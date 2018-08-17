# Command Line Basics

## Prerequisite Concepts

1. N/A

## Required Setup

1. Terminal or GitBash installed and configured (ie Windows users have to change shortcut properties for git bash so it opens in their user root )
2. X-code for Mac users
3. Z-shell for Mac users

## Review of Previous Concept

N/A

## Objective

Students will be able to 
1. navigate their file system
2. view, add, move, and delete directories and files
3. understand how to create and use aliases
4. how to source their terminal session (? Need wording help here )

## Overview
Definition of terminal/shell. (? What's the difference between the two, anyway?)
The command line is where you actually type in the commands.

## Timeline

### Context and Purpose

The terminal is where you communicate directly with your machine and its file system. You use it to issue commands for creating, moving, and even editing files, as well as for running programs. You are used to doing these things via the operating system ( Windows, OSX, Ubuntu ), but as a developer you can work much more quickly and efficiently by interfacing directly with your computer using the terminal. 

### Live Code 1

1. `pwd` and explain concept of "know where you are"
1. `ls`
1. Make the workspace directory with `mkdir`
1. `ls` again to see the newly created directory
1. `cd` into workspace
1. make a new directory called 'myproject'
1. cd into it
1. `touch` some files
1. delete some files, move others around, remove direcotories, etc with `mv`, `rm`, `rm -rf`, etc
1. show how to back out of a directory with `cd ..`
1. `cd` alone takes you to user root
1. `.` means current directory ( or 'here')

### Lightning Exercise 

1. navigate to your user root
2. change directories to be inside workspace
3. make a new directory
4. create a file for that directory
5. cd into the directory
6. make a new file inside the directory
7. mv the file located outside this directory into the directory you are in

### Live Code 2
1. Show how to open files/directories in VS Code
1. Show how to open config file in VS Code from the terminal ( `code ~/.zshrc` or `code ~/.bash_profile` )
1. Create an alias for a common command 
2. Show how source works 

### Lightning Exercise 2
Do all that stuff we just did

### Live Code 3
Create a simple function in your shell config file (.zshrc or .bash_profile)
```bash
mg() {
 [ -n "$1" ] && mkdir -p "$@" && cd $_;
}
``` 
## Concrete Exercises

## Abstract Challenges

## Setup for Future Learning

1. You should use this for all future file navigation 
2. In general, use your file explorer/finder and menus as little as possible, and your mouse/trackpad very rarely. Comfort with the command line is primary to this.
2. If you find you're using a command over and over, make an alias for it
3. Always know where you are!

# Resources
[Learn Enough Command Line to be Dangerous](https://www.learnenough.com/command-line-tutorial)