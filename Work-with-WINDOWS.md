* [](#link)
* [](#) 
* [](#)

---
## Microsoft training:
https://learn.microsoft.com/en-us/training/

---
## Install & Setup:

* To install Windows 11 without a Microsoft Account and create a local account follow the usual instructions until you get to the login window.

 
>  Open CMD using `Shift + F10` or `Shift + Fn + F10` 

>  Type `ipconfig /release` then hit "enter" to disable internet

>  Click the back button on the screen

or

>  Use "No Thank You" method, `no@thankyou.com` email and incorrect password used many times

Then

   *  On the next window "Who's going to use this device?" enter your name and password
   *  Finish the rest of installing process




---
## Administrator account

How to enable the default Administrator account on Windows 11

Launch CMD as administrator

`net user` list all accounts of users

`net user Administrator`  check the Administrator account "account active" status - (yes) or (no)

`net user Administrator /active:yes`  enable the Administrator account

`net user Administrator /active:no`  disable the account

`net user administrator * `  set password. Password will not display.

    * Hit Enter. 

    * Type the password, hit Enter

    * Repeat the password. Password will not display.

```
C:\WINDOWS\system32>net user

C:\WINDOWS\system32>net user Administrator
    ...
    Account active               No
    ...

C:\WINDOWS\system32>net user Administrator /active:yes

C:\WINDOWS\system32>net user administrator *

```
