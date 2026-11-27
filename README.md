# 🛒 TULOGO E-Commerce — Frontend

Frontend for **TULOGO**, a full-stack e-commerce store. Users can browse products by category, sign up or log in (including Google Sign-In), manage a shopping cart and check out.

**Live demo:** [tulogo-ecommerce.netlify.app](https://tulogo-ecommerce.netlify.app/)  
**Backend repo:** [ts-backend-ecommerce](https://github.com/amontalvof/ts-backend-ecommerce) (Node.js + Express + MySQL)

## Tech stack

- TypeScript
- React
- Redux + Redux Thunk
- React Query
- React Router DOM v5
- Formik + Yup
- Styled Components + Bootstrap
- Deployed on Netlify

## Features

- Product catalog with categories, subcategories, sliders and banners
- Authentication with JWT and Google Sign-In
- reCAPTCHA protection on forms
- Shopping cart and checkout form with credit card validation
- Lazy-loaded routes, toasts and loading states

## Project structure

```
src
├── components   # Reusable UI components
├── context
├── helpers      # Fetch wrapper and utilities
├── hooks        # Custom hooks
├── interfaces   # TypeScript types
├── layout
├── pages
├── redux        # Store, actions and reducers
└── router
```

## Getting started

### Environment variables

Create a `.env` file in the project root:

```bash
REACT_APP_API_URL=http://localhost:8080
REACT_APP_GOOGLE_CLIENT_ID=your_google_client_id
REACT_APP_RECAPTCHA_KEY=your_recaptcha_site_key
```

### Run

```bash
npm install
npm start
```

## Author

**Andy Montalvo** — [Portfolio](https://andymontalvowd-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/andy-montalvo-6a9a37148) · [GitHub](https://github.com/amontalvof)
