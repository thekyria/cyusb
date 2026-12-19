# cyusb
An API-wrapper to the Cypress CY7C68016 USB2.0 controller


## Building

Windows only, with MSVC (Visual Studio 2015 or later) and CMake 3.15+.
It links the prebuilt Cypress `CyAPI.lib` from `lib/cyapi/`.

```bat
cmake -S . -B build -A Win32
cmake --build build --config Release
```

Use `-A x64` for a 64-bit build. The output goes to `build/bin/<config>/`:
`CyUSB.dll` (`CyUSBd.dll` for Debug) and `cyusb_test.exe`, an interactive test
that needs a connected device and the Cypress USB driver. Add
`-DCYUSB_WARNINGS_AS_ERRORS=ON` to fail on compiler warnings, as CI does.

## CI

GitHub Actions (`.github/workflows/ci.yml`) runs on every push and pull request:

- MSVC builds for Win32 and x64, Release and Debug, with warnings as errors.
  The built DLLs are attached to each run as artifacts. `cyusb_test` is built
  but not run, since it needs hardware.
- A MinGW compile check (compile only; MinGW can't link `CyAPI.lib`).
- cppcheck and clang-tidy (configured in `.clang-tidy`).
- An EditorConfig check, skipping the Cypress third-party files.
- A check that no build artifacts are committed outside `lib/`.
