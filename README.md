# toggle_devbox

A toggle script for Jetify Devbox with state validation. It toggles a local [Jetify Devbox](https://www.jetify.com/devbox) environment (with or without `direnv`) on and off within a project directory.

## Motivation

When working on specific projects, you often need to use an isolated toolchain or compiler (e.g., Clang 12) to match a specific grading, testing, or production environment, while keeping your host system unmodified. 

While Devbox handles environment isolation effectively, temporarily disabling it requires manually deleting or moving configuration files. `toggle_devbox` automates this process safely. It stashes your `devbox.json`, `devbox.lock`, `.envrc` (if present), and the `.devbox/` directory into a hidden backup folder (`.devbox_disabled_backup`), thereby restoring your host environment. Executing the script again restores the Devbox configuration to its original state.

**Compatibility:**
This script is environment-agnostic. Whether you rely on `direnv` for automatic activation or manually invoke `devbox shell`, the script handles missing files and toggles the available configuration accordingly.

## Features

* **State Machine Logic:** Accurately detects if the environment is `enabled`, `disabled`, `inconsistent`, or `uninitialized` prior to execution.
* **Collision Guardrails:** Refuses to overwrite existing files during a state toggle unless explicitly overridden.
* **Strict Execution:** Written with `set -euo pipefail` and utilizes pure-Bash array checks to prevent accidental deletions or undefined behavior.
* **Zero Dependencies:** Relies entirely on native POSIX/Linux commands and standard Bash built-ins.

## Installation

1. Download the script and make it executable:
   ```bash
   curl -O https://raw.githubusercontent.com/twoelz/toggle_devbox/main/toggle_devbox
   chmod +x toggle_devbox
   ```
2. Move it to a directory within your system's PATH (e.g., `~/.local/bin`):
   ```bash
   mkdir -p ~/.local/bin
   mv toggle_devbox ~/.local/bin/
   ```
*(Note: Ensure `~/.local/bin` is sourced in your `$PATH` via your `~/.zshrc` or `~/.bashrc`).*

## Usage

Navigate to your target project directory containing the Devbox configuration and execute:

```bash
toggle_devbox
```

### Options
* `toggle_devbox` : Safely toggle between the enabled and disabled states.
* `-s, --status`  : Output the current state of the directory without modifying any files.
* `-f, --force`   : Force the toggle by deliberately overwriting file collisions in the destination path.
* `-h, --help`    : Output usage information.

### State Definitions
* **enabled:** Devbox configuration files are active in the root directory.
* **disabled:** Devbox configuration files are stashed in the backup directory.
* **inconsistent:** Configuration files exist in *both* the root and the backup directory. The script will safely abort; manual resolution is required.
* **uninitialized:** No Devbox configuration files or backup directories were found.

## License

This project is licensed under the [MIT License](LICENSE). You are free to use, copy, modify, merge, publish, and distribute this software as you see fit.

## Disclaimer & Warning

**I am not responsible for any loss of data or any additional damage from the use of the script: one should use at their own risk.** This tool manipulates hidden configuration files and directories. While it includes strict safety checks and guards against overwriting, unexpected behavior can occur depending on your OS configuration. Always ensure your code is committed to version control before running environment-altering scripts.
