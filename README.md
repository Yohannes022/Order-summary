# Frontend Mentor - Order summary card solution

This is my solution to the [Order summary card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/order-summary-component-QlPmajDUj). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Project structure](#project-structure)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Build an order summary card that looks as close to the design as possible. Users should be able to:

- See hover states for interactive elements

### Screenshot

![Screenshot of my order summary card](./screenshot.jpg)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- HTML5
- CSS3
- Flexbox
- A media query for small screens (375px and below)
- [Red Hat Display](https://fonts.google.com/specimen/Red+Hat+Display) from Google Fonts

### Project structure

```text
.
├── images/       # Illustration, background pattern and icons
├── index.html    # Page markup
├── style.css     # Styles and responsive rules
└── README.md
```

### What I learned

**Centering a card on the page with Flexbox**

```css
body {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

**Placing a background pattern behind the content**

```css
.pattern {
  position: absolute;
  inset: 0;
  z-index: -1;
  pointer-events: none;
}
```

**Letting the plan details take up the free space on small screens**

```css
.annual {
  width: auto;
  flex: 1;
}
```

**Clipping the hero image to the card's rounded corners**

```css
.main-container {
  border-radius: 20px;
  overflow: hidden;
}
```

### Continued development

- Add hover and keyboard focus states to the link and buttons
- Use more semantic elements, such as `<main>` and `<h1>`
- Make the card fluid at every width from 320px upwards
- Store the style guide colors in CSS custom properties
- Practise a mobile-first workflow
- Use the mobile background pattern on small screens

### Useful resources

- [MDN: Basic concepts of Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox) - A reference for aligning and spacing items.
- [MDN: Using media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries) - A guide to responsive styles.

### AI collaboration

I used Claude to draft this README from my HTML, CSS and the challenge's style guide.

## Author

- Name - Yohannes Tesfaye
- Frontend Mentor - https://www.frontendmentor.io/profile/Yohannes022
- GitHub - https://github.com/Yohannes022