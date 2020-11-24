# Building for Windows

Thanks to [CvldYT](https://github.com/CvldYT) for some of this documentation.

---

## GitHub actions

These can be buggy, but will be the latest, most up-to-date version of the software currently available.

0. Make a GitHub Account.
2. Download the action [here](https://github.com/Element-0/ElementZero/actions)
3. Click the newest action that is complete
4. Download the artifact called `dist`.
5. Download newest release of BDS software from mojang [here](https://www.minecraft.net/en-us/download/server/bedrock/)
6. Copy `dist.zip` file contents into the BDS folder (where you extracted BDS software to)
7. Run bedrock_server_mod.exe and enjoy!

## Building yourself

0. Download bedrock dedicated server binary
1. Generate bedrock_server_mod.lib (see below)
2. Install vcpkg and install dependencies (see below)
3. Build it with Visual Studio 2019 (or use CMake manually see .githubn/workflows/ci.yaml)
4. Copy Dist/* to bds folder (or use [symlink](https://blogs.windows.com/windowsdeveloper/2016/12/02/symlinks-windows-10/))
5. Run bedrock_server_mod.exe

### Visual Studio 2019 workloads and components

0. Microsoft.VisualStudio.Workload.NativeDesktop
1. Microsoft.VisualStudio.Workload.ManagedDesktop
2. Microsoft.VisualStudio.Component.VC.Tools.x86.x64
3. Microsoft.VisualStudio.Component.Windows10SDK.18362
4. Microsoft.VisualStudio.ComponentGroup.NativeDesktop.Llvm.Clang

### How to use vcpkg

0. Install vcpkg in source tree `cd vcpkg && bootstrap-vcpkg.bat`
1. Install dependencies by `vcpkg\vcpkg.exe install @vcpkg.txt` (run in $(SolutionDir))

### How to get bedrock_server_mod.lib

0. Download and install [EatPdb](https://github.com/CodeHz/EatPdb)
1. Copy `$(SolutionDir)\eatpdb.yaml` to bds folder
2. Run `eatpdb exec eatpdb.yaml`
3. Open `x64 Native Tools Command Prompt for VS 2019`, then run `lib /def:bedrock_server_mod.def /machine:x64`
4. Copy bedrock_server_mod.lib, addition_symbols.db, bedrock_server_mod.exe to `$(SolutionDir)\Lib\`