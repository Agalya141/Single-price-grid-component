# Single-price-grid-component
# Frontend Mentor - Single Price Grid Component Solution

This is a solution to the [Single Price Grid Component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/single-price-grid-component-j363973ovc).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### Screenshot

![Single Price Grid Component Screenshot](./Single_price_grid.png)

### Links

- Solution URL: [GitHub Repo](https://github.com/Agalya141/Single-price-grid-component)
- Live Site URL: [Live Demo](https://agalya141.github.io/Single-price-grid-component/)

## My process

I built this pricing card using CSS Grid to lay out the heading, subscription, and reason sections with named `grid-template-areas`. I used CSS custom properties (variables) in `:root` to centralize all the colors, which made it easy to keep the design consistent and simple to update. The card is centered on the page using Flexbox on the body, and `overflow: hidden` on the grid container ensures the rounded corners apply cleanly to all child sections. I also added a media query to stack the grid into a single column on smaller screens.

### Built with

- Semantic HTML5 markup
- CSS Grid (`grid-template-areas`)
- CSS Flexbox (for centering)
- CSS Custom Properties (variables)
- CSS Media Queries (Mobile-first responsive design)

### What I learned

I learned that `grid-template-rows: 1fr 1fr` can cause serious overlap issues if the parent container has no defined height, since `1fr` relies on available space — switching to `auto` fixed this. I also learned that `overflow: hidden` is essential when a grid container has `border-radius`, otherwise the rounded corners don't apply to the individual grid areas inside it. Another key lesson was about CSS specificity: a generic `p { color: white; }` rule was silently overriding a more specific `.access { color: gray; }` rule because it was declared later in the file, which taught me to write more targeted selectors instead of broad tag-based ones.

## Author

- GitHub - [@Agalya141](https://github.com/Agalya141)
- Frontend Mentor - [@Agalya141](https://www.frontendmentor.io/profile/Agalya141)
- LinkedIn - [Agalya M](https://www.linkedin.com/in/agalya6)