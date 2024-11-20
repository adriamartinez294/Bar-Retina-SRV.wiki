# Welcome to bar retina SRV wiki!

## BBDD

The `barretina2` database is designed to manage orders in a restaurant environment. Each order is associated with a table and a waiter, and includes a list of products and the order status. This database allows you to record and track customer orders efficiently, keeping everything organized and easily accessible.

The database contains two primary tables: `Command` and `Command_details`. These tables work together to manage both the general order information and the specific products included in each order.

---

## Structure
The database structure designed for `barretina2` is composed of two main tables: `Command` and `Command_details`. Below is a diagram that illustrates how they are related:

<div align="center">
    <img src="https://i.imgur.com/VJYjCcd.jpeg" alt="Database Structure" width="400">
</div>

### Why only two tables?

We have decided to implement only two tables because we consider that they are sufficient to guarantee the correct functioning of the application. The `Command` table manages the general information of each order, while `Command_details` manages the specific details of the products associated with each order. This structure is simple but effective, allowing for efficient data management.

However, the design is scalable and additional tables can be added if new needs arise. For example:
- **Waiters:** An additional table to manage waiters, where each one would have their username and password, allowing a personalized login and tracking system.
- **Products:** An independent table to manage a centralized product catalog, making it easy to update prices or names without having to edit each order.
- **Tables:** A table to better manage the layout and characteristics of the restaurant tables.

The goal of this initial design is to maintain simplicity, without limiting the possibilities for expansion in the future.

---

## Table: `Command`

The `Command` table is used to store general information about each order in the restaurant. This includes the order's identifier, the associated table, the waiter who took the order, the status of the order, and the timestamp (hour and day) when the order was placed.

| **Name**     | **Data type**       | **Description**                                                   |
| ------------- | ------------------- | ----------------------------------------------------------------- |
| `id`          | `INT`               | Primary key. It is generated automatically (`AUTO_INCREMENT`).      |
| `tableid`     | `INT`               | The table identifier. This associates the order with a specific table in the restaurant. |
| `waiter`      | `VARCHAR(255)`       | Name of the waiter who took the order.                            |
| `state`       | `VARCHAR(255)`       | Current status of the order (e.g., 'pending', 'complete'). It tracks the progress of the order from creation to fulfillment. |
| `hour`        | `VARCHAR(255)`       | The time when the order was placed, formatted as HH.            |
| `day`         | `DATE`               | The date when the order was placed, formatted as YYYY-MM-DD.      |

### SQL to create the `Command` table:
```sql
CREATE TABLE IF NOT EXISTS Command (
  id INT AUTO_INCREMENT PRIMARY KEY,           -- Unique identifier for each order
  tableid INT NOT NULL,                        -- ID of the table where the order is placed
  waiter VARCHAR(255) NOT NULL,                -- The waiter who took the order
  state VARCHAR(255) NOT NULL,                 -- The current status of the order (e.g., "pending", "complete")
  hour VARCHAR(255) NOT NULL,                  -- The time the order was placed (HH format)
  day DATE NOT NULL                            -- The date the order was placed (YYYY-MM-DD format)
);
```
***

## Table: Command_details

The `Command_details` table stores the details for each product within an order. This table includes information about each product's identifier, name, price, and the status of the product (whether it's pending, completed, etc.). It links back to the `Command` table via the `id_command` foreign key, which connects the products to the specific order.

| **Name**        | **Data type**       | **Description**                                                   |
| --------------- | ------------------- | ----------------------------------------------------------------- |
| `id_command`    | `INT`               | Foreign key that references the `id` from the `Command` table. This links each product to its specific order. |
| `id_products`   | `INT`               | Unique identifier for each product. This allows different products to be included in the same order. |
| `product_name`  | `VARCHAR(10000)`     | Name of the product (e.g., 'Coca-Cola', 'Fanta', 'Beer').         |
| `price`         | `DECIMAL(10, 2)`     | The price of the product, stored with two decimal places.        |
| `state`         | `VARCHAR(255)`       | The state of the product in the order (e.g., 'pending', 'complete'). |

### SQL to create the `Command_details` table:

```sql
CREATE TABLE IF NOT EXISTS Command_details (
  id_command INT NOT NULL,                    -- Reference to the order ID in the Command table
  id_products INT NOT NULL,                   -- Unique ID for each product
  product_name VARCHAR(10000) NOT NULL,       -- Name of the product
  price DECIMAL(10, 2) NOT NULL,              -- Price of the product
  state VARCHAR(255) NOT NULL,                -- Status of the product in the order (e.g., "pending", "complete")
  PRIMARY KEY (id_command, id_products),      -- Composite primary key to uniquely identify each product in an order
  FOREIGN KEY (id_command) REFERENCES Command(id)  -- Foreign key linking this table to the Command table
);
```

## Explanation of Relationships

- **Command and Command_details**: The two tables are linked through the `id_command` field. Each order in the `Command` table can have multiple associated products in the `Command_details` table, allowing each order to contain one or more products.
- **`id_command` in `Command_details`**: This field is a foreign key referencing the `id` from the `Command` table, ensuring that each product record in the `Command_details` table is associated with a valid order.

