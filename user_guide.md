# rclone Backup Configurator User Guide

Welcome to the **rclone Backup Configurator**. This is a standalone, local Windows desktop application designed to easily create, test, and schedule advanced `rclone` backup jobs without having to manually write complex scripts or remember CLI flags.

## Overview
The configurator provides a graphical user interface (GUI) to define everything from your source folders to your destination remote, filter rules, retry logic, bandwidth limits, and scheduling. It works by taking your configuration and **generating an independent Python script** (`backup_XYZ.py`) that performs the actual backup. 

Because the configurator generates a pure Python script, your backups are fully standalone. They do not rely on the GUI being open to run.

## Workflow

Using the configurator usually follows these steps:
1. **Configure**: Fill out the fields in the UI.
2. **Preview**: Instantly preview the `rclone` command and the generated Python script at the bottom of the window.
3. **Validate**: Click `Validate` to ensure no required fields are missing and all configurations are structurally correct.
4. **Generate**: Click `Generate` to write the backup script and supporting files to your chosen Output Folder.
5. **Schedule**: Optionally copy the generated Task Scheduler commands to automate the backup.

## Key Features & Settings

### Left Panel: Source Folders
- Add one or multiple source folders to be backed up.
- If multiple folders are selected, they will be backed up sequentially to subfolders within the remote destination.

### Middle Panel: Destination & General
- **Remote Name**: The exact name of your rclone remote (e.g., `gdrive`, `dropbox`).
- **Remote Path**: The folder path on the remote (e.g., `Backups/MyPC`).
- **Output Folder**: Where the configurator should save the generated scripts.
- **Log Folder**: Where the actual backup script will write its log files when it runs.

### Backup Settings Tab
- **Backup Mode**: 
  - `Copy (safe default)`: Performs a standard `rclone copy`. Files are only added or updated; nothing is deleted from the destination.
  - `Dry-run`: Simulates the backup without actually copying any data. Excellent for testing your exclude rules.
  - `Check only`: Runs `rclone check` to verify parity between source and destination.
- **rclone Flags**: Tweak `Retries`, `Low-level Retries`, `Checkers`, and `Transfers` to optimize network usage and reliability.
- **Log Level**: Sets how verbose the log file should be (DEBUG, INFO, WARNING, ERROR).
- **Bwlimit**: Limits the bandwidth used by rclone (e.g., `5M` for 5 megabytes per second, or leave blank for unlimited).
- **Checksum / Post-copy Validation**: Enable checksums for stricter file comparison, and run a full `rclone check` pass automatically after a successful copy.

### Exclude Rules Tab
- Define files or directories to ignore during the backup.
- **Patterns**: Enter generic rclone filter patterns (e.g., `*.tmp`, `node_modules/`, `*/Cache/*`). Put one pattern per line.
- **Exclude-from file**: Point to an existing text file containing complex filter rules.

### Scheduler Tab
- Configure when the backup should run (Manual, Hourly, Daily, Weekly).
- Note: Setting this mereley generates the schedule command. You must execute the generated command to actually register it with Windows.

## Understanding Output Files (Artifacts)
When you click **Generate**, the app creates up to four files in your chosen Output Folder:

1. `backup_[Name].py`: The primary runtime script. **This is what actually performs the backup.** It handles logging, lock-file protection (preventing concurrent runs), retry logic, and the actual execution of `rclone`.
2. `backup_[Name].bat`: A convenient Windows batch file that acts as a shortcut to double-click and run the Python script.
3. `backup_[Name].json`: A snapshot of your exact configuration.
4. `backup_[Name]_task.txt`: Contains copy-pasteable commands for Windows Command Prompt (`schtasks`) and PowerShell to register the job with the Windows Task Scheduler.

## Saving & Loading Jobs
The Configurator supports saving multiple job templates. 
- Click **Save** at the top to store the current configuration into your local profile (`AppData/Local/RcloneBackupConfigurator`).
- Use the **Saved Jobs** dropdown to easily switch between different backup profiles you've created.

## Safety & Concurrency
The generated Python scripts are designed for unattended execution. They feature built-in **Lock File** mechanisms. If a backup is scheduled to run but the previous backup is still transferring data, the new run will detect the lock file and automatically abort to prevent file conflicts and network saturation. Stale locks (e.g., from a power outage) are automatically cleared after a configurable timeout.
