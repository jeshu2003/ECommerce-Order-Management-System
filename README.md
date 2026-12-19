# 🛒 E-Commerce Order Management System

A Python project that manages customer orders for an online shopping company: it stores orders, finds the second-highest order, detects repeat customers, groups orders, totals customer spend, searches by order ID, and sorts by price. It uses **object-oriented inheritance, lists, dictionaries, and sets**, with no built-in `sort()` or `max()`.

> Developed and executed in a notebook environment.

---

## 📌 Project Scenario

An online shopping company wants an Order Management System to manage customer orders, calculate bills, track order details, and analyze customer purchases efficiently.

## 🎯 Objectives

| # | Task | Output (sample data) |
|---|------|----------------------|
| 1 | Add customer orders with ID, name, product, and price | 4 orders stored and displayed (IDs 101–104) |
| 2 | Find the second-highest order amount (no `sort()` / `max()`) | `3000` |
| 3 | Identify duplicate customers using a set | `Arun` |
| 4 | Group orders using a dictionary | Groups keyed by `101`, `102`, `103`, `104` |
| 5 | Find customers with total purchases above ₹5,000 | Arun: `5500` |
| 6 | Search for an order by order ID | ID `102` → Priya, Mobile, ₹4,500 |
| 7 | Sort orders by price (no built-in `sort()`) | `1500, 2500, 3000, 4500` |

---

## 📊 Visual Analysis

**Sample data**

| Order ID | Customer | Product | Price (₹) |
|----------|----------|---------|-----------|
| 101 | Arun | Laptop | 2,500 |
| 102 | Priya | Mobile | 4,500 |
| 103 | Kumar | Trimmer | 1,500 |
| 104 | Arun | Headset | 3,000 |

**Total sales revenue: ₹11,500**

### Order Price Comparison

```mermaid
xychart-beta
    title "Order Price by Order ID (₹)"
    x-axis ["101 Laptop", "102 Mobile", "103 Trimmer", "104 Headset"]
    y-axis "Price (₹)" 0 --> 5000
    bar [2500, 4500, 1500, 3000]
```

### Customer Spend vs ₹5,000 Threshold

Bars show each customer's total spend; the line marks the high-value threshold.

```mermaid
xychart-beta
    title "Total Spend per Customer vs ₹5,000 Threshold"
    x-axis ["Arun (2 orders)", "Priya (1 order)", "Kumar (1 order)"]
    y-axis "Total Spend (₹)" 0 --> 6000
    bar [5500, 4500, 1500]
    line [5000, 5000, 5000]
```

### Revenue Share by Customer

```mermaid
pie showData
    title Revenue Share by Customer (₹)
    "Arun" : 5500
    "Priya" : 4500
    "Kumar" : 1500
```

> Arun is the only customer above the ₹5,000 threshold, with two orders totalling ₹5,500.

---

## 🧠 Implementation Overview

A base `Ecommerce` class holds the orders list. Each task is implemented as a **subclass** that inherits from it.

| Task | Class | Approach |
|------|-------|----------|
| **1. Add orders** | `Ecommerce` | `add_customer()` appends order dictionaries to a list; `display()` prints them |
| **2. Second highest** | `SecondHigh` | Single linear pass tracking `large` and `second` |
| **3. Duplicates** | `Duplicates` | Collect customer names, check counts across `set(names)` |
| **4. Grouping** | `Group` | Dictionary mapping each key to a list of matching orders |
| **5. Total > ₹5,000** | `Total` | Accumulate spend per customer with `dict.get()` |
| **6. Search** | `SearchOrder` | Linear search by order ID with early `break` |
| **7. Sort by price** | `Sort` | Exchange sort on a copy of the orders list |

### Example: Base class

```python
class Ecommerce:
    def __init__(self):
        self.orders = []

    def add_customer(self, order_id, cust_name, prod_name, price):
        order = {
            "id": order_id,
            "Customer_Name": cust_name,
            "Product_Name": prod_name,
            "Price": price
        }
        self.orders.append(order)
```

### Example: Customer totals

```python
class Total(Ecommerce):
    def purchase(self):
        total = {}
        for order in self.orders:
            name = order["Customer_Name"]
            total[name] = total.get(name, 0) + order["Price"]
        for n, price in total.items():
            if price > 5000:
                print(f"Total purchase of {n}:{price}")
```

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Concepts used:** classes and inheritance, lists, dictionaries, sets, linear search, exchange sort, f-strings

## ▶️ How to Run

1. Open the notebook in Jupyter, Databricks, or any Python environment.
2. Run the cells in order to create orders and call each task's method.
3. For Task 6, enter an order ID (for example `102`) when prompted.

**Sample output (Task 6)**
```
Enter Order ID to search: 102
{'id': 102, 'Customer_Name': 'Priya', 'Product_Name': 'Mobile', 'Price': 4500}
```

---

## 🔧 Known Improvements / Future Work

- **Task 4:** add a separate `customer_id` field. Grouping by the order ID gives single-item groups, so multiple orders per customer are never grouped.
- **Task 2:** initialize `large` and `second` to `float('-inf')`, so it also works when the first price is the largest.
- **Task 6:** add a `for ... else` clause to print "Order ID not found" when nothing matches.
- **Task 3:** to detect exact duplicate orders, compare `(Customer_Name, Product_Name, Price)` tuples.
- **Task 3:** replace `names.count(name)` with a single-pass frequency dictionary, reducing O(n²) to O(n).

## 📚 What I Learned

- Designing programs with classes and inheritance
- Using dictionaries and sets for grouping, counting, and duplicate detection
- Implementing searching and sorting algorithms without built-in shortcuts
- Reviewing code for edge cases and real-world data modeling

---

## 👤 Author

**Jeshu Denzil Deve**
GitHub: [@jeshu2003](https://github.com/jeshu2003)
