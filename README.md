# DroidOverwatch

![Version](https://img.shields.io/badge/version-v1.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Linux-lightgrey)

**DroidOverwatch** is a comprehensive Android device management and security auditing tool for Linux. It provides a terminal-based interface for ADB operations, device monitoring, and penetration testing features — all in a single, portable Python script with zero external dependencies.

---

## Features

### Device Management
- **Device detection & info** — model, Android version, battery
- **ADB over Wi-Fi** — enable TCP/IP mode and connect wirelessly
- **Screen recording & mirroring** — capture video or mirror with scrcpy (low-latency profile for Wi-Fi)
- **Screenshots & photos** — pull screen captures or trigger camera
- **File transfer** — push/pull files between host and device
- **App management** — list, install, uninstall, launch packages
- **SMS & contacts** — send SMS, dump contacts (where permitted)
- **System controls** — reboot, power off, toggle Wi-Fi, check storage

### Security Auditing (Cyber Defence Mode)
- **Root detection** — multiple heuristic checks
- **Dangerous permissions audit** — granted runtime permissions per app
- **Security posture** — patch level, encryption, build tags, debuggable apps
- **Network security** — Wi-Fi encryption check, optional nmap scan
- **Log analysis** — filter logcat for security/permission events
- **Vulnerability scan** — security patch age assessment
- **Data extraction** — SMS/call logs (requires permissions)
- **Network connections** — netstat / /proc/net/tcp on device

---

## Requirements

| Tool | Required | Install |
|------|----------|---------|
| `adb` | Yes | `sudo apt install android-tools-adb` |
| `scrcpy` | For screen mirror | `sudo apt install scrcpy` |
| `nmap` | For network scan | `sudo apt install nmap` |

**Python**: 3.8+ (stdlib only — no `pip install` needed)

---

## Quick Start

```bash
# Clone or download
git clone <your-fork-or-local-path>
cd DroidOverwatch

# Make executable and run
chmod +x droidoverwatch.py
./droidoverwatch.py
```

Or run directly with Python:
```bash
python3 droidoverwatch.py
```

---

## Output Directory

All generated files (logs, screenshots, recordings, dumps) are written to a dedicated output directory, resolved automatically:

1. `DROIDOVERWATCH_OUTPUT_DIR` environment variable (if set)
2. `$XDG_DATA_HOME/droidoverwatch` (default `~/.local/share/droidoverwatch`)
3. `/tmp/droidoverwatch-<user>`
4. Script directory (only if writable)

Override at runtime:
```bash
DROIDOVERWATCH_OUTPUT_DIR=~/my-output ./droidoverwatch.py
```

---

## Security Considerations

- **ADB access** grants high privilege on the target device. Only use on devices you own or have explicit authorization to test.
- **Sensitive data** (SMS, call logs, contacts, logcat) is written to plaintext files in the output directory. Protect this directory (`chmod 700`).
- **Network ADB** (TCP/IP) expands the attack surface — disable when not in use.
- See [SECURITY.md](SECURITY.md) for full details.

---

## License

MIT License — see [LICENSE](LICENSE).

---

## Author

**Arush Shakya**  
GitHub: [agiprogrammerch](https://github.com/agiprogrammerch)  
Instagram: [@agi_programmer](https://instagram.com/agi_programmer)

---

*Use for educational purposes only. Unauthorized access to devices is illegal.*