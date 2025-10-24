# EBlink Features

- **Multi-core support** (STM32H7x5 auto-detected)
- GDB server with flash caching and live variable support
- Up to four concurrent GDB connections
- Semi-hosting support
- CLI and scripting functionality
- Hot-plug support
- Flash memory read/write/dump/compare
- Squirrel scripting for device functions
- Remote debugging via GDB proxy
- Supports multiple interfaces

#### Remarks
1. EBlink uses flash caching for performance. Disable caching with the `nc` GDB server option if real-time flash updates are needed.
2. By default, "Connection under reset" is enabled for STlink. For hot-plugging, use the CLI `--hotplug (-H)` or `dr` option.
3. From version 5.30+, EBlink can be used with CubeIDE (STlink, JLink, or OpenOCD mode) with live variables support.

See [Usage](Usage) for CLI commands.
[← Back to Home](Home)
