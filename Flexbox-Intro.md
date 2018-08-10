# Introduction to Flexbox

## Prerequisite Concepts

1. CSS Selectors
2. Specifically, the suckiness of float

## Required Setup

1. Chrome installed

## Review of Previous Concept

1. How to use the CSS inspection tool in dev tools
2. Elements tab inspection
3. Block/inline elements (box model)
4. How to edit CSS directly
5. DOM tree review (parent/child elements)

## Objective

How to use Flexbox to layout a navigation bar and a collection of components representing cute puppies and kittens. You will start with some elements for a navigation bar and articles with kitten images and end with horizontally aligned animals.

## Overview

Developers use Flexbox to create interesting, sometimes complex, layouts without needed floats and tables and other hard to maintain methods. Flexbox is a built-in series of layout rules that is supported by all major browsers.

## Timeline

### Context and Purpose

During the course, you will be tasked with displaying HTML representation of cars, friends, messages, todo items, articles, pictures, etc. Flexbox will allow you to position and lay out a collection of elements to achieve the visual style you want.

### Live Code 1

1. Provide students with the example code below.
2. Use the whiteboard to create a wireframe for the layout we are going to achieve.
3. Label each box with its corresponding semantic HTML tag
4. Open dev tools and show students how to inspect the current DOM
5. Talk about how header and footer represent the top and bottom of any section in an HTML document.
6. Show students how to create and add styles in the dev tools

Time to start showing CSS

Flexbox is all about parent containers and their items. The parent container controls the order in which their items are displayed, and the individual items are styled with things like their width, height, alignment, etc.

1. Add a `nav` class to the `ul`
2. Tell students to pay attention to the navbar, NOT THE CATS
3. Add a selector in the CSS
    ```css
    .nav {
        display: flex;
    }
    ```
4. Show result
5. Explain that the default layout is row based
6. Add the corresponding css rule of `flex-direction: row`
7. Change the prop in the dev tools and have some fun showing how the layout changes immediately with column and row and reversals
8. Show space-evenly for `justify-content`
9. Remove bullets with `list-style-type: none;`
10. Remind that there should be 4 animals per row, so that means we need row direction on animals
11. Add a parent container to all articles. Add class of `container`. 
12. Add `display: flex` to container and show how awful it still is
13. Add `animal` class to each article
14. Create rule in CSS
	```css
	.animal {
		flex-basis: 25%;
	}
	```
15. Explain that `flex-basis` is 100 divided by how many you want per row
16. Oops, still looks awful
17. Add `flex-wrap: wrap` to container

### Lightning Exercise 

1. Make a `dogs.html`
2. Copy the structure from `index.html` and the css from `flexbox.css`
3. Make the dogs layout to be 5 dogs per row instead of 4

### Live Code 2

Iterate that any HTML element that has children can be a container. Including the `article` element which has three children.

1. Add `display:flex` to the `.animal` selector to show how it changes the layout of the HTML to row-based by default
2. Add `flex-direction: column` to change it back to column layout

Explain that one of the reasons Flexbox was developed was for a developer to change the layout of an enture HTML document without being required to change the DOM struture itself.

1. Change the flex direction to `flex-direction: column-reverse;` to show how layout can be changed without modifying the HTML again.

### Lightning Exercise _n_

## Concrete Exercises

## Abstract Challenges

## Setup for Future Learning

1. You should use Flexbox for your first group project
2. Other group projects (mention Nutshell) and exercises will require specific HTML layouts which you can use Flexbox to achieve

# Resources

## HTML

```html
	<nav>
		<ul class="nav">
			<li><a href="#">Kittens</a></li>
			<li><a href="#">Puppies</a></li>
			<li><a href="#">Monitor Lizzzerd</a></li>
		</ul>
	</nav>

	<div class="container">
		<article class="animal">
			<header>Curled up kitten</header>
			<section>
				<img src="https://i.redditmedia.com/dYE5ZY20eklitx3Ur44O8O3lI-G2vZ7nG2RL5XP1xQI.jpg?s=9d48ad1c1e3edb3191884e4b6c2d36ec" alt="">
			</section>
			<footer><a href="https://www.reddit.com/r/aww/comments/4x4d7b/theres_cute_and_then_theres_baby_kitten_cute/">Source</a></footer>
		</article>

		<article class="animal">
			<header>Curled up kitten</header>
			<section>
				<img src="https://i.redditmedia.com/dYE5ZY20eklitx3Ur44O8O3lI-G2vZ7nG2RL5XP1xQI.jpg?s=9d48ad1c1e3edb3191884e4b6c2d36ec" alt="">
			</section>
			<footer><a href="https://www.reddit.com/r/aww/comments/4x4d7b/theres_cute_and_then_theres_baby_kitten_cute/">Source</a></footer>
		</article>

		<article class="animal">
			<header>Curled up kitten</header>
			<section>
				<img src="https://i.redditmedia.com/dYE5ZY20eklitx3Ur44O8O3lI-G2vZ7nG2RL5XP1xQI.jpg?s=9d48ad1c1e3edb3191884e4b6c2d36ec" alt="">
			</section>
			<footer><a href="https://www.reddit.com/r/aww/comments/4x4d7b/theres_cute_and_then_theres_baby_kitten_cute/">Source</a></footer>
		</article>

		<article class="animal">
			<header>Curled up kitten</header>
			<section>
				<img src="https://i.redditmedia.com/dYE5ZY20eklitx3Ur44O8O3lI-G2vZ7nG2RL5XP1xQI.jpg?s=9d48ad1c1e3edb3191884e4b6c2d36ec" alt="">
			</section>
			<footer><a href="https://www.reddit.com/r/aww/comments/4x4d7b/theres_cute_and_then_theres_baby_kitten_cute/">Source</a></footer>
		</article>

		<article class="animal">
			<header>Curled up kitten</header>
			<section>
				<img src="https://i.redditmedia.com/dYE5ZY20eklitx3Ur44O8O3lI-G2vZ7nG2RL5XP1xQI.jpg?s=9d48ad1c1e3edb3191884e4b6c2d36ec" alt="">
			</section>
			<footer><a href="https://www.reddit.com/r/aww/comments/4x4d7b/theres_cute_and_then_theres_baby_kitten_cute/">Source</a></footer>
		</article>

		<article class="animal">
			<header>Curled up kitten</header>
			<section>
				<img src="https://i.redditmedia.com/dYE5ZY20eklitx3Ur44O8O3lI-G2vZ7nG2RL5XP1xQI.jpg?s=9d48ad1c1e3edb3191884e4b6c2d36ec" alt="">
			</section>
			<footer><a href="https://www.reddit.com/r/aww/comments/4x4d7b/theres_cute_and_then_theres_baby_kitten_cute/">Source</a></footer>
		</article>

		<article class="animal">
			<header>Curled up kitten</header>
			<section>
				<img src="https://i.redditmedia.com/dYE5ZY20eklitx3Ur44O8O3lI-G2vZ7nG2RL5XP1xQI.jpg?s=9d48ad1c1e3edb3191884e4b6c2d36ec" alt="">
			</section>
			<footer><a href="https://www.reddit.com/r/aww/comments/4x4d7b/theres_cute_and_then_theres_baby_kitten_cute/">Source</a></footer>
		</article>
	</div>
```