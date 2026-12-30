# SuLoria Online Store — Premium Sri Lankan E-Commerce Platform

**Tagline:** *Shop Smart. Live Better.*  
**Primary Market:** Sri Lanka (LKR / Islandwide Cash on Delivery & Bank Transfer)  
**WhatsApp Concierge:** `+94 78 489 8454`

---

## Architecture & Technology Stack

- **Frontend:** Semantic HTML5, CSS3 (Grid & Flexbox, Glassmorphism, Motion Design, `prefers-reduced-motion` support), Vanilla ES6+ JavaScript, Intersection Observer API, GSAP entrance animations.
- **Backend:** Node.js + Express.js REST API, Helmet security headers, `express-rate-limit`, JWT HTTP-only cookies, `bcryptjs` password hashing, `multer` secure image uploads.
- **Database:** MySQL 8+ (`database/schema.sql`, `mysql2/promise` connection pool) with a built-in `sqlite` (`node:sqlite`) local fallback driver for zero-configuration local evaluation.

---

## Project Structure

```
suloria-online-store/
├── index.html, shop.html, product.html, cart.html, checkout.html
├── about.html, contact.html, login.html, register.html, account.html, wishlist.html
├── privacy.html, terms.html, robots.txt
├── admin/                  # Role-protected executive dashboard
│   ├── index.html          # KPIs, Daily & Monthly sales reports, Low-stock alerts
│   ├── products.html       # Product & Category CRUD + Multi-image upload
│   ├── orders.html         # Order processing & status updates
│   ├── customers.html      # Customer directory & order history
│   └── settings.html       # Logo, Banners, Announcement bar & Shipping config
├── css/                    # style.css, animations.css, responsive.css, admin.css
├── js/                     # main.js, cart.js, wishlist.js, products.js, checkout.js, admin.js
├── assets/                 # logo/, images/, uploads/
├── server/                 # server.js, config/, controllers/, middleware/, routes/, utils/
└── database/               # schema.sql, init.js, seed.js
```

---

## Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment
Copy `.env.example` to `.env` and update your MySQL credentials and `JWT_SECRET`:

```env
DB_CLIENT=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=suloria_store
JWT_SECRET=your_long_random_secret_key
```

*(For local testing without a running MySQL server, set `DB_CLIENT=sqlite` or `AUTO_SQLITE_FALLBACK=true`.)*

### 3. Initialize & Seed Database
- **MySQL:** Run `npm run db:seed` (creates `suloria_store` schema from `database/schema.sql` and seeds demo catalog).
- **Or manually in MySQL:** Import `database/schema.sql` then run `node database/seed.js`.

### 4. Start the Server
```bash
npm start
# or for development auto-reload:
npm run dev
```

Visit:
- Storefront: `http://localhost:4000`
- Admin Dashboard: `http://localhost:4000/admin/index.html`

---

## Development Seed Accounts & Demo Data

Sample products created by `database/seed.js` are flagged `is_demo = 1` (and badged `Demo Sample` in the Admin Products view) so you can clearly distinguish them from real inventory added via the dashboard.

- **Default Admin Account:** `admin@suloria.lk` / `Admin@SuLoria2026` *(change immediately in production)*
- **Sample Customer Account:** `kasun@suloria.lk` / `Customer@123`
- **Sample Promo Codes:** `SULORIA10` (10% off orders over Rs. 5,000), `WELCOME500` (Rs. 500 off orders over Rs. 3,000)

---

## Payment Gateway Integration Architecture

`POST /api/orders` supports:
1. `cod` — Cash on Delivery
2. `bank_transfer` — Direct Sri Lankan Bank Transfer with reference instructions
3. `online_gateway` — Architecture slot prepared in `orders.payment_method` and `.env.example` (`PAYMENT_GATEWAY_PROVIDER`, `PAYMENT_MERCHANT_ID`, `PAYMENT_MERCHANT_SECRET`) for PayHere or Stripe integration.
