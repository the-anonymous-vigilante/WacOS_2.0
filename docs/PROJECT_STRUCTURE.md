# WacOS Project Structure & Module Map

This guide maps every directory, source module, build target, icon pack, script, and documentation folder in the WacOS repository.

## Root Files

| File | Purpose |
|---|---|
| `build.cmd` | Master MSVC (`cl.exe`) build script for all apps, shell, installer, and title-bar DLLs |
| `README.md` | Project overview, screenshots, feature guide, safety notes, and build instructions (English) |
| `README.pt-BR.md` | Portuguese (Brazil) project documentation |
| `CONTRIBUTING.md` | Contribution rules and guidelines |
| `LICENSE` | WacOS Source-Available License |
| `THIRD-PARTY-NOTICES.md` | Third-party licenses (`stage-manager-for-windows`, `perfect-freehand`) |
| `.gitignore` | Excludes build outputs (`bin/`, `dist/`), local caches, and personal/local asset packs |

## CI & Repository Metadata (`.github/`)

- `.github/workflows/build.yml` — GitHub Actions workflow (`windows-2022`) running `build.cmd` and `build.cmd janelas` on pushes to `main`.
- `.github/FUNDING.yml` — Funding metadata.

## Source Code (`src/`)

All native Win32 / Direct2D / DirectComposition C++20 source code is organized into 27 modules under `src/`:

### Core Shell, Shared Code & Window Integration

| Folder | Output Binary | Role |
|---|---|---|
| `src/shell/` | `bin/WacOSShell.exe` | Main desktop shell (menu bar, Dock, Spotlight, Control Center, Notification Center, Mission Control, Launchpad, Stage Manager, Quick Look, Dynamic Island, Siri UI, Liquid Glass, desktop, lock/watchdog) |
| `src/comum/` | Header-only / `.inc` | Shared headers: executable names (`nomes.h`), localization (`idioma*.inc`), Liquid Glass/shadows (`vidro.h`, `sombra.h`, `composicao.h`), game detection (`jogos.h`), theme helpers (`leopard.h`, `semaforo.h`), Siri/weather/symbols |
| `src/menu/` | `bin/obj/context_menu.obj` | macOS-style context menus layered over native Windows shell extensions |
| `src/janelas/` | `bin/WacOSWindow.dll`, `WacOSWindow32.dll`, `WacOSGancho.dll`, `WacOSGancho32.dll` | Injected macOS title bars & traffic lights (64-bit & 32-bit DLLs + fixed hook loader `gancho.cpp`) |
| `src/titulos/` | `bin/WacOSTitleBars.exe` | Standalone macOS title bars runner without replacing the shell |
| `src/dialogo/` | `bin/DialogoMac.dll` | macOS-style Open/Save file dialog hook |
| `src/setup/` | `bin/WacOSSetup.exe` | Unified GUI installer, updater, and uninstaller |

### Built-in macOS-Style Applications

| Folder | Output Binary | App |
|---|---|---|
| `src/finder/` | `bin/WacOSFinder.exe` | Finder file manager (tabs, tags, folder colors, thumbnails, search, Cover Flow) |
| `src/ajustes/` | `bin/WacOSSettings.exe` | System Settings (themes, Dock, menu bar, Apple Intelligence & Siri, Software Update) |
| `src/monitor/` | `bin/WacOSActivityMonitor.exe` | Activity Monitor (CPU, memory pressure, processes) |
| `src/terminal/` | `bin/WacOSTerminal.exe` | Terminal (PowerShell & Command Prompt host) |
| `src/calculadora/` | `bin/WacOSCalculator.exe` | Calculator |
| `src/notas/` | `bin/WacOSNotes.exe` | Notes (rich editor, ink/drawing via `tinta.h`, Writing Tools) |
| `src/captura/` | `bin/WacOSScreenshot.exe` | Screenshot (`Win+Shift+3/4/5`) |
| `src/preview/` | `bin/WacOSPreview.exe` | Preview (images and PDFs) |
| `src/lembretes/` | `bin/WacOSReminders.exe` | Reminders |
| `src/calendario/` | `bin/WacOSCalendar.exe` | Calendar (with public holidays) |
| `src/textedit/` | `bin/WacOSTextEdit.exe` | TextEdit |
| `src/relogio/` | `bin/WacOSClock.exe` | Clock (world clock & alarms) |
| `src/clima/` | `bin/WacOSWeather.exe` | Weather |
| `src/contatos/` | `bin/WacOSContacts.exe` | Contacts |
| `src/fotos/` | `bin/WacOSPhotos.exe` | Photos |
| `src/timemachine/` | `bin/WacOSTimeMachine.exe` | Time Machine |
| `src/musica/` | `bin/WacOSMusic.exe` | Music |
| `src/quicktime/` | `bin/WacOSQuickTime.exe` | QuickTime Player |
| `src/forcar/` | `bin/WacOSForceQuit.exe` | Force Quit Applications (`Ctrl+Alt+Esc`) |

