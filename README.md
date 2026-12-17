# 🔧 MCU-Entwicklung mit VS Code: STM32 · ESP32 · Arduino

> Ein Setup für Linux **und** Windows: **CMake** zum Bauen, **clangd** für Autovervollständigung und Hover-Doku, kurze Befehle im Terminal (`b`, `f`, `m`).

![Linux](https://img.shields.io/badge/Linux-Ubuntu_26.04-E95420?logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6?logo=windows&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-clangd-007ACC?logo=visualstudiocode&logoColor=white)
![CMake](https://img.shields.io/badge/Build-CMake_%2B_Ninja-064F8C?logo=cmake&logoColor=white)

---

## 📑 Inhalt

1. [Für wen ist dieses Setup?](#-für-wen-ist-dieses-setup)
2. [Überblick](#-überblick)
3. [Spickzettel für den Alltag](#-spickzettel-für-den-alltag)
4. [Setup Linux (Ubuntu)](#-setup-linux-ubuntu)
5. [Setup Windows](#-setup-windows)
6. [VS Code (beide Systeme)](#-vs-code-beide-systeme)
7. [Neues Projekt starten](#-neues-projekt-starten)
8. [.gitignore](#-gitignore)
9. [Fehlerbehebung](#-fehlerbehebung)
10. [Updaten & Aufräumen](#-updaten--aufräumen)

---

## 🎯 Für wen ist dieses Setup?

Dieses Setup ist das **„Profi-Fundament“**: Es nutzt direkt die Werkzeuge, auf denen auch die Hersteller-Tools aufbauen (CMake bei ST, `idf.py` bei Espressif), ohne zusätzliche Komfort-Schicht dazwischen.

### ✅ Passt gut, wenn du …

- gerne im **Terminal** arbeitest und Befehle lieber tippst als klickst
- **verstehen willst, was beim Bauen passiert** (CMake, Toolchain, Linker-Script, Flashen)
- **Linux** nutzt oder zwischen Linux und Windows wechselst
- mehrere Plattformen (STM32, ESP32, Arduino) **mit demselben Ablauf** bedienen willst
- **schnelles, genaues IntelliSense** willst (clangd statt Microsoft C/C++)
- **unabhängig vom Editor** bleiben willst. Dasselbe Projekt baut auch in Neovim, CLion, code-server oder in CI/CD
- in einem **Team oder Industrie-Umfeld** arbeitest bzw. dich darauf vorbereitest, wo CMake, Git und das Terminal Standard sind (z.B. ROS2, Formula Student)
- immer die **aktuellsten Framework-Versionen** direkt vom Hersteller willst

### ❌ Eher nicht, wenn du …

| Du willst … | Dann besser |
|---|---|
| möglichst **alles per Mausklick**, mit grafischen Menüs | offizielle Extensions: **STM32Cube for VS Code**, **ESP-IDF-Extension** |
| **schnell etwas zusammenstecken** mit Arduino-Libraries | **PlatformIO** oder die **Arduino IDE** |
| **viele verschiedene Boards** ohne Toolchain-Gedanken | **PlatformIO** |
| **ein RTOS für alle Hersteller** (STM32, ESP32, nRF …) | **Zephyr RTOS** (`west`) |
| eine **voll integrierte IDE** mit allem eingebaut | **CLion** (für Studenten gratis) oder **STM32CubeIDE** |
| zum ersten Mal überhaupt programmieren | erst **Arduino IDE**, dann hierher wechseln |

> 💡 Die Wege schliessen sich nicht aus. Projekte aus diesem Setup sind normale CMake- bzw. ESP-IDF-Projekte und lassen sich jederzeit auch mit den offiziellen Extensions oder in CLion öffnen. Die Befehle `b`, `f` und `m` sind nur eine persönliche Abkürzung. Das Projekt selbst baut auch ohne sie.

---

## 🧭 Überblick

| Plattform | Framework | Build | Flashen | Konfiguration |
|---|---|---|---|---|
| **STM32** | STM32Cube HAL | CubeMX → CMake + Ninja | OpenOCD (Linux) / STM32CubeProgrammer (Windows) | STM32CubeMX |
| **ESP32 / -C3 / -S3** | ESP-IDF | `idf.py` (CMake) | `idf.py flash` | `idf.py menuconfig` |
| **Arduino (AVR)** | Arduino | PlatformIO | `pio run -t upload` | `platformio.ini` |

**Wie es zusammenspielt:**

```
 CMakeLists.txt ──► CMake ──► Ninja ──► Cross-Compiler ──► firmware.elf ──► Board
                     │
                     └──► compile_commands.json ──► clangd ──► VS Code (Hover, Autocomplete)
```

**Extensions:** nur `clangd`, `CMake Tools` (optional) und `Cortex-Debug` (für das STM32-Debugging). Der Rest läuft über das Terminal.

> **STM32CubeMX oder MX2?** Das klassische **STM32CubeMX** deckt alle gängigen Chips ab (F1, F4, G4, L4, H7 …). **MX2** brauchst du nur für die neuen HAL2-Serien (ab STM32C5).

---

## ⚡ Spickzettel für den Alltag

| Befehl | Funktion |
|---|---|
| `b` | **bauen**: erkennt ESP-IDF, PlatformIO oder CMake automatisch und aktualisiert dabei clangd |
| `f` | **flashen** |
| `m` | **serieller Monitor** (beenden mit `Ctrl+]` bzw. `Ctrl+T` `Ctrl+X`) |
| `idf` | ESP-IDF-Umgebung laden |
| `cubemx` | STM32CubeMX starten |
| `newmcu esp32 <name>` | neues ESP32-Projekt aus der Vorlage |
| `newmcu stm32 <name>` | neues STM32-Projekt aus der Vorlage |
| `F5` in VS Code | STM32 debuggen (Breakpoints) |

```bash
# ESP32-C3: vom neuen Projekt zum blinkenden Board
newmcu esp32 projekt && idf && idf.py set-target esp32c3 && b && f && m
```

---

## 🐧 Setup Linux (Ubuntu)

> Alle Blöcke einfach ins Terminal kopieren (Kitty oder das VS-Code-Terminal). Jeder Schritt kann gefahrlos mehrmals ausgeführt werden.

### 1. Pakete

```bash
sudo apt update
sudo apt install -y cmake ninja-build clangd git python3 python3-venv python3-pip \
  gcc-arm-none-eabi gdb-multiarch openocd stlink-tools \
  wget flex bison gperf ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
sudo usermod -aG dialout "$USER"
```

> ⏳ Das dauert ein paar Minuten, weil `gcc-arm-none-eabi` 1–2 GB gross ist.
> ⚠️ Danach **einmal ab- und wieder anmelden**, sonst gibt es keinen Zugriff auf `/dev/ttyUSB*`. VS Code neu zu starten reicht nicht.

### 2. ESP-IDF

```bash
mkdir -p ~/esp && cd ~/esp
[ -d esp-idf ] || git clone -b v5.5 --recursive --depth 1 --shallow-submodules \
  https://github.com/espressif/esp-idf.git
./esp-idf/install.sh esp32,esp32c3,esp32s3
cd ~
```

> Den Chip-Typ **musst** du hier angeben. Der ESP32-C3 ist RISC-V und braucht eine andere Toolchain als der ESP32 oder S3 (Xtensa). Einen Chip später nachrüsten: `~/esp/esp-idf/install.sh esp32c6`.
> Eine neuere Version (v6.x) installierst du mit einem anderen `-b`-Tag.

### 3. STM32CubeMX

1. Von <https://www.st.com/stm32cubemx> die Linux-Version herunterladen (Login bei myST nötig).
2. Den Installer starten und als Pfad `~/STM32CubeMX` wählen, also **nicht** den Ordner, in dem der Installer liegt.
3. In CubeMX unter **Help → Manage embedded software packages** das Paket deiner Serie installieren (z.B. STM32F4).

### 4. clangd global konfigurieren

```bash
mkdir -p ~/.config/clangd
cat > ~/.config/clangd/config.yaml <<'EOF'
# Entfernt GCC-Flags, die clang nicht kennt (v.a. ESP32/Xtensa/RISC-V)
CompileFlags:
  Remove:
    - -mlongcalls
    - -mtext-section-literals
    - -fstrict-volatile-bitfields
    - -fno-tree-switch-conversion
    - -mfix-esp32-psram-cache-issue
    - -mdisable-hardware-atomics
    - -fno-shrink-wrap
    - -fcyclomatic-complexity
    - -specs=*
    - -march=*
    - -mabi=*
  Add:
    - -Wno-unknown-warning-option
EOF
```

### 5. VS Code: Extensions und Settings

```bash
code --install-extension llvm-vs-code-extensions.vscode-clangd
code --install-extension ms-vscode.cmake-tools
code --install-extension marus25.cortex-debug
```

Settings automatisch ergänzen (legt vorher ein Backup an):

```bash
S=~/.config/Code/User/settings.json
mkdir -p "$(dirname "$S")"; [ -f "$S" ] || echo '{}' > "$S"; cp "$S" "$S.bak"
python3 - "$S" "$HOME" <<'EOF'
import json, re, sys
p, h = sys.argv[1], sys.argv[2]
raw = re.sub(r',(\s*[}\]])', r'\1', re.sub(r'^\s*//.*$', '', open(p).read(), flags=re.M))
d = json.loads(raw or '{}')
d.update({
  "C_Cpp.intelliSenseEngine": "disabled",
  "clangd.arguments": [
    f"--query-driver=/usr/bin/arm-none-eabi-*,{h}/.espressif/tools/**/bin/*-gcc*,/usr/bin/avr-*,{h}/.platformio/packages/**/bin/*",
    "--background-index", "--header-insertion=never", "--clang-tidy"],
  "cmake.configureOnOpen": False,
})
json.dump(d, open(p, "w"), indent=2); print("✓ Settings ergänzt")
EOF
```

### 6. Shell-Befehle

```bash
for rc in ~/.zshrc ~/.bashrc; do
  [ -f "$rc" ] || continue
  sed -i '/# >>> mcu-setup >>>/,/# <<< mcu-setup <<</d' "$rc"
  cat >> "$rc" <<'EOF'
# >>> mcu-setup >>>
alias idf='. $HOME/esp/esp-idf/export.sh >/dev/null && echo "✓ ESP-IDF geladen"'
cubemx() { (cd ~/STM32CubeMX && nohup ./STM32CubeMX >/dev/null 2>&1 &) }

_is_idf() { [[ -f sdkconfig || -f sdkconfig.defaults || -f main/CMakeLists.txt ]]; }
_is_pio() { [[ -f platformio.ini ]]; }

b() {
  if _is_pio; then pio run && pio run -t compiledb
  elif _is_idf; then command -v idf.py >/dev/null || idf
    idf.py build && ln -sf build/compile_commands.json .
  elif [[ -f CMakePresets.json ]]; then
    cmake --preset Debug && cmake --build build/Debug && ln -sf build/Debug/compile_commands.json .
  else
    cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON && cmake --build build \
      && ln -sf build/compile_commands.json .
  fi
}

f() {
  if _is_pio; then pio run -t upload
  elif _is_idf; then idf.py flash
  else
    local elf; elf=$(find build -maxdepth 2 -name '*.elf' | head -1)
    local tgt=${STM32_TARGET:-$(cat .target 2>/dev/null || echo stm32f4x)}
    openocd -f interface/stlink.cfg -f "target/${tgt}.cfg" -c "program $elf verify reset exit"
  fi
}

m() {
  if _is_pio; then pio device monitor
  elif _is_idf; then idf.py monitor
  else python3 -m serial.tools.miniterm "${1:-/dev/ttyACM0}" "${2:-115200}"; fi
}

newmcu() {
  local t="$HOME/dev/templates/$1"
  [[ -d "$t" ]] || { echo "Vorlagen: $(ls ~/dev/templates)"; return 1; }
  cp -r "$t" "./$2" && cd "$2" && git init -q && echo "✓ $2 erstellt"
}
# <<< mcu-setup <<<
EOF
done
exec $SHELL
```

Test: `type b f m newmcu cubemx` muss überall „shell function“ melden.

### 7. Vorlagen

```bash
mkdir -p ~/dev/templates

# --- ESP32 ---
T=~/dev/templates/esp32
[ -d $T ] || cp -r ~/esp/esp-idf/examples/get-started/blink $T
rm -f $T/pytest_*.py $T/README.md $T/sdkconfig.defaults.esp32?*

# --- STM32 ---
T=~/dev/templates/stm32
mkdir -p $T/.vscode
echo "stm32f4x" > $T/.target
```

Danach noch die [`.gitignore`](#-gitignore) in beide Vorlagen legen und die [`launch.json`](#stm32-debugging-launchjson) in `~/dev/templates/stm32/.vscode/` speichern.

---

## 🪟 Setup Windows

> Alles läuft **nativ unter Windows** in der PowerShell, ohne WSL. Unter WSL bräuchtest du für USB `usbipd-win`, und das ist umständlicher.
> Die Befehle führst du in **PowerShell** aus (`Win+X` → *Terminal*).

### 1. Grundwerkzeuge mit winget

```powershell
winget install --id Git.Git -e
winget install --id Microsoft.VisualStudioCode -e
winget install --id Python.Python.3.12 -e
winget install --id LLVM.LLVM -e          # enthält clangd
winget install --id Espressif.EIM -e      # ESP-IDF Installation Manager
```

Danach PowerShell **neu öffnen**, damit `PATH` aktualisiert ist. Skripte musst du einmalig erlauben:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 2. ESP-IDF mit EIM

1. **ESP-IDF Installation Manager** aus dem Startmenü starten.
2. **Easy Installation** wählen. Für eine bestimmte Version oder einen eigenen Pfad nimmst du *Custom Installation*.
3. Standardpfad: `C:\Espressif`. EIM installiert die Toolchains aller Chips, also auch die für den C3.

> USB-Treiber: Viele ESP32-Boards brauchen den **CP210x**- oder **CH340**-Treiber vom Hersteller. Der Port erscheint dann im Geräte-Manager als `COM3`, `COM4` usw.

### 3. STM32: CubeMX + CubeCLT

| Tool | Wofür | Download |
|---|---|---|
| **STM32CubeMX** | Pins/Clocks konfigurieren, Code generieren | <https://www.st.com/stm32cubemx> |
| **STM32CubeCLT** | ARM-GCC, CMake, Ninja, GDB, STM32CubeProgrammer, ST-LINK-GDB-Server, ST-Link-Treiber | <https://www.st.com/stm32cubeclt> |

Beide mit den Standardpfaden installieren (`C:\ST\...`). Die CubeCLT trägt ihre Tools in den `PATH` ein. Prüfen kannst du das so:

```powershell
arm-none-eabi-gcc --version; cmake --version; ninja --version; STM32_Programmer_CLI --version
```

### 4. clangd global konfigurieren

```powershell
New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\clangd" | Out-Null
@'
CompileFlags:
  Remove: [-mlongcalls, -mtext-section-literals, -fstrict-volatile-bitfields,
           -fno-tree-switch-conversion, -mfix-esp32-psram-cache-issue,
           -mdisable-hardware-atomics, -fno-shrink-wrap, -fcyclomatic-complexity,
           -specs=*, -march=*, -mabi=*]
  Add: [-Wno-unknown-warning-option]
'@ | Set-Content "$env:LOCALAPPDATA\clangd\config.yaml"
```

### 5. VS Code

```powershell
code --install-extension llvm-vs-code-extensions.vscode-clangd
code --install-extension ms-vscode.cmake-tools
code --install-extension marus25.cortex-debug
```

`Ctrl+Shift+P` → **Preferences: Open User Settings (JSON)** öffnen und diese Einträge hinzufügen:

```jsonc
"C_Cpp.intelliSenseEngine": "disabled",
"clangd.arguments": [
  "--query-driver=C:/ST/**/arm-none-eabi-*.exe,C:/Espressif/tools/**/*-gcc.exe,C:/Users/*/.platformio/packages/**/*-gcc.exe",
  "--background-index",
  "--header-insertion=never"
],
"cmake.configureOnOpen": false,
"terminal.integrated.defaultProfile.windows": "PowerShell"
```

### 6. PowerShell-Befehle

```powershell
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Force $PROFILE | Out-Null }
$block = @'
# >>> mcu-setup >>>
function idf {
  $s = Get-ChildItem "C:\Espressif" -Recurse -Filter "Microsoft.*PowerShell_profile.ps1" -ErrorAction SilentlyContinue | Select-Object -First 1
  if ($s) { . $s.FullName; Write-Host "✓ ESP-IDF geladen" }
  else { Write-Host "Aktivierungsskript nicht gefunden – ESP-IDF-PowerShell aus dem Startmenü verwenden" }
}
function cubemx { Start-Process "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeMX\STM32CubeMX.exe" }
function _isIdf { (Test-Path sdkconfig) -or (Test-Path sdkconfig.defaults) -or (Test-Path main/CMakeLists.txt) }

function b {
  if (Test-Path platformio.ini) { pio run; pio run -t compiledb }
  elseif (_isIdf) {
    if (-not (Get-Command idf.py -ErrorAction SilentlyContinue)) { idf }
    idf.py build; if ($?) { Copy-Item build/compile_commands.json . -Force } }
  elseif (Test-Path CMakePresets.json) {
    cmake --preset Debug; cmake --build build/Debug
    if ($?) { Copy-Item build/Debug/compile_commands.json . -Force } }
  else {
    cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON; cmake --build build
    if ($?) { Copy-Item build/compile_commands.json . -Force } }
}

function f {
  if (Test-Path platformio.ini) { pio run -t upload }
  elseif (_isIdf) { idf.py flash }
  else {
    $elf = Get-ChildItem build -Recurse -Depth 2 -Filter *.elf | Select-Object -First 1
    STM32_Programmer_CLI -c port=SWD -w $elf.FullName -v -rst }
}

function m([string]$port = "COM3", [int]$baud = 115200) {
  if (Test-Path platformio.ini) { pio device monitor }
  elseif (_isIdf) { idf.py monitor }
  else { python -m serial.tools.miniterm $port $baud }
}

function newmcu([string]$typ, [string]$name) {
  $t = "$HOME\dev\templates\$typ"
  if (!(Test-Path $t)) { Write-Host "Vorlagen: $(Get-ChildItem $HOME\dev\templates -Name)"; return }
  Copy-Item $t ".\$name" -Recurse; Set-Location $name; git init -q; Write-Host "✓ $name erstellt"
}
# <<< mcu-setup <<<
'@
$content = Get-Content $PROFILE -Raw
$content = [regex]::Replace("$content", '(?s)# >>> mcu-setup >>>.*?# <<< mcu-setup <<<', '')
Set-Content $PROFILE ($content.TrimEnd() + "`r`n" + $block)
. $PROFILE
```

> Falls CubeMX woanders installiert ist, passt du den Pfad in `cubemx` an.

### 7. Vorlagen

```powershell
New-Item -ItemType Directory -Force "$HOME\dev\templates\stm32\.vscode" | Out-Null
idf
$T = "$HOME\dev\templates\esp32"
if (!(Test-Path $T)) { Copy-Item "$env:IDF_PATH\examples\get-started\blink" $T -Recurse }
Remove-Item "$T\pytest_*.py", "$T\README.md", "$T\sdkconfig.defaults.esp32?*" -ErrorAction SilentlyContinue
```

Dann noch die [`.gitignore`](#-gitignore) und die [`launch.json`](#stm32-debugging-launchjson) in die Vorlagen legen.

---

## 🧩 VS Code (beide Systeme)

| Extension | Pflicht? | Wofür |
|---|---|---|
| **clangd** | ✅ | Autovervollständigung, Hover, Go-to-Definition, Fehler im Editor |
| **CMake Tools** | optional | Syntax in `CMakeLists.txt`, Build-Buttons |
| **Cortex-Debug** | für STM32 | Breakpoints, Variablen, Register |
| ~~C/C++ (Microsoft)~~ | ❌ | **nicht** als IntelliSense nutzen, stört clangd |

**Wichtig:** Beim ersten Öffnen eines Ordners zeigt VS Code den **Restricted Mode** an, und darin ist clangd aus. Klick unten links auf **Restricted Mode → Trust**. Am besten vertraust du gleich dem übergeordneten Ordner `~/dev`.

### STM32-Debugging (`launch.json`)

In `~/dev/templates/stm32/.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "STM32 Debug (Linux, OpenOCD)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "openocd",
      "cwd": "${workspaceFolder}",
      "executable": "${workspaceFolder}/build/Debug/${workspaceFolderBasename}.elf",
      "configFiles": ["interface/stlink.cfg", "target/stm32f4x.cfg"],
      "gdbPath": "gdb-multiarch",
      "runToEntryPoint": "main",
      "preLaunchTask": "build"
    },
    {
      "name": "STM32 Debug (Windows, ST-Link)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "stlink",
      "cwd": "${workspaceFolder}",
      "executable": "${workspaceFolder}/build/Debug/${workspaceFolderBasename}.elf",
      "runToEntryPoint": "main",
      "preLaunchTask": "build"
    }
  ]
}
```

Und `tasks.json` daneben:

```json
{
  "version": "2.0.0",
  "tasks": [
    { "label": "build", "type": "shell",
      "command": "cmake --preset Debug && cmake --build build/Debug",
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": "$gcc" }
  ]
}
```

> Für einen anderen Chip als den F4 ersetzt du `stm32f4x` in `.target` und in `launch.json`, z.B. durch `stm32f1x`, `stm32g4x`, `stm32l4x` oder `stm32h7x`.

---

## 🚀 Neues Projekt starten

### ESP32

```bash
newmcu esp32 projekt
idf
idf.py set-target esp32c3      # esp32 | esp32c3 | esp32s3 | …
b && f && m
code .
```

- LED-Pin und -Typ einstellen: `idf.py menuconfig` → **Example Configuration**. Beim C3 ist das meist `LED strip` bzw. `GPIO`, Pin **8**.
- Die LED ist **active-low**, also ON und OFF vertauscht? Das ist bei vielen C3-Super-Mini-Boards so. Dann schreibst du `gpio_set_level(BLINK_GPIO, !s_led_state);`.
- **Ohne Hardware** testen geht mit dem Emulator: `python $IDF_PATH/tools/idf_tools.py install qemu-xtensa`, danach `idf.py qemu monitor` (nur für den klassischen ESP32).

### STM32

```bash
newmcu stm32 projekt
cubemx
```

1. **Board Selector** → Board wählen, z.B. `NUCLEO-F446RE`.
2. **Project Manager**:
   - *Project Name*: `projekt`
   - *Project Location*: der Ordner **über** `projekt/`
   - *Toolchain/IDE*: **CMake**
3. **GENERATE CODE**, dann:

```bash
b && f
code .
```

### Arduino (AVR) mit PlatformIO

```bash
pio project init --board uno && b && f && m
```

### Auf GitHub hochladen

```bash
git add . && git commit -m "Init"
gh repo create projekt --private --source=. --push
```

---

## 🙈 .gitignore

Diese Datei legst du in **beide Vorlagen** und in jedes Projekt:

```gitignore
# Build
build/
compile_commands.json

# clangd-Index
.cache/

# ESP-IDF: heruntergeladene Komponenten & generierte Konfiguration
managed_components/
sdkconfig
sdkconfig.old

# PlatformIO
.pio/

# Editor
.vscode/*
!.vscode/launch.json
!.vscode/tasks.json
*.swp
.DS_Store
```

**Was du committest:** `CMakeLists.txt`, `sdkconfig.defaults`, `dependencies.lock`, `main/`, `Core/`, `Drivers/`, die `.ioc`-Datei (CubeMX), `.target` und `.vscode/launch.json`.

---

## 🩺 Fehlerbehebung

| Problem | Ursache | Lösung |
|---|---|---|
| Kein Hover und keine Autovervollständigung | Restricted Mode / noch nie gebaut | **Trust** anklicken, einmal `b` |
| Alles rot unterstrichen | `compile_commands.json` fehlt | `b`, danach `Ctrl+Shift+P` → *clangd: Restart language server* |
| `stdint.h` nicht gefunden | clangd kennt den Compiler nicht | `--query-driver`-Pfad prüfen (`which arm-none-eabi-gcc` bzw. `where.exe`) |
| `unknown argument: -mxyz` | GCC-Flag, das clang nicht kennt | in `config.yaml` unter `Remove` eintragen |
| `This chip is ESP32-C3, not ESP32` | falscher Target-Chip | `idf.py set-target esp32c3` (Toolchain vorher mit `install.sh esp32c3`) |
| `No serial ports found` / scannt `ttyS0–15` | kein Board erkannt | Datenkabel statt Ladekabel; `ls /dev/ttyUSB* /dev/ttyACM*` |
| `Permission denied: /dev/ttyUSB0` | dialout-Gruppe nicht aktiv | `groups` prüfen, ab- und wieder anmelden |
| `Failed to connect … Wrong boot mode` | Board geht nicht in den Flash-Modus | **BOOT** gedrückt halten, bis „Connecting…“ erscheint |
| `Found 0 stlink programmers` | udev-Regeln (Linux) / Treiber (Windows) | `sudo udevadm control --reload-rules && sudo udevadm trigger` / CubeCLT neu installieren |
| `cubemx` macht nichts | Alias zeigt auf den Ordner statt auf das Programm | Funktion aus Schritt 6 verwenden |
| CubeMX startet nicht (Linux) | Java/Wayland | `_JAVA_AWT_WM_NONREPARENTING=1 GDK_BACKEND=x11 ~/STM32CubeMX/STM32CubeMX` |
| Windows: `idf` findet nichts | EIM-Pfad weicht ab | ESP-IDF-PowerShell aus dem Startmenü nutzen oder den Pfad in `idf` anpassen |
| Windows: Skripte blockiert | ExecutionPolicy | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| Monitor lässt sich nicht beenden | `]` auf der CH-Tastatur | `Ctrl+T`, dann `Ctrl+X` |

Fehlerdetails von clangd findest du in VS Code unter **Output** → Dropdown **clangd**.

---

## 🔄 Updaten & Aufräumen

```bash
# Linux
sudo apt update && sudo apt upgrade
cd ~/esp/esp-idf && git fetch --tags && git checkout v6.1 \
  && git submodule update --init --recursive && ./install.sh esp32,esp32c3,esp32s3

# Projekt neu bauen (nach einem Update oder bei komischen Fehlern)
rm -rf build && b

# Programm auf dem ESP32 löschen
idf.py erase-flash
```

```powershell
# Windows
winget upgrade --all
# ESP-IDF: über EIM → Manage Installations
```

---

<sub>Projektstruktur: Vorlagen in `~/dev/templates/{esp32,stm32}` · clangd-Config in `~/.config/clangd/` bzw. `%LOCALAPPDATA%\clangd\` · Befehle in `~/.zshrc` bzw. `$PROFILE`</sub>
