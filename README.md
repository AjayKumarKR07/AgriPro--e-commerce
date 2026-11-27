# 🌾 AgriPro — Agricultural E-Commerce & Farmer Advisory Platform

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](https://github.com/AjayKumarKR07/AgriPro--e-commerce/pulls)

> **AgriPro** is a modern, responsive e-commerce web application inspired by platforms like **BigHaat** and **FarmConnect**. Designed specifically for the agricultural community, it connects farmers, agricultural vendors, and buyers directly to high-quality seeds, crop protection, fertilizers, and farming equipment with transparent pricing, instant expert advisory, and seamless order management.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
  - [🛒 Product Catalog & Discovery](#-product-catalog--discovery)
  - [🔐 Phone OTP & Account Management](#-phone-otp--account-management)
  - [🛍️ Shopping Cart & Multi-Payment Checkout](#️-shopping-cart--multi-payment-checkout)
  - [👨‍🌾 Farmer Profile & Farming Preferences](#-farmer-profile--farming-preferences)
  - [🌱 Ask an Expert (Agricultural Advisory)](#-ask-an-expert-agricultural-advisory)
  - [🔔 Interactive Notification Toast System](#-interactive-notification-toast-system)
- [Tech Stack](#-tech-stack)
- [Project Architecture & Directory Structure](#-project-architecture--directory-structure)
- [Getting Started & Installation](#-getting-started--installation)
  - [Prerequisites](#prerequisites)
  - [Option 1: VS Code Live Server (Recommended)](#option-1-vs-code-live-server-recommended)
  - [Option 2: Python HTTP Server](#option-2-python-http-server)
  - [Option 3: Node.js Serve](#option-3-nodejs-serve)
  - [Option 4: Direct Browser Launch](#option-4-direct-browser-launch)
- [Application Flow & Usage](#-application-flow--usage)
- [Data Storage & Client State](#-data-storage--client-state)
- [Roadmap & Future Enhancements](#-roadmap--future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)
- [Author & Acknowledgements](#-author--acknowledgements)

---

## 📖 Overview

Access to reliable agricultural inputs (authentic seeds, proper fertilizers, organic bio-pesticides, and ergonomic tools) is vital for maximizing crop yields and farmer profitability. **AgriPro** eliminates intermediaries and provides:

1. **Direct Access to Quality Inputs**: A catalog curated with verified products, detailed specifications, pricing in Indian Rupees (`₹`), and ratings.
2. **Farmer-Centric UX**: Simple, fast Single-Page Application (SPA) architecture with zero complex build dependencies.
3. **Integrated Advisory Support**: In addition to commerce, farmers can submit inquiries directly to agronomists and crop specialists.

---

## ✨ Key Features

### 🛒 Product Catalog & Discovery
- **Comprehensive Agricultural Categories**:
  - 🌱 **Seeds**: High-yield hybrid tomato, basmati rice, wheat, and vegetable seeds.
  - 🧪 **Fertilizers**: Organic compost, vermicompost, NPK formulas, urea, and micronutrients.
  - 🛡️ **Crop Protection**: Bio-pesticides, neem oil spray, fungicides, and disease management products.
  - 🚜 **Tools & Equipment**: Knapsack sprayers, garden rakes, hand trowels, pruning shears, and safety gear.
- **Dynamic Filtering**: Switch seamlessly between categories with instant DOM updates.
- **Debounced Live Search**: Instant search bar with 300ms debounce for high-performance product discovery.
- **Interactive Product Modal**: Click on any product card to view detailed specifications, stock status, ratings, and quantity controls.

### 🔐 Phone OTP & Account Management
- **Phone-Based Authentication**: Simulated 6-digit OTP verification mimicking real Indian agri-commerce authentication workflows.
- **User Registration**: Simple sign-up capturing name, 10-digit phone number, email, delivery address, and secure password.
- **Auto-Login & Session Persistence**: Retains user sessions across browser reloads via `localStorage`.
- **Dynamic Navigation Bar**: Context-aware navigation toggling between Login/Register and user profile avatar with one-click logout.

### 🛍️ Shopping Cart & Multi-Payment Checkout
- **Real-Time Cart Drawer**:
  - Increment / decrement item quantities.
  - Remove individual products or clear entire cart.
  - Automatic calculation of subtotal, delivery charges, and final order total.
- **Streamlined Checkout Flow**:
  - Shipping address pre-filled from user profile with options to update delivery destination.
  - Delivery instructions and special farm notes.
- **Multiple Payment Options**:
  - 💵 **Cash on Delivery (COD)**
  - 📱 **UPI / Net Banking** (PhonePe, Google Pay, BHIM)
  - 💳 **Credit / Debit Cards** (Visa, MasterCard, RuPay)
- **Order Confirmation Page**: Detailed order success screen displaying unique Order ID, estimated delivery dates, and order summary.

### 👨‍🌾 Farmer Profile & Farming Preferences
- **Profile Dashboard**: View personal contact details, recent orders, and query history.
- **Editable Farming Preferences**:
  - **Primary Crops**: Cereals, Pulses, Vegetables, Fruits, Spices, Commercial Crops.
  - **Farm Size**: Track acreage (acres / hectares).
  - **Farming Practice**: Organic, Conventional, or Integrated/Mixed Farming.
- **Password Security**: In-app password update dialog with confirmation checks.

### 🌱 Ask an Expert (Agricultural Advisory)
- Farmers can submit queries regarding pest outbreaks, soil nutrient deficiencies, irrigation advice, or seasonal recommendations.
- Submissions are logged to the farmer's profile for future tracking.

### 🔔 Interactive Notification Toast System
- Non-blocking, animated toast alerts (Success, Warning, Error, Info) that inform users of cart updates, authentication events, and form validation status.

---

## 🛠️ Tech Stack

| Technology | Role | Description |
| :--- | :--- | :--- |
| **HTML5** | Markup | Semantic markup, modal structures, and accessible UI forms |
| **CSS3** | Styling | Responsive layout using CSS Grid, Flexbox, custom CSS variables, and fluid typography |
| **Vanilla JavaScript (ES6+)** | Logic | Modular architecture for routing, cart state, search debouncing, and DOM rendering |
| **Font Awesome 6.4** | Icons | Vector icons for agricultural symbols, cart, ratings, and navigation |
| **Web Storage API (`localStorage`)** | Storage | Persistent client-side database for users, sessions, cart items, orders, and inquiries |

---

## 📂 Project Architecture & Directory Structure

```
AgriPro--e-commerce/
├── AgriPro/
│   ├── .vscode/
│   │   └── settings.json             # Workspace editor settings
│   ├── project/
│   │   ├── css/
│   │   │   ├── style.css             # Main stylesheet, variables, components & modals
│   │   │   └── responsive.css        # Responsive breakpoints for tablets and smartphones
│   │   ├── data/
│   │   │   └── products.js           # Agricultural products catalog & mock dataset
│   │   ├── js/
│   │   │   ├── app.js                # App lifecycle, SPA navigation & event orchestration
│   │   │   ├── auth.js               # Phone OTP generation/validation & registration
│   │   │   ├── cart.js               # Cart state, item math, checkout & order placement
│   │   │   ├── products.js           # Product rendering, category filters & debounced search
│   │   │   ├── profile.js            # Farmer profile, preference forms & advisory history
│   │   │   ├── utils.js              # Currency formatters, star rating, toasts & validation
│   │   │   └── otp-service.js        # (Optional) OTP helper utility
│   │   └── index.html                # Single-Page Application container & UI layout
│   └── .hintrc                       # Webhint linter configuration
└── README.md                         # Project documentation
```

---

## 🚀 Getting Started & Installation

AgriPro is built purely with web standards (HTML5, CSS3, JavaScript) and requires **no external npm package installation, bundler compilation, or database configuration** to test and run.

### Prerequisites
- Any modern web browser (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari).
- A code editor (e.g., [Visual Studio Code](https://code.visualstudio.com/)) or a local HTTP utility.

---

### Option 1: VS Code Live Server (Recommended)
1. Clone the repository:
   ```bash
   git clone https://github.com/AjayKumarKR07/AgriPro--e-commerce.git
   cd AgriPro--e-commerce
   ```
2. Open the project in VS Code:
   ```bash
   code .
   ```
3. Install the **Live Server** extension (`ritwickdey.liveserver`) if not already installed.
4. Right-click on `AgriPro/project/index.html` and select **"Open with Live Server"**.
5. The application will launch at `http://127.0.0.1:5500/AgriPro/project/index.html`.

---

### Option 2: Python HTTP Server
If you have Python installed, launch a local web server:

```bash
# Navigate to the project directory
cd AgriPro/project

# For Python 3
python -m http.server 8000
```
Open your browser and navigate to `http://localhost:8000`.

---

### Option 3: Node.js Serve
If you prefer Node.js:

```bash
# Navigate to the project directory
cd AgriPro/project

# Run directly with npx
npx serve .
```

---

### Option 4: Direct Browser Launch
You can also open the application directly by double-clicking `AgriPro/project/index.html` or dragging it into your web browser.

---

## 🔄 Application Flow & Usage

```mermaid
flowchart TD
    A[Visitor Lands on Homepage] --> B{Explore Options}
    B -->|Browse / Search| C[Products Catalog]
    B -->|Ask Question| D[Expert Advisory Form]
    B -->|Sign In / Sign Up| E[Phone OTP Login or Register]

    C --> F[View Product Details Modal]
    F --> G[Add to Shopping Cart]

    G --> H[Open Cart Drawer]
    H --> I[Proceed to Checkout]
    
    I --> J{User Logged In?}
    J -->|No| E
    J -->|Yes| K[Select Payment Method & Review Address]
    
    K --> L[Place Order]
    L --> M[Order Confirmation & Invoice Summary]
    
    E --> N[Farmer Profile Dashboard]
    N --> O[View Orders & Advisory History]
    N --> P[Update Farm Preferences]
```

### Quick Walkthrough
1. **Browse Products**: Navigate to the **Products** section or use the home page category pills. Filter by *Seeds*, *Fertilizers*, *Protection*, or *Tools*.
2. **Search Items**: Type in the search input (e.g., "Tomato", "Fertilizer", "Neem") to see instant filtered results.
3. **Cart Management**: Add products to cart. Adjust quantities directly in the Cart page.
4. **Login / Register**:
   - Click **Create Account** to register a test user with your name, phone number, and address.
   - Or click **Login**, enter your registered 10-digit phone number, click **Send OTP**, and view the simulated OTP in the browser console / alert. Enter the 6-digit code to log in.
5. **Checkout**: Select your payment method (COD, UPI, or Card), verify your delivery address, and click **Place Order**.
6. **Farmer Profile**: Visit **Profile** to view your newly generated order, customize your farm size and crops, or change your password.

---

## 💾 Data Storage & Client State

AgriPro maintains client state in the browser's `localStorage` across the following keys:

| Storage Key | Data Structure | Purpose |
| :--- | :--- | :--- |
| `currentUser` | Object `{ name, phone, email }` | Active logged-in user session |
| `users` | Array of User Objects | Registered user database with profiles & addresses |
| `cart` | Array of Cart Items `{ id, quantity }` | Items currently added to the shopping basket |
| `orders` | Array of Order Objects | Historical orders placed with status and items |
| `questions` | Array of Question Objects | Inquiries submitted to the agricultural expert portal |
| `farmingPreferences` | Object `{ primaryCrops, farmSize, farmingType }` | Customized farming parameters per user |

---

## 🗺️ Roadmap & Future Enhancements

- [ ] **Backend Integration**: Build a robust RESTful API with Node.js/Express.js or Python FastAPI.
- [ ] **Database Migration**: Persist user accounts and orders using MongoDB or PostgreSQL.
- [ ] **Live SMS & WhatsApp OTP Gateway**: Integration with Twilio or Fast2SMS for genuine OTP verification.
- [ ] **Payment Gateways**: Live checkout integration with Razorpay, Stripe, and Cashfree.
- [ ] **AI Plant Disease Doctor**: Integrate camera photo upload with a machine learning model to detect crop diseases and suggest treatments.
- [ ] **Multi-Lingual Support**: Add localization for regional Indian languages (Hindi, Kannada, Telugu, Tamil, Marathi, Punjabi).
- [ ] **Live Mandi Prices & Weather API**: Integrate APMC daily crop prices and hyper-local weather alerts.

---

## 🤝 Contributing

Contributions make the open-source community a place to learn, inspire, and create! Any contributions to improve AgriPro are **greatly appreciated**.

1. **Fork the Project**
2. **Create your Feature Branch** (`git checkout -b feature/AmazingFeature`)
3. **Commit your Changes** (`git commit -m 'Add some AmazingFeature'`)
4. **Push to the Branch** (`git push origin feature/AmazingFeature`)
5. **Open a Pull Request**

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

## 👨‍💻 Author & Acknowledgements

- **Developer**: [Ajay Kumar](https://github.com/AjayKumarKR07)
- **Repository**: [AgriPro — E-Commerce](https://github.com/AjayKumarKR07/AgriPro--e-commerce)
- **Inspiration**: Agricultural platforms like **BigHaat**, **KisanKraft**, and **AgroStar** working to empower farming communities.

---
*Empowering agriculture through technology and transparency.* 🌾🚜
