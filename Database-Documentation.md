### Tables

1. **Category**
   - **Table Name:** `category`
   - **Purpose:** Stores product categories.
   - **Columns:**
     - `name` (String, Index): The name of the category.
   - **Relationships:**
     - One-to-Many relationship with the `Product` table. Each category can have multiple associated products.

2. **Inventory**
   - **Table Name:** `inventory`
   - **Purpose:** Manages inventory levels for products.
   - **Columns:**
     - `product_id` (String, Foreign Key): Relates to the `Product` table to identify the product associated with the inventory.
     - `stock_quantity` (Integer): The quantity of the product in stock.
   - **Relationships:**
     - One-to-One relationship with the `Product` table. Each product has one corresponding inventory entry.
     - One-to-Many relationship with the `InventoryChange` table. Each inventory entry can have multiple changes over time.

3. **InventoryChange**
   - **Table Name:** `inventory_change`
   - **Purpose:** Records changes in inventory over time.
   - **Columns:**
     - `inventory_id` (String, Foreign Key): Relates to the `Inventory` table to identify the inventory entry associated with the change.
     - `old_stock` (Integer): The previous stock quantity.
     - `current_stock` (Integer): The stock quantity after the change.
   - **Relationships:**
     - Many-to-One relationship with the `Inventory` table. Each inventory change is associated with one inventory entry.

4. **Product**
   - **Table Name:** `product`
   - **Purpose:** Stores information about products.
   - **Columns:**
     - `name` (String, Index): The name of the product.
     - `description` (String, Nullable): A description of the product.
     - `price` (Float): The price of the product.
     - `currency` (String, Default: "USD"): The currency in which the price is denoted.
     - `unit` (Enum): The unit of quantity for the product.
     - `category_id` (String, Foreign Key): Relates to the `Category` table to identify the category of the product.
   - **Relationships:**
     - Many-to-One relationship with the `Category` table. Each product belongs to one category.
     - One-to-One relationship with the `Inventory` table. Each product has one corresponding inventory entry.
     - One-to-Many relationship with the `Sales` table. Each product can have multiple sales.

5. **Sales**
   - **Table Name:** `sales`
   - **Purpose:** Records sales transactions.
   - **Columns:**
     - `quantity` (Integer): The quantity of the product sold.
     - `amount` (Float): The total amount of the sale.
     - `product_id` (String, Foreign Key): Relates to the `Product` table to identify the product associated with the sale.
   - **Relationships:**
     - Many-to-One relationship with the `Product` table. Each sale is associated with one product.

### Relationships

- **Category to Product**: One-to-Many. Each category can have multiple products, but each product belongs to one category.
- **Inventory to Product**: One-to-One. Each product has one corresponding inventory entry.
- **Inventory to InventoryChange**: One-to-Many. Each inventory entry can have multiple changes over time.
- **InventoryChange to Inventory**: Many-to-One. Each inventory change is associated with one inventory entry.
- **Product to Category**: Many-to-One. Each product belongs to one category.
- **Product to Inventory**: One-to-One. Each product has one corresponding inventory entry.
- **Product to Sales**: One-to-Many. Each product can have multiple sales.
- **Sales to Product**: Many-to-One. Each sale is associated with one product.

This documentation provides a clear overview of each table's purpose, its columns, and its relationships with other tables in the database. It helps in understanding the structure of the database and how different tables are related to each other.