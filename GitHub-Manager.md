# GitHub Manager Guide

---

> [!IMPORTANT]
> Before using the WinPaletter GitHub Manager for the first time, you must read the following documentation if you have not already reviewed the introduction and sign-in guide:
>
> - [GitHub Manager – Introduction](https://github.com/Abdelrhman-AK/WinPaletter/wiki/GitHub-Manager-Introduction)  
> - [Sign in / Sign out with GitHub using WinPaletter](https://github.com/Abdelrhman-AK/WinPaletter/wiki/GitHub-Sign-Up)
> - [GitHub Manager and security analysis](https://github.com/Abdelrhman-AK/WinPaletter/wiki/GitHub-Manager-And-Security)
>
> These guides explain the setup process and authentication requirements before you proceed.

> [!WARNING]
> **Do not use unofficial builds.** Some "cracked" versions appear on GitHub. WinPaletter is completely **free** and does **not require a paid license**. With GitHub integration for uploading and managing themes directly in the app, always use the **official build** for your safety.

> [!WARNING]
> The GitHub Manager feature is highly experimental.
>
> You may encounter bugs, unexpected behavior, or errors during usage.
>
> If you experience any issues, please report them here:
> https://github.com/Abdelrhman-AK/WinPaletter/issues/new/choose
>
> Your feedback helps improve stability and functionality.

---

## Introduction

The WinPaletter GitHub Manager is an integrated tool that connects WinPaletter with GitHub to manage, organize, and publish theme files through a structured branch-based workflow.

It allows users to:

- Connect securely using GitHub authentication.
- Fork and manage a personal copy of the WinPaletter Store repository.
- Create and manage branches for theme development.
- Upload, modify, and organize theme files inside an Explorer-style interface.
- Submit themes for review through automated Pull Requests, to be available for everyone using WinPaletter.

---

## GitHub Manager – Technical Limitations

> [!WARNING]
> The GitHub integration uses the official `C#` client library (Octokit) to communicate with GitHub APIs. All operations depend on API requests, so they are subject to GitHub rate limiting rules.
>
> Rate limits vary based on authentication method, permissions, and the number of requests triggered during bulk operations such as sync, upload, delete, or repository scanning. These actions often generate multiple API calls, which can quickly exhaust the allowed quota and cause temporary throttling or request failures.
>
> This limitation comes from GitHub’s platform restrictions, not the application itself.
>
> When rate limits are reached, the application detects the restriction and clearly shows when it is safe to retry.

> [!WARNING]
> Accurate progress tracking for file operations is difficult because:
>
> - Operations are executed through multiple API calls.
> - Some processes complete asynchronously on GitHub’s side.
> - The API does not always provide granular status updates.
> - Batch tasks may partially complete before failing.
>
> As a result, progress indicators represent estimated progress rather than the exact backend state.

---

## Index

1. [Start the GitHub Manager](#1-start-the-github-manager)  
2. [Wait for Account Data to Load](#2-wait-for-account-data-to-load)  
3. [Account Overview](#3-account-overview)  
4. [Open My Themes and Manage Branches](#4-open-my-themes-and-manage-branches)  
5. [Branches Toolbar Buttons](#5-branches-toolbar-buttons)
6. [Branches Legends](#6-branches-legends)  
7. [Open a Branch (Explorer Mode)](#6-open-a-branch-explorer-mode)  
8. [Explorer Toolbar Buttons](#7-explorer-toolbar-buttons)  
9. [Keyboard Shortcuts](#8-keyboard-shortcuts)  
10. [Context Menus](#9-context-menus)  
11. [Folder Options](#10-folder-options)  
12. [Linked Files](#11-linked-files)  
13. [Item Properties](#12-item-properties)  
14. [Download Items](#13-download-items)  
15. [Sync a Branch](#14-sync-a-branch)  
16. [Upload a Theme](#15-upload-a-theme)  
17. [Close Your Session](#16-close-your-session)  
18. [Send a Publication Request](#17-send-a-publication-request)  
19. [After Approval](#18-after-approval)  
20. [Continue Working on a Pending PR](#19-continue-working-on-a-pending-pr)  

---

## 1. Start the GitHub Manager

You can start the GitHub Manager using one of the following methods:

| Method 1 | Method 2 |
|----------|----------|
| Click the **Users** button on the main form to open the manager. | Open **WinPaletter Store**, then click the **Users** button to open the manager. |
| ![MainFormAvatar](Assets/GitHub_SignUp/MainForm_LoggedIn.png) ![UsersDashboard](Assets/GitHubMgr/UsersDashboard.png) | ![Store](Assets/GitHubMgr/StoreDashboard.png) |

---

## 2. Wait for Account Data to Load

After launching the manager, wait until your account data is fully loaded.

![Loading](Assets/GitHubMgr/Loading.png)

---

## 3. Account Overview

Once loading is complete, an account overview page will appear. This confirms that you are successfully signed in.

![AccountOverview](Assets/GitHubMgr/AccountOverview.png)

---

## 4. Open My Themes and Manage Branches

Open the **My Themes** tab and read the instructions while WinPaletter loads your personal themes repository and its branches.

### Repository Setup

If the repository has not been forked yet:

- Click the **Fork** button to create your own copy of the WinPaletter Store repository on GitHub.
- Wait until the forking process completes and the branches are loaded.

### What the Instructions Screen Means

![Instructions](Assets/GitHubMgr/Instructions.png)  

The instructions screen explains the initial setup process:

- WinPaletter must load your forked repository before you can manage themes.
- If no fork exists, a **Fork** button will appear to create one automatically.
- After forking, the application retrieves branch information from your repository.
- If a fork already exists, loading skips the fork step and proceeds directly to branch management.
- Technical Limitations: [discussed above](#github-manager--technical-limitations)

![Fork](Assets/GitHubMgr/Fork.png)

Once loading finishes — either after forking or if a fork already exists — the page automatically switches to the branches view.

![Branches](Assets/GitHubMgr/Branches.png)

> [!IMPORTANT]
> - By default, the `main` branch is hidden.
> - The `main` branch acts as the primary source for creating and updating branches.
> - It is refreshed each time GitHub Manager opens and is used for synchronization.
> - Click the **`+`** button to create a new branch.
	
---

## 5. Branches Toolbar Buttons

| Button | Function on the selected branch |
|--------|---------------------------------|
| ![Add](Assets/GitHubMgr/BranchesButtons/Add.png) | Create a new branch |
| ![Clone](Assets/GitHubMgr/BranchesButtons/Clone.png) | Clone the selected branch |
| ![Delete](Assets/GitHubMgr/BranchesButtons/Delete.png) | Delete the selected branch |
| ![Rename](Assets/GitHubMgr/BranchesButtons/Rename.png) | Rename the selected branch |
| ![Protect](Assets/GitHubMgr/BranchesButtons/Protect.png) | Toggle protection/unprotection |
| ![Sync](Assets/GitHubMgr/BranchesButtons/Sync.png) | Sync with the main branch * |

> [!IMPORTANT]
> - Synchronizing a branch with the main branch discards all changes made in that branch.

## 6. Branches Legends

| Legend | Description | Accessibility |
|--------|-------------| ------------- |
| ![L](Assets/GitHubMgr/BranchesLegends/Branch_Protected_Updated.png) | Protected branch that is synchronized with or ahead of `main` | Not accessible |
| ![L](Assets/GitHubMgr/BranchesLegends/Branch_Protected_Unupdated.png) | Protected branch where `main` is ahead | Not accessible |
| ![L](Assets/GitHubMgr/BranchesLegends/Branch_Verified_Protected_Updated.png) | Verified by GitHub, protected, and synchronized with or ahead of `main` | Not accessible |
| ![L](Assets/GitHubMgr/BranchesLegends/Branch_Verified_Protected_Unupdated.png) | Verified by GitHub, protected, but not synchronized (`main` is ahead) | Not accessible |
| ![L](Assets/GitHubMgr/BranchesLegends/Branch_Unprotected_Updated.png) | Unprotected branch that is synchronized with or ahead of `main` | Accessible by a `double-click` |
| ![L](Assets/GitHubMgr/BranchesLegends/Branch_Unprotected_Unupdated.png) | Unprotected branch where `main` is ahead | Accessible by a `double-click` |
| ![L](Assets/GitHubMgr/BranchesLegends/Branch_Verified_Unprotected_Updated.png) | Verified by GitHub, unprotected, and synchronized with or ahead of `main` | Accessible by a `double-click` |
| ![L](Assets/GitHubMgr/BranchesLegends/Branch_Verified_Unprotected_Unupdated.png) | Verified by GitHub, unprotected, but not synchronized (`main` is ahead) | Accessible by a `double-click` |

> [!IMPORTANT]
> - Protected branches prevent force pushes and deletion, and can enforce pull request reviews.  
> - Unprotecting a branch removes these restrictions.  
> - Only unprotected branches are accessible for editing. Protected branches act as backups.  

> [!TIP]
> - A branch is **at `main`** when it contains the same commits as `main` (fully synchronized).
> - A branch is **ahead of `main`** when it has new commits that are not yet merged into `main`.
> - `main` is **ahead of a branch** when it contains commits that the branch does not yet include.
> - A branch is considered **updated** when it is at or ahead of `main`.
> - It is considered **not updated** when `main` contains newer commits than the branch.
	
> [!WARNING]
> You cannot open protected branches.  
> Protected branches include:
> - ![L](Assets/GitHubMgr/BranchesLegends/Branch_Protected_Updated.png)  
> - ![L](Assets/GitHubMgr/BranchesLegends/Branch_Protected_Unupdated.png)  
> - ![L](Assets/GitHubMgr/BranchesLegends/Branch_Verified_Protected_Updated.png)  
> - ![L](Assets/GitHubMgr/BranchesLegends/Branch_Verified_Protected_Unupdated.png)  
> All other branches can be opened normally.

---

## 7. Open a Branch (Explorer Mode)

Double-click a branch to open it.

![ExplorerLoading](Assets/GitHubMgr/ExplorerLoading.png)

Wait until the branch data finishes loading. An Explorer-style manager will then appear, allowing you to perform standard file and folder operations.

![Explorer](Assets/GitHubMgr/Explorer.png)

---

## 8. Explorer Toolbar Buttons

| Button | Function |
|--------|----------|
| ![UploadTheme](Assets/GitHubMgr/ToolbarButtons/UploadTheme.png) | Upload new theme(s) |
| ![Download](Assets/GitHubMgr/ToolbarButtons/Download.png) | Download selected items |
| ![Cut](Assets/GitHubMgr/ToolbarButtons/Cut.png) | Cut selected items |
| ![Copy](Assets/GitHubMgr/ToolbarButtons/Copy.png) | Copy selected items |
| ![Paste](Assets/GitHubMgr/ToolbarButtons/Paste.png) | Paste into the current directory |
| ![Rename](Assets/GitHubMgr/ToolbarButtons/Rename.png) | Rename selected item |
| ![Delete](Assets/GitHubMgr/ToolbarButtons/Delete.png) | Delete selected items |
| ![Sync](Assets/GitHubMgr/ToolbarButtons/Sync.png) | Sync the open branch with the main branch * |
| ![View](Assets/GitHubMgr/ToolbarButtons/View.png) | Toggle and manage view options |
| ![Settings](Assets/GitHubMgr/ToolbarButtons/Settings.png) | Folder options |
| ![Back](Assets/GitHubMgr/ToolbarButtons/Back.png) | Navigate backward |
| ![Forward](Assets/GitHubMgr/ToolbarButtons/Forward.png) | Navigate forward |
| ![Up](Assets/GitHubMgr/ToolbarButtons/Up.png) | Navigate up |
| ![Refresh](Assets/GitHubMgr/ToolbarButtons/Refresh.png) | Refresh the current directory |
| ![Search](Assets/GitHubMgr/ToolbarButtons/Search.png) | Search |

---

## 9. Keyboard Shortcuts

| Shortcut | Function |
|----------|----------|
| `Enter` | Open selected directory |
| `ALT` + `Enter` | Open properties |
| `F2` or `CTRL` + `R` | Rename selected item |
| `Backspace` or `ALT` + `←` | Navigate backward |
| `ALT` + `→` | Navigate forward |
| `F5` | Refresh |
| `CTRL` + `A` | Select all |
| `CTRL` + `N` | Create a new directory |
| `CTRL` + `C` | Copy |
| `CTRL` + `X` | Cut |
| `CTRL` + `V` | Paste |
| `Delete` | Delete selected item(s) |

---

## 10. Context Menus

| Preview | Function |
|----------|----------|
| ![EntryContextMenu](Assets/GitHubMgr/Explorer_EntryContextMenu.png) | Item context menu |
| ![NewContextMenu](Assets/GitHubMgr/Explorer_New_ContextMenu.png) | New folder or theme options |
| ![ViewsContextMenu](Assets/GitHubMgr/Explorer_Views_ContextMenu.png) | View options menu |
| ![ViewsToolbar](Assets/GitHubMgr/Explorer_Views_Toolbar.png) | View options from toolbar |

---

## 11. Folder Options

![FolderOptions](Assets/GitHubMgr/Explorer_FolderOptions.png)

Folder Options control how the Explorer behaves inside the GitHub Manager.

Available settings:

- **Show or hide hidden files** — Toggle visibility of hidden items inside the branch.
- **Change the current view mode** — Switch between different layout styles for browsing files and folders.
- **Linked-file behavior** — Define how the system handles theme files that are connected to resource packs:
  - **Ask for confirmation** — When an operation affects a theme file (`*.wpth`) that has a linked resource pack (`*.wptp`), the system prompts you to confirm applying the same operation to the linked file.
  - **Perform the same operation** — Any action applied to the theme file is automatically applied to its linked resource pack without asking.
  - **Do nothing** — Operations affect only the selected file, and linked files are ignored (behaves like a standard file explorer).

---

## 12. Linked Files

![LinkedFileOperation](Assets/GitHubMgr/LinkedFileOperation.png)

Linked files describe the relationship between a theme file and its optional resource pack.

- A theme file (`*.wpth`) may have an optional companion resource pack (`*.wptp`).
- Both files must:
  - Share the **exact same file name**
  - Be located in the **same directory**
- If the resource pack file is missing or renamed, it will not automatically load with the theme.

Because these two files function as a pair:

- File operations such as rename, move, copy, or delete should ideally apply to both.
- Linked-file behavior is controlled from **Folder Options**.
- If you need to manage only the theme file without affecting its resource pack, disable linked-file synchronization from the settings.

## 13. Item Properties

Open properties using:

- `ALT` + `Enter`, or  
- Right-click → **Properties**

![Properties0](Assets/GitHubMgr/Explorer_Properties0.png) ![Properties1](Assets/GitHubMgr/Explorer_Properties1.png)

---

## 14. Download Items

To download:

- Right-click → **Download**, or  
- Click the **Download** button in the toolbar.

Select the destination folder. The downloader window will appear:

![Downloader](Assets/GitHubMgr/Explorer_Downloader.png)

---

## 15. Sync a Branch

This resets all changes and synchronizes the branch with the latest approved store themes.

- Click **Sync** in the toolbar or from the branches view.

> [!WARNING]
> Synchronizing a branch with the main branch permanently discards all changes made in that branch.

---

## 16. Upload a Theme

Uploading themes allows you to publish theme files to your branch in the repository.

### Steps to Upload

1. Create a new directory for your theme(s).
2. Start the upload process using one of the following methods:
   - Click the **Upload Theme** button in the toolbar (![UploadTheme](Assets/GitHubMgr/ToolbarButtons/UploadTheme.png)).
   - Or right-click → **New** → **WinPaletter theme file**.

![NewContextMenu](Assets/GitHubMgr/Explorer_New_ContextMenu.png)

### Upload Options

When the uploader window opens, you can choose one of the following sources:

1. Upload a single theme file from your device.  
2. Upload multiple theme files from a selected folder (including subfolders for batch uploads).  
3. Use the theme currently loaded inside WinPaletter.  
4. Use the theme currently applied on your system.

![Uploader](Assets/GitHubMgr/Uploader.png)

After selecting the source, click **Upload Theme** to begin uploading.

> [!WARNING]
> The GitHub API library used (Octokit for `C#`) does not provide upload progress tracking.
> During upload, a marquee progress animation appears in the address bar to indicate activity.
>
> ![Marquee](Assets/GitHubMgr/Explorer_Marquee.png)

---

## 17. Close Your Session

Click the close button to end your session.

![CloseSession](Assets/GitHubMgr/Explorer_CloseSession.png)

> [!IMPORTANT]
> All operations (copy, cut, create, delete, etc.) are committed automatically. Closing the session does not discard changes.

You can reopen GitHub Manager later and resume the branch session.

## 18. Send a Publication Request

To publish your themes and request approval:

- Click the green **Send themes publication request** / **Pull Request** button in the bottom toolbar.

![ExplorerPR](Assets/GitHubMgr/Explorer_PR.png)

A **Confirm Pull Request** dialog will appear containing important notes and guidelines.

![PRDialog](Assets/GitHubMgr/PR.png)

### Approval Requirements

- Every Pull Request must be reviewed and approved by **Abdelrhman-AK** before it can be merged into the main branch and made public.
- Approval may take time depending on availability.

### Working on the Pull Request

- You can continue updating your branch until it is approved.
- Any fixes, improvements, or adjustments must be committed to the **same branch** that generated the PR.
- Avoid creating multiple PRs for the same upload session unless necessary.
- Review your changes inside GitHub Explorer before submission to ensure no unintended files are included.

### Branch Handling

- After the PR is approved and merged, **delete the approved branch**.
- Always create a fresh branch for new uploads or new sessions.
- Do not reuse old branches for new submissions to prevent conflicts.

### Best Practices

- Keep each PR focused — ideally one theme or one upload session per PR.
- You are responsible for copyrights of all included media (e.g., wallpapers, sounds, icons, screensavers) if a resource pack is included.
- Sync your branch with the `main` branch before submitting the PR to reduce merge conflicts.

After reviewing the confirmation dialog, click **Continue** to automatically create and submit the Pull Request.  
The PR page will open in your browser for tracking.

---

## 19. After Approval

Once your Pull Request is approved:

- Delete the approved branch.
- Create a new branch for your next upload session.

---

## 20. Continue Working on a Pending Pull Request

If your Pull Request has not yet been approved:

- Reopen its branch in GitHub Manager.
- Continue uploading, modifying, or removing themes as needed.
- Commit updates to the same branch so they are reflected in the existing Pull Request.

---

## Summary

GitHub Manager provides a controlled workflow for theme publication:

1. Sign in and fork the store repository.
2. Create a branch for each upload session.
3. Manage theme files using the integrated Explorer interface.
4. Configure file behavior, including linked theme resource handling.
5. Upload themes and organize content inside your branch.
6. Submit a Pull Request for approval.
7. After approval, delete the branch and start a new session for future uploads.

---

## See Also

- [Introduction](https://github.com/Abdelrhman-AK/WinPaletter/wiki/GitHub-Manager-Introduction)
- [Sign in\out GitHub using WinPaletter](https://github.com/Abdelrhman-AK/WinPaletter/wiki/GitHub-Sign-Up)
- [GitHub Manager and security analysis](https://github.com/Abdelrhman-AK/WinPaletter/wiki/GitHub-Manager-And-Security)