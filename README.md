# 🌭 HotDog House: Fast-Food Landing Page

A bright, one-page website for a hot dog café called **HotDog House**. 🍔 It has a photo hero, a menu with prices in söm, an "About us" block with stats, a contact form and a footer. The interface text is in **Uzbek**.

It is built with plain **HTML, CSS and a little JavaScript**: no framework, no build step, no backend. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [📷 Photo Credits](#-photo-credits)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🧭 **Sticky top bar** with the logo and links to the Menu, About and Contact sections.
- 🔥 **Full-screen hero** with a big hot dog photo, a slogan and an order button.
- 🍔 **Menu cards** for three hot dogs with photo, name and price: Classic (15 000 söm), Cheese (20 000 söm) and Spicy (18 000 söm). Every **Buyurtma** button confirms the order, and cards grow a little on hover.
- 👨‍🍳 **About block** with a short story and three yellow stat tiles (10k+ orders, 4.9 rating, 24/7 service).
- 📞 **Contact form** (name, phone, message) with the browser's required-field check, next to the address, phone and opening hours. After sending, a pop-up confirms it and the form is cleared.
- 🔗 **Footer** with the brand text, quick links, contacts and social links.
- 📄 **Extra pages:** `menu.html` (a simple price list) and `contact.html` (a standalone form), styled like the home page.
- 📱 **Responsive layout** built on Flexbox with wrapping cards; on phones the header stacks and everything falls into one column.
- 🧷 **Anchor jumps land right:** section titles stay visible below the sticky header.
- 🪶 **Lightweight:** one stylesheet, a tiny script and four local WebP photos (about 220 KB in total).

## 📸 Screenshots

### 🖥️ Home page (1440 px)

| Hero | Menu |
| :---: | :---: |
| ![Hero section](./screenshots/home-hero.webp) | ![Menu section](./screenshots/home-menu.webp) |

| About | Contact and footer |
| :---: | :---: |
| ![About section](./screenshots/home-about.webp) | ![Contact section](./screenshots/home-contact.webp) |

<details>
<summary>📜 Whole home page</summary>

![Home page, top](./screenshots/home-full-1.webp)
![Home page, bottom](./screenshots/home-full-2.webp)

</details>

### 🖱️ Interactions

| Card on hover | Empty form sent | After sending |
| :---: | :---: | :---: |
| ![Menu card on hover](./screenshots/menu-card-hover.webp) | ![Required-field check](./screenshots/contact-validation.webp) | ![Form cleared after sending](./screenshots/contact-sent.webp) |

### 📄 Extra pages

| `menu.html` | `contact.html` |
| :---: | :---: |
| ![Menu page](./screenshots/menu-page.webp) | ![Contact page](./screenshots/contact-page.webp) |

### 📱 Mobile (390 px)

| Home (top) | Home (bottom) | `menu.html` | `contact.html` |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/mobile-home-1.webp" alt="Mobile home, top" width="180"> | <img src="./screenshots/mobile-home-2.webp" alt="Mobile home, bottom" width="180"> | <img src="./screenshots/mobile-menu-page.webp" alt="Mobile menu page" width="180"> | <img src="./screenshots/mobile-contact-page.webp" alt="Mobile contact page" width="180"> |

## 🧭 How to Use

1. 🏠 Open `index.html`: the hero and the menu come first.
2. 🍔 Use the top links to jump to **Menu**, **Biz haqimizda** (About) or **Aloqa** (Contact).
3. 🚀 Press **Buyurtma beriş** in the hero, or **Buyurtma** on any menu card: a pop-up confirms the order (a demo, nothing is sent).
4. 📞 Fill in the contact form and press **Yuboriş**: empty fields are flagged, a filled form shows a "message sent" pop-up and is cleared.

> 📝 This is a front-end demo. Orders and messages are not stored or sent anywhere.

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/html-hotdog-house.git
cd html-hotdog-house
```

### 2️⃣ Open it

Double-click `index.html`, or serve the folder locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## 🗂 Structure

```
html-hotdog-house/
├── index.html     # The landing page: hero, menu, about, contact, footer
├── menu.html      # A simple price list page
├── contact.html   # A standalone contact form page
├── style.css      # All styles (dark theme, yellow accents, Flexbox layout)
├── script.js      # Order and contact-form pop-ups
├── images/        # Hero and menu photos (WebP)
├── screenshots/   # Pictures used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5:** semantic sections and a native form with `required` fields.
- 🎨 **CSS3:** Flexbox, gradients, hover transforms and a sticky header.
- ⚙️ **Vanilla JavaScript:** two small functions for the pop-ups.

## 📷 Photo Credits

All photos are free to use under **CC0**, resized and cropped for this site:

- `hero.webp`, `classic-hotdog.webp`: [WordPress Photo Directory #145395](https://wordpress.org/photos/?post_type=photo&p=145395)
- `spicy-hotdog.webp`: [WordPress Photo Directory #206314](https://wordpress.org/photos/?post_type=photo&p=206314)
- `cheese-hotdog.webp`: [Hot Dog Chinaleño, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hot_Dog_Chinale%C3%B1o.jpg)

## 🤝 Contributing

Contributions are welcome! 💡 A few ideas:

- 🛒 a small cart that adds menu items and shows a total in söm;
- 📲 sending the contact form to a Telegram bot;
- 🌐 a Russian and English language switch.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit, push and open a pull request.

## 📄 License

[MIT](LICENSE) © 2026 Iqbolshoh Ilhomjonov.

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
