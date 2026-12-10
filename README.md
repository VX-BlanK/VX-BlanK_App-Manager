# App Manager

### This is an application that lets you centrally manage many programs. You can open and close them quickly, launch or shut down multiple programs in bulk, and it supports being called up via hotkeys.Inside the centralized application manager, click a program to launch it. You may also add custom programs, adjust their order, and organize them into groups.

<img width="1460" height="1072" alt="PixPin_2026-12-11_03-29-51" src="https://github.com/user-attachments/assets/5e63495e-3aec-4126-808a-976631a27893" />
<img width="1462" height="1072" alt="PixPin_2026-12-11_03-29-40" src="https://github.com/user-attachments/assets/944a3842-bb52-453e-b15c-3dea15b89550" />
<img width="1306" height="1434" alt="PixPin_2026-12-11_06-08-32" src="https://github.com/user-attachments/assets/06c39d59-7844-4a56-9b16-39be448edce2" />


<div align="center">

<a href="README.md">English</a> ·
<a href="README_zh.md">简体中文</a> ·
</div>

# App Manager User Guide

## Features

- Add programs from EXE, LNK, BAT, and CMD files
- Batch-add from currently running processes
- Create, rename, delete, reorder, and collapse groups
- Launch programs, detect running status, and close process trees
- Read and modify shortcut arguments
- Extract, manually replace, and restore program icons
- Import and export configuration
- Borderless window dragging, resizing, minimizing, and maximizing
- System tray and global shortcut
- Start with Windows configuration
- Add programs by dragging files into the manager

## Data Directory

Configuration and managed resources are stored in:

```text
%APPDATA%\AppManager
├─ config.json
├─ icons
└─ links
```

Removing a program from the manager does not delete the original EXE/BAT files; LNK shortcuts and icons copied by the manager are cleaned up along with it.

This guide only explains how to use the software.

## 1. Add Programs

1. Click "Add Program" to select an EXE, LNK, BAT, or CMD file.
2. You may select one or more files at a time.
3. After adding a program to a group, it appears inside that group.

## 2. Add a Running Program

1. Click "Add Program" and choose "Running Programs".
2. The panel supports searching and multiple selection.
3. Select the programs you need, then click "Add Selected".
4. System processes and programs without a readable path are not shown.

## 3. Add Programs by Drag and Drop

1. You can drag EXE, LNK, BAT, or CMD files directly into App Manager.
2. Drop files over a group to add them to that group.
3. Drop files on an empty area of the window to add them to "Uncategorized".
4. Multiple files can be added at once.

## 4. Launch Programs

1. By default, click a program icon once to launch it.
2. If "Double-click to launch" is enabled in Settings, double-click the icon instead.
3. Click "Launch" beside a group title to launch its programs in sequence.
4. Running programs appear in the "Running" group.
5. The original entry displays a gray "Running" status.

## 5. Running Status

1. App Manager detects programs launched outside the manager as well.
2. Each program is shown once using its main process, without duplicate renderer or helper processes.
3. When a program exits, it is removed from the "Running" group automatically.

## 6. Close Running Programs

1. Click an icon in the "Running" group to select it.
2. Use "Close Selected", "Close Unselected", or "Close All" to close programs.
3. Right-click a running program to close it directly.
4. Related child processes are closed together with the program.

## 7. Group Management

1. Click "New Group" to create a group.
2. Click a group title to expand or collapse it.
3. Drag a group title to change the group order.
4. Right-click a group title to rename, move up, move down, or delete it.
5. Deleting a group removes its manager entries, but not the original programs on the computer.

## 8. Arrange and Move Programs

1. Drag a program icon to change its order.
2. Drag a program into another group to move it there.
3. Hold Ctrl or Shift to select multiple programs.
4. After selecting programs, click the gap between icons to insert them together.
5. Right-click a program and use "Move to" to move it to another group.

## 9. Edit Programs

1. Right-click a program and choose "Rename" to change its display name.
2. Choose "Launch Arguments" to set launch arguments.
3. The same program can be added multiple times with different arguments.
4. The context menu can open the program folder or copy its path.

## 10. Icon Management

1. The original program icon is imported automatically.
2. Transparent margins are removed and the visible icon is centered.
3. Choose "Change Icon" to use a custom image.
4. Choose "Restore Default Icon" to reload the original program icon.

## 11. Remove and Clear Programs

1. Choose "Remove Program" to remove only the manager entry.
2. Removing an entry does not delete the original program.
3. Right-click an empty area to clear all programs or selected programs.

## 12. Import and Export

1. Click "Export Data" to save the current programs and groups.
2. Click "Import Data" to restore a saved configuration.
3. Merge Import appends the backup contents to the current configuration.
4. Replace Import clears the current programs and groups before restoring the backup.
5. A confirmation is shown before replacing the current configuration.

## 13. Global Shortcut

1. The default shortcut is Ctrl+Shift+L.
2. Press the shortcut to show App Manager after it has been hidden.
3. Press it again to hide App Manager.
4. Record a new shortcut in Settings.

## 14. Minimize After Launch

1. When enabled, App Manager hides to the system tray after launching a program.
2. Click the option to toggle it on or off.
3. A quick press of Alt also toggles the option.

## 15. System Tray and Exit

1. Clicking the window close button hides App Manager in the system tray.
2. Double-click the tray icon to show or hide App Manager.
3. Right-click the tray icon to open its menu.
4. To exit completely, choose "Exit" from the tray menu.

## 16. Start with Windows

1. Enable "Start with Windows" in Settings.
2. App Manager starts automatically and stays in the system tray after Windows sign-in.

## 17. User Guide

1. Click "User Guide" in the upper-right corner to open this file.
2. This guide is a read-only usage document.
