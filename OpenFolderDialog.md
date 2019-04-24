Dialog for opening/adding folders into workspace.

#### Initialize
Since the dialogs are different on each system, you will need to initialize the dialog through ```DialogHandler```.
```typescript
import { DialogHandler } from 'vscode-extension-tester';
...
const dialog = await DialogHandler.getFolderDialog();
```

#### Select a Folder
```typescript
// navigate to a folder
await dialog.selectFolder('/my/awesome/folder');
// confirm
await dialog.confirm();
// or cancel
await dialog.cancel();
```