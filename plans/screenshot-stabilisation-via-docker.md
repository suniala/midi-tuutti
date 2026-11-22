# Screenshot stabilisation via Docker container — background and plan

Status: **deferred** (considered too complicated for now). Current state: UI tests pass locally
pixel-perfect; the `ui-test` CI job fails on small anti-aliasing differences (see below).

## What exists today

- JUnit 5 (jupiter 5.14.4 / platform-launcher 1.14.4), TestFX 4.0.18 (`testfx-core` +
  `testfx-junit5`), `org.testfx:openjfx-monocle:21.0.2` (Monocle is NOT shipped in the JavaFX 25
  jars; no Xvfb on runners).
- `test` / `updateScreenshots` Gradle tasks configured headless: `glass.platform=Monocle`,
  `monocle.platform=Headless`, `prism.order=sw`, `prism.text=t2k` (note: no-op in JavaFX 25 — T2K
  classes are gone from the jar), `testfx.robot=glass`, `java.awt.headless=true`,
  `midituutti.noAudio=true` (engine falls back to a no-op MIDI receiver; GitHub runners have no
  sound device and Gervill's `open()` throws `MidiUnavailableException` there).
- POC test `UiPocTest`: loads `measures-44-34-58.mid` via `RootView`, stage pinned to 704x440
  (min/max locked too; headless Monocle has no decorations so scene == window == 704x440),
  screenshot `player-01-initial`, presses `Right` (">" button shortcut; jumping starts playback,
  so the test presses `Space` to stop before the stable second shot), screenshot
  `player-02-next-measure`.
- Goldens in `src/test/resources/midituutti/ui/screenshots/`; `Screenshot.kt` does pixel-perfect
  ARGB compare, writes actual + red diff PNGs to `build/screenshots-failures/` on mismatch;
  `./gradlew updateScreenshots` regenerates goldens (run on the dev machine, commit PNGs).
- Test-only `test-style.css` pins `.root` to the bundled `DejaVu Sans Mono` (bold) so controls
  don't fall back to OS fonts via fontconfig.
- CI (`.github/workflows/gradle.yml`): `test` job matrix = ubuntu on every push, +windows/macos
  only on PRs and `v*` tags (`-PexcludeUiTests` elsewhere); `ui-test` job on `ubuntu-latest` runs
  `./gradlew test --tests "midituutti.ui.*"` and uploads `build/screenshots-failures/` +
  test results as `ui-screenshot-failures` artifact on failure.

## CI failure analysis (from the `ui-screenshot-failures` artifact)

- First failure was an image **size** mismatch → fixed by pinning the stage to 704x440.
- Remaining failure: `player-01-initial` differs in 4426 px (1.43%), bbox spanning the whole
  window, **all on text glyph edges**; glyph positions/layout identical. Channel deltas:
  3306 px at ±1, 832 at ±2, 141 at ±3, ~148 px at ±19–22 (max 22).
- Ruled out locally:
  - Font file selection: goldens byte-identical when fontconfig is restricted to only the bundled
    `DejaVuSansMono-Bold.ttf`, and when hintstyle/lcdfilter/rgba are forced to `hintfull` etc.
    → bundled font (loaded via `Font.loadFont`) always wins; fontconfig rendering props don't
    affect JavaFX text.
  - Pipeline: SW + gray AA on both sides.
- **Root cause**: `libjavafx_font_freetype.so` inside `javafx-graphics-25.0.5-linux.jar` links the
  SYSTEM `libfreetype.so.6` (verified with `ldd`). Dev machine = Linux Mint 22.1, freetype
  2.13.2; `ubuntu-latest` (2026) ships a newer freetype → same glyph outlines, slightly different
  hinting/AA coverage → the ±1–3 noise. Pixel-perfect matching across different OS/freetype
  versions is not achievable.

## Options considered

1. **Tolerance-based compare** in `Screenshot.kt`: fail only if any pixel's max channel delta
   exceeds a threshold (e.g. 32; observed CI noise maxes at 22, real text/layout changes produce
   deltas ~100+ on glyph interiors), keep diff-count reporting and failure artifacts. Simple,
   works without containers. Slight risk of missing very small text changes.
2. **Ship a pinned `libfreetype.so.6`** via `LD_LIBRARY_PATH` in tests — per-arch binaries, fragile.
3. **Generate goldens on the CI runner** (workflow_dispatch job running `updateScreenshots`) —
   identical environment by construction, but abandons "goldens from the dev machine".
4. **`runs-on: ubuntu-24.04`** instead of `ubuntu-latest` — pins freetype on the CI side only;
   dev machine still differs.
5. **Docker container for tests (the plan below)** — pins freetype/fontconfig/glibc for BOTH dev
   machines and CI, so pixel-perfect goldens work everywhere.

## Plan: run UI tests in a pinned Docker image (option 5)

1. `docker/Dockerfile.test`:
   - `FROM eclipse-temurin:25-jdk-noble@sha256:<pinned digest>` (digest pin freezes freetype).
   - `apt-get install fontconfig`; copy only the bundled `DejaVuSansMono-Bold.ttf` into
     `/usr/share/fonts/truetype/midituutti/` so fontconfig sees exactly one font.
   - Point `FONTCONFIG_FILE` at a repo-pinned `fonts.conf` for that dir (verified locally to render
     byte-identically to a full system font set).
2. CI `ui-test` job: build the image with `docker/build-push-action@v6` using
   `cache-from: type=gha` / `cache-to: type=gha,mode=max` + `load: true` (warm cache → build takes
   seconds; no need for change-detection logic), then
   `docker run --rm -v "$GITHUB_WORKSPACE:/work" -v "$HOME/.gradle:/gradle-home" -e GRADLE_USER_HOME=/gradle-home -w /work midi-tuutti-test ./gradlew test --tests "midituutti.ui.*"`.
   Artifact upload unchanged (workspace is mounted).
3. Base image mirror: push `eclipse-temurin:25-jdk-noble` to GHCR once and base the Dockerfile on
   the GHCR copy — avoids Docker Hub anonymous rate limits and speeds cold pulls.
4. Gradle cache inside the container: keep `gradle/actions/setup-gradle@v4` on the host (caches
   distro + deps across runs) and mount `~/.gradle`; mind root-owned files — run the container
   with `--user $(id -u):$(id -g)` or mount a dedicated `actions/cache` dir instead.
5. Dev workflow: wrapper script (e.g. `scripts/gradlew-docker.sh`) running the same image with the
   repo mounted; `./gradlew updateScreenshots` MUST also go through the container so goldens come
   from the pinned image ("goldens from my machine" → "goldens from the image").
6. Belt and braces: keep the tolerance threshold from option 1 in `Screenshot.kt` even with the
   container.
7. Engine tests stay on the plain host runner; only `ui-test` uses the container.

Trade-offs noted: devs need Docker; cold-cache CI runs are a few minutes slower; container runs
as root by default (cache-volume permissions).
