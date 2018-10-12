## Prerequisite Concepts
1. CSS selectors
1. Intro to Javascript (loops, conditions, arrays)

## Required Setup
N/A

## Review of Previous Concept
1. CSS ids and classes
1. Methods and method chaining

## Objective

Students will be able to
1. Use Javascript to retrieve a reference to a single matching component from the DOM
1. Use Javascript to retrieve a reference to multiple matching components from the DOM
1. Use add and remove class methods

## Overview
The DOM (Document Object Model) is the structure a web browser generates from an HTML file. The browser reads the HTML file and generates a version of the elements that is formatted for your JavaScript code to communicate with. We need this “translated” version of the HTML so that we can use JavaScript to talk to the elements on the page. If JavaScript could not talk to the DOM, we wouldn’t be able to use JavaScript to change the appearance of the page. We query the DOM in order to manipulate content and styling in single page applications and create dynamic HTML representations. 

## Timeline

### Context and Purpose
In the past, developers would have to write each HTML page separately. By having access to the DOM through Javascript we can have just one page and manipulate the HTML representation as needed. Not only does this save development hours, it also promotes clean file structures and helps us to compartmentalize our code.

### Live Code 1
1. Use HTML example below
1. Explain how to get a reference by id and class using `document.querySelector()`
1. Add the following to JS
  ```js
       const headerEl = document.querySelector("#blog__header")
  ```
4. Show the result
1. Add the following to JS
  ```js
       const sectionEl = document.querySelector(".article__section")
  ```
6. Explain why it returns only the first component
1. Add the following to JS
  ```js
       const footerEl = document.querySelector(".article__footer")
  ```
8. Explain why it returns only the third component
1. Add the following to JS
  ```js
       const smallTextEl = document.querySelector(".smallText")
       smallTextEl.classList.remove("smallText")
       smallTextEl.classList.add("largeText")
  ```
10. Explain how add and remove class works

### Lightning Exercise 
1. Make a basic `index.html` page with an `h1` tag that says "My Favorite Snack" and an `p` tag that contains the string "Spicy Nacho Cheese Doritos and an icy cold Coca-Cola"

1. Create a `main.js` file and add it to your HTML file with a script tag

1. Create a `styles.css` file and include it in your HTML file with a link tag

1. Add this to `styles.css`

```css
.urgent {
  color: red;
}
```

5. Use JavaScript to:

    1. add a class of `urgent` to `title`

### Live Code 2
1. Use the same HTML example below
1. Explain the result difference when using `document.querySelectorAll()`
1. Add the following to JS
  ```js
       const sectionEl = document.querySelectorAll(".article__section")
  ```
4. Show the format of the result
1. Explain how this format is like an array and how to access it
1. Add the following to JS
  ```js
       const sectionEl = document.querySelectorAll(".article__footer")
  ```
7. Show it returns only the third component still but in a different format.

### Lightning Exercise 2
1. Make a basic `index.html` page

1. Create a `styles.css` file and include it in your HTML file with a link tag

1. Add this to `styles.css`

```css
.article__section {
  background-color: black;
  color: white;
}
.highlight {
  background-color: yellow;
  color: black;
}
```

4. Use JavaScript to:

    1. add a class of `highlight` to the second `article__section`

## Concrete Exercises

## Abstract Challenges

## Setup for Future Learning

# Resources

## HTML

```html
<h1 id="blog__header">NSS Blog</h1>
<article>
    <section class="article__section article__header smallText">
        Welcome to Nashville Software School
    </section>

    <section class="article__section article__body">
        We are ecstatic that you chose us to guide you through your journey to being a software developer.
    </section>

    <section class="article__section article__footer">
        Contact us at info@nashvillesoftwareschool.com
    </section>
</article>
```