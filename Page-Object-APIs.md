In order to keep everyone from having to go through the VS Code DOM, which is quite complicated, the framework provides page objects to work with parts of VS Code directly.

See the individual page object pages below for quick usage guide. For complete API reference, look into the docs folder in the root of this repository.

##### Activity Bar
 - [[ActionsControl]]
 - [[ActivityBar]]
 - [[ViewContol]]

##### Bottom Bar
 - [[BottomBarPanel]]
 - [[DebugConsoleView]]
 - [[ProblemsView]]
 - [[OutputView]]
 - [[TerminalView]]

##### Editor
 - [[ContentAssist]]
 - [[Editor]]
 - [[EditorView]]

##### Menu
 - [[ContextMenu]]
 - [[ContextMenuItem]]

##### Title Bar
 - [[TitleBar]]
 - [[TitleBarItem]]
 - [[WindowControls]]

##### Side Bar
 - [[SideBarView]]
 - [[ViewContent]]
 - [[ViewItem]]
 - [[ViewSection]]
 - [[ViewTitlePart]]

##### Status Bar
 - [[StatusBar]]

##### Workbench
 - [[Notification]]
 - [[NotificationsCenter]]
 - [[Workbench]]
 - [[Input]]

***

##### Native Dialogs
There is also a limited support for handling native dialogs done via virtual key presses. If you venture into this territory, make sure the application does not lose focus and you are not touching the keyboard while a native dialog is being handled.
 - [[OpenFolderDialog]]