### Developer & Test Utilities (`src/tools/`)

| File | Output / Purpose |
|---|---|
| `src/tools/menu_teste.cpp` | `bin/ferramentas/MenuTeste.exe` — context menu test harness |
| `src/tools/dialogo_teste.cpp` | `bin/ferramentas/DialogoTeste.exe` — Open/Save dialog test harness |
| `src/tools/bandeja_teste.cpp` | `bin/ferramentas/BandejaTeste.exe` — system tray test prototype |
| `src/tools/perfil.cpp` | Performance / profiling helper |
| `src/tools/svg2png.cpp` | SVG-to-PNG conversion utility |

## Installer Scripts (`instalador/`)

- `instalador/instalar.cmd` / `instalador/instalar.ps1` — Command-line & PowerShell installer
- `instalador/atualizar.cmd` — Update script
- `instalador/desinstalar.cmd` / `instalador/desinstalar.ps1` — Uninstaller
- `instalador/README.txt` — Quick install, shortcut, and uninstall instructions

## Build, Asset & VM Tooling (`tools/`)

- **Build & Packaging:** `recursos.ps1` (generates `.ico` and `VERSIONINFO` `.rc` files), `versao.ps1` (version stamping), `empacotar.ps1` (builds `dist/WacOS-<date>.zip`), `publicar.ps1`, `atualizar-github.ps1`, `baixar-apple.ps1`
- **Icons, Cursors & Assets:** `baixar-icones.ps1`, `icones-goldengate.py`, `icones-leopard.py`, `icones-leopard-desenhados.py`, `icones-mactahoe.ps1`, `icones-sistema.ps1`, `icones-sistema-extra.ps1`, `icones-sistema.py`, `aqua_icone.py`, `cursor-leopard.py`, `logo-wacos.py`, `mapa-mundi.py`, `semaforo-mac27.py`, `icones-lista.txt`
- **System Integration & Checks:** `dialogo-ligar.ps1`, `dialogo-desligar.ps1`, `musica-registrar.ps1`, `quicktime-registrar.ps1`, `travar-atualizacoes.ps1`, `idioma-conferir.py`
- **VM & Reverse-Engineering Helpers:** `criar-vm-authux.ps1`, `vm-*.ps1`, `vm-windows-mac-rsrc.cs`, `gancho-chrome/desmonta.py`, `gancho-chrome/simbolos.py`

## Icon Packs (`icones/`)

- `icones/sequoia/` — macOS Sequoia PNG icon pack (+ `api-cache/`)
- `icones/tahoe/` & `icones/tahoe-macosicons/` — macOS Tahoe icon packs (+ `api-cache/`)
- `icones/simbolos/` — SF Symbols assets
- `icones/menubar/` — Menu bar status & utility icons
- `icones/extra/` — Additional application icons
- `icones/bloqueio/` — Lock screen icons

## Documentation, Themes & Test Artifacts (`docs/`)

- **Core Docs:** `docs/BRIEFING.md`, `docs/dock-e-barra-de-menus.md`, `docs/sem-explorer.md`, `docs/estudo-bandeja.md`, `docs/problemas-conhecidos.md`, `docs/pendencias.md`, `docs/nativo-mudancas-boas.md`, `docs/debloat.md`, `docs/registro-mudancas.txt`
- **Visual Assets:** `docs/logo.png`, `docs/logo-256.png`, `docs/screenshots/`, `docs/fotos-ilha/`, `docs/diagnostico/`
- **Windhawk Mods & Backups:** `docs/windhawk/` (including `docs/windhawk/bloqueio-sequoia/` under GPL-3.0) and `docs/backup-desktopini/`
- **VM / Debloat / Test Logs & Captures:** `docs/debloat-*.ps1`, `docs/iniciar-com-windows.ps1`, `docs/teste-powershell.ps1`, `docs/backup-*.json`, `docs/vm-*`, `docs/authux-*`
