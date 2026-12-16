# Acontese AMD Legacy — English launcher build

This repository contains the Windows GitHub Actions build setup for the English-translated Acontese AMD Legacy v0.2.0 source.

## Add the source archive

Upload `amd-vega64-ui-english.zip` (the prepared translated source archive) to the repository root and commit it. The workflow expects the ZIP to contain `acontese-amd-legacy/launcher/Cargo.toml`.

## Build

Every push to `main` that changes the archive or workflow starts a Windows x64 MSVC build. The workflow runs the locked Cargo build and tests, then uploads `AconteseAMDLegacy.exe` as the artifact `amd-vega64-launcher-windows-x64`.

To download it: open the repository's **Actions** tab, select the successful **Windows launcher build** run, and download the artifact at the bottom of the run page.

## Important limitations

- The artifact is the launcher executable, not the complete game or game assets.
- The upstream project targets Radeon RX 580 / Polaris. Radeon RX Vega 64 support is not established by this build and must be tested separately.
- A successful compile does not prove that the launcher or game works correctly on a Vega 64.
