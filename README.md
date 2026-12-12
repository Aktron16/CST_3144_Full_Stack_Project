# CST 3144 - After-School Courses & Tutoring Web App

A Vue.js (v2) single-page application for browsing, searching, and booking after-school tutoring courses via an Express and MongoDB backend.

## Features

- **Course Catalog**: Loads courses and teachers from the Render backend API and displays descriptions, locations, prices, ratings, and remaining spaces.
- **Backend Search**: Filters courses in real time via the backend `/search` endpoint by title, teacher, location, or description.
- **Sorting**: Sorts courses by title, teacher, location, price, rating, or available inventory in ascending or descending order.
- **Shopping Cart**: Adds or removes course quantities and prevents booking beyond available inventory.
- **Checkout & Order Submission**: Validates customer name and phone number, posts orders to `/collection/orders`, and updates stock via `/collection/products/:_id`.
- **Responsive Layout**: Uses CSS Grid and Flexbox in `css/style.css` to adapt the header, catalog, and two-column checkout view across screen sizes.

## Project Structure

```text
Full_Stack_Project/
├── css/
│   └── style.css    # Stylesheet and responsive layout
├── .gitignore       # Excludes local js/products.js and js/teachers.js
├── index.html       # Vue.js frontend connected to the Render backend
└── README.md        # Project documentation
```

## Getting Started

1. Clone or download the repository.
2. Open `index.html` in any modern browser with an internet connection for Vue.js, Font Awesome, and the backend API (`https://m01042658-cst3144backend.onrender.com`).
