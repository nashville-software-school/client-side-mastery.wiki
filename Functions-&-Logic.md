## Prerequisite Concepts
1. Javascript intro (loops, conditions, arrays, objects)
1. Javascript methods (arrays, objects, DOM elements, strings)

## Required Setup
**Note: If you are using Quokka for demonstration purposes you will have to console log to see results

## Review of Previous Concept

## Objective
Students will be able to
1. Write a function with or without arguments that does or does not return a value

## Overview
Developers use **objects** called functions to perform particular tasks or actions. When a function is **called or invoked** it will **execute** and perform a set of instructions. Functions can take values called **arguments**, which are **passed in** as **parameters** when they are called, and they always return a value. In Javascript if no return value is specified, the function will return `undefined`.

## Timeline

### Context and Purpose
If variables are the nouns of programming, then functions are the verbs of programming. Developers use functions to perform actions and to keep code efficient or **DRY** and organized. Functions are reusable so, if we find we're repeating lines of code in a program, chances are we want to condense those repeated lines into one block of code and place it inside a function. Functions can also keep our code organized assuming we take a 'call it what it does' naming convention approach.

### Live Code 1
1. Show the basic function format
1. Add this line to JS
  ```js
       function sayMyName(){
         return `My name is ${<add a name here>}`;
       }
  ```
3. Explain the basic pieces of the makeup of a function
1. Add this line to JS
  ```js
       const sayMyNameFatArrow = () => `My name is ${<add a name here}`;
  ```
5. Explain fat arrow format and difference between simple return and more complex instruction set
1. Add this line to JS (replace `sayMyNameFatArrow`)
  ```js
       const sayMyNameFatArrow = () => {
         let string = `My name is `;
         return string + `<add a name here>`;
       }
  ```
7. Use fat arrow format for the remainder of the demo
1. Explain the difference between function call and function reference
1. Demo a function reference `sayMyNameFatArrow`
1. Demo a function call `sayMyNameFatArrow()`
1. Demo various types that can be returned (string, boolean, empty object, etc)
1. Explain that functions always return something and show the result when you take the `return` out
1. Add a parameter to the function and call it with an argument `sayMyNameFatArrow(<add a name here>)`
1. Explain how arguments become variables as parameters
1. Add this line to JS
  ```js
       const sayMyNameUpperCase = (name) => `${name}`.toUpperCase();
  ```
16. Explain how functions can be used to manipulate data
1. Demo a manipulated return
1. Demo two arguments (first name, last name)

### Lightning Exercise 1
## Functions can return a value that we can capture

1. Write a function that takes a string of a dog breed as an argument (like 'border collie')

2. Have the function return "my favorite dog breed is" plus the passed in string. If no argument is passed to the function, return "I like cats".

3. Execute the function in a way that captures the returned value in a variable.

4. Console.log the string "When it comes to pets," plus the returned value of the function.

### Live Code 2
1. Add this line to JS
  ```js
       const getMyFullName = (first, last) => `${first} ${last}`
       const sayMyFullName = () => getMyFullName(<add a first name>, <add a last name>);
  ```
2. Explain how a function can call another function

### Lightning Exercise 2
## Functions can perform actions, even calling other functions

1. Create a function that creates an object with three properties: name, age, profession. Have the function take an array as an argument. In the body of the function, loop over the array to set the values of the object's properties. log the result to the console as a table.

2. Create a second function that takes three arguments: name, age, profession. Have the function place the three arguments into an array and pass that array to the first function by calling it.

### Live Code 3
1. Explain how a function can be passed as an argument to another function by passing it's reference (called a lambda)
1. Add this line to JS
  ```js
       const add = (num1, num2) => {
         return num1 + num2
       }

       const performAction(numberOne, numberTwo, action) {
         action(numberOne, numberTwo);
       }
  ```
3. Execute `performAction` and save as variable `let result = performAction(1, 2, add)`
1. This will return `undefined`. Add the return statement to the `performAction` function to illustrate importance of return
1. Add this line to JS
  ```js
       const subtract = (num1, num2) => {
         return num1 - num2
       }
  ```
6. Call the `performAction` with the new lambda reference `performAction(5, 4, subtract)`
1. Reiterate how you can use function references as arguments

### Lightning Exercise 3
1. Create a function that logs the result of adding two numbers

2. Create a second function called `calculate` that takes three arguments: two numbers and a function

3. Execute the second function and make it output `5`

## Concrete Exercises

## Abstract Challenges

## Setup for Future Learning