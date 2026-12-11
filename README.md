# Hollow‑Knight SaveManager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-65a30d?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-ea580c?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-e11d48?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0d9488?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

A robust, open‑source tool that lets you safely back up, restore, and manage your Hollow Knight save files across multiple devices and installations. Whether you are switching between Steam, GOG, or a portable copy, or simply want to experiment with different game states without losing progress, SaveManager provides a clear, user‑friendly interface and a set of powerful command‑line utilities that keep your save data consistent and secure.

---

## Overview

Hollow Knight is a beloved Metroidvania that rewards exploration, skill, and perseverance. As you delve deeper into Hallownest, the amount of data stored in your save files grows dramatically – from the list of discovered charms to the precise state of every boss you have defeated. Accidentally overwriting a save, moving to a new computer, or reinstalling the game can result in hours of lost progress.

**SaveManager** solves these problems by offering:

* **Automatic detection** of the correct save directory for all supported platforms (Steam, GOG, Epic, and the Windows Store).
* **Version‑aware backups** that preserve a chronological history, allowing you to revert to any previous point in time.
* **Cross‑profile synchronization** so you can maintain a single, unified save state across multiple machines.
* **Integrity checks** that verify the consistency of each backup and alert you to potential corruption before it becomes a problem.

All of these capabilities are delivered through a clean, well‑documented codebase written in Python 3.10+, with optional GUI front‑ends for users who prefer a point‑and‑click experience. The project follows the MIT License, encouraging community contributions, extensions, and integration with other modding tools.

---

## Key Features

- **Multi‑platform support** – Detects and works with the default save locations for Steam, GOG Galaxy, Epic Games Store, and the Microsoft Store versions of Hollow Knight.
- **Automatic, timestamped backups** – Every time you run the `backup` command, a new copy is created with a human‑readable timestamp (e.g., `2024‑09‑15_14‑30‑00`).
- **Retention policy** – Configure how many backups to keep (e.g., keep the last 30 days or the most recent 10 backups) and let the tool prune older files automatically.
- **Restore & merge** – Choose a specific backup to restore, or merge selected elements (e.g., only the inventory) into the current save.
- **Checksum validation** – SHA‑256 hashes are calculated for each backup; any mismatch triggers a warning, helping you detect disk errors or accidental modifications.
- **Portable mode** – Run the manager from a USB stick without installing any dependencies on the host machine (requires a portable Python environment).
- **CLI & optional GUI** – Full command‑line interface for power users and a lightweight Qt‑based graphical front‑end for those who prefer visual interaction.
- **Extensible plugin system** – Write custom plugins (Python modules) that can manipulate save data, add new backup destinations (e.g., cloud storage), or integrate with version‑control systems.
- **Comprehensive logging** – All actions are logged to a rotating file (`save_manager.log`) with timestamps, severity levels, and detailed error messages.
- **Cross‑save compatibility** – Convert between the Windows and Linux save formats when moving between operating systems.

---

## Configuration

SaveManager uses a single YAML configuration file located at `~/.hollow_knight_save_manager/config.yaml` (Linux/macOS) or `%APPDATA%\HollowKnightSaveManager\config.yaml` (Windows). Below is a sample configuration with explanations for each option.

```yaml
# ~/.hollow_knight_save_manager/config.yaml
general:
 # Enable verbose logging (true = very detailed, false = standard)
 verbose: false

paths:
 # Override the automatically detected save directory.
 # Leave empty to let SaveManager locate the default folder.
 custom_save_dir: ""

 # Directory where backups will be stored.
 backup_dir: "${HOME}/HollowKnightBackups"

retention:
 # Keep a maximum number of backups per profile.
 max_backups: 30

 # Or keep backups for a maximum number of days.
 max_days: 90

integrity:
 # When true, a SHA‑256 checksum file (.sha256) is created for each backup.
 checksums: true

 # If a checksum mismatch is detected during restore, abort the operation.
 abort_on_mismatch: true

gui:
 # Enable the optional Qt GUI on startup (true/false).
 launch_on_start: false

 # Theme can be "light", "dark", or "system".
 theme: "system"

plugins:
 # List of enabled plugin module names (relative to the plugins directory).
 enabled:
    - cloud_sync
    - stats_exporter
```

### Editing the Configuration

1. **Locate the file** – Open a terminal and run `hksm locate-config`. The command prints the full path to the active configuration file.
2. **Edit safely** – Use any text editor (`nano`, `vim`, `notepad`, etc.) to modify the YAML. The file is validated on each run; any syntax error will produce a clear message pointing to the offending line.
3. **Apply changes** – After saving, run `hksm reload` or simply restart the GUI to load the new settings.

### Advanced Options

* **Multiple profiles** – If you maintain separate playthroughs (e.g., “Vanilla” vs. “Modded”), you can create additional sections under `profiles:` with their own `backup_dir` and `retention` policies.
* **Cloud destinations** – Plugins can define extra backup locations (e.g., Dropbox, Google Drive). The configuration for each plugin lives in its own sub‑section under `plugins:`.
* **Encryption** – While not enabled by default, the `crypto` plugin provides AES‑256 encryption of backups. To use it, add `crypto` to the `plugins.enabled` list and set a passphrase in the `crypto:` section.

---

## Usage

Below is a step‑by‑step guide covering the most common workflows. All commands assume the executable is available as `hksm` (installed via `pip install hollow-knight-savemanager` or from the repository’s `scripts/` folder).

### 1. Installation

```bash
# Using pip (recommended)
python -m pip install --upgrade pip
python -m pip install hollow-knight-savemanager

# Verify installation
hksm --version
```

If you prefer a development build:

```bash
git clone https://github.com/yourusername/Hollow-Knight-SaveManager.git
cd Hollow-Knight-SaveManager
python -m venv .venv
source .venv/bin/activate # On Windows: .venv\Scripts\activate
pip install -e .
```

### 2. Initial Setup

```bash
# Locate the default save directory
hksm locate-save

# Create the default backup directory (if it does not exist)
hksm init
```

The `init` command also generates the default configuration file if one is missing.

### 3. Creating a Backup

```bash
# Simple backup of the currently detected profile
hksm backup

# Backup with a custom label (useful for marking milestones)
hksm backup --label "Beat_The_Collector"

# Backup only the inventory portion (advanced)
hksm backup --partial inventory
```

After execution, you will see a line similar to:

```
[INFO] Backup created: /home/user/HollowKnightBackups/2024-09-15_14-30-00.zip
```

### 4. Listing Available Backups

```bash
hksm list
```

Output example:

```
ID Timestamp Label Size
-------------------------------------------------------------
1 2024-09-12_09-15-02 (none) 2.3 MiB
2 2024-09-13_18-42-11 Beat_The_Collector 2.3 MiB
3 2024-09-15_14-30-00 (none) 2.4 MiB
```

### 5. Restoring a Backup

```bash
# Restore by ID
hksm restore --id 2

# Restore and keep a copy of the current save as a safety backup
hksm restore --id 2 --keep-current
```

The tool will verify checksums (if enabled) before overwriting the live save. Any mismatch aborts the operation and prints a detailed error.

### 6. Pruning Old Backups

```bash
# Apply the retention policy defined in config.yaml
hksm prune
```

You can also force a manual limit:

```bash
hksm prune --max 10 # Keep only the newest 10 backups
```

### 7. Using the GUI

```bash
hksm gui
```

The graphical front‑end presents a dashboard with:

* **Backup timeline** – Visual representation of all backups with thumbnails of the in‑game map (generated by the optional `map_preview` plugin).
* **One‑click restore** – Select a backup and click “Restore”.
* **Settings panel** – Direct access to configuration options without editing YAML manually.

### 8. Plugin Management

```bash
# List installed plugins
hksm plugins list

# Enable a plugin
hksm plugins enable cloud_sync

# Disable a plugin
hksm plugins disable stats_exporter
```

Each plugin may expose its own CLI sub‑commands; use `hksm help <plugin>` to discover them.

---
