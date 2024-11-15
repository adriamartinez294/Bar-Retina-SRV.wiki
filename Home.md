Welcome to bar retina SRV wiki!
## BBDD
The `barretina2` database is designed to manage orders in a restaurant environment. Each order is associated with a table and a waiter, and includes a list of products and the order status. This database allows you to record and track customer orders efficiently.

## Table: `BarRetina2`

| **Campo**     | **Tipo de dato**       | **Descripción**                                                   |
| ------------- | ---------------------- | ----------------------------------------------------------------- |
| `id`          | `INT`                  | Clave primaria. Se genera automáticamente (`AUTO_INCREMENT`).      |
| `tableid`     | `INT`                  | El identificador de la mesa. Es un número entero.                  |
| `waiter`      | `VARCHAR(255)`          | Nombre del camarero encargado de la orden.                         |
| `orderid`     | `VARCHAR(255)`          | Identificador único de la orden.                                   |
| `products`    | `VARCHAR(10000)`        | Lista de productos en la orden, separados por comas (ejemplo: "cocacola,fanta"). |
| `state`       | `VARCHAR(255)`          | Estado actual de la orden (por ejemplo, 'pending', 'complete').    |