# Agents

## Cursor Cloud specific instructions

### Overview

This is the **Zephyr RTOS** (v4.2.0-rc1) codebase — an embedded real-time operating system for resource-constrained devices. It is **not** a web application. "Running the application" means building firmware and executing it on emulated or native targets.

### Environment

- **ZEPHYR_BASE** = `/workspace`
- **ZEPHYR_SDK_INSTALL_DIR** = `/opt/zephyr-sdk-0.17.2` (minimal SDK with `x86_64-zephyr-elf` and `arm-zephyr-eabi` toolchains)
- **ZEPHYR_TOOLCHAIN_VARIANT** = `zephyr`
- These are persisted in `~/.bashrc`. The `PATH` also includes `~/.local/bin` (for `west`, `ruff`, `pylint`, etc.).

### West workspace

A `.west/config` exists in `/workspace` with `path = .` so that `west` commands work directly from the repo root. This is non-standard (normally the manifest repo is a subdirectory named `zephyr/`), but it works for in-tree development without running `west update` (which would download ~60 external modules).

Note: `west update` has **not** been run. External modules (HALs, crypto libs, bootloaders) are not present. Builds that depend on them will fail. For `native_sim` and host-based builds/tests this is fine.

### Building

Standard build command (from the west workspace):
```
west build -b native_sim samples/hello_world -d /tmp/build_hello
```

Or directly via CMake:
```
cmake -B /tmp/build_hello -GNinja -DBOARD=native_sim -DZEPHYR_BASE=/workspace samples/hello_world
ninja -C /tmp/build_hello
```

The resulting binary for `native_sim` is at `<build-dir>/zephyr/zephyr.exe`. Run it with `-stop_at=<seconds>` to auto-terminate.

### Testing

- **Twister** (Zephyr's test runner): `python3 scripts/twister -p native_sim -T <test-path> -N`
  - `-N` = no QEMU (use native_sim instead)
  - `-T` = test path filter
  - `-p` = platform
  - Example: `python3 scripts/twister -p native_sim -T tests/kernel/common -N`
- **Pytest** (for twister's own unit tests): `python3 -m pytest scripts/tests/twister/ -x -q`

### Linting / Compliance

Compliance checks run against a git commit range:
```
python3 scripts/ci/check_compliance.py -c HEAD~1..HEAD -m Ruff -m Pylint -m YAMLLint
```

Use `-l` to list all available check modules. Key modules: `Ruff`, `Pylint`, `YAMLLint`, `KconfigBasicNoModules`, `Nits`, `TextEncoding`, `ClangFormat`.

### Gotchas

- `native_sim` builds require `gcc-multilib` / `g++-multilib` (32-bit support).
- The compliance check modules that reference Kconfig (e.g. `KconfigBasic`) require a working `west topdir`. The `.west/config` at `/workspace` handles this.
- Python packages are installed with `--break-system-packages` since there is no virtualenv. If you need to reinstall, use the same flag.
