# Wasip1libc-d

A minimal [WASI Preview 1](https://github.com/WebAssembly/WASI) libc +
browser host for the [D programming language](https://dlang.org/).

## Quick Start

First, install [LDC](https://github.com/ldc-developers/ldc) and
the [WASI Preview 1 addon](https://github.com/ldc-developers/ldc/releases) for LDC.
The addon can be ignored if the `-betterC` flag is supported by the target project.

To install wasip1libc and build a Wasm file, run:

```sh
git clone --depth 1 https://github.com/Kapendev/wasip1libc-d
cd wasip1libc-d
./build
# Or: .\build.bat
```

To test the Wasm file, serve the folder with:

```sh
./serve
# Or: .\serve.bat
```

## Notes

- Function `free` is a no-op. The allocator is a growing arena.
- Functions like `printf` print only the format string.
- Functions like `atoi` parse nothing and return 0.
- Files only exist in memory. The page loads them from an optional `index.data` file,
  which is a list of: path length (`u32`), path, data length (`u32`), data.
- Up to 16 files can be open at once.
- Things like `pthread`, `signal`, `env`, `scanf`, `localtime_r` are stubs.
- Math functions use simple implementations.
- D `real` is emulated with `double` precision.
