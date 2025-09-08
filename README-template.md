# Frontend Mentor - NFT preview card component solution

This is a solution to the [NFT preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![](./screenshots/desktop_active_states.png)
![](./screenshots/desktop_design.png)
![](./screenshots/mobile_active_states.png)
![](./screenshots/mobile_design.png)

### Links

- Solution URL: [Add solution URL here](https://github.com/tortiman/nft_preview_card_component)
- Live Site URL: [Add live site URL here](https://tortiman.github.io/nft_preview_card_component/)

## My process

### Built with

- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

Use BEM architectural and I use clamp function to make the responsive design.
To see how you can add code snippets, see below:

```html
<div class="card__details">
  <div class="card__price">
    <img
      src="./images/icon-ethereum.svg"
      alt="ethereum icon"
      class="card__icon"
    />
    <span class="card__value">0.041 ETH</span>
  </div>
  <div class="card__time">
    <img src="./images/icon-clock.svg" alt="clock icon" class="card__icon" />
    <span class="card__left">3 days left</span>
  </div>
</div>
```

```css
.card {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  width: clamp(20.625rem, 75%, 21.875rem); /*20.625rem; */
  min-height: 33.875rem;
  background-color: var(--bgCard);
  border-radius: 20px;
}
```
