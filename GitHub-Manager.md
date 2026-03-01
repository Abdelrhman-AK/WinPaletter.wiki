## 1. Start the GitHub Manager

You can begin using one of the following methods:

| Method 1 | Method 2 |
|----------|----------|
| Click the **Users** button on the main form and start the manager. | Open **WinPaletter Store**, then click the **Users** button and start the manager. |
| ![MainFormAvatar](Assets/GitHub_SignUp/MainForm_LoggedIn.png) ![UsersDashboard](Assets/GitHubMgr/UsersDashboard.png) | ![Store](Assets/GitHubMgr/StoreDashboard.png) |

## 2. Please wait until WinPaletter loads your account data

![Loading](Assets/GitHubMgr/Loading.png)

## 3. An account overview will be shown (an indication of sign in success)

![Loading](Assets/GitHubMgr/AccountOverview.png)

## 4. Open my themes tab, read the instructions until WinPaletter loads your personal themes repository and branches.
- If the repository is not forked, press on `Fork` button and wait until the repository is forked and branches are loaded.

![Instructions](Assets/GitHubMgr/Instructions.png)

- When loading finishes (in case you have already a forked repository and branches, this page will be switched directly to branches page.

![Fork](Assets/GitHubMgr/Fork.png)

- By defaults, the main branch is hidden. It is the primary source from which the new branches are created and updated. `Main` branch is updated everytime you open GitHub Manager, and used for sync function.
- Press on **`+`** button to create a new branch.

![Branches](Assets/GitHubMgr/Branches.png)

## 5. Toolbar buttons functions

| Button | Function on the selected branch |
| ------ | -------- |
| ![Button](Assets/GitHubMgr/BranchesButtons/Add.png) | Create a new branch |
| ![Button](Assets/GitHubMgr/BranchesButtons/Clone.png) | Clone |
| ![Button](Assets/GitHubMgr/BranchesButtons/Delete.png) | Delete |
| ![Button](Assets/GitHubMgr/BranchesButtons/Rename.png) | Rename |
| ![Button](Assets/GitHubMgr/BranchesButtons/Protect.png) | Toggle Protection/Unprotection * |
| ![Button](Assets/GitHubMgr/BranchesButtons/Sync.png) | Sync with main branch * |

> [!TIP]
> - Protected branches help prevent force pushes and deletion, and can enforce pull request reviews.
> - Unprotecting a branch will remove restrictions such as preventing force pushes, deletions, and mandatory pull request reviews.
> - The accessible branches are the unprotected ones. Protected ones used as a backup for accidental actions. You cannot navigate through a protected branch.
> - Syncing a branch with the main branch will discard all changes made in this branch. This can be used to update it or revert previous changes.

## 6. Double click a branch to open it.

![ExplorerLoading](Assets/GitHubMgr/ExplorerLoading.png)

- Wait until loading the branch data is finished.
- A Explorer-Style manager is loaded. You can do basic functions like what you do with your files and folders in your Explorer.

![Explorer](Assets/GitHubMgr/Explorer.png)

## 5. Toolbar buttons functions

| Button | Function |
| ------ | -------- |
| ![Button](Assets/GitHubMgr/ToolbarButtons/UploadTheme.png) | Upload new theme/s |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Download.png) | Download selected items |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Cut.png) | Cut selected items |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Copy.png) | Copy selected items |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Paste.png) | Paste into current directory |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Rename.png) | Rename selected item |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Delete.png) | Delete selected items |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Sync.png) | Sync open branch with main branch * |
| ![Button](Assets/GitHubMgr/ToolbarButtons/View.png) | Toggle current view and open menu of views |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Settings.png) | Folder options |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Back.png) | Navigate backward |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Forward.png) | Navigate forward |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Up.png) | Navigate up |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Refresh.png) | Refresh current directory |
| ![Button](Assets/GitHubMgr/ToolbarButtons/Search.png) | Search |

## 6. Keyboard shortcuts

| Key\Keys combination | Function |
| -------------------- | -------- |
| `Enter`			   | Opens the selected directory |
| `ALT`+`Enter`		   | Opens properties of selected items |
| `F2` or `CTRL`+`R`   | Rename the selected item |
| `Backspace` or `ALT`+`←`   | Navigate backward |
| `ALT`+`→`			   | Navigate forward |
| `F5`			       | Refresh current directory |
| `CTRL`+`A`		   | Select all |
| `CTRL`+`N`		   | Create a new directory |
| `CTRL`+`C`		   | Copy selected item/s |
| `CTRL`+`X`		   | Cut selected item/s |
| `CTRL`+`V`		   | Paste into current directory |
| `Delete`			   | Delete selected item/s |

