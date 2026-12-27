# Eterna - Elegant Jewelry E-Commerce Platform 💎

Eterna is an elegant jewelry e-commerce platform designed to provide a seamless online shopping experience. The front end is built with React and TypeScript. Firebase handles sign-in, and products and categories come from a separate Express API, [`eterna-api`](https://github.com/dantvi/eterna-api), which stores its data in Firestore.

This is an earlier project from 2025. There is no live demo right now.

## Table of contents

- [Eterna - Elegant Jewelry E-Commerce Platform 💎](#eterna---elegant-jewelry-e-commerce-platform-)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [Screenshot](#screenshot)
    - [Links](#links)
    - [Built with](#built-with)
      - [Frontend](#frontend)
      - [Backend](#backend)
      - [Other Tools](#other-tools)
    - [How It Works](#how-it-works)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Setup Instructions](#setup-instructions)
    - [Useful resources](#useful-resources)
  - [Author](#author)
  - [Acknowledgments](#acknowledgments)

## Overview

Eterna allows users to:
- Browse and filter luxury jewelry collections including rings, necklaces, earrings, bracelets, and brooches.
- Authenticate and manage their accounts using Firebase authentication.
- Add items to a shopping cart for a streamlined shopping experience.
- Explore categories via a responsive and visually engaging interface.

### Screenshot

![](./screenshot.png)

### Links

- Frontend: [GitHub Repository](https://github.com/dantvi/eterna)
- Backend: [GitHub Repository](https://github.com/dantvi/eterna-api)

### Built with

#### Frontend
- React & TypeScript – For a modular and scalable UI.
- SCSS – For responsive and maintainable styling.
- React Router – For seamless navigation.
- Vite – For fast and efficient development.

#### Backend
- Firebase Authentication – For secure user sign-in/sign-up.
- Node.js, Express & Firestore – Product and category data, in the separate `eterna-api` repository.

#### Other Tools
- Cloudinary (planned) – For optimized product image storage.
- PostgreSQL (future update) – For advanced product management and user data.

### How It Works

- Shopping Experience
  - Users can browse and explore various jewelry categories.
- Authentication
  - Users can sign in with an email & password or Google Sign-In.
  - Upon authentication, their email is displayed in the navigation.
- Shopping Cart
  - Users can add and remove products from their cart.
  - The cart icon dynamically updates with the number of selected items.

### What I learned

This project allowed me to:
- Enhance my skills in React & TypeScript for type-safe, maintainable code.
- Work with Firebase Authentication for a modern user authentication system.
- Implement a shopping cart system with React state management.
- Optimize styling with SCSS for a polished UI.

### Continued development

Future updates will include:
- Moving product data from Firestore to PostgreSQL.
- Adding a payment gateway for real transactions.
- Optimizing images with Cloudinary for faster loading.
- Implementing user order history and wishlists.

### Setup Instructions

1. Clone the repository: 
```bash
git clone https://github.com/dantvi/eterna.git
cd eterna
```
2. Install dependencies:
```bash
npm install
```
3. Start the development server: 
```bash
npm run dev
```

The project will now run on localhost:5173 (Vite default port). Sign-in needs your own Firebase settings in `.env` (the `VITE_FIREBASE_*` variables in `src/utils/firebase.utils.ts`), and products need `eterna-api` running on port 3000.

### Useful resources

- [React Docs: Quick Start](https://react.dev/learn) - Learn React fundamentals.
- [Firebase Docs](https://firebase.google.com/docs) - Developer documentation for Firebase. 
- [SCSS Guide](https://sass-lang.com/guide/) - Advanced styling techniques.
- [Vite Documentation](https://v3.vitejs.dev/guide/) - Faster build tool for React apps.

## Author

- GitHub - [@dantvi](https://github.com/dantvi)
- LinkedIn - [@danielanderssonsteiger](https://www.linkedin.com/in/danielanderssonsteiger/)

## Acknowledgments

A big thanks to the developer community for their valuable resources. Platforms like MDN Web Docs, Stack Overflow, and various open-source contributors have provided essential guidance throughout the project.