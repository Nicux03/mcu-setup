# MCU Development with VS Code: STM32, ESP32, Arduino

Setup for embedded development on Linux and Windows. CMake builds the firmware, clangd provides autocompletion and hover docs in VS Code, and a few shell functions (`b`, `f`, `m`) cover building, flashing and the serial monitor.

## Contents

1. [Who is this setup for?](#who-is-this-setup-for)
2. [Overview](#overview)
3. [Cheat sheet](#cheat-sheet)
4. [Linux setup (Ubuntu)](#linux-setup-ubuntu)
5. [Windows setup](#windows-setup)
6. [VS Code (both systems)](#vs-code-both-systems)
7. [Starting a new project](#starting-a-new-project)
8. [.gitignore](#gitignore)
9. [Troubleshooting](#troubleshooting)
10. [Updating and cleaning up](#updating-and-cleaning-up)

## Who is this setup for?

This setup uses the same tools the vendor IDEs and extensions are built on (CMake for ST, `idf.py` for Espressif), without an extra layer in between.

### Good fit if you

- prefer working in the terminal and typing commands over clicking
- want to understand what happens during a build (CMake, toolchain, linker script, flashing)
- use Linux, or switch between Linux and Windows
- work with several platforms (STM32, ESP32, Arduino) and want the same workflow for all of them
- want fast, accurate code completion (clangd instead of Microsoft C/C++)
- want to stay editor-independent: the same project also builds in Neovim, CLion, code-server or CI
- work in a team where CMake, Git and the terminal are standard (e.g. ROS2, Formula Student)
- want the latest framework versions directly from the vendor

### Less suitable if you

| You want | Better choice |
|---|---|
| to do everything through graphical menus | the official extensions: STM32Cube for VS Code, ESP-IDF extension |
| to put something together quickly with Arduino libraries | PlatformIO or the Arduino IDE |
| to use many different boards without dealing with toolchains | PlatformIO |
| one RTOS for all vendors (STM32, ESP32, nRF, ...) | Zephyr RTOS (`west`) |
| a fully integrated IDE | CLion (free for students) or STM32CubeIDE |
| to program for the very first time | start with the Arduino IDE |

Projects created with this setup are plain CMake or ESP-IDF projects. They can also be opened with the official extensions or in CLion. The `b`, `f` and `m` commands are personal shortcuts; the projects build without them.

## Overview

| Platform | Framework | Build | Flash | Configuration |
|---|---|---|---|---|
| STM32 | STM32Cube HAL | CubeMX, CMake + Ninja | OpenOCD (Linux) / STM32CubeProgrammer (Windows) | STM32CubeMX |
| ESP32 / C3 / S3 | ESP-IDF | `idf.py` (CMake) | `idf.py flash` | `idf.py menuconfig` |
| Arduino (AVR) | Arduino | PlatformIO | `pio run -t upload` | `platformio.ini` |

Build flow:

```
CMakeLists.txt -> CMake -> Ninja -> cross compiler -> firmware.elf -> board
                    |
                    +-> compile_commands.json -> clangd -> VS Code (hover, completion)
```

VS Code extensions: `clangd`, `CMake Tools` (optional) and `Cortex-Debug` (STM32 debugging). Everything else runs in the terminal.

STM32CubeMX or MX2: the classic STM32CubeMX covers all common chips (F1, F4, G4, L4, H7, ...). MX2 is only needed for the newer HAL2 series (STM32C5 and later).

## Cheat sheet

| Command | Description |
|---|---|
| `b` | build; detects ESP-IDF, PlatformIO or CMake and updates `compile_commands.json` for clangd |
| `f` | flash |
| `m` | serial monitor (quit with `Ctrl+]`, or `Ctrl+T` then `Ctrl+X`) |
| `idf` | load the ESP-IDF environment |
| `cubemx` | start STM32CubeMX |
| `newmcu esp32 <name>` | new ESP32 project from the template |
| `newmcu stm32 <name>` | new STM32 project from the template |
| `F5` in VS Code | debug STM32 |

```bash
# ESP32-C3: new project to flashed board
newmcu esp32 project && idf && idf.py set-target esp32c3 && b && f && m
```

## Linux setup (Ubuntu)

Copy each block into a terminal. All steps can be run more than once.

### 1. Packages

```bash
sudo apt update
sudo apt install -y cmake ninja-build clangd git python3 python3-venv python3-pip \
  gcc-arm-none-eabi gdb-multiarch openocd stlink-tools \
  wget flex bison gperf ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
sudo usermod -aG dialout "$USER"
```

`gcc-arm-none-eabi` is 1-2 GB, so this takes a few minutes. Log out and back in afterwards, otherwise there is no access to `/dev/ttyUSB*`. Restarting VS Code is not enough.

### 2. ESP-IDF

```bash
mkdir -p ~/esp && cd ~/esp
[ -d esp-idf ] || git clone -b v5.5 --recursive --depth 1 --shallow-submodules \
  https://github.com/espressif/esp-idf.git
./esp-idf/install.sh esp32,esp32c3,esp32s3
cd ~
```

The chip list matters: the ESP32-C3 is RISC-V and needs a different toolchain than the ESP32 and S3 (Xtensa). To add a chip later: `~/esp/esp-idf/install.sh esp32c6`. For a newer version (v6.x), use a different `-b` tag.

### 3. STM32CubeMX

1. Download the Linux version from <https://www.st.com/stm32cubemx> (myST login required).
2. Run the installer and choose `~/STM32CubeMX` as the install path, not the folder containing the installer.
3. In CubeMX, open Help > Manage embedded software packages and install the package for your series (e.g. STM32F4).

### 4. Global clangd configuration

```bash
mkdir -p ~/.config/clangd
cat > ~/.config/clangd/config.yaml <<'EOF'
# Remove GCC flags that clang does not understand (mainly ESP32 Xtensa/RISC-V)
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

### 5. VS Code extensions and settings

```bash
code --install-extension llvm-vs-code-extensions.vscode-clangd
code --install-extension ms-vscode.cmake-tools
code --install-extension marus25.cortex-debug
```

Merge the settings into the user `settings.json` (a backup is written to `settings.json.bak`):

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
json.dump(d, open(p, "w"), indent=2); print("Settings updated")
EOF
```

### 6. Shell commands

```bash
for rc in ~/.zshrc ~/.bashrc; do
  [ -f "$rc" ] || continue
  sed -i '/# >>> mcu-setup >>>/,/# <<< mcu-setup <<</d' "$rc"
  cat >> "$rc" <<'EOF'
# >>> mcu-setup >>>
alias idf='. $HOME/esp/esp-idf/export.sh >/dev/null && echo "ESP-IDF loaded"'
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
  [[ -d "$t" ]] || { echo "Templates: $(ls ~/dev/templates)"; return 1; }
  cp -r "$t" "./$2" && cd "$2" && git init -q && echo "$2 created"
}
# <<< mcu-setup <<<
EOF
done
exec $SHELL
```

Check with `type b f m newmcu cubemx`; each should be reported as a shell function.

### 7. Templates

```bash
mkdir -p ~/dev/templates

# ESP32
T=~/dev/templates/esp32
[ -d $T ] || cp -r ~/esp/esp-idf/examples/get-started/blink $T
rm -f $T/pytest_*.py $T/README.md $T/sdkconfig.defaults.esp32?*

# STM32
T=~/dev/templates/stm32
mkdir -p $T/.vscode
echo "stm32f4x" > $T/.target
```

Then copy the [.gitignore](#gitignore) into both templates and save the [launch.json](#stm32-debugging-launchjson) in `~/dev/templates/stm32/.vscode/`.

## Windows setup

Everything runs natively in PowerShell (`Win+X` > Terminal), without WSL. WSL would require `usbipd-win` for USB access.

### 1. Base tools via winget

```powershell
winget install --id Git.Git -e
winget install --id Microsoft.VisualStudioCode -e
winget install --id Python.Python.3.12 -e
winget install --id LLVM.LLVM -e          # includes clangd
winget install --id Espressif.EIM -e      # ESP-IDF Installation Manager
```

Reopen PowerShell so `PATH` is updated, then allow local scripts once:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 2. ESP-IDF via EIM

1. Start the ESP-IDF Installation Manager from the Start menu.
2. Choose Easy Installation. Use Custom Installation for a specific version or path.
3. Default path: `C:\Espressif`. EIM installs the toolchains for all chips, including the C3.

Many ESP32 boards need a CP210x or CH340 USB driver from the board manufacturer. The board then appears in Device Manager as `COM3`, `COM4`, etc.

### 3. STM32: CubeMX and CubeCLT

| Tool | Purpose | Download |
|---|---|---|
| STM32CubeMX | pin/clock configuration, code generation | <https://www.st.com/stm32cubemx> |
| STM32CubeCLT | ARM GCC, CMake, Ninja, GDB, STM32CubeProgrammer, ST-LINK GDB server, ST-Link driver | <https://www.st.com/stm32cubeclt> |

Install both with the default paths (`C:\ST\...`). CubeCLT adds its tools to `PATH`. Check:

```powershell
arm-none-eabi-gcc --version; cmake --version; ninja --version; STM32_Programmer_CLI --version
```

### 4. Global clangd configuration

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

Open `Ctrl+Shift+P` > Preferences: Open User Settings (JSON) and add:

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

### 6. PowerShell commands

```powershell
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Force $PROFILE | Out-Null }
$block = @'
# >>> mcu-setup >>>
function idf {
  $s = Get-ChildItem "C:\Espressif" -Recurse -Filter "Microsoft.*PowerShell_profile.ps1" -ErrorAction SilentlyContinue | Select-Object -First 1
  if ($s) { . $s.FullName; Write-Host "ESP-IDF loaded" }
  else { Write-Host "Activation script not found, use the ESP-IDF PowerShell from the Start menu" }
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

function newmcu([string]$type, [string]$name) {
  $t = "$HOME\dev\templates\$type"
  if (!(Test-Path $t)) { Write-Host "Templates: $(Get-ChildItem $HOME\dev\templates -Name)"; return }
  Copy-Item $t ".\$name" -Recurse; Set-Location $name; git init -q; Write-Host "$name created"
}
# <<< mcu-setup <<<
'@
$content = Get-Content $PROFILE -Raw
$content = [regex]::Replace("$content", '(?s)# >>> mcu-setup >>>.*?# <<< mcu-setup <<<', '')
Set-Content $PROFILE ($content.TrimEnd() + "`r`n" + $block)
. $PROFILE
```

If CubeMX is installed elsewhere, adjust the path in `cubemx`.

### 7. Templates

```powershell
New-Item -ItemType Directory -Force "$HOME\dev\templates\stm32\.vscode" | Out-Null
idf
$T = "$HOME\dev\templates\esp32"
if (!(Test-Path $T)) { Copy-Item "$env:IDF_PATH\examples\get-started\blink" $T -Recurse }
Remove-Item "$T\pytest_*.py", "$T\README.md", "$T\sdkconfig.defaults.esp32?*" -ErrorAction SilentlyContinue
```

Then copy the [.gitignore](#gitignore) and the [launch.json](#stm32-debugging-launchjson) into the templates.

## VS Code (both systems)

| Extension | Required | Purpose |
|---|---|---|
| clangd | yes | completion, hover, go to definition, diagnostics |
| CMake Tools | optional | `CMakeLists.txt` syntax, build buttons |
| Cortex-Debug | for STM32 | breakpoints, variables, registers |
| C/C++ (Microsoft) | no | do not use its IntelliSense together with clangd |

When a folder is opened for the first time, VS Code starts in Restricted Mode, which disables clangd. Click Restricted Mode > Trust in the status bar. Trusting the parent folder (`~/dev`) avoids the prompt for new projects.

### STM32 debugging (launch.json)

`~/dev/templates/stm32/.vscode/launch.json`:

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

`tasks.json` in the same folder:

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

For a chip other than the F4, replace `stm32f4x` in `.target` and `launch.json` (e.g. `stm32f1x`, `stm32g4x`, `stm32l4x`, `stm32h7x`).

## Starting a new project

### ESP32

```bash
newmcu esp32 project
idf
idf.py set-target esp32c3      # esp32 | esp32c3 | esp32s3 | ...
b && f && m
code .
```

- LED pin and type: `idf.py menuconfig` > Example Configuration. On most C3 boards this is `LED strip` or `GPIO` on pin 8.
- If ON and OFF are swapped, the LED is active-low (common on C3 Super Mini boards). Use `gpio_set_level(BLINK_GPIO, !s_led_state);`.
- Testing without hardware (classic ESP32 only): `python $IDF_PATH/tools/idf_tools.py install qemu-xtensa`, then `idf.py qemu monitor`.

### STM32

```bash
newmcu stm32 project
cubemx
```

1. Board Selector: choose a board, e.g. `NUCLEO-F446RE`.
2. Project Manager:
   - Project Name: `project`
   - Project Location: the folder above `project/`
   - Toolchain/IDE: CMake
3. Generate Code, then:

```bash
b && f
code .
```

### Arduino (AVR) with PlatformIO

```bash
pio project init --board uno && b && f && m
```

### Pushing to GitHub

```bash
git add . && git commit -m "Init"
gh repo create project --private --source=. --push
```

## .gitignore

Use this in both templates and in every project:

```gitignore
# Build
build/
compile_commands.json

# clangd index
.cache/

# ESP-IDF: downloaded components and generated config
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

Files to commit: `CMakeLists.txt`, `sdkconfig.defaults`, `dependencies.lock`, `main/`, `Core/`, `Drivers/`, the CubeMX `.ioc` file, `.target` and `.vscode/launch.json`.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| No hover or completion | Restricted Mode, or project not built yet | click Trust, run `b` once |
| Everything underlined in red | `compile_commands.json` missing | run `b`, then `Ctrl+Shift+P` > clangd: Restart language server |
| `stdint.h` not found | clangd cannot query the compiler | check the `--query-driver` path (`which arm-none-eabi-gcc` / `where.exe`) |
| `unknown argument: -mxyz` | GCC flag unknown to clang | add it under `Remove` in `config.yaml` |
| `This chip is ESP32-C3, not ESP32` | wrong target | `idf.py set-target esp32c3` (install the toolchain first: `~/esp/esp-idf/install.sh esp32c3`) |
| `No serial ports found` / scans `ttyS0-15` | board not detected | use a data cable, not a charge-only cable; `ls /dev/ttyUSB* /dev/ttyACM*` |
| `Permission denied: /dev/ttyUSB0` | dialout group not active | check `groups`, log out and back in |
| `Failed to connect ... Wrong boot mode` | board does not enter download mode | hold BOOT until "Connecting..." appears |
| `Found 0 stlink programmers` | udev rules (Linux) / driver (Windows) | `sudo udevadm control --reload-rules && sudo udevadm trigger` / reinstall CubeCLT |
| `cubemx` does nothing | alias points to the folder, not the executable | use the function from step 6 |
| CubeMX does not start (Linux) | Java on Wayland | `_JAVA_AWT_WM_NONREPARENTING=1 GDK_BACKEND=x11 ~/STM32CubeMX/STM32CubeMX` |
| Windows: `idf` finds nothing | EIM path differs | use the ESP-IDF PowerShell from the Start menu or adjust the path in `idf` |
| Windows: scripts blocked | execution policy | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| Cannot quit the monitor | `]` is awkward on some layouts (e.g. Swiss German) | `Ctrl+T`, then `Ctrl+X` |

clangd logs are in VS Code under Output > clangd.

## Updating and cleaning up

```bash
# Linux
sudo apt update && sudo apt upgrade
cd ~/esp/esp-idf && git fetch --tags && git checkout v6.1 \
  && git submodule update --init --recursive && ./install.sh esp32,esp32c3,esp32s3

# Clean rebuild (after updates or on odd errors)
rm -rf build && b

# Erase the ESP32 flash
idf.py erase-flash
```

```powershell
# Windows
winget upgrade --all
# ESP-IDF: EIM > Manage Installations
```

Paths: templates in `~/dev/templates/{esp32,stm32}`, clangd config in `~/.config/clangd/` (Windows: `%LOCALAPPDATA%\clangd\`), shell functions in `~/.zshrc` (Windows: `$PROFILE`).
