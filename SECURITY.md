# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| v1.0    | ✅        |

## Reporting a Vulnerability

If you discover a security vulnerability in DroidOverwatch, please report it responsibly:

1. **Do not** open a public issue.
2. Email the details to **agiprogrammer@protonmail.com** with:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)
3. You will receive acknowledgment within 48 hours.
4. A fix will be targeted for the next patch release.

## Security Model

### Threat Assumptions

- **Trusted user**: The operator is authorized to manage the target device.
- **Trusted device**: The Android device has USB debugging authorized for this host.
- **Untrusted network**: ADB over TCP/IP may be exposed to local network attackers.
- **Untrusted input**: Device serials, package names, file paths from the device are treated as untrusted.

### Mitigations Implemented

| Risk | Mitigation |
|------|------------|
| Shell injection via ADB serial | Allowlist validation (`^[A-Za-z0-9.:_-]+$`) + `shlex.quote()` on every interpolation |
| Command injection via user input | All subprocess calls use `shell=False` with list arguments; no `eval`/`exec` |
| Path traversal from device filenames | Basename-only extraction; strip `\r`; reject `..` and absolute paths |
| Sensitive data at rest | Output directory defaults to user-owned `~/.local/share` (chmod 700 recommended); no secrets in code |
| ADB daemon trust | Tool assumes authorized ADB; no auth bypass attempted |
| Network ADB exposure | Warning on Wi-Fi connect; user must explicitly enable TCP/IP |

### Data Handling

| Data Type | Stored | Location | Protection |
|-----------|--------|----------|------------|
| Connection logs | Yes | `OUTPUT_DIR/connection_log.txt` | User directory permissions |
| Screenshots/recordings | Yes | `OUTPUT_DIR/*.png, *.mp4` | User directory permissions |
| SMS / call logs | On demand | `OUTPUT_DIR/sms_logs.txt`, `call_logs.txt` | User directory permissions |
| Contacts | On demand | `OUTPUT_DIR/contacts.txt` | User directory permissions |
| Package lists / dumpsys | Transient | Memory only | Not persisted |

### Recommendations for Operators

- Set `DROIDOVERWATCH_OUTPUT_DIR` to an encrypted or restricted partition if handling sensitive data.
- `chmod 700` the output directory after first run.
- Delete output files after analysis: `rm -rf "$(DROIDOVERWATCH_OUTPUT_DIR)"`.
- Disable ADB over TCP/IP when not in use: `adb disconnect` + `adb usb` on device.
- Use a dedicated Linux user for device management if possible.

## Known Limitations

- **No encryption at rest** for output files — operator responsibility.
- **No audit trail** of operator actions beyond connection logs.
- **Root detection** is heuristic; false negatives possible on custom ROMs.
- **Permission dump** requires `dumpsys` access; may be restricted on Android 10+.

## Disclosure Timeline

- Day 0: Vulnerability reported
- Day 1–2: Acknowledgment & triage
- Day 7: Preliminary assessment
- Day 30: Target fix release (sooner for critical)
- Day 30+: Public disclosure after fix available

---

*This policy applies to DroidOverwatch v1.0 and later.*