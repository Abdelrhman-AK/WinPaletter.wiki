## You can get WinPaletter from one of these sources:

### 1. [GitHub releases](https://github.com/Abdelrhman-AK/WinPaletter/releases) 

   - It is the first source to be updated
  
***

### 2. Microsoft WinGet (Windows 10 and higher)
   - Type in Command Prompt:
```
winget install Abdelrhman-AK.WinPaletter -l "UnzipPath"
```
   - you must use `-l` or `--location` parameter as the downloaded file is ZIP, not a setup file (WinPaletter is a portable application)
   - Respect the quotes `"` if you are using a path with space/s
   - For example: 
```
winget install Abdelrhman-AK.WinPaletter -l "D:\My Apps\WinPaletter"
```
   - To uninstall it, type in Command Prompt:
```
winget uninstall Abdelrhman-AK.WinPaletter
```

***

### 3. Chocolatey
   - Coming soon (pending verification)