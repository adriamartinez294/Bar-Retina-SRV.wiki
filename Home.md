**Welcome to bar retina SRV wiki!**
## BBDD
The `barretina2` database is designed to manage orders in a restaurant environment. Each order is associated with a table and a waiter, and includes a list of products and the order status. This database allows you to record and track customer orders efficiently.

## Table: `BarRetina2`

| **Name**     | **Data type**       | **Description**                                                   |
| ------------- | ---------------------- | ----------------------------------------------------------------- |
| `id`          | `INT`                  | Primary key. It is generated automatically (`AUTO_INCREMENT`).      |
| `tableid`     | `INT`                  | The table identifier. It is an integer.                  |
| `waiter`      | `VARCHAR(255)`          | Name of the waiter in charge of the order.                         |
| `orderid`     | `VARCHAR(255)`          | Unique identifier of the order.                                   |
| `products`    | `VARCHAR(10000)`        | List of products in the order, separated by commas (Example: "cocacola, fanta"). |
| `state`       | `VARCHAR(255)`          | Current status of the order (For example: 'pending', 'complete').    |

***