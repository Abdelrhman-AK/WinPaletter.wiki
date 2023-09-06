## This is a temporary option, it will be removed in 1.0.8.1 as this issue will be fixed there.

## ⚠️ Use it at your own risk

- WinPaletter can patch `imageres.dll` to change Windows startup sound

- Due to a bug, Windows Explorer icons may be blank with labels only. 

> **Note**
>
> This bug will be fixed in WinPaletter 1.0.8.1
>
> ![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/Sounds/imageres.dll_bug.png?raw=true)

- When you run a `sfc /SCANFILE=%windir%\System32\imageres.dll` in Command Prompt as administrator and restart your Windows, it will find an error in this file and will repair it. When it is repaired, default Windows startup sound will be restored and this bug will be fixed.

- So this feature is blocked and can be unblocked in settings. 

- Open Settings `>` Theme applying behavior `>` General `>` Check `Patch imageres.dll to change Windows startup sound (use it on your own risk)`

![alt text](https://github.com/Abdelrhman-AK/WinPaletter/blob/master/Media/Wiki/Settings/PatchImageres.png?raw=true)