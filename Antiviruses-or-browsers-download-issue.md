## 1. Reason of these issues

   1. The program is not signed (as I can't afford to buy annual certificates to make WinPaletter's executable file not from unknown publisher)

   2. WinPaletter is editing Windows Registry in an extensive way

- So the browser, Windows and antivirus will tell you that the program is from unknown source\organization and may be harmful

- And this is a false positive in browsers and antiviruses

***

## 2. Antivirus issue

| Tested antiviruses | Result                  |
| ------------------ | ----------------------- |
| Avast, Avast One   | :white_check_mark: safe |
| Kaspersky          | :white_check_mark: safe |
| Malwarebytes       | :white_check_mark: safe |
| SmadAV             | :white_check_mark: safe |
| BitDefender        | :white_check_mark: safe |

- Sometimes, you may face that the program is infected with `IDP.Generic`, `SuspiciusBehavior` or something else. If so, open your Antivirus `>` Updates `>` Update Definitions and then reopen WinPaletter after restoring it from quarantine

- In Windows Security (formerly Windows Defender), you may need to do extra steps:

   1. Run Command Prompt as administrator and enter the following lines

   ```
   CD C:\Program Files\Windows Defender
   MpCmdRun.exe -removedefinitions -dynamicsignatures
   MpCmdRun.exe -SignatureUpdate
   ```

   2. Update your Windows from Settings

- If it still infected, create a new issue with descriptions in it and I will send this app for antivirus (that has the problem) developers for a deep analysis

***

## 3. Browsers download issue

- Some browsers like Edge and Firefox will prompt you that the program may harm the computer. It is a false positive and you can download it anyway.
