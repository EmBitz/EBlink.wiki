# EBlink Cortex-M Debug Tool

EBlink automatically detects Silabs, STmicro, Atmel, NXP, and Renesas devices.

[EmBitz EBlink Forum](https://embitz.org/forum/forum-3.html)

The Windows installer includes a shell context menu and **all files are digitally signed**.

The installer sets:
- `EB_DEFAULT_SCRIPT` = "auto" (.script) → automatic vendor detection
- `EB_DEFAULT_PROBE` = "stlink"

![EBlink Screenshot](https://www.embitz.org/context3.png)

### Why choose EBlink over OpenOCD?
- Live variable support for EmBitz (OpenOCD requires Tandem-GDB)
- Non-intrusive memory inspection (hot-plug and non-stop mode)
- CLI memory reader/writer for testing or flash modifications
- Fast flash operations with caching
- Remote debugging via WiFi GDB server
- Easy auto-configuration scripts
- Multi-core support for STM32H7x5
- Lightweight standalone flashing tool

See [Features](Features) for full details.
