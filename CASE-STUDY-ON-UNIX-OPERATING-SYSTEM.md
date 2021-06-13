# The kernel and shell relationship in unix operating system.
![](https://github.com/akshay385/beginners-guide-to-UBUNTU-LINUX/blob/main/screenshots/kernal.jpg)
* **Kernel: is the heart of UNIX system. It contains two basic parts of the OS: process control and
resource management. All other components of the system call on the kernel to perform these
services for them.**
* **Shell: interface between Kernel and User. It functions as command interpreter i,e it receives
and interprets the command from user and interacts with the hardware. There is only one kernel
running on the system, there could be several shells in action- one for each user who is logged
in. Shell has two major parts.**
* **a. Interpreter: reads your commands and works with the kernel to execute them.**
* **b. Shell Programming: is a programming capability that allows you to write a shell scripts.**
* **A shell script is a file that contains the shell commands that perform a useful function. It is also
known as shell program.**
## There are three standard shells used in UNIX today.
* ** Bourne shell: developed by steve bourne at AT&T labs, is the oldest.**
* ** Bash(Bourne Again shell): An enhanced version of the Bash shell.**
* ** C shell: developed in the Berkeley by Bill joy, Its commands look like C statements.**
* ** Tesh: A compatible version of C shell.**

## features of Unix operating system.
* FEATURES OF UNIX

Several features of UNIX have made it popular. Some of them are:
** Portable: UNIX can be installed on many hardware platforms. Its widespread use
can be traced to the decision to develop it using the C language. Because C programs
are easily moved from one hardware environment to another, it is relatively simple to
port it to different environments **
** Multiuser: The UNIX design allows multiple users to concurrently share hardware
and software**
** Multitasking: UNIX allows a user to run more than one program at a time. In fact
more than one program can be running in the background while a user is working
foreground**
** Networking: While UNIX was developed to be an interactive, multiuser,
multitasking system, networking is also incorporated into the heart of the operating
system. Access to another system uses a standard communications protocol known as
Transmission Control Protocol/Internet Protocol (TCP/IP).**
** Organized File System: UNIX has a very organized file and directory system that
allows users to organize and maintain files.**
** Device Independence: UNIX treats input/output devices like ordinary files. Input or
output to a program can be from any device or file.The source or destination for file
input and output is easily controlled through a UNIX design feature called redirection.**
** Utilities: UNIX provides a rich library of utilities that can be use to increase user
productivity.**
** Services: UNIX also includes the support utilities for system administration and
control.**
** Korn shell: developed by David Korn, also of AT&T Labs is the newest and powerful.**