# CXCPMEmulator

Run CP/M COM programs using modeled CP/M 2.2 console and file services.

## Run

```sh
CXCPMEmulator PROGRAM.COM
```

Use `CXCPMEmulatorTUI` for the terminal interface or `CXCPMEmulatorGUI` for the desktop interface. Z80 is the default CPU. Use `--format 8080` for Intel 8080 behavior or `--workdir` to map a directory to drive A:.

## Build and package

Keep the required libraries in a sibling `_mylibs/` directory (`cdisasm`, `xxbyte`, `xxemul`, `xxfclib`, `xxwidgets`, `xxdebugscript`, and `xxdebug`). Keep [CXEmulator](https://github.com/horsicq/CXEmulator) beside this checkout. The Linux GUI requires GTK 3 development headers.

```sh
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
