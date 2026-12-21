# Tricyclette Racing Manager — V6.5 Unified RC2 Test Preview (Post-Deploy Patch)

- **Source Repository:** `TricycletteRacingManager` (`integration/v65-unified-visual-rc1`)
- **Final Integrated Source Commit:** `b999d4de8fa4a2298b8116be1f4f0781d714930a`
- **Previous Deployed Preview (Rollback Reference):** `e55db8acb0aa240ecc8dcd4602ef3c2644e4eee3`
- **Unity Version:** `6000.2.15f1` (`m_ShowUnitySplashScreen: 0`, `m_ShowUnitySplashLogo: 0`)
- **Build Date:** 2026-12-21

## Included Patch Scope (`38979dc6..b999d4de`)
- `38d00e1` (`TRM-V65-POSTDEPLOY-01`): Feedback routing, garage tyre fit, timing touch scroll, Q2 second run, P/Q sectors, 3-decimal precision, Hub polish, Grid back-nav, Race start HUD & filter, single CCW landscape.
- `0e7e246` (`TRM-V65-POSTDEPLOY-04`): Authoritative `TeamPracticeProgrammeReadModel` binding in Qualifying `SETUP` with `CommittedTeamSetup`, 3 read-only driver tabs, and Parc Fermé lock.
- `b999d4d` (`TRM-V65-POSTDEPLOY-06`): Recorded historical session weather, race-start panel placeholders, orientation pause token.
- **Excluded:** Uduntu Phase C (not merged or deployed).

## Automated Verification (`b999d4de8fa4a2298b8116be1f4f0781d714930a`)
- `./scripts/build-check.sh`: **PASS** (`0` errors)
- `./scripts/run-tests.sh`: **1,020 / 1,020 PASS** (`0` failures)
- `./scripts/run-unity-parity-tests.sh`: **16 / 16 PASS** (`0` failures)

## Validated WebGL Artifact SHA-256 Hashes
| Artifact | SHA-256 |
|---|---|
| `Build/WebGL.data` | `b654c869355b08808da9fdc65830b30edd7a7db79bd7f0c2bd39dbe4985459e2` |
| `Build/WebGL.wasm` | `796fd7b0b27601a548a53622ab354aadeec93733dd0e48022c135c23d16b6255` |
| `Build/WebGL.framework.js` | `055ec36c098efa51c0af82a9472bf5298798237accff60d2df1a6bc4b0b833cb` |
| `Build/WebGL.loader.js` | `85a04de5843a15db52ef7ce370112c1fca242bfd7d8f7b3cdbc8de77745c4b84` |
| `index.html` | `fa4a8e328517d9a0bdfc883dfeaa16d4adec9f2edab496d54483d0bb675bfa37` |
| `media/loading.mp4` | `93a1b18f2f2ae920904fc520b835f76454f8c997b5ca1e4c87664d9df5faee39` |
| `media/loading_poster.jpg` | `37ed0442ab07183993cbcfb8e2f66425e3841ba0d1a54561de0c3baa10c7b967` |
