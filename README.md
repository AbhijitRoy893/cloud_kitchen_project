![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)
![Python](https://img.shields.io/badge/Python-3.9+-green)
![Streamlit](https://img.shields.io/badge/Streamlit-1.35-red)
# 🍔 Cloud Kitchen & Food Delivery Management System (MySQL Edition)

A full SQL project modeled on real-world platforms like **Swiggy, Zomato, and EatClub** —
featuring a normalized relational schema, database-driven business logic, reporting views,
and an interactive Streamlit dashboard front-end. Converted from an original SQLite
implementation to run on **MySQL**.

---

## 📑 Table of Contents

- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [How to Run](#how-to-run)
- [Data Model](#data-model-11-tables)
- [Business Logic: Trigger](#trigger-order-delivered--increase-restaurant-rating)
- [Reporting Views](#views-reporting-layer)
- [Dashboard Screenshots](#-dashboard-screenshots)
- [Tech Stack](#tech-stack)
- [SQLite → MySQL Migration Notes](#what-changed-from-the-sqlite-version)

---

## Project structure

```
cloud_kitchen_project/
├── database/
│   ├── schema.sql          -> Tables, triggers, views (MySQL DDL — run this first)
│   ├── db_config.py         -> Shared MySQL connection config (env-driven)
│   └── seed_data.py         -> Truncates + fills the DB with sample data
├── app/
│   └── app.py                -> Streamlit dashboard (front-end)
├── screenshots/
│   └──Dashboard preview images
├── requirements.txt
├── .env.example
└── README.md
```

## Prerequisites

- MySQL Server **8.0.16+** (needed for `CHECK` constraint enforcement)
- Python 3.9+

## How to Run

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Configure DB credentials
cp .env.example .env
# then edit .env with your MySQL host/user/password

# 3. Create the database, tables, triggers & views
mysql -u <user> -p < database/schema.sql

# 4. Seed it with sample data (60 customers, 15 restaurants, 220 orders, etc.)
python database/seed_data.py

# 5. Launch the dashboard
streamlit run app/app.py
```

> `seed_data.py` truncates existing rows and reseeds every time you run it — handy for
> resetting the "⚡ Trigger Demo" page once every delivery has been marked `Delivered`.

## Data Model (11 tables)

| Table | Purpose |
|---|---|
| `Restaurants` | Partner restaurants / cloud kitchens |
| `Menus` | Menu items per restaurant |
| `Customers` | End users placing orders |
| `Drivers` | Delivery riders |
| `Coupons` | Platform-wide discount codes |
| `Offers` | Restaurant-specific promotions |
| `Orders` | One row per customer order |
| `Order_Items` | Line items linking Orders ↔ Menus (junction table) |
| `Payments` | 1-to-1 with Orders |
| `Deliveries` | 1-to-1 with Orders, linked to a Driver |
| `Ratings` | Customer feedback after delivery |

## Trigger: `Order Delivered → Increase Restaurant Rating`

Two triggers implement this business rule end-to-end:

1. **`trg_order_delivered_bump_rating`** — fires whenever a row in `Deliveries` is updated;
   checks that `delivery_status` just flipped to `'Delivered'`, marks the parent `Orders.status`
   as `'Delivered'`, and gives the restaurant's live rating a small automatic bump
   (capped at 5.0 via `LEAST()`).
2. **`trg_rating_recalc_restaurant_avg`** — fires when a customer submits a star rating into
   `Ratings`, recalculating the restaurant's `rating` as the true average of every rating
   it has ever received.

Try it live in the Streamlit app under **⚡ Trigger Demo** — pick a pending delivery, mark it
delivered, and watch the restaurant's rating change in real time, driven entirely by the
database trigger.

## Views (reporting layer)

| View | Description |
|---|---|
| `vw_todays_orders` | All orders placed today, with customer & restaurant names |
| `vw_top_restaurants` | Restaurants ranked by rating, with order count & revenue |
| `vw_pending_deliveries` | Deliveries not yet `Delivered` or `Cancelled` |

---

## 📸 Dashboard Screenshots

### Main Dashboard
KPIs, order-status breakdown, revenue by cuisine, and 30-day trend.
![Dashboard](screenshots/dashboard.png)

### Top Restaurants
Ranked by live rating, order volume, and revenue.
![Top Restaurants](screenshots/top_restaurants.png)

### Pending Deliveries
Live view of deliveries still in progress.
![Pending Deliveries](screenshots/pending_deliveries.png)

### Trigger Demo
Fire the delivery trigger and watch the restaurant rating update in real time.
![Trigger Demo](screenshots/trigger_demo.png)

### Browse Raw Tables
Generic viewer across all 11 tables.
![Browse Tables](screenshots/browse_tables.png)

### Run Custom SQL
A SELECT-only ad-hoc query console.
![Run Custom SQL](screenshots/run_custom_sql.png)

### Entity-Relationship Model
Relationship summary and trigger-flow explanation.
![ER Model](screenshots/er_model.png)

---

## Tech Stack

- **Database:** MySQL 8+ (`CHECK` constraints, `AUTO_INCREMENT`, `DELIMITER`-based triggers, views)
- **Connectivity:** PyMySQL (raw DB-API for seeding), SQLAlchemy engine (for the app, integrates with `pandas.read_sql_query`)
- **Front-end:** Streamlit + Plotly
- **Sample data:** Faker (60 customers, 15 restaurants, 134 menu items, 20 drivers, 220 orders)

## What changed from the SQLite version

- **`schema.sql`**: `AUTOINCREMENT` → `AUTO_INCREMENT`, `REAL` → `DECIMAL`, added `CREATE DATABASE`/`USE`, triggers rewritten with `DELIMITER $$ ... END$$`, `date('now')` → `CURDATE()`, `MIN()` → `LEAST()`.
- **`seed_data.py`**: `sqlite3` → `pymysql`, `?` → `%s`, file-based reset → `TRUNCATE TABLE`.
- **`app.py`**: `sqlite3` connection → cached SQLAlchemy engine, `?` → `%s`, date arithmetic rewritten with `INTERVAL`.

---

**Author:** 

**1. Abhijit Roy**

**2. Aakash Nath**
