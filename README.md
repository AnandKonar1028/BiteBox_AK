# BiteBox – Food Delivery Website

BiteBox is a front-end food delivery website project built using HTML, CSS and JavaScript. It includes a home page, food menu, shopping cart, about page and contact page.

## Features

- Food menu with category filtering
- Shopping cart with browser local storage
- Light and dark theme
- Menu management using an external MockAPI endpoint
- Food photography and custom icons

## Technologies

- HTML5
- CSS3
- JavaScript
- MockAPI

## Run locally

Clone or download this repository and open `index.html` in your browser. Alternatively, open the folder in VS Code and use Live Server.

## Project structure

```text
BiteBox/
├── index.html
├── menu.html
├── cart.html
├── about.html
├── contact.html
├── css/style.css
├── js/script.js
└── assets/
    ├── icons/
    └── images/
```

## Deployment

The static website can be hosted using GitHub Pages. In the repository settings, select Pages, deploy from a branch, and choose `main` and `/ (root)`.

## API note

The original JavaScript uses an external MockAPI endpoint for menu operations. Its availability and permissions are not guaranteed. Review the endpoint before publishing; do not store private credentials in client-side code. This project is not a production payment or ordering service.
