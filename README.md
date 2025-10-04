# 🛒 Mini E-Commerce Module (Assessment)

## 📌 Objective
Build a **mini e-commerce module** using **Laravel (backend)** and **Vue.js or Angular (frontend)**, integrated with the provided **HTML theme**.

This assessment is designed to evaluate:
- Code quality & structure (**SOLID, clean architecture**).
- Use of **Abstract Classes, Interfaces, Services, Repositories**.
- Ability to **integrate frontend with backend**.
- UI implementation using the provided theme.
- Handling a simple **fake order & payment flow**.
- Correct usage of **MySQL database** with migrations & seeders.

---

## 🔧 Requirements

### 1. Backend (Laravel + MySQL)
- **Database**
  - Use **MySQL** as the database engine.
  - Create migrations for all required tables.
  - Use seeders/factories to insert demo data (e.g., sample products).
  - Modules and relationships required (Country, Warehouse, product, inventory, InventoryTransaction, Order, OrderItems)

- **Products**
  - Create a `Product` model with fields: `id`, `name`, `description`, `price`, `image`.
  - Implement **Repository pattern**:
    - `ProductRepositoryInterface`
    - `EloquentProductRepository`
  - Create a `ProductService` for product business logic (search, filtering).
  - Expose REST API endpoints:
    - `GET /api/products` → list products (with search filter).
    - `POST /api/cart` → add product(s) to cart.
    - `POST /api/order` → place an order with cart data.
    - `POST /api/payment` → simulate a fake payment.

- **Orders**
  - Define `Order` model: `id`, `user_id`, `total_price`, `status`.
  - Define `OrderItem` model: `order_id`, `product_id`, `quantity`, `price`.
  - Save orders on checkout.
    
- **CRUD Operations:**
  - Countries: Create, List, Update, Delete.
  - Warehouses: Create, List, Update, Delete. (Must be linked to a country)
  - Products: Create, List, Update, Delete.
  - Suppliers: Create, List, Update, Delete.
  - Inventory Transactions:
    - Record IN and OUT transactions per warehouse.
    - Prevent transactions if the stock level is insufficient in the specified warehouse.

- **Abstract Class / Interface**
  - Create an **abstract class `PaymentGateway`** with method `processPayment($order)`.
  - Implement `FakePaymentGateway` class extending it.
  - Bind via Laravel’s **Service Container**.

---

### 2. Frontend (Blade + Vue.js/Angular)
- Use the **provided HTML theme** for styling.
- Implement the following pages:
  1. **Product Listing Page**
     - Show products from API.
     - Include a search bar to filter products.
  2. **Cart Page**
     - Show products added to cart.
     - Update quantity / remove items.
  3. **Checkout Page**
     - Confirm order.
     - Send order to API.
     - Fake payment simulation.
     - Show success message + order summary.

---

## 📦 Features to Implement
- [ ] Product Listing with search  
- [ ] Add to Cart functionality  
- [ ] Cart management (increase/decrease/remove items)  
- [ ] Checkout (create order + fake payment)  
- [ ] Integration of **theme HTML** into Blade/Vue/Angular layout  
- [ ] Use of **MySQL database** for persistence  

---

## 📂 Deliverables
- Laravel project source code (with **MySQL migrations + seeders**).
- Frontend integrated with provided theme.
- README with instructions to run the project.
- API documentation (simple list of endpoints).
- Git repository with commits (showing logical progress).

---

## ✅ Evaluation Criteria
- Code quality & organization (Repository, Service, Interface, Abstract class usage).
- Proper separation of concerns (no direct DB queries in controllers).
- MySQL database usage with correct migrations & seeders.
- Frontend integration (theme usage, clean UI, API calls).
- Search, add to cart, and order flow correctness.
- Git usage (commit history shows logical steps).

---

