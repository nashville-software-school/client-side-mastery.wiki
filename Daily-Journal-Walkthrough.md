## Prerequisite Concepts

## Required Setup

Students must configure a project directory named `dailyjournal` as a Browserify project.

## Review of Previous Concept

## Objective

## Overview

The class will build a project with the instructor that has two components to it.

1. A form for a daily journal entry
1. A list of journal entries rendered beneath it

## Timeline

### Live Code 1

1. Whiteboard data structure
1. Whiteboard dependency graph
1. Whiteboard functional graph (actions, inputs, outputs)
1. Wireframe of form
1. Wireframe of entry list

#### Acceptance Criteria

Given the user wants to create a journal entry

When the user loads the application

Then the user should see the entry form

And if there are current entries, they should be listed beneath the form

---

Given the user has filled out all form fields

When the user clicks on the save affordance

Then the form fields should be cleared

And an HTML representation of the journal entry should immediately appear in the form

And it should be the first entry in the list

And the HTML representation should have the following content

1. Title of entry
1. Content of entry
1. Date of entry
1. Delete hyperlink

---

Given the user wants to remove a journal entry

When the user clicks on the delete affordance

Then the journal entry should immediately disappear

### Lightning Exercise

Create a module that exports a function. That function should return a string template that is the HTML representation of the form to be displayed to the user.

1. Use fieldsets
1. Use labels
1. Use inputs
1. Use a `button` element for the save button

### Live Code 2

Show students how to render the form in `main` module

### Lightning Exercise 2

Have students render the form in `main` module

### Live Code 3

Build a module that returns a function that renders the individual entry component

### Lightning Exercise 3

Students do the same

### Live Code 4

1. Create a container element in your HTML file
1. Create the event listener on the save button that uses the entry component to append to the DOM

### Lightning Exercise 4

Have students write their event listener and append the dom

### Live Code 5

1. Refresh the page. Oops! No journal entries appear.
1. Explain the a module needs to be written to have the responsibility of interacting with the API
1. Write a function that saves a journal entry to the API
1. Export it
1. Use it in the event listener

### Lightning Exercise 5

Have students create their API Manager module and save entries when the save button is clicked

### Live Code 6

1. Refresh the screen. No items appear. This does not meet the requirements
1. In order to list the individual entries, we need the data and then use the entry component module to create the HTML representation.
1. A common pattern is to create a separate component which has the responsibility of displaying a list of individual components. Create the `EntryList` module. It should require API Manager and Entry Component modules.

Create the `getEntries` method on the API Manager object, but don't write implementation.

### Lightning Exercise 6

Add the `getEntries` method, using `fetch`, to the object you created in the APIManager module

### Lightning Exercise 7

Create EntryList component and require API manager module

### Lightning Exercise 8

Invoke `getEntries`, and use the resulting array to create individual HTML representations based on the individual objects in the array

### Lightning Exercise 9

Render each component to the DOM



1. Create a list component that queries the API to get an array of entries. Use `forEach` on the array to create individual components - using the function from the previous exercise - and then attach them to the DOM element you created in the previous step.


### Live Code _n_

### Lightning Exercise _n_

## Concrete Exercises

## Abstract Challenges

## Setup for Future Learning