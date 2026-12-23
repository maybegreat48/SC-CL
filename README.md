# SC-CL (Modified — VS 2026 / Windows 11 Build)

## WARNING: THIS IS NOT MY PROJECT! Original can be found [in here](https://github.com/NativeFunction/SC-CL)

## See [contributors](./contributors.txt) for all the people that made this excellent compiler

Updated SC-CL to use **LLVM v14.0.0** and patched for both modern and legacy toolchains (**Visual Studio 2017–2026**, **MSVC 14.10–14.52+**, **CMake 3.10–4.3+**, **Python 2.7–3.15+**, and **Windows 11 26H2**). XCompress was removed from the upstream fork (so GTA IV and RDR targets may not work), while the block preventing compilation to **GTA V PC** has been removed.

You can load unencrypted `.ysc` files using [External](https://github.com/maybegreat48/External). Note that the `--no-rsc7` flag must be passed to the compiler, and `PC_Natives.bin` must be placed in the same directory as `SC-CL.exe`.
See [SC-CL Sample Project](https://github.com/NativeFunction/SC-CL-SampleProject) for header files and an example project.

### Supported Targets

---------------------------------

* Grand Theft Auto 4
  * SCO format
* Red Dead Redemption
  * SCO format
  * XSC format
  * CSC format
* Grand Theft Auto 5
  * XSC format
  * CSC format
  * YSC format

### Tested Build Environment

---------------------------------

* **OS:** Windows 11 (26H2)
* **CPU:** Intel Core i5-8365U (`x86-64-v3` / AVX2)
* **Compiler:** Visual Studio 2026 Community Edition (`MSVC 19.52` / `v145` toolset)
* **Build System:** CMake 4.3.1+ (bundled with Visual Studio 2026) & Python 3.15

### Source Patches Applied (Forward & Backward Compatible)

---------------------------------

1. **`tools/clang/tools/extra/SC-CL/CMakeLists.txt`**:
   * Updated `cmake_minimum_required(VERSION 3.10)` for CMake 3.10 through 4.x compatibility.
   * Guarded `target_compile_features(SC-CL PRIVATE cxx_std_17)` with `if(NOT MSVC OR MSVC_VERSION GREATER_EQUAL 1914)` so VS 2017 (15.7+) through VS 2026 use C++17 while early VS 2017 keeps C++14.
   * Guarded the `SC-CL_Version_Selector.exe` `PRE_BUILD` custom command with `if(EXISTS ...)` so it runs when present and safely skips when absent.
2. **`tools/clang/tools/extra/SC-CL/Include/Utils/Utils.cpp`**:
   * Used `#if defined(__has_include) && __has_include(<filesystem>)` to use standard C++17 `std::filesystem` on modern compilers while falling back to `<experimental\filesystem>` on early MSVC.
3. **`llvm-14.0.0.src/CMakeLists.txt` & `tools/clang/lib/Tooling/CMakeLists.txt`**:
   * Set `CMP0116` to `NEW` (when supported) and quoted multi-word `COMMENT` strings for `CMP0175`.
4. **`tools/clang/lib/Tooling/DumpTool/generate_cxx_src_locs.py`**:
   * Converted the generated header docstring to a raw string literal (`r"""`) to eliminate Python 3.12+ `SyntaxWarning` on `\*` while keeping identical output across Python 2.7 through 3.15+.

### How To Build

---------------------------------

1. Open **Developer PowerShell for VS 2026** (or add VS 2026's bundled CMake to `$env:PATH`).
2. Navigate to `llvm-14.0.0.src` and create an out-of-source `build` directory:

   ```powershell
   cd llvm-14.0.0.src
   mkdir build
   cd build
   ```

3. Configure with CMake targeting `x64` (`X86` LLVM backend):

   ```powershell
   cmake -G "Visual Studio 18 2026" -A x64 "-DLLVM_TARGETS_TO_BUILD=X86" "-DLLVM_INCLUDE_BENCHMARKS=OFF" "-DCMAKE_POLICY_VERSION_MINIMUM=3.5" ..
   ```

   *(For older Visual Studio versions, replace `"Visual Studio 18 2026"` with `"Visual Studio 17 2022"`, `"Visual Studio 16 2019"`, or `"Visual Studio 15 2017"`.)*

4. Build only the `SC-CL` target in `Release` mode (4 threads for 4-core/8-thread CPUs like the i5-8365U):

   ```powershell
   cmake --build . --config Release --target SC-CL -j 4
   ```

5. Locate the compiled binary at `llvm-14.0.0.src\build\Release\bin\SC-CL.exe` and copy `PC_Natives.bin` next to it.

### Usage

---------------------------------

Note: Pass `--out-dir` with a trailing backslash (e.g., `--out-dir=.\`) and end compiler flags with `--` so Clang does not search for a `compile_commands.json` database:

```powershell
.\SC-CL.exe --target=GTAV --platform=PC --no-rsc7 --emit-asm --out-dir=.\ main.c --
```

```console
USAGE: SC-CL.exe [options] <source0> [... <sourceN>]

OPTIONS:

Clang Options:

  --extra-arg=<string>        - Additional argument to append to the compiler command line
  --extra-arg-before=<string> - Additional argument to prepend to the compiler command line
  --p=<string>                - Build path

Compiler Options:

  Choose obfuscation level: (This option is experimental use at your own risk)
    --Fs                      - Obfuscate string table - GTA V Only
    --F1                      - Enable low obfuscations
    --F2                      - Enable default obfuscations
    --F3                      - Enable high obfuscations
    --F4                      - Enable very high obfuscations
    --F5                      - Enable max obfuscations
  Choose optimization level:
    -g                        - No optimizations, enable debugging
    --O1                      - Enable trivial optimizations
    --O2                      - Enable default optimizations
    --O3                      - Enable expensive optimizations
  --emit-asm                  - Emits the pre compiled ASM representation of the script
  --emit-asm-only             - Only emits the pre compiled ASM representation of the script
  --hvi=<uint>                - Sets the starting index for host variables to ignore
  --hvs=<uint>                - Sets the amount of host variables to ignore
  --ivscr                     - Choose GTAIV sco output config:
    =CompressEncrypt          -   Sco output with compression and encryption (Default)
    =None                     -   Sco output with no compression or encryption
    =Encrypt                  -   Sco output with encryption
  -n                          - Disable function names in script output, Enabled when optimisations are turned on
  --name=<string>             - File name of output script, defaults to input file name
  --no-rsc7                   - Removes the RSC7 header from the output (GTAV)
  --out-dir=<string>          - Specify the output directory of the script
  --pc-version=<uint>         - Sets the pc version for use in the native translation table
  --platform                  - Choose target platform:
    =X360                     -   Target Xbox (32 bit, big endian)
    =PS3                      -   Target PS3 (32 bit, big endian)
    =PC                       -   Target PC (64 bit, little endian)
  --pvi=<uint>                - Sets the starting index for player variables to ignore
  --pvs=<uint>                - Sets the amount of player variables to ignore
  -s                          - Limits script to one instance on runtime (GTAV | GTAIV)
  --target                    - Choose build target:
    =GTAIV                    -   Grand Theft Auto IV (sco output)
    =GTAIV_TLAD               -   Grand Theft Auto IV The Lost and Damned (sco output)
    =GTAIV_TBOGT              -   Grand Theft Auto IV The Ballad of Gay Tony (sco output)
    =GTAV                     -   Grand Theft Auto V (#sc output)
    =RDR_SCO                  -   Red Dead Redemption (sco output)
    =RDR_#SC                  -   Red Dead Redemption (#sc output)
  --vcx=<vcxproj path>        - Parses source files out of a vcxproj file to allow for seamless linking in Visual Studio

Generic Options:

  --help                      - Display available options (--help-hidden for more)
  --help-list                 - Display list of available options (--help-list-hidden for more)
  --version                   - Display the version of this program
```
