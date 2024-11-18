# Welcome to bar retina SRV wiki!

## BBDD

The `barretina2` database is designed to manage orders in a restaurant environment. Each order is associated with a table and a waiter, and includes a list of products and the order status. This database allows you to record and track customer orders efficiently, keeping everything organized and easily accessible.

The database contains two primary tables: `Command` and `Command_details`. These tables work together to manage both the general order information and the specific products included in each order.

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
