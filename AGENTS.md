# AGENTS.md

## Cursor Cloud specific instructions

This is a PlatformIO-based embedded C++ firmware project (LoRa mesh networking). There are no web servers, databases, or runtime services — only cross-compilation to hardware targets.

### Building

Build any firmware target with `pio run -e <environment>`. The CI matrix in `.github/workflows/pr-build-check.yml` lists the representative targets:

| Platform | Target |
|----------|--------|
| ESP32-S3 | `Heltec_v3_companion_radio_ble`, `Heltec_v3_repeater`, `Heltec_v3_room_server` |
| nRF52 | `RAK_4631_companion_radio_ble`, `RAK_4631_repeater`, `RAK_4631_room_server` |
| RP2040 | `PicoW_repeater` |
| STM32 | `wio-e5-mini_repeater` |
| ESP32-C6 | `LilyGo_Tlora_C6_repeater_` |

To list all 400+ environments: `pio project config --json-output | python3 -c "import sys,json; [print(s.replace('env:','')) for s,_ in json.load(sys.stdin) if s.startswith('env:')]"`

### Linting

Use `clang-format` (v19+) with the repo's `.clang-format`. Version 18 fails on `AlignEscapedNewlines: LeftWithLastLine`. Format check: `clang-format --dry-run -Werror <file>`. Note: existing code has pre-existing format violations, so `--dry-run -Werror` against existing files may return non-zero.

### Testing

There is no automated test suite. Validation is build-based: if `pio run -e <target>` succeeds, the firmware compiles correctly. End-to-end testing requires physical LoRa hardware.

### PR conventions

- Submit PRs against the `dev` branch (per README).
- Coding style: 2-space indent, `camelCase` functions/variables, `PascalCase` classes, `ALL_CAPS` defines. See `.clang-format` and `CONTRIBUTING.md`.

### First build caveats

The first `pio run` for a given platform downloads its full toolchain (Espressif, Nordic, RP2040, STM32) and all library dependencies. This can take 2-3 minutes. Subsequent builds use the cached toolchain in `~/.platformio`.
