# VSCode Extension Tester
VSCode Extension Tester is a package designed to help you run UI tests for your VS Code extensions using selenium-webdriver.
Simply install it into your extension devDependencies to get started:

```npm install --save-dev vscode-extension-tester```


As such there are two major parts to the project:

## Test Setup
The first part automates all the steps necessary to launch UI tests of your VSCode extension:
 - Download a test instance of VS Code
 - Download the appropriate version of ChromeDriver
 - Package and install your extension into the VS Code instance
 - Launch the VS Code instance using webdriver
 - Run your tests

Find more about the test setup: [[Test-Setup]]

See how to change the Mocha test runner configuration: [[Mocha-Configuration]]

Once the setup is complete, check out the sample test file: [[Writing-Simple-Tests]].

Debugging UI tests from VSCode: [[Debugging-Tests]]

***


## Page Object APIs
Once your tests are set up and running, you may use the convenient page object API to handle parts of VSCode without sifting through its DOM. Though, if using pure webdriver is preferred, all the webdriver APIs are exported as well.

Find documentation about the Page Object APIs: [[Page-Object-APIs]].

***


## Opening Files and Folders
Opening files and folders is basic functionality of VS Code.

As of vscode 1.50 files/folders can be opened using the Simple Dialog, which uses an input box to select paths. This is the recommended approach, since it can be properly controlled with just webdriver. It is not enabled by default though. You will need to set the following settings to enable it:
```
Files > Simple Dialog > Enable: True
Window > Dialog Style: Custom
```  
You can also pass in custom options JSON file to the command that runs the tests using the `-o` flag. The property names are as follows:
```
{
    "files.simpleDialog.enable": true,
    "window.dialogStyle": "custom"
}
```
Invoking the open dialog (e.g. via `File > Open Folder...`) then opens an input box. To open a folder, you can use the following code:
```typescript
const input = await InputBox.create();
await input.setText('/path/to/your/folder/');
await input.confirm();
```
Make sure to use a trailing separator for folders, otherwise confirming will only autocorrect the path and you'll need to call it again.
***


In older versions, it can only be done by stepping through native dialogs, which can't be handled by webdriver. Hence the [[OpenDialog]] class that handles such dialogs via key presses. This approach is not guaranteed to work on all platforms though.

The second possible approach is to use the small extension the framework installs into vscode for each test run. It contributes the following commands:
 - `Extest: Open File` - open given path as text file in the editor
 - `Extest: Open Folder` - open a given folder in workspace, closing any other currently open folders
 - `Extest: Add Folder to Workspace` - add a given folder to the current workspace

Use these commands if you need a file or a folder in your workspace and don't really care how it got there. Simply execute the given command (e.g. by calling `Workbench#executeCommand` method), fill in the desired absolute path into the input box that appears and confirm.