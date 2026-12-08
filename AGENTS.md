# StormVector agent handoff

StormVector is a US-focused desktop weather workstation. The app uses React,
TypeScript, Vite and MapLibre for the UI, and Tauri 2/Rust for native windows,
weather fetching and GRIB decoding. Start with [README.md](README.md) for setup.
The Vite preview is useful for UI work; use the native dev app to verify Tauri
commands, packaged resources, separate windows and process cleanup.

## Where to start

| Area | Entry points |
| --- | --- |
| Map workstation, place search, preferences, playback controls, hazards | `src/App.tsx`, `src/App.css`, `src/components/MapCanvas.tsx` |
| Live radar and satellite | Timeline hooks in `src/hooks/`, data clients in `src/services/` |
| HRRR future radar | `src/hooks/useFutureRadarTimeline.ts`, `src/services/futureRadar.ts`, native code in `src-tauri/src/` |
| Current conditions and sidebar forecast | `src/hooks/useLocationWeather.ts`, `src/services/weatherData.ts` |
| Forecast Briefing | `src/components/WeatherDeskWindow.tsx`, `src/services/forecastBriefing.ts`, native window/source-link commands in `src-tauri/src/lib.rs` |
| Shared weather visuals | `src/components/WeatherIcon.tsx`, `ForecastTemperature.tsx` and `weatherVisuals.css` in the same directory |
| Linux packaging | `.github/workflows/linux-build.yml`, `scripts/prepare-decoders.mjs`, [Linux notes](docs/linux-arch.md) |

## Product decisions worth preserving

- Keep the map prominent and the controls compact. Reuse the briefing's icons,
  temperature colors and readable warning/watch labels in both themes.
- Forecast Briefing loads sources automatically for the selected map pin:
  NWS hourly and model precipitation comparisons over 24 hours, NWS day/night
  periods for days 1-3 and 4-7, GFS/Euro IFS via Open-Meteo for days 8-15, and
  NOAA CPC for seasonal outlooks. NWS alerts are independent of model guidance.
  No AI, Ask Luna, API key UI or model-source dropdowns. The first section of
  [the briefing notes](docs/storm-desk.md) describes the current view; the native
  model-tool section documents retained code and historical workflows.
- Keep missing weather values distinct from dry/zero. Hourly model totals
  describe the hour **ending** at the timestamp; NWS periods have a start and
  an end. Match intervals before comparing sources. Don't infer precise
  probabilities from deterministic model totals.
- When changing radar playback, verify the shown time matches the image
  actually displayed, including warm-up and missing frames. Test pan/zoom,
  not just a stationary loop. Keep Windows decoder subprocesses hidden and
  verify clean shutdown on the packaged app if changing their lifecycle.
- Preserve saved places, preferences, and unrelated local changes. Never
  commit local `.env` files, credentials, generated decoders, or installers.
  Don't publish, reinstall, or replace an active app unless requested.

## Build and verify

```sh
npm ci
npm run tauri:dev
npm run lint
npm run build
node scripts/check-forecast-briefing.mjs
cargo test --manifest-path src-tauri/Cargo.toml --locked --lib
```

Tauri dev uses port 1420; check for an existing dev server before starting a
second copy. Add `--live` to the briefing check for an optional public-endpoint
smoke test. Check both themes and the default-sized window for visual changes.

For a requested Windows release, use `npm run tauri:build -- --bundles nsis`.
The x64 installer goes under `src-tauri/target/release/bundle/nsis/`. The
build prepares bundled decoder resources. Keep version metadata aligned in
`package.json`, its lockfile, `src-tauri/Cargo.toml`, its lockfile,
`src-tauri/tauri.conf.json`, `src/App.tsx`, and the README when bumping.

Linux Build runs on qualifying pushes to `main` or by manual dispatch. CI uses
the repository secret `VITE_CARTO_BASEMAP_KEY`; do not put its value in the
repo. Verify the run for the exact pushed SHA and confirm that AppImage,
Debian, and RPM all appear in its Artifacts section. A docs-only change to
this file does not trigger packaging. Distinguish built, installed, and
tested on the target system when handing off a release.
