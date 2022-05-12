### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 

---

# CMD - Command Prompt - basic commands

---

## Help

`help` - a list of all commands

`C:\WINDOWS\system32>help`

## Change the directory

`cd\` takes you to the **top directory**

`C:\WINDOWS\system32>cd\` -> `C:\>`

`cd..` takes you one **folder up**

`C:\WINDOWS\system32>cd..` -> `C:\WINDOWS>`

`cd next/specific-folder` takes you to a **specific folder**

`C:\WINDOWS>cd system32` -> `C:\WINDOWS\system32`

`C:\WINDOWS>cd C:\Users\specific-folder` -> `C:\Users\specific-folder`

## To view the contents of a directory

`dir`

`C:\WINDOWS>dir`

## To create a new directory

`mkdir`

`C:\Users\>mkdir directory-name`

## To rename files and folders

`ren`

`C:\Users\directory-name>ren folder-name new-folder-name`

`C:\Users\directory-name>ren file-name.extension new-folder-name.extension`

## To delete files 

`del`

`del folder-name` to delete **all the files** from a folder

`/h` delete **hidden files**

`del file.extension` - **deletes file** from the directory you are currently in 

`del *.txt` - to delete **all .txt files**

`del abc*.*` - delete all **files beginning with** abc;

`del  C:\Users\folder-name\*.* /P` - **prompts** ( `/P` ) **for confirmation** before **deleting each file** in a folder ( `folder-name\*.*` )

## To delete folders

`rd`

`rd /s folder-name` to remove a **directory and all** its subdirectories and files

`rd /s /q folder-name` specifies quiet mode,  directory tree is **deleted without confirmation**

## To launch an app

`C:\Windows\System32>program-file.exe`

> `code .`

> `C:\Users\app-folder>code .` launch **Visual Studio Code**

or

> `start file-name`  Starts a separate window to run a specified program or command.

## Exit 

`exit` - quits the cmd.exe program

`.exit` - To exit from another program, press ^C  or type .exit


[▲ Page Up](#cmd---command-prompt---basic-commands)

---

### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 

---



