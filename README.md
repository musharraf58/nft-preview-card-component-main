# NFT Preview Card Component - Main Solution

This is a solution to the [NFT preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of Contents

- [Overview](#overview)
  - [The Challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My Process](#my-process)
  - [Built With](#built-with)
  - [What I Learned](#what-i-learned)
  - [Continued Development](#continued-development)
- [Author](#author)

## Overview

### The Challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements (NFT title, Creator name, and Image overlay)

### Screenshot

![NFT Preview Card Design](./preview.jpg)

### Links

- Solution URL: [Add your solution URL here](https://your-solution-url.com)
- Live Site URL: [Add your live site URL here](https://your-live-site-url.com)

## My Process

### Built With

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I Learned

This project was a great way to practice handling image overlays and hover states. One specific challenge was getting the cyan overlay to appear smoothly over the main image when hovered.

Here is the CSS snippet for the overlay effect:

```css
.image-container {
    position: relative;
    border-radius: 8px;
    overflow: hidden;
}

.overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: hsla(178, 100%, 50%, 0.5);
    opacity: 0;
    transition: opacity 0.3s ease;
    display: flex;
    justify-content: center;
    align-items: center;
}

.image-container:hover .overlay {
    opacity: 1;
}
```

This ensures the overlay sits perfectly on top of the image and fades in nicely.

### Continued Development

In future projects, I aim to focus more on:
- Accessibility best practices (ARIA labels, etc.)
- Using CSS Grid for more complex layouts
- Improving responsive design techniques

## Author

- Website - [Musharraf58](https://github.com/musharraf58)
- Frontend Mentor - [@musharraf58](https://www.frontendmentor.io/profile/musharraf58)
