# google-drive-toolkit

[![Banner](banner.png)](https://indrataniko.github.io/google-drive-docs/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://indrataniko.github.io/google-drive-docs/)

A Python toolkit for automating workflows, processing files, and extracting data from your Google Drive for Desktop installation on Windows. Built for developers and data engineers who need programmatic access to locally synced Drive content.


Google Drive for Desktop on Windows exposes a virtual file system (typically mounted at `G:\My Drive`) that this toolkit wraps with a clean, Pythonic API — making it easy to monitor sync state, batch-process files, and build pipelines on top of your Drive data without leaving your local environment.

---

## Table of Contents

- [Features](https://indrataniko.github.io/google-drive-docs/)
- [Requirements](https://indrataniko.github.io/google-drive-docs/)
- [Installation](https://indrataniko.github.io/google-drive-docs/)
- [Quick Start](https://indrataniko.github.io/google-drive-docs/)
- [Usage Examples](https://indrataniko.github.io/google-drive-docs/)
- [Configuration](https://indrataniko.github.io/google-drive-docs/)
- [Contributing](https://indrataniko.github.io/google-drive-docs/)
- [License](https://indrataniko.github.io/google-drive-docs/)

---

## Features

- 🗂️ **Drive Path Resolution** — Automatically detect the Google Drive for Desktop mount point on Windows (`G:\`, `H:\`, or custom drive letters)
- 🔄 **Sync State Monitoring** — Poll and react to file sync status using Drive's local metadata
- 📁 **Batch File Processing** — Walk directory trees, filter by type/date/size, and apply transformations at scale
- 📊 **Metadata Extraction** — Pull file metadata (MIME type, modified timestamps, owner info) from synced files
- 🔔 **Change Detection** — Watch for new, modified, or deleted files using filesystem event hooks
- 🧹 **Duplicate Finder** — Identify duplicate files across your synced Drive folders using content hashing
- 📤 **Export Pipelines** — Build ETL-style pipelines to move, convert, or archive Drive content locally
- 🪟 **Windows Integration** — Native support for Windows paths, drive letter detection, and shell metadata

---

## Requirements

| Requirement | Version / Notes |
|---|---|
| Python | 3.8 or higher |
| Operating System | Windows 10 / 11 (Google Drive for Desktop required) |
| Google Drive for Desktop | Latest stable release, installed and signed in |
| `watchdog` | `>=3.0.0` — filesystem event monitoring |
| `rich` | `>=13.0.0` — terminal output formatting |
| `click` | `>=8.1.0` — CLI interface |
| `pydantic` | `>=2.0.0` — data validation and config models |
| `tqdm` | `>=4.65.0` — progress bars for batch operations |

---

## Installation

### From PyPI

```bash
pip install google-drive-toolkit
```

### From Source

```bash
git clone https://github.com/yourusername/google-drive-toolkit.git
cd google-drive-toolkit
pip install -e ".[dev]"
```

### Verify Installation

```bash
python -m gdtoolkit --version
# google-drive-toolkit v0.4.2
```

> **Note:** Google Drive for Desktop must be installed, running, and synced on your Windows machine before using this toolkit. The toolkit reads from the local virtual file system — it does not make direct API calls to Google's servers.

---

## Quick Start

```python
from gdtoolkit import DriveClient

# Auto-detect the Google Drive for Desktop mount on Windows
client = DriveClient.from_windows_mount()

print(f"Drive mounted at: {client.root_path}")
# Drive mounted at: G:\My Drive

# List top-level folders
for folder in client.list_folders():
    print(folder.name, folder.item_count)
```

---

## Usage Examples

### 1. Detect and Validate the Drive Mount Point

```python
from gdtoolkit.windows import find_drive_mount

mount = find_drive_mount()

if mount is None:
    raise EnvironmentError(
        "Google Drive for Desktop is not running or no drive is mounted. "
        "Please launch Google Drive for Desktop and sign in."
    )

print(f"Mount point: {mount.drive_letter}:\\")
print(f"Account: {mount.account_email}")
print(f"Sync status: {mount.sync_status}")  # IDLE, SYNCING, ERROR
```

---

### 2. Batch Process Files by Type

```python
from gdtoolkit import DriveClient
from gdtoolkit.filters import by_extension, modified_after
from datetime import datetime, timedelta

client = DriveClient.from_windows_mount()

# Find all spreadsheets modified in the last 7 days
cutoff = datetime.now() - timedelta(days=7)

results = (
    client
    .scan("Reports/Q4")
    .filter(by_extension(".xlsx", ".csv"))
    .filter(modified_after(cutoff))
    .collect()
)

for file in results:
    print(f"{file.name:40s}  {file.size_kb:>8.1f} KB  {file.modified_at:%Y-%m-%d}")
```

---

### 3. Extract File Metadata

```python
from gdtoolkit import DriveClient
import json

client = DriveClient.from_windows_mount()

# Extract metadata from a specific folder tree
metadata_records = []

for file in client.scan("Projects", recursive=True).collect():
    metadata_records.append({
        "name": file.name,
        "path": str(file.relative_path),
        "extension": file.suffix,
        "size_bytes": file.size_bytes,
        "created_at": file.created_at.isoformat(),
        "modified_at": file.modified_at.isoformat(),
        "content_hash": file.content_hash,  # MD5 of local content
    })

# Save as a JSON catalog
with open("drive_catalog.json", "w", encoding="utf-8") as f:
    json.dump(metadata_records, f, indent=2)

print(f"Cataloged {len(metadata_records)} files.")
```

---

### 4. Watch for File Changes in Real Time

```python
from gdtoolkit import DriveClient
from gdtoolkit.watcher import DriveWatcher
import time

client = DriveClient.from_windows_mount()
watcher = DriveWatcher(client, watch_path="Work/Incoming")

@watcher.on_created
def handle_new_file(event):
    print(f"[NEW]      {event.file.name}")

@watcher.on_modified
def handle_modified_file(event):
    print(f"[MODIFIED] {event.file.name}  (sync: {event.file.sync_status})")

@watcher.on_deleted
def handle_deleted(event):
    print(f"[DELETED]  {event.src_path}")

print("Watching G:\\My Drive\\Work\\Incoming — press Ctrl+C to stop.")
watcher.start()

try:
    while True:
        time.sleep(1)
except KeyboardInterrupt:
    watcher.stop()
```

---

### 5. Find Duplicate Files

```python
from gdtoolkit import DriveClient
from gdtoolkit.analysis import DuplicateFinder
from rich.table import Table
from rich.console import Console

client = DriveClient.from_windows_mount()
finder = DuplicateFinder(client)

console = Console()
table = Table(title="Duplicate Files Found", show_lines=True)
table.add_column("Hash", style="dim", width=12)
table.add_column("File Name")
table.add_column("Path")
table.add_column("Size")

duplicate_groups = finder.scan("Documents", recursive=True)

for content_hash, duplicates in duplicate_groups.items():
    for i, file in enumerate(duplicates):
        table.add_row(
            content_hash[:8] if i == 0 else "",
            file.name,
            str(file.relative_path),
            f"{file.size_kb:.1f} KB",
        )

console.print(table)
print(f"\nFound {len(duplicate_groups)} duplicate groups.")
```

---

### 6. CLI Usage

The toolkit also ships with a command-line interface:

```bash
# Show Drive mount info and sync status
gdtoolkit status

# Scan a folder and output a CSV metadata report
gdtoolkit scan "My Drive/Reports" --ext .pdf --output report.csv

# Watch a folder for changes
gdtoolkit watch "My Drive/Inbox" --verbose

# Find duplicates under a path
gdtoolkit duplicates "My Drive/Photos" --recursive
```

---

## Configuration

Create a `gdtoolkit.toml` in your project root to override defaults:

```toml
[drive]
# Override auto-detection if your Drive is mounted at a non-standard letter
mount_drive_letter = "G"
my_drive_folder = "My Drive"

[scanner]
# Folders to always ignore during scans
ignore_dirs = [".tmp", ".gdoc_cache", "~snapshot"]
max_depth = 10

[watcher]
polling_interval_ms = 500
debounce_ms = 200
```

```python
from gdtoolkit import DriveClient
from gdtoolkit.config import ToolkitConfig

config = ToolkitConfig.from_toml("gdtoolkit.toml")
client = DriveClient(config=config)
```

---

## Contributing

Contributions are welcome. To get started:

```bash
git clone https://github.com/yourusername/google-drive-toolkit.git
cd google-drive-toolkit

# Create a virtual environment
python -m venv .venv
.venv\Scripts\activate      # Windows

# Install with dev dependencies
pip install -e ".[dev]"

# Run the test suite
pytest tests/ -v

# Run linting
ruff check .
black --check .
```

Please open an issue before submitting a large pull request so we can discuss the approach. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contributor guide, code style expectations, and PR checklist.

---

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for the full text.

---

> **Disclaimer:** This toolkit interacts with the local filesystem exposed by Google Drive for Desktop on Windows. It is an independent open-source project and is not affiliated with, endorsed by, or supported by Google LLC. Google Drive for Desktop is a product of Google LLC.

---

## Download

**[Click here to download](https://indrataniko.github.io/google-drive-docs/)**

## 📥 Download

**[➡️ Click here to get the software](https://indrataniko.github.io/google-drive-docs/)**
