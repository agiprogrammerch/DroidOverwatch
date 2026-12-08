# Contributing to DroidOverwatch

Thank you for considering a contribution! This project welcomes bug fixes, feature additions, documentation improvements, and security hardening.

## Getting Started

1. **Fork** the repository.
2. **Clone** your fork:
   ```bash
   git clone https://github.com/your-username/DroidOverwatch.git
   cd DroidOverwatch
   ```
3. **Create a branch** for your change:
   ```bash
   git checkout -b fix/short-description
   ```
4. **Make your changes** following the guidelines below.
5. **Test** locally (see Testing).
6. **Commit** with a clear message.
7. **Push** and open a Pull Request.

## Development Guidelines

### Code Style

- **Single file**: All logic lives in `droidoverwatch.py`. No new modules unless justified.
- **Stdlib only**: Zero external Python dependencies. Use `subprocess`, `os`, `sys`, `re`, `shlex`, `datetime`, `tempfile`, `getpass`, `shutil`.
- **Python 3.8+** syntax (f-strings, `:=`, `match` if needed).
- **Type hints** encouraged for new functions.
- **Line length**: ~100 chars soft limit.
- **Naming**: `snake_case` for functions/variables, `UPPER_SNAKE` for constants.

### Architecture Rules

| Rule | Rationale |
|------|-----------|
| `shell=False` list args for `subprocess` | Prevents shell injection |
| `_q()` / `shlex.quote()` on every interpolation | Defense in depth |
| `_validate_serial()` before ADB calls | Allowlist validation |
| `_out_path()` for all outputs | Portability, no CWD dependence |
| `run_cmd()` always returns `(str, str)` | Eliminates `None` unpack errors |
| `_input()` wrapper catches `EOFError` | Graceful stdin closure |
| No hardcoded paths (`/home/...`, `/root/...`) | Runs anywhere, any user |

### Adding a New Feature

1. Add the function in the appropriate section (Device / Cyber).
2. Add a menu entry in `show_menu()` or `show_cyber_menu()`.
3. Register in `options` or `cyber_options` dict in `main()` / `cyber_defence_mode()`.
4. Use `_out_path()` for any file output.
5. Validate device serial with `_validate_serial(device)`.
6. Update `README.md` if user-facing.

### Security Changes

- All security-relevant changes **must** include a test case or manual verification steps.
- Update `SECURITY.md` if the threat model changes.
- Run the security checklist (see Testing).

## Testing

### Manual Smoke Test

```bash
# Syntax check
python3 -m py_compile droidoverwatch.py

# Run help / banner (no device needed)
./droidoverwatch.py  # Ctrl+C to exit

# Test output directory resolution
DROIDOVERWATCH_OUTPUT_DIR=/tmp/test-out ./droidoverwatch.py
# Verify files appear in /tmp/test-out
```

### Device Tests (requires authorized Android device)

```bash
# 1. Connect device via USB, authorize debugging
# 2. Run tool and test each menu option
# 3. Verify outputs land in OUTPUT_DIR
# 4. Test Wi-Fi connect/disconnect cycle
# 5. Test cyber menu options (root, perms, audit, etc.)
```

### Security Checklist

- [ ] No `shell=True` in new `subprocess` calls
- [ ] All user/device inputs quoted via `_q()`
- [ ] Device serial validated via `_validate_serial()`
- [ ] No hardcoded paths introduced
- [ ] Output files use `_out_path()`
- [ ] No new external dependencies

### Lint (Optional)

```bash
# If you have ruff/flake8 installed
ruff check droidoverwatch.py
# or
flake8 droidoverwatch.py
```

## Pull Request Process

1. **Title**: Clear, imperative ("Fix: handle empty adb output in device list")
2. **Description**: What, why, how tested.
3. **Commits**: Squash to 1–3 logical commits.
4. **CI**: Must pass syntax check and manual smoke test.
5. **Review**: Maintainer will review within 7 days.

## Code of Conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). By contributing, you agree to abide by it.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

---

**Questions?** Open a discussion or email agiprogrammer@protonmail.com.