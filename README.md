# git_dirty

[![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white&style=flat-square)](https://www.gnu.org/software/bash/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

An interactive Bash CLI utility for creating backdated Git commits timestamped in **Myanmar Time (`Asia/Yangon`, UTC+06:30)**.

---

## How It Works

`dirty.sh` guides you through a short interactive prompt inside any Git repository:

1. Displays the current date in `Asia/Yangon` (MMT) and the valid day range (`1` through today).
2. Prompts for a **day of the current month** and a **commit message**.
3. Shows a confirmation summary (`Day`, `Message`, `Date`) before touching Git.
4. Sets `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE` to the chosen date with the current MMT time, stages all changes (`git add .`), and commits with the format `Day XX: <message>`.

---

## Prerequisites

- Bash 4+
- Git
- GNU `date` (for `date -d` parsing)

---

## Usage

Make the script executable and run it inside a Git repository:

```bash
chmod +x dirty.sh
./dirty.sh
```

Or link it into your `PATH` (e.g. `~/.local/bin/git-dirty`):

```bash
ln -sf "$(pwd)/dirty.sh" ~/.local/bin/git-dirty
```

---

## License

This project is licensed under the [MIT License](LICENSE).
