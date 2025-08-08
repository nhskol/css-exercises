## Overview

This project contains a set of HTML/CSS exercises with a few JavaScript-driven UI behaviors. This document describes the public surface (HTML structure, CSS class APIs, and JavaScript functions/event wiring) for the interactive components so you can reuse or adapt them.

- **Scope**: Plain browser JavaScript (no build tools), HTML, and CSS.
- **Audience**: Learners and contributors who want to understand and reuse the small components provided in the exercises.

## Conventions

- **Class-based state**: Visibility and interaction are driven by toggling CSS classes.
- **No modules**: Scripts are included directly via `<script src="...">` and run in the browser’s global scope.
- **Accessibility**: Examples focus on visual behavior. If you reuse in production, add appropriate ARIA roles, keyboard handling, and focus management.

---

## Pop-up Modal

Location: `advanced-html-css/animation/02-pop-up`

### Public surface

- **HTML structure** (required):
  - `.backdrop`: Full-screen overlay behind the modal.
  - `.popup-modal`: Centered modal container.
  - `#trigger-modal`: Button that opens the modal.
  - `#close-modal`: Button inside the modal that closes it.
- **CSS state classes**:
  - `.popup-modal.show`: Makes the modal visible and interactive.
  - `.backdrop.show`: Fades in the backdrop.
- **JavaScript behavior**:
  - `toggleModal()`: Toggles the `.show` class on both `.popup-modal` and `.backdrop`.
  - Event wiring:
    - `#trigger-modal` click → `toggleModal()`
    - `#close-modal` click → `toggleModal()`

### Minimal HTML

```html
<div class="backdrop"></div>
<div class="popup-modal">
  <h1>Look at me!</h1>
  <p>I'm a pop up dialog!</p>
  <button id="close-modal">Close Modal</button>
</div>
<div class="button-container">
  <button id="trigger-modal">Open Modal</button>
</div>
```

### Minimal CSS

```css
.popup-modal { pointer-events: none; opacity: 0; /* positioning omitted */ }
.backdrop { pointer-events: none; opacity: 0; }
.popup-modal.show { pointer-events: all; opacity: 1; }
.backdrop.show { opacity: 0.3; }
```

### Minimal JS

```js
const openButton = document.getElementById('trigger-modal');
const closeButton = document.getElementById('close-modal');

function toggleModal() {
  const modalDiv = document.querySelector('.popup-modal');
  const backdrop = document.querySelector('.backdrop');
  modalDiv.classList.toggle('show');
  backdrop.classList.toggle('show');
}

openButton.addEventListener('click', toggleModal);
closeButton.addEventListener('click', toggleModal);
```

### Usage instructions

1. Include the HTML structure above on your page.
2. Add the CSS rules (you can copy from `advanced-html-css/animation/02-pop-up/style.css`).
3. Include the JS snippet (or `script.js`) at the end of `<body>`.
4. Customize modal content within `.popup-modal`; keep the IDs for the open/close buttons unless you update the JS selectors.

### Customization tips

- Replace `#trigger-modal`/`#close-modal` with your own selectors and update the query selectors accordingly.
- Adjust the backdrop opacity by changing `.backdrop.show { opacity: ... }`.
- Add a close-on-backdrop-click by attaching `click` to `.backdrop` and calling `toggleModal()`.

---

## Dropdown Menu

Location: `advanced-html-css/animation/03-dropdown-menu`

### Public surface

- **HTML structure** (required):
  - `.dropdown-container`: Wrapping element for the menu.
  - `.menu-title`: Click target to toggle the menu.
  - `.dropdown-menu`: The collapsible list of items.
- **CSS state class**:
  - `.visible`: Applied to `.dropdown-menu` to show it.
- **JavaScript behavior**:
  - Clicking `.menu-title` toggles `.visible` on `.dropdown-menu` (only when the title itself is clicked, not its children).
  - Clicking anywhere outside `.dropdown-container` removes `.visible` to close the menu.

### Minimal HTML

```html
<div class="dropdown-container">
  <div class="menu-title">MENU</div>
  <ul class="dropdown-menu">
    <li>ITEM 1</li>
    <li>ITEM 2</li>
    <li>ITEM 3</li>
  </ul>
</div>
```

### Minimal CSS

```css
.dropdown-menu { display: none; }
.visible { display: block; }
```

### Minimal JS

```js
const dropdownContainer = document.querySelector('.dropdown-container');
const menuTitle = document.querySelector('.menu-title');
const dropdownMenu = document.querySelector('.dropdown-menu');

menuTitle.addEventListener('click', (event) => {
  if (event.target === event.currentTarget) {
    dropdownMenu.classList.toggle('visible');
  }
});

window.addEventListener('click', (event) => {
  if (!dropdownContainer.contains(event.target)) {
    dropdownMenu.classList.remove('visible');
  }
});
```

### Usage instructions

1. Include the HTML structure above on your page.
2. Add the CSS rules (you can copy from `advanced-html-css/animation/03-dropdown-menu/style.css`).
3. Include the JS snippet (or `script.js`) at the end of `<body>`.
4. Populate the `ul.dropdown-menu` with your items; style as needed.

### Customization tips

- Change the show/hide mechanism (e.g., opacity + transform) by replacing the `.visible` rules.
- For keyboard accessibility, handle `keydown` on `.menu-title` for `Enter`/`Space` and manage focus within the menu list.

---

## Configuration Files (Non-API)

- `.eslintrc.js`: ESLint configuration used for linting in a browser environment. This is not part of the runtime API.

---

## Examples index

- Pop-up Modal example files:
  - HTML: `advanced-html-css/animation/02-pop-up/index.html`
  - CSS: `advanced-html-css/animation/02-pop-up/style.css`
  - JS: `advanced-html-css/animation/02-pop-up/script.js`
- Dropdown Menu example files:
  - HTML: `advanced-html-css/animation/03-dropdown-menu/index.html`
  - CSS: `advanced-html-css/animation/03-dropdown-menu/style.css`
  - JS: `advanced-html-css/animation/03-dropdown-menu/script.js`