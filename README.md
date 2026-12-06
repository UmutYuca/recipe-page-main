# Frontend Mentor - Recipe Page Solution

This is my solution to the [Recipe Page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [AI collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive recipe page displaying an omelette recipe, including preparation time, ingredients, instructions and nutritional information. The layout adapts to different screen sizes while maintaining a consistent design.

### The challenge

Users should be able to:

- View the recipe page on different screen sizes.
- See a responsive layout that matches the provided design.
- Read the recipe information in a clear and organized structure.

### Screenshot

![Recipe Page](./screenshot.jpg)

### Links

- Repository URL: [GitHub Repository](https://github.com/UmutYuca/recipe-page-main)
- Live Site URL: [Live Demo](https://recipe-page-main-six-tau.vercel.app/)

## My process

I started by building the semantic HTML structure and then moved on to styling the page with CSS. I followed a mobile-first approach and used a media query to adjust the card layout, spacing and image appearance for larger screens.

### Built with

- Semantic HTML5 markup
- CSS custom properties for the color palette
- CSS box model
- Mobile-first workflow
- CSS media queries
- CSS pseudo-classes and pseudo-elements
- Responsive images

### What I learned

**Using structural pseudo-classes and combinators**

I learned how to use `:not()`, `:last-child` and the direct child combinator (`>`) to target specific elements without adding extra classes.

For example, I used `:not(:last-child)` to apply spacing to every list item except the last one.

```css
.instructions-sect ol li:not(:last-child) {
  margin-bottom: 0.5rem;
}
```

I also learned how `> *` selects all direct children of an element. I used it to remove the bottom border from every cell in the last table row.

```css
.nutrition-sect tr:last-child > * {
  border-bottom: 0;
}
```

### What tripped me up

**Adjusting spacing in the nutrition table.**

I spent time understanding how table column widths, padding and borders affect the position of table content. I experimented with `width: 50%` on the table header cells to create a more balanced column layout.

### Continued development

- Improve my understanding of CSS selectors and combinators.
- Become more confident with table layouts and responsive sizing.
- Keep improving accessibility and semantic HTML.
- Practice making better spacing and typography decisions.
- Write cleaner and more maintainable CSS.

### AI collaboration

I used ChatGPT as a learning and review partner during this project.

- I asked questions about CSS properties and selectors to understand why they work, rather than simply copying code.
- I used feedback to identify areas for improvement and make adjustments myself.
- I focused on understanding the reasoning behind layout, spacing and accessibility decisions.

## Author

- Frontend Mentor - [@UmutYuca](https://www.frontendmentor.io/profile/UmutYuca)
- GitHub - [@UmutYuca](https://github.com/UmutYuca)
