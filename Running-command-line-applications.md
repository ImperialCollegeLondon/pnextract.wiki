
## In MS-Windows
The first rule is not to run an exe file unless you really trust its source.

The simplest option to run a Windows exe file is to use the Windows file explorer to copy the exe file into the directory where you want to run it so that you don't have to type the full path to the exe file, or to add it to PATH system variable.   The default terminal for running command-line apps in Windows is `PowerShell`, or `cmd` in older versions of Windows.  

To open the PowerShell,  **hold down Shift key** and **right-click in the folder**, in the file explorer and click **Open PowerShell Here**. 

Finally type the **appname.exe arguments** and hit the `Entre` key.  

In most apps/commands, a help message is printed if the arguments wrong or if the first argument is `-h` or in some cases `--help`, i.e. if you run **appname.exe -h**.

To terminate an executable before it ends, you can press `Ctrl+c` (press `Ctrl` and `c` simultaneously).

## Redirecting output streams to a log file

Note: the following are applicable to Linux terminals, or new versions of Windows PowerShell.

You can redirect the output of a command into a file by adding `> run.log` after the command, i.e. run:      
`command.exe args > log.txt`       
Doing so, the output messages of the command will not be shown on the terminal screen and will be written to the log.txt file instead. 
replacing `>` with `>>` will append to the log.txt file instead of overwriting it.  

Command-line apps have often two output message streams called stdout and stderr. To have both redirected to the same file add '2>&1' at the end of command:      
`command.exe args > log.txt 2>&1`   

Finally to release the terminal for running further commands, add  `&` at the very end:
`command.exe args > log.txt 2>&1 &`   

