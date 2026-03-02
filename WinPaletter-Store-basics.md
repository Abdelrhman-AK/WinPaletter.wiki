# WinPaletter Store for Themes — New Experience

The **WinPaletter Store** has been redesigned with a cleaner interface, improved navigation, and seamless integration with the built-in GitHub workflow.

You can now upload and publish themes directly using the **GitHub Manager**, eliminating the previous complex manual process.

GitHub Manager documentation:  
https://github.com/Abdelrhman-AK/WinPaletter/wiki/GitHub-Manager

---

# Getting Started with WinPaletter Store

## 1. Open WinPaletter Store

From the main window, click the **Store** button:

![Open Store](Assets/Store/0.png)

---

## 2. First-Time Setup and Introduction

When opening the Store for the first time, a short introduction will guide you through the initial configuration.  
During this process, you can choose how WinPaletter retrieves themes.

There are three available modes:

### Online Mode
Themes are loaded from repository URLs configured in Settings.  
This mode allows you to browse and download themes directly from online sources.

### Offline Mode
Themes are loaded only from a local folder on your device.  
This is useful if you prefer working without an internet connection or managing a private collection.

### Hybrid Mode
Hybrid Mode combines both online and offline sources.  
You can browse and apply themes from the web while keeping your local themes accessible, allowing you to preview and manage everything in one place.

![Setup Sources](Assets/Store/Setup_Sources.png)

## 3. Store Layout Overview

Once themes finish loading from the internet, they appear in the main list:

![Store List](Assets/Store/1.png)

### Search for Themes

You can search by:
- Theme name  
- Author  
- Tags  
- Description  

Type your search query here and click the search button:

![Search Box](Assets/Store/2_0.png)

### Edit Search Filters

To refine results (such as filtering by OS support or other criteria), click the filter button:

![Filter Button](Assets/Store/2_1.png)

Filter settings window:

![Filter Settings](Assets/Store/2_2.png)

---

## 4. Understanding Theme Cards

Each theme appears as a card in the store.

Click any card to open its detailed page:

![Theme Card](Assets/Store/3.png)

Each card displays:

1. Theme Name  
2. Author  
3. Two representative colors  
   These provide a quick visual impression of the theme’s style.  
4. Supported Operating Systems  
5. Background pattern (decorative preview)  
6. Theme version  

- Right-click any theme card to generate a preview thumbnail for that theme.

![ThumbPreview](Assets/Store/ThumbPreview.png)

This layout helps you quickly compare themes before opening them.

---

## 5. Theme Page

When you open a theme, you will see its full details:

![Theme Page](Assets/Store/4_0.png)

### Back Button

Return to the store list:

![Back Button](Assets/Store/4_1.png)

---

### Theme Information Panel

![Theme Info](Assets/Store/ThemeInfo.png)

This section includes:

1. Theme name  
2. Author and version  
   - If the theme is local (not downloaded from the store), its local file path will also appear.  
3. Theme file size and Resources pack size  
4. Supported operating systems and enabled editable aspects  

> [!Tip]  
>
> Hover over icons in the 4th row to see detailed hints.
>
> Supported OS hint example:  
> ![Hover OS](Assets/Store/Hover_OS.png)
>
> Enabled aspect hint example:  
> ![Hover Aspect](Assets/Store/Hover_Aspect.png)

---

### Theme Description

Detailed description provided by the author:

![Description](Assets/Store/4_8.png)

---

### Theme Previews

Preview images of edited aspects can be browsed using the scroll bar:

![Previews](Assets/Store/4_10.png)

---

### Apply the Theme

Click the **Apply** button:

![Apply Button](Assets/Store/Apply.png)

---

### Additional Actions (Context Menu)

Right-click the theme page to open the context menu:

![Context Menu](Assets/Store/ContextMenu.png)

Available options:

- **Edit** — Open the theme in editor without applying it.  
- **Save as…** — Save the theme file locally without applying it.  

---

## 6. Theme License

If the theme includes a license or credits, this window will appear:

![License](Assets/Store/5.png)

You can:
- Read the license terms  
- Accept or reject the license  

The theme will not proceed unless the license is accepted.

---

## 7. Theme Aspects Review

Before applying a theme, WinPaletter shows a summary of all edited aspects to prevent accidental changes:

![Aspects Review](Assets/Store/6_0.png)

This helps you verify exactly what will be modified.

---

## 8. Resources Pack Download

If the theme includes a **Resources Pack**, a download window will appear:

![Resources Download](Assets/GitHubMgr/Explorer_Downloader.png)

### What is a Resources Pack?

It may contain:
- Wallpapers  
- Sounds  
- Screensavers  
- Other media assets  

These files are usually stored on the author’s device and are not included directly in the theme file.

After the download completes:
- The theme will be applied automatically.

---

# See Also

- Designing themes for upload:  
  https://github.com/Abdelrhman-AK/WinPaletter/wiki/Designing-themes-rules

- Using GitHub Manager to upload and publish themes:  
  https://github.com/Abdelrhman-AK/WinPaletter/wiki/GitHub-Manager

- Developer documentation:  
  https://github.com/Abdelrhman-AK/WinPaletter/wiki/WinPaletter-Store-Developers