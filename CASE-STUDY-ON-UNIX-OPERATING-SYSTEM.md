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
* **• Bourne shell: developed by steve bourne at AT&T labs, is the oldest.**
* **• Bash(Bourne Again shell): An enhanced version of the Bash shell.**
* **• C shell: developed in the Berkeley by Bill joy, Its commands look like C statements.**
* **• Tesh: A compatible version of C shell.**
* **• Korn shell: developed by David Korn, also of AT&T Labs is the newest and powerful.**