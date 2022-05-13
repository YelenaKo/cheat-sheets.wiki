### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 

---

# Bash
_( *THE BOURNE - AGAIN SHELL* )_

---

_[ # Basic commands](#basic-commands)_

_[ # Set permissions in bash](#set-permissions-in-bash)_

* _[Classes of users](#classes-of-users)_
* _[Numerical permissions](#numerical-permissions)_
* _[chmod](#chmod-change-mode)_

_[ # Redirection](#Redirection)_

_[ # Bash script syntax](#bash-script-syntax)_

---

---

## Basic commands
<table> <tr> <td>

`cd ~` change directory to ~ directory point

`ls` list files in a folder

`cat [options] [file_names]`  show the file content in the terminal. 
Used to read a file sequentially and print it to the standard output

`vi [file-name]` create/open file in terminal
> to exit from file(editor) esc - key button then ZZ 

`clear` clean terminal window

`rm [file-name]` remove file
> `rm .[body-file-name].swp` delete swapped files  
> `rm -r [folder-name]` delete folder and all its content
</td></tr><tr><td>

`python [python-file-name]` run python code

`sh [shell-file-name]` run shell code

`gcc [c-file-name] -o [body-file-name]` compile c files  
then  
`./[body-file-name]` run compiled c code
</td></tr><tr><td>

`exit` log out

`mv` move files and folders, also can rename files

`scp  [user@user:directory/file-name newUser@newUser:new-directory/new-file-name]` copy files from one computer or server to another  

</td></tr><tr><td>

### launch an app

`C:\Windows\System32>program-file.exe`

> `code .`

> `C:\Users\app-folder>code .` launch **Visual Studio Code**

or

> `start file-name`  Start a separate window to run a specified program or command.
</td> </tr> </table>

## Set permissions in bash

#### _Classes of users_

Reference | Class | Description |
----------|-------|-------------|
u | user | file owner
g | group | members of the file's group
o | others | users who are neither the file's owner nor members of the file's group
a | all | all three of the above ( or  _ugo_ )

#### _Numerical permissions_

Octal|  Binary | Symbols | Permissions |
-----|---------|---------|-------------|
0 | 000 | --- | none
1 | 001 | --x | execute only
2 | 010 | -w- | write only
3 | 011 | -wx | write and execute
4 | 100 | r-- | read only
5 | 101 | r-x | read and execute
6 | 110 | rw- | read and write
7 | 111 | rwx | read, write and execute	

```
For example:  

       user
      owner group others 
          ↓   ↓   ↓ 
   0700 (-rwx------) =>  (rwx)+(---)+(---) 
                         read, write, & execute only for owner
   0770 (-rwxrwx---) =>  (rwx)+(rwx)+(---)
                         read, write, & execute for owner and group
   0777 (-rwxrwxrwx) =>  (rwx)+(rwx)+(rwx) read, write, & execute for owner, group and others
                         read, write, & execute for owner, group and others

   644  (-rw-r--r--) =>  (rw-)+(r--)+(r--) default setting for files -
              read and write for user &  read only for group and others
   755  (-rwxr-xr-x) =>  (rwx)+(r-x)+(r-x) default setting for directories - 
              full permissions for user & read and execute permissions for group and others
```
#### chmod _(change mode)_
```
chmod [options] mode[,mode] file1 [file2 ...]

chmod [references][operator][modes] file ...
```
```
For example: 

    chmod  ug=r file-name
       (sets read permissions for user and group)

    chmod  u+rw file-name
       (adds read and write permissions for user)

    chmod  g-w file-name
       (removes write permissions for group)

    chmod u+rw,g-w file-name 
       (adds read and write permissions for user & removes write permissions for group)

    chmod 755 file-name
       (sets permissions for file)
```
[▲ Page Up](#bash)

---

## Redirection

Name| File Descriptors (n)| Description|
---|---|---|
stdin | 0 | standard input stream (e.g. keyboard) 
stdout | 1 | standard output stream (e.g. monitor)
stderr | 2 | standard error output stream (usually also on monitor)
```
command n> file
```

[▲ Page Up](#bash)

---

## Bash script syntax

Open nano editor:
```
 nano myfile.sh

 ctrl+o - save the file
 ctrl+x - exit
```

```
# one-line comment

: '
multi-line
comment
'
```
```
#!/bin/bash
commands
   commands
   commands
   commands
commands
```
[▲ Page Up](#bash)

---
### `variables` and `echo`
```
name="John"

echo $name
echo statement
echo 'statement'
echo "statement"
```
### Adding attributes to variables
```
declare -i a=123    //  declare a as integer
declare -l a=Abc  // abc ->convert to to lower case
declare -u a=Abc  // ABC ->convert to to upper case

```
### Arithmetic operations
| Operators| Description| Example | Evaluates To |
|---|---|---|---|
| +, -, \*, \*\*, /	| addition, subtraction, multiply, exponentiation, divide | echo $(( 1 + 2 )) |  3 |
| var++	 var-- | Increase / Decrease the variable var by 1 | echo $(( x++ )) | |
| %	| Modulus | echo $(( 9 % 2 )) | 1 |
| | | echo 1+2 | 12 (return string) |

#### bc command (Bash/Basic Calculator)

Arithmetic Operators: 
```
Input :
$ echo "1+2" | bc 

Output : 3
```
```
Input:
$ a=`echo "1+2" | bc`
$ echo $a

Output : 3
```

### Comparison Operators

 -lt (<), 
 -gt (>), 
 -le (<=), 
 -ge (>=), 
 -eq (==), 
 -ne (!=)
```
[[ $a -lt $b ]]
```

[▲ Page Up](#bash)

---

### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 

---


| :+1: Useful and interesting resources: |
|---|
| [The Bash Hackers Wiki](https://wiki.bash-hackers.org/) |
| [Bash scripting cheatsheet](https://devhints.io/bash) |
| [All about redirections](https://catonmat.net/bash-one-liners-explained-part-three)|