## 7. Context menus

| Context menu preview | Function |
| -------------------- | -------- |
| ![CM](Assets/GitHubMgr/Explorer_EntryContextMenu.png) | Context menu of an item |
| ![CM](Assets/GitHubMgr/Explorer_New_ContextMenu.png) | Context menu of current directory, to add a new folder or a theme\themes |
| ![CM](Assets/GitHubMgr/Explorer_Views_ContextMenu.png) | Context menu for current views |
| ![CM](Assets/GitHubMgr/Explorer_Views_Toolbar.png) | Context menu for current views, but in toolbar |

## 8. Folder options

![ExplorerLoading](Assets/GitHubMgr/Explorer_FolderOptions.png)

- It has an option to show/hide hidden files.
- It has another option for current view.
- There is an important options for linked files operations; either confirm by a dialog, or do the same operation or do nothing like what a regular explorer does.

## 9. What is a linked-file?

- WinPaletter theme files (`*.wpth`) may have an optional theme resources pack (`*.wptp`).
- To be linked correctly, both files must have the exact same name, in the same folder.
- If a `*.wptp` file has a different name or is not present in the same directory as the `*.wpth` file, it will not be loaded automatically when opening the theme.
- So it is recommended to perform the same operation on the linked file to preserve consistency.
- If you want to operate on a single file, disable this option in the GitHub Explorer Folder Options.

- ![LinkedFileOperation](Assets/GitHubMgr/LinkedFileOperation.png)

## 10. Item properties

- Either press on `ALT`+`Enter` on the selected item\s or `Right click` → `Properties`

 ![Properties](Assets/GitHubMgr/Explorer_Properties0.png) ![Properties](Assets/GitHubMgr/Explorer_Properties1.png)

## 11. Download item\s

- Either `Right click` → `Download` or press on download button in the toolbar (![Button](Assets/GitHubMgr/ToolbarButtons/Download.png))
- Select the folder in which the new files will be saved.
- This downloader form will open up.

- ![Explorer_Downloader](Assets/GitHubMgr/Explorer_Downloader.png)

## 12. Sync the branch (Reset all of your changes, make it synchronized with latest approved WinPaletter Store themes.
- Use it in case of you changed your mind and want to go back.
- Press on Sync button on toolbar (![Button](Assets/GitHubMgr/ToolbarButtons/Sync.png)) or sync it in branches form.
 
> [!TIP]
> - Syncing a branch with the main branch will discard all changes made in this branch. This can be used to update it or revert previous changes.

## 12. Upload a theme
- Create a new directory for your new theme\s.
- Press on this toolbar button (![Button](Assets/GitHubMgr/ToolbarButtons/UploadTheme.png)) or `Right click` → `New` → `WinPaletter theme file`

![CM](Assets/GitHubMgr/Explorer_New_ContextMenu.png)

1. Upload one theme from you device: Check it and select a single theme file.
2. Upload multiple themes inside a folder: Check it, select a folder for batch upload. You can include subfolders too.
3. Use the theme currently loaded in WinPaletter.
4. Use the applied theme.

![Uploader](Assets/GitHubMgr/Uploader.png)

- Finally press on `Upload theme`

> [!WARNING]
> Unfortuantely, GitHub API provider for `C#` by Octokit doesn't support upload progress. You will see a marquee progress in the address bar.
> ![Explorer_Marquee](Assets/GitHubMgr/Explorer_Marquee.png)

## 13. Close your session.

- Click on this button. It doesn't forget changes. Everything you make (copy/cut/new/...) are commited automatically.

![Explorer_CloseSession](Assets/GitHubMgr/Explorer_CloseSession.png)

- You can re-open GitHub Manager and resume this branch session.

## 14. Send themes publication request

- Press on this green button.

![Explorer_PR](Assets/GitHubMgr/Explorer_PR.png)

- A confirmation dialog will show up with tips. Read it and choose what you want to do.

![PR](Assets/GitHubMgr/PR.png)

- When you press on `Continue`, a Pull Request will be sent to `Abdelrhman-AK`\\`WinPaletter-Store` automatically and its URL will be opened in your browser automatically. Do nothing to it, it is just a reference. When Abdelrhman-AK approves it, your theme will be publically available for everyone.

## 15. When your session is approved, delete the approved branch. When you want to start a new themes uploading session, create a new branch.

## 16. If your PR has not been approved yet, you can open its branch in WinPaletter GitHub manager and resume themes upload/removal.