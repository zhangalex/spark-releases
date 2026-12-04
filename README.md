# Spark Code

Releases of Spark Code (`spark`), a coding agent for the terminal. Binaries only.

## Install

```bash
curl -fsSL https://github.com/zhangalex/spark-releases/releases/latest/download/install.sh | bash
```

This installs `~/.local/bin/spark` (macOS on Apple Silicon). Spark keeps itself up to date:
it checks for a new release when it starts and every 30 minutes, and `spark update` updates
right away. Turn automatic updates off with `DISABLE_AUTOUPDATER=1` or `"autoUpdates": false`
in `~/.config/spark/settings.json`.

Every release's `manifest.json` is signed with Spark's release key, and Spark installs only
releases whose signature and checksum check out.
