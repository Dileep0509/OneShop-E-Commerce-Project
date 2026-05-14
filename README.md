# 🛍️ OneShop — E-Commerce Project

A responsive front-end e-commerce web application built with pure HTML, CSS, and JavaScript. OneShop allows users to browse products, search and filter by category, manage a shopping cart, and authenticate — all without a backend.

🌐 **Live Demo:** [https://dileep0509.github.io/OneShop-E-Commerce-Project/](https://dileep0509.github.io/OneShop-E-Commerce-Project/)

---

## 📄 Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Landing page with welcome message |
| Products | `products.html` | Browse, search, and filter products |
| Cart | `cart.html` | View cart, update quantities, see total |
| Login | `login.html` | User login with localStorage auth |
| Sign Up | `signup.html` | Register a new account |

---

## ✨ Features

- 🔍 **Search & Filter** — Search products by name and filter by category
- 🛒 **Shopping Cart** — Add, remove, and update item quantities
- 💰 **Live Total** — Cart total updates in real time
- 🔢 **Cart Count** — Navbar shows live item count
- 👤 **Authentication** — Sign up and login with form validation
- 💾 **Persistent Cart** — Cart data saved in `localStorage`
- 📱 **Responsive** — Works on mobile, tablet, and desktop

---

## 🗂️ Project Structure

```
OneShop-E-Commerce-Project/
├── index.html        # Home page
├── products.html     # Products listing page
├── cart.html         # Shopping cart page
├── login.html        # Login page
├── signup.html       # Sign up page
├── styles.css        # Global stylesheet
└── README.md         # Project documentation
```

---

## 🛠️ Tech Stack

| Technology | Usage |
|-----------|-------|
| HTML5 | Page structure and layout |
| CSS3 | Styling, Grid, Flexbox, Media Queries |
| JavaScript (ES6+) | DOM manipulation, API calls, cart logic |
| [Fake Store API](https://fakestoreapi.com/) | Product data source |
| localStorage | Cart and user data persistence |

---

## 🚀 Getting Started

### Run Locally

```bash
# Clone the repository
git clone https://github.com/Dileep0509/OneShop-E-Commerce-Project.git

# Navigate into the folder
cd OneShop-E-Commerce-Project

# Open in browser
open index.html
```

> Tip: Use the **Live Server** extension in VS Code for a better development experience.

---

## ⚠️ Limitations

Since this is a frontend-only project:

- User credentials are stored in `localStorage` — not secure for production
- Passwords are stored in plain text — do **not** use real passwords
- Cart resets if browser storage is cleared
- No real payment or order processing

---

## 🔮 Future Improvements

- [ ] Backend integration (Node.js / Firebase)
- [ ] Secure authentication with hashed passwords
- [ ] Product detail page
- [ ] Checkout and order flow
- [ ] Wishlist feature
- [ ] User profile page

---

## 👨‍💻 Author

**Dileep** — [github.com/Dileep0509](https://github.com/Dileep0509)

---

