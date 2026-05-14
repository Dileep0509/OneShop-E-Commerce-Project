# 🛍️ OneShop — E-Commerce Project

A responsive front-end e-commerce web application built with pure HTML, CSS, and JavaScript. OneShop allows users to browse products, search and filter by category, manage a shopping cart, and authenticate — all without a backend.

🌐 **Live Demo:** [https://dileep0509.github.io/OneShop-E-Commerce-Project/](https://dileep0509.github.io/OneShop-E-Commerce-Project/)

---

## 📄 Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Attractive landing page with hero, categories, and features |
| Products | `products.html` | Browse, search, and filter products (login required) |
| Cart | `cart.html` | View cart, update quantities, see total (login required) |
| Login | `login.html` | User login |
| Sign Up | `signup.html` | Register a new account |

---

## ✨ Features

- 🔒 **Authentication Guards** — Products and Cart pages are protected; only logged-in users can access them
- 🚪 **Logout** — Navbar shows Logout button when logged in, Login/Sign Up when logged out
- 🔍 **Search & Filter** — Search products by name and filter by category
- 🛒 **Shopping Cart** — Add, remove, and update item quantities
- 💰 **Live Total** — Cart total updates in real time
- 🔢 **Cart Count** — Navbar shows live item count
- 💾 **Persistent Cart** — Cart data saved in `localStorage`
- 📱 **Responsive Design** — Works on mobile, tablet, and desktop

---

## 🏠 Home Page Sections

- **Hero** — Full-screen banner with headline, CTA buttons, and stats
- **Marquee Strip** — Scrolling announcement bar
- **Shop By Category** — Men's, Women's, Jewellery, Electronics
- **Why OneShop** — Fast Delivery, Secure Payments, Easy Returns, Best Prices
- **Footer** — Project credits

---

## 🗂️ Project Structure

```
OneShop-E-Commerce-Project/
├── index.html        # Home page
├── products.html     # Products listing page (protected)
├── cart.html         # Shopping cart page (protected)
├── login.html        # Login page
├── signup.html       # Sign up page
├── styles.css        # Global stylesheet
└── README.md         # Project documentation
```

---

## 🔒 How Authentication Works

This project uses `localStorage` for a simple auth flow:

1. User registers on the **Sign Up** page → credentials saved to `localStorage`
2. User logs in on the **Login** page → `isLoggedIn: true` saved to `localStorage`
3. **Products** and **Cart** pages check for `isLoggedIn` on load → redirect to Login if not set
4. **Logout** clears `isLoggedIn` and cart data, redirects to Login

---

## 🛠️ Tech Stack

| Technology | Usage |
|-----------|-------|
| HTML5 | Page structure and layout |
| CSS3 | Styling, Grid, Flexbox, Media Queries |
| JavaScript (ES6+) | DOM manipulation, API calls, auth, cart logic |
| [Fake Store API](https://fakestoreapi.com/) | Product data source |
| localStorage | Cart and user data persistence |
| Google Fonts | Playfair Display & DM Sans (home page) |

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
- Only one user account can be stored at a time
- Cart resets on logout or if browser storage is cleared
- No real payment or order processing

---

## 🔮 Future Improvements

- [ ] Backend integration (Node.js / Firebase)
- [ ] Secure authentication with hashed passwords
- [ ] Support multiple user accounts
- [ ] Product detail page
- [ ] Checkout and order flow
- [ ] Wishlist feature
- [ ] User profile page

---

## 👨‍💻 Author

**Dileep** — [github.com/Dileep0509](https://github.com/Dileep0509)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
