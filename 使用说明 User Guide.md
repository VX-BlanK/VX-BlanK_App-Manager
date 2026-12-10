# App-Manager
App Manager 使用说明
App Manager User Guide

本说明仅介绍软件的实际使用方法。
This guide only explains how to use the software.


一、添加程序
1. Add Programs

1. 点击“添加程序”，可以选择 EXE、LNK、BAT 或 CMD 文件。
   Click "Add Program" to select an EXE, LNK, BAT, or CMD file.

2. 可以一次选择一个或多个文件。
   You may select one or more files at a time.

3. 添加到指定分组后，程序会显示在该分组中。
   After adding a program to a group, it appears inside that group.


二、从运行中的程序添加
2. Add a Running Program

1. 点击“添加程序”，选择“正在运行的程序”。
   Click "Add Program" and choose "Running Programs".

2. 面板支持搜索和多选。
   The panel supports searching and multiple selection.

3. 选择需要的程序，然后点击“添加所选”。
   Select the programs you need, then click "Add Selected".

4. 系统进程或无法读取路径的程序不会显示。
   System processes and programs without a readable path are not shown.


三、通过拖入文件添加
3. Add Programs by Drag and Drop

1. 可以将 EXE、LNK、BAT 或 CMD 文件直接拖入管理器。
   You can drag EXE, LNK, BAT, or CMD files directly into App Manager.

2. 拖到某个分组上方并松开，会把程序添加到该分组。
   Drop files over a group to add them to that group.

3. 拖到窗口空白处时，程序会进入“未分类”。
   Drop files on an empty area of the window to add them to "Uncategorized".

4. 支持一次拖入多个文件。
   Multiple files can be added at once.


四、启动程序
4. Launch Programs

1. 默认单击程序图标即可启动。
   By default, click a program icon once to launch it.

2. 在“设置”中开启“双击运行程序”后，需要双击图标启动。
   If "Double-click to launch" is enabled in Settings, double-click the icon instead.

3. 点击分组标题栏右侧的“启动”，会按照分组中的顺序依次启动程序。
   Click "Launch" beside a group title to launch its programs in sequence.

4. 已运行的程序会进入“已运行”组。
   Running programs appear in the "Running" group.

5. 普通分组中的程序会显示灰色“运行中”状态。
   The original entry displays a gray "Running" status.


五、运行状态
5. Running Status

1. 管理器会自动检测通过其他方式启动的程序。
   App Manager detects programs launched outside the manager as well.

2. 每个程序只显示一个主进程，不会重复显示后台渲染进程或辅助进程。
   Each program is shown once using its main process, without duplicate renderer or helper processes.

3. 程序结束后，会自动从“已运行”组中移除。
   When a program exits, it is removed from the "Running" group automatically.


六、关闭运行中的程序
6. Close Running Programs

1. 在“已运行”组中单击图标可以进行选择。
   Click an icon in the "Running" group to select it.

2. 使用“关闭已选择”“关闭未选择”或“关闭全部”批量关闭程序。
   Use "Close Selected", "Close Unselected", or "Close All" to close programs.

3. 右键运行中的程序，可以直接关闭该程序。
   Right-click a running program to close it directly.

4. 关闭程序时，会同时结束该程序的相关子进程。
   Related child processes are closed together with the program.


七、分组管理
7. Group Management

1. 点击“新建分组”可以创建新的程序分组。
   Click "New Group" to create a group.

2. 点击分组标题可以展开或折叠分组。
   Click a group title to expand or collapse it.

3. 拖动分组标题可以调整分组顺序。
   Drag a group title to change the group order.

4. 右键分组标题可以重命名、上移、下移或删除分组。
   Right-click a group title to rename, move, or delete it.

5. 删除分组会同时移除该分组中的管理器条目，但不会删除电脑上的原程序。
   Deleting a group removes its manager entries, but not the original programs on the computer.


八、程序排序和移动
8. Arrange and Move Programs

1. 拖动程序图标可以调整程序顺序。
   Drag a program icon to change its order.

2. 将一个程序拖到其他分组，可以把程序移动到该分组。
   Drag a program into another group to move it there.

3. 按住 Ctrl 或 Shift 可以选择多个程序。
   Hold Ctrl or Shift to select multiple programs.

4. 选中多个程序后，点击图标之间的空隙可以批量插入。
   After selecting programs, click the gap between icons to insert them together.

5. 右键程序可以选择“移动到”其他分组。
   Right-click a program and use "Move to" to move it to another group.


九、编辑程序
9. Edit Programs

1. 右键程序选择“重命名”可以修改显示名称。
   Right-click a program and choose "Rename" to change its display name.

2. 选择“设置启动参数”可以修改程序的启动参数。
   Choose "Launch Arguments" to set launch arguments.

3. 同一程序可以添加多次，并分别设置不同参数。
   The same program can be added multiple times with different arguments.

4. 右键菜单可以打开文件所在目录或复制程序路径。
   The context menu can open the program folder or copy its path.


十、图标管理
10. Icon Management

1. 添加程序时会自动读取原程序图标。
   The original program icon is imported automatically.

2. 图标会自动裁掉透明边缘并居中显示。
   Transparent margins are removed and the visible icon is centered.

3. 右键选择“更改图标”可以设置自定义图片。
   Choose "Change Icon" to use a custom image.

4. 选择“恢复默认图标”可以重新读取原程序图标。
   Choose "Restore Default Icon" to reload the original program icon.


十一、移除和清空
11. Remove and Clear Programs

1. 右键程序选择“移除程序”，只会从管理器中移除。
   Choose "Remove Program" to remove only the manager entry.

2. 移除操作不会删除电脑上的原始程序。
   Removing an entry does not delete the original program.

3. 在窗口空白处右键，可以清空所有程序或清空指定程序。
   Right-click an empty area to clear all programs or selected programs.


十二、导入和导出
12. Import and Export

1. 点击“导出数据”可以保存当前程序与分组配置。
   Click "Export Data" to save the current programs and groups.

2. 点击“导入数据”可以恢复之前保存的配置。
   Click "Import Data" to restore a saved configuration.

3. 合并导入会把备份内容追加到当前配置。
   Merge Import appends the backup contents to the current configuration.

4. 覆盖导入会先清空当前程序和分组，再恢复备份。
   Replace Import clears the current programs and groups before restoring the backup.

5. 覆盖导入前会显示确认提示。
   A confirmation is shown before replacing the current configuration.


十三、全局快捷键
13. Global Shortcut

1. 默认快捷键为 Ctrl+Shift+L。
   The default shortcut is Ctrl+Shift+L.

2. 管理器隐藏后，按快捷键可以重新呼出。
   Press the shortcut to show App Manager after it has been hidden.

3. 再次按下快捷键可以隐藏管理器。
   Press it again to hide App Manager.

4. 在“设置”中可以重新录制快捷键。
   Record a new shortcut in Settings.


十四、启动后自动最小化
14. Minimize After Launch

1. 勾选“启动后自动最小化”后，启动程序时管理器会自动隐藏到托盘。
   When enabled, App Manager hides to the system tray after launching a program.

2. 可以点击该选项切换开启或关闭。
   Click the option to toggle it on or off.

3. 也可以在键盘上轻按 Alt 切换此选项。
   A quick press of Alt also toggles the option.


十五、系统托盘和退出
15. System Tray and Exit

1. 点击窗口右上角关闭按钮，只会隐藏到系统托盘。
   Clicking the window close button hides App Manager in the system tray.

2. 双击托盘图标可以显示或隐藏管理器。
   Double-click the tray icon to show or hide App Manager.

3. 右键托盘图标可以打开菜单。
   Right-click the tray icon to open its menu.

4. 需要彻底退出时，请在托盘菜单中选择“退出”。
   To exit completely, choose "Exit" from the tray menu.


十六、开机自启
16. Start with Windows

1. 在“设置”中可以开启“开机自启”。
   Enable "Start with Windows" in Settings.

2. 开启后，登录 Windows 时管理器会自动运行并隐藏到托盘。
   App Manager starts automatically and stays in the system tray after Windows sign-in.


十七、使用说明
17. User Guide

1. 点击界面右上角的“使用说明”，可以直接打开本说明文件。
   Click "User Guide" in the upper-right corner to open this file.

2. 本说明文件为只读使用文档。
   This guide is a read-only usage document.
