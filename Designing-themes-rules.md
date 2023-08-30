## 1. Summary

- Design theme with WinPaletter 1.0.7.7 and higher (not lower) and make this theme included with its theme resources pack (if there are sounds and images not included inside system directories) and edit theme info to make it previewed correctly on the store, and test your theme before publishing.

---

## 2. Steps that are done for one time before designing themes

1. Use WinPaletter 1.0.7.7 and higher (not lower)

2. Open 'Settings' > 'Theme file type management' and always make `Save theme files compressed` checked

![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/Settings/WPTHCompress.png?raw=true)

---

## 3. Steps that are done each time you design themes

#### 1. Use WinPaletter 1.0.7.7 and higher (not lower)

#### 2. Design the theme as you want

#### 3. `Optional` On main form, open 'WinPaletter application theme' 

- [Here you are](https://github.com/Abdelrhman-AK/WinPaletter/wiki/Edit-WinPaletter-application-theme) how to modify it

![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/Store/WPTheme.png?raw=true)

![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/WPTheme/4_0.png?raw=true)

#### 4. [Edit theme info](https://github.com/Abdelrhman-AK/WinPaletter/wiki/Edit-theme-info)

1. Enter all required info, especially description box (You can include tags in it to make Store search easier)

---

2. Open `Theme Resources Pack`
   
   A. Optional: Check `Make saving this theme as a file exports a resources pack that contains files used in theme` if you are going to design a theme contains sounds and images not included natively inside system directories
   
![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/ThemeInfo/i3.png?raw=true)

   > By checking this, you're responsible for copyrights of included resources (images, sounds and screen savers). WinPaletter developer is not responsible for users' uploaded themes copyrights in WinPaletter Store.
   
   - Files inside `%windir%\Web`, `%windir%\Media`, `Windows XP: %windir%\Resources\Themes\Luna` and `Screen Savers: %windir\System32%` are not included inside themes resources pack. If you insist on a file inside these folders, copy them first to a new folder outside these folders and design your theme by WinPaletter and depend on the new files inside new folder.
   
   - When you save a theme with this option enabled, a file with extension `.wptp` will be created, having exactly the same file name of the theme.
   
   - When this theme is loaded, WinPaletter tries to get resources pack file from the file name of the theme, if the pack exists with the same name, WinPaletter will open this theme and extract the associated resources pack file.
   
   - If this resources pack exists but doesn't have the same name as its theme file, theme will be loaded without theme resources pack file.
   
   - For example, files names must be as this format to load the resources pack
     
     |                                | File extension is hidden      | File extension is visible     |
     | ------------------------------ | ----------------------------- | ----------------------------- |
     | Theme file name                | `MyWinPaletterThemeFile`      | `MyWinPaletterThemeFile.wpth` |
     | Theme resources Pack file name | `MyWinPaletterThemeFile`      | `MyWinPaletterThemeFile.wptp` |
     | Screenshot (for demonstration) | ![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/Store/extscheme0.png?raw=true) |![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/Store/extscheme1.png?raw=true)|

   - This is wrong, this won't load theme resources pack:

![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/Store/extscheme2.png?raw=true) 

   - This pack is extracted at `%localappdata%\Abdelrhman-AK\WinPaletter\ThemeResPack_Cache`
   
   ---
   
   B. Type the credits and licenses of files used in your theme (images, audios, screen savers, ...). You can leave it empty if you didn't use any file in the theme. This is previewed to the user in  WinPaletter Store, if the user didn't accept this, the theme won't be applied

![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/ThemeInfo/i4.png?raw=true)

---

3. Open 'Store item info' tab
   
   1. Choose two descriptive colors, they should give the user an idea or a figure about your theme
   
![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/ThemeInfo/i5.png?raw=true)

   2. Choose a decoration pattern for your theme
   
![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/ThemeInfo/i6.png?raw=true)

   3. Choose the operation systems for which your theme is designed especially
   
![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/ThemeInfo/i7.png?raw=true)

   4. Load into current theme

![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/ThemeInfo/i8.png?raw=true)

---

#### 5. Save your theme

#### 6. `Optional` test your theme (and theme resources pack file if it is created) inside a Virtual Machine using all supported operation systems (from Windows XP to Windows 11) to check if the theme is working as it should

#### 7. Publish theme file (and theme resources pack file if it is created) into server\GitHub repository as explained in [this documentation](https://github.com/Abdelrhman-AK/WinPaletter/wiki/Upload-themes-to-WinPaletter-Store-repository)
