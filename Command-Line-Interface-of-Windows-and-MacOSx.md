Command line interfaces (CLIs) =Terminal window by Mac OS X = command prompt by Windows

Graphical user interfaces (GUIs)

The source of this summary http://www.cs.princeton.edu/courses/archive/fall14/cos126/precepts/CommandPromptTutorial.pdf

# Windows #
#####Prompt Text
Default prompt is the **entire path** to the present working directory followed by a > sign.

#####Directories COMMAND
Listing the files in the directory: `dir`. You can add path to the file to list another file contents.

Creating: `dir`    e.g. dir temparary

Go back: cd ..

#####Running a program
* simply tpye the name of the program
* If run something that's not on the system path or present working directory, type the full path of the file

#####Finding where a program is located
* type `where "[name of program]"`

#####Redirecting StdOut
`Program name [command line arguments]>[filename]`
e.g. `dir>curentdir.txt` this file will be created or changed, the contents is the output result of `dir`

#####Redirecting StdIn
When a program requests input from StdIn, this information is gathered from the keyboard.but one can redirect StdIn to refer to a file.
```Program name [command line argments] < [filename]```
e.g.??????????
#####System Path
To see the system path, echo %PATH%






#Mac OS X #
#####Prompt Text
* Default command prompt is computer name, 
* followed by the name of your present working directory
* your user name
* by $

#####Present working directory
use `pwd`to see

> Note that in Unix based operating system, the "~" directory is shorthand for your home directory

#####Directories COMMAND
Listing the files in the directory: `ls`  You can add path to the file to list another file contents.

> Sub directories are listed in the same format, but you can tell Mac to mark folders with a / by typing `ls -F`

Creating: `dir`    e.g. dir temparary

#####Running a program
* simply tpye the name of the program
* If run something that's not on the system path or present working directory, type the full path of the file

#####Finding where a program is located
* type `which "[name of program]"`

#####Redirecting StdOut
`Program name [command line arguments]>[filename]`
e.g. `ls>curentdir.txt` this file will be created or changed, the contents is the output result of `ls`

#####Redirecting StdIn
When a program requests input from StdIn, this information is gathered from the keyboard.but one can redirect StdIn to refer to a file.
```Program name [command line argments] < [filename]```

#####System Path
To see the system path, echo $PATH




###
###For commands in programming, see http://www.cs.princeton.edu/courses/archive/fall14/cos126/cmdline.html
