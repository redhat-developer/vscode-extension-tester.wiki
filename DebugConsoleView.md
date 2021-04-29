Page object needs extending, currently minimal support.

#### Lookup
```typescript
import { BottomBarPanel, DebugConsoleView } from 'vscode-extension-tester';
...
const debugView = await new BottomBarPanel().openDebugConsoleView();
```

#### Get All Text
```typescript
const text = await debugView.getText()
```