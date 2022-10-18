### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 
---

* [Microsoft training](#microsoft-training)
* [Install & Setup](#install--setup) 
* [How to enable Administrator account](#administrator-account)

---
## Microsoft training:
https://learn.microsoft.com/en-us/training/

---
## Install & Setup:

1. To install Windows 11 without a Microsoft Account and create a local account follow the usual instructions until you get to the login window.

2. >  Open CMD using `Shift + F10` or `Shift + Fn + F10` 

   >  Type `ipconfig /release` then hit Enter to disable Wi-Fi connection 

   >  Click the back button on the screen

   or

   >  Use "No Thank You" method, `no@thankyou.com` email and incorrect password used many times

3.  On the next window "Who's going to use this device?" enter your name and password
4.  Finish the rest of installing process




---
## Administrator account:

How to enable the default Administrator account on Windows 10, 11

1. Launch CMD as **administrator** and use the following commands

2. `net user` list all accounts of users

3. `net user Administrator`  check the Administrator account "account active" status - (yes) or (no)

4. `net user Administrator /active:yes`  enable the Administrator account

   `net user Administrator /active:no`  disable the account

5. `net user administrator *` set a password (optional). By default administrator account is not password protected


```
C:\WINDOWS\system32>net user

C:\WINDOWS\system32>net user Administrator
    ...
    Account active               No
    ...

C:\WINDOWS\system32>net user Administrator /active:yes

C:\WINDOWS\system32>net user administrator *
   * Hit Enter 
   * Type the password (password will not display)
   * Hit Enter
   * Repeat the password

```

### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 