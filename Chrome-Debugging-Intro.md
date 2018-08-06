## Prerequisite Concepts

1. Conditional logic
1. Iteration

## Required Setup

1. Chrome installed
1. node and npm installed
1. http-server installed
1. Code editor installed

## Review of Previous Concept

1. Review JavaScript expressions (i.e. variable assignment)
1. Review `if`
1. Review `for`

## Objective

By the end of this end of this lesson, a student should be able to do 

1. Understand what an error/exception is
1. Get to the source of the error
1. Use breakpoints
1. Step through logic in debugger
1. Watch variables
1. Opening different sources
1. Identifying available sources
1. Know how to use mouse hover to see current value of variable
1. Using Network tab to identify 404 reponses


## Overview

You will be showing students how to use the Chrome developer tools to identify, and track their code to find out where errors are occuring, and why.

## Timeline

### Context and Purpose

The purpose of us showing this to students is because 80% of a developer's time, when working on software features, is spent using the debugging tools to understand how the code works, and how to identify the source of bugs. Employers in the Nashville area have identified that this is one of the top 3 skills that our graduates should be proficient at.

### Live Code 1

```js
const name = "Fred"

if (nmae === "Fred") {
   console.log("Hello Fred")
}
```

Put this code into Quokka/Dev Tools/Project and show the exception that JavaScript throws.

1. Explain that Chrome will display red text in the Console tab. Show them how to read it.
1. Show them how to click on the damn filename and line number to show exactly where the error is.
1. Explain what undefined even means
1. Show students that clicking on error will switch to Sources, but hitting Escape will bring up Console beneath the source view
1. Fix the error in the editor
1. Refresh and done

### Lightning Exercise 

```js
const drinkingAge = 21
const age = 35

if (age < drnikingAge) {
    console.log("You can't drink here")
} else {
    console.log("Have a beer")
}
```

Use your developer tools to read the error, show the error in the sources tab. Then fix the error in your editor.

### Live Code 2

1. Breakpoints
1. Watching variables

```js
const message = "You're done"

for (let i = 0; i < 5; i++) {
    if (i === 5) {
        console.log(mesage)
    } else {
        console.log(`You are current at ${i}`)
    }
}
```

1. Show that it doesn't output what you expect
1. Add a breakpoint on line 4
1. Refresh browser
1. Explain how the execution halts on that line of code
1. Show how to add `i` to the watched variables
1. Use step over icon or Cmd+' to go one line at a time to show line 5 never gets executed
1. Refresh again and show play button or Cmd+\ to let it run until next breakpoint
1. Remove breakpoint
1. Fix condition which exposes undefined error
1. Show steps from live code 1 to fix that error

### Lightning Exercise 2

You need to debug this code to make sure you `console.log()` each of the colors in the array, and nothing else.

```js
const colors = ["Red", "Orange", "Periwinkle", "Goldenrod", "Tomato", "Dodger Blue"]

for (let i = 0; i <= colors.length; i++) {
    console.log(colors[0])
}
```

### Live Code 3

1. Show students how to use the `Show navigator` icon to open panel that lists all static files that were downloaded
1. Show students how to use Cmd+P to open a specific file

### Live Code 4

> Objective: Using Network tab to identify 404 reponses

1. Change the name of the JavaScript file in index.html.
1. Refresh browser
1. Show students Network tab, highlight that it's red, describe 404 status code
1. You named the file incorrectly. Go check your index.html

### Lightning Exercise 4

Tell students to change the name of the file in index.html so they can play around with the debugger themselves.


## Concrete Exercises

## Abstract Challenges

## Setup for Future Learning

Tell students that we expect them to start using these tools, and that the developer tools should **always** be open when they come ask a question. They must be able to have the code open in the Sources tab. They must understand how to get to Network tab and see if there is a 404 status code or not.

As the instructor, **you** must ensure that in all live coding sessions from this point forward, you use the debugging tools laid out in this lesson. Avoid `console.log()` as a pure debugging tool. You can use it for verifying information, such as logging the response from an XHR.

## Instructor Notes

