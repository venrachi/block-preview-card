# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: <!-- TODO: paste the URL Frontend Mentor gives you after submitting -->
- Live Site URL: <!-- TODO: your GitHub Pages / Netlify / Vercel URL -->

## My process

### Built with

- Semantic HTML5
- CSS custom properties
- Flexbox
- Google Fonts

### What I learned

- Flex-direction: column swaps the axes — justify-content and align-items trade jobs.
- Unitless line-height: Using percentages resolve once and inherit as pixels; unitless inherits as a ratio.
- Box-shadow takes up no layout space.
- Design numbers are outputs, not inputs. The 327px on mobile-design card width is what's left over from a 384px max-width and a 24px gutter on each side. 
- Block elements fill their container — that's why the yellow tag stretched at first, and using fit-content fixed it.

### Continued development

- Media queries and mobile-first
- A consistent unit strategy
- Naming design tokens by role, not value
- Self-hosting fonts with @font-face


### Useful resources

- [MDN: line-height](https://developer.mozilla.org/en-US/docs/Web/CSS/line-height) - Explains why unitless values behave differently from percentages when inherited. 
- [CSS-Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - The visual diagrams for how flex-direction swaps justify-content and align-items.

## Author

- Frontend Mentor - [@venrachi](https://www.frontendmentor.io/profile/venrachi)
