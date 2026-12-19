# cyusb
An API-wrapper to the Cypress CY7C68016 USB2.0 controller


## Building

Windows only, with MSVC (Visual Studio 2015 or later) and CMake 3.15+.
It links the prebuilt Cypress `CyAPI.lib` from `lib/cyapi/`.

```bat
cmake -S . -B build -A Win32
cmake --build build --config Release
```

Use `-A x64` for a 64-bit build. The output goes to `build/bin/`:
`CyUSB.dll` (`CyUSBd.dll` for Debug) and `cyusb_test.exe`, an interactive test
that needs a connected device and the Cypress USB driver.
