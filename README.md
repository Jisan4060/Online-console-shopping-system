# Online Console Shopping System (C++)

A role-based command-line (CLI) e-commerce application built in C++ with persistent file handling. It supports separate **Admin** and **Customer** workflows, product inventory management, shopping carts, coupon discounts, order history tracking, and basic sales analytics.

## Features

### 1. Admin Panel
- **Authentication:** Single-admin registration (password > 5 characters) and login (`admin.txt`).
- **Product Management (CRUD):** Add, view, search (case-insensitive), edit, and delete products.
- **Product Filtering:** Filter catalog by category, price range, or both combined.
- **Coupon Management:** Create percentage (`PERCENT`) or flat (`FLAT`) discount coupons with minimum purchase rules, view all coupons, and deactivate active coupons.
- **Daily Sales Report:** Query total orders and revenue (in BDT) for any specific date (`YYYY-MM-DD`).
- **Analytics Dashboard:** Displays total products, registered customers, total orders, and cumulative revenue.
- **Feedback Review:** View customer feedback submitted through the customer portal.

### 2. Customer Panel
- **Authentication:** Customer registration (unique username, password > 5 characters) and login.
- **Browsing & Discovery:** View all products, search by name, and filter by category/price range.
- **Shopping Cart:** Add items with real-time stock checks, view itemized cart totals, and remove items.
- **Checkout & Coupons:** Apply active `PERCENT` or `FLAT` coupon codes, automatically deduct purchased quantities from inventory, and generate timestamped bills.
- **Order History:** View personal past orders stored per user.
- **Feedback:** Submit timestamped feedback saved to the system log.

## File-Based Storage Structure
All data is persisted locally using pipe-delimited (`|`) text files generated automatically at runtime:

| File | Purpose |
| :--- | :--- |
| `admin.txt` | Stores admin credentials (single admin account) |
| `customers.txt` | Stores registered customer usernames and passwords |
| `products.txt` | Stores product catalog (`ID|Name|Stock|Price|Category`) |
| `coupons.txt` | Stores coupon definitions (`Code|Type|Value|MinPurchase|Status`) |
| `cart_<username>.txt` | Stores active cart items per customer (`ProductID|Qty`) |
| `orders_<username>.txt` | Stores timestamped order history and totals per customer |
| `feedback.txt` | Stores timestamped customer feedback entries |

## Build & Run

Make sure you have a C++ compiler (such as GCC/`g++`) installed.

```bash
# Compile
g++ -std=c++17 main.cpp -o shop

# Run (Linux / macOS)
./shop

# Run (Windows)
shop.exe
