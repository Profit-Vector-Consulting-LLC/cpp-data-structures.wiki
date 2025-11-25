# cpp-data-structures – Developer Setup (macOS + VS Code)

This project is set up to build with CMake on macOS using VS Code, Clang/g++, and a small LLVM runtime configuration.

Follow these steps if you’re setting up the project for the first time.

## 1. Prerequisites

### 1.1. Xcode Command Line Tools

You need the Apple toolchain installed:

```bash
xcode-select --install
```
If this command says they’re already installed, you’re good.

### 1.2. Homebrew (recommended)
Install Homebrew if you don’t already have it:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
### 1.3. CMake
Install CMake via Homebrew:

```bash
brew install cmake
```
Verify:

```bash
cmake --version
which cmake
```

Typical path will be something like /opt/homebrew/bin/cmake or /usr/local/bin/cmake.

### 1.4. (Optional) LLVM
If you don’t already have LLVM installed at /usr/local/opt/llvm, install it with:

```bash
brew install llvm
```

The project’s CMake configuration assumes:

Includes at: /usr/local/opt/llvm/include

Libraries at: /usr/local/opt/llvm/lib and /usr/local/opt/llvm/lib/c++

It links against unwind

If your LLVM is installed elsewhere, you’ll need to adjust paths in CMakeLists.txt.

## 2. VS Code Setup
### 2.1. Recommended Extensions
Install these extensions in VS Code:

C/C++ (Microsoft)

CMake Tools (Microsoft)

You can find them in the Extensions panel (⇧⌘X) by searching their names.

### 2.2. Configure cmake.cmakePath (if needed)
If CMake Tools complains with something like:

Bad CMake executable "" please ensure it is installed or that the value of the 'cmake:cmakePath' setting contains the correct path

then:

Open Settings (⌘,).

Search for cmakePath.

Set CMake: Cmake Path to either:

cmake (if cmake works from your terminal), or

The full path from which cmake, for example:

/opt/homebrew/bin/cmake

/usr/local/bin/cmake

Reload the window after changing it (⇧⌘P → “Developer: Reload Window”).

## 3. Project Structure
Relevant layout:

```text
cpp-data-structures/
  CMakeLists.txt
  CMakePresets.json
  src/
    stack/
      ... your .cpp/.h files ...
```
All source files to be built live under src/stack/ for now.

The main executable target is named cpp-data-structures.

## 4. CMake Configuration (Presets)
The project uses CMakePresets.json to define a default configure/build setup.

Current preset (simplified):

```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "default",
      "displayName": "default (macOS LLVM/g++)",
      "generator": "Unix Makefiles",
      "binaryDir": "${sourceDir}/build",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_C_COMPILER": "/usr/bin/clang",
        "CMAKE_CXX_COMPILER": "/usr/bin/g++",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON"
      }
    }
  ],
  "buildPresets": [
    {
      "name": "default",
      "displayName": "default build",
      "configurePreset": "default"
    }
  ]
}
```
You normally shouldn’t need to change this unless your compilers/paths are different.

## 5. First-Time Build in VS Code
### 5.1. Open the project
Start VS Code.

File → Open Folder…

Select the cpp-data-structures repo root (the folder containing CMakeLists.txt).

### 5.2. Select the configure preset
Open the Command Palette: ⇧⌘P.

Run: CMake: Select Configure Preset.

Choose: default.

If CMake Tools doesn’t show that command, just run CMake: Configure and it should prompt you to choose a preset; pick default.

### 5.3. Select the build preset
⇧⌘P → CMake: Select Build Preset.

Choose: default.

### 5.4. Configure and build
⇧⌘P → CMake: Delete Cache and Reconfigure (recommended the first time).

Then ⇧⌘P → CMake: Build
or use the CMake Tools status bar buttons to build.

On success, you’ll get an executable:

```text
build/cpp-data-structures
```
## 6. Running and Debugging from VS Code
### 6.1. Set the debug target
⇧⌘P → CMake: Set Debug Target.

Select cpp-data-structures as the target.

## 6.2. Launch configuration
A typical launch.json entry (under .vscode/launch.json) can look like this:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug cpp-data-structures (CMake)",
      "type": "cppdbg",
      "request": "launch",
      "program": "${command:cmake.launchTargetPath}",
      "args": [],
      "stopAtEntry": false,
      "cwd": "${workspaceFolder}",
      "environment": [],
      "externalConsole": false,
      "MIMode": "lldb"
    }
  ]
}
```
To debug:

Choose Debug cpp-data-structures (CMake) from the Run and Debug dropdown.

Hit F5.

## 7. Command-Line Build (Alternative)
You can always build without VS Code to make sure the CMake configuration is sound.

From the project root:

```bash
cmake --preset default
cmake --build --preset default
```

This will configure into build/ and then build the executable cpp-data-structures.

## 8. Adjusting for Different LLVM Paths
If your LLVM install is not at /usr/local/opt/llvm, update the paths in CMakeLists.txt:

```cmake
target_include_directories(cpp-data-structures PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/src/stack"
    "/your/llvm/path/include"
)

target_link_directories(cpp-data-structures PRIVATE
    "/your/llvm/path/lib/c++"
    "/your/llvm/path/lib"
)
```
You may also need to remove or adjust unwind in:

```cmake
target_link_libraries(cpp-data-structures PRIVATE
    unwind
)
```
if your environment doesn’t provide that library.

You should now be able to clone the repo, open it in VS Code, select the default CMake preset, build, and debug without any extra manual wiring.








