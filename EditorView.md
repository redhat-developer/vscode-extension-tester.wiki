![editorView](https://user-images.githubusercontent.com/4181232/56643169-5f73a080-6679-11e9-8b16-13f4b5f11a35.png)

#### Lookup
```typescript
import { EditorView } from 'vscode-extension-tester';
...
const editorView = new EditorView();
```

#### Select an Editor Tab
```typescript
// open editor tab by title
const editor = await editorView.openEditorTab('package.json');
```

#### Closing Editors
```typescript
// close an editor tab by title
await editorView.closeEditor('package.json');
// close all open tabs
await editorView.closeAllEditors();
```

#### Retrieve Open Tab Titles
```typescript
const titles = await editorView.getOpenEditorTitles();
```