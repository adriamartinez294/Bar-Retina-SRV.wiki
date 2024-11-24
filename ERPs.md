# ERPs for Bar Retina

This page describes and compares three ERP systems (Odoo, ERPNext, and SAP Business One) that could be used for managing the Bar Retina system. Each ERP has unique features, customization capabilities, and specific cost models.

---

## 1. **Odoo**

**Description**  
Odoo is a modular, open-source ERP offering a wide range of features for businesses of all sizes. Its intuitive interface and flexibility make it ideal for small and medium-sized enterprises.

### Advantages and Features
- **Licensing and Costs:**
  - **Odoo Community:** Free and open-source.
  - **Odoo Enterprise:** Paid version with technical support and advanced features (€14.90/month standard, or €22.40/month personalized per user).
- **Platforms:** Windows, Linux, macOS, and cloud versions.
- **Functional Modules:**
  - POS (Point of Sale)
  - Inventory
  - CRM
  - Accounting
  - Marketing
- **Database:** PostgreSQL
- **Customization:** High, with customizable modules. It uses Python for backend and JavaScript for frontend.

### Resources
- [Pricing page](https://www.odoo.com/es_ES/pricing)
- [Installation guide](https://www.odoo.com/es_ES/page/download)

---

## 2. **ERPNext**

**Description**  
ERPNext is an open-source ERP designed for small and medium-sized enterprises. It stands out for its simplicity and flexibility.

### Advantages and Features
- **Licensing and Costs:**
  - **Free version:** Self-hosted with no cost.
  - **Small Business:** Unlimited users for €50/month.
  - **Enterprise:** Customized pricing based on requirements.
- **Platforms:** Windows, Linux, macOS, and cloud versions.
- **Functional Modules:**
  - POS
  - Inventory
  - CRM
  - Accounting
  - Human Resources
- **Database:** MariaDB, with support for PostgreSQL.
- **Customization:** High. Also uses Python for backend and JavaScript for frontend.

### Resources
- [Pricing page](https://erpnext.com/pricing)
- [Installation guide](https://docs.erpnext.com/docs/v13/user/manual/es/introduction/getting-started-with-erpnext)

---

## 3. **SAP Business One**

**Description**  
SAP Business One is a proprietary, robust, and scalable ERP designed for larger enterprises requiring advanced functionality.

### Advantages and Features
- **Licensing and Costs:**
  - Subscription or perpetual license model.
  - Costs range from €50 to €100 per user/month, depending on the modules.
- **Platforms:** Windows and Linux servers (SAP HANA). Can be deployed on AWS and Azure.
- **Functional Modules:**
  - POS
  - Inventory
  - CRM
  - Accounting
  - Production
- **Database:** Microsoft SQL Server and SAP HANA.
- **Customization:** Moderate, using SDK with support for ABAP, C#, .NET, and Java.

### Resources
- [Pricing page](https://www.cronomia.com/software/sap-business-one)
- [Installation guide](https://www.dropbox.com/scl/fi/1ziykgt3i2fbb4tfyba5h/MANUAL-INSTALACION-SAP.doc?rlkey=9pqbg8f78tmm7lluzmcsq4mf5&e=2&dl=0)

---

[Dowload PDF](https://github.com/adriamartinez294/Bar-Retina-SRV/raw/main/Bar%20Retina%20ERP.pdf)

---

## Comparative Summary

| **ERP**           | **Costs**               | **Database**            | **Key Modules**                  | **Customization** | **Best For**                     |
|--------------------|-------------------------|-------------------------|-----------------------------------|-------------------|-----------------------------------|
| **Odoo**          | From €0 (Community)     | PostgreSQL              | POS, CRM, Accounting, Marketing  | High              | SMEs with diverse needs          |
| **ERPNext**       | From €0 (Self-hosted)   | MariaDB, PostgreSQL     | POS, CRM, Accounting, HR         | High              | SMEs with low budgets            |
| **SAP Business One** | From €50/user/month   | SQL Server, SAP HANA    | POS, CRM, Production, Inventory  | Moderate          | Medium and large enterprises      |

---

### Conclusion

We chose **Odoo** as the ERP for Bar Retina mainly because of its **flexibility, integration capability,** and **affordability** in both costs and functionality. Unlike more complex solutions like **SAP Business One**, which is robust but expensive and aimed at larger enterprises, Odoo offers an ideal balance between functionality and price. Being a **modular** and **scalable** solution, Odoo meets the needs of small businesses like Bar Retina that require an ERP capable of growing alongside the company.

Additionally, Odoo's **free version** (Odoo Community) and its **high customization potential** make it a perfect choice for businesses that want to adapt the system to their specific needs without the burden of heavy upfront costs. Its **intuitive interface** and wide range of **functional modules** (including POS, inventory, sales, CRM, accounting, and marketing) enable us to manage all aspects of the business with one comprehensive tool.

Compared to **ERPNext**, Odoo offers **more advanced marketing features**, which are crucial for Bar Retina's growth and customer engagement strategy.

In short, **Odoo** provides an **effective, affordable ERP solution** tailored to the specific needs of Bar Retina.

### Dashboard

Below is the visual dashboard with the Bar Retina data:

<div align="center">
    <img src="https://i.imgur.com/2LqNRiG.png" alt="Verdana font" width="700">
</div>

---

# Business Supply Chain

## 1. **Management of Orders to Suppliers:**

### Name of Suppliers:
- **Oblanca**: Main supplier of meat, fish, and cheese. It distributes fresh and frozen products of high quality.
- **MFI Cash & Carry**: In charge of supplying all types of drinks.
- **Bgrup**: Responsible for distributing condiments, raw materials, nuts/snacks, fruits, vegetables, and potatoes.

### Product Typology:
- **Drinks (MFI Cash & Carry)**: Waters, wines, liquors, isotonic drinks, beers...
- **Appetizers and Snacks (Bgrup)**: Potatoes, olives, tomatoes, vegetables, and breads.
- **Meat and Fish (Oblanca)**:
  - **Pork meat, beef, and poultry**: Chicken, cow, and pig.
  - **Fish**: Salmon, cod.
  - **Cephalopods**: Octopus, squid, cuttlefish.

### Process:
Periodic orders (weekly or monthly) can be defined depending on the product rotation.

For products with high turnover, such as beverages, more frequent orders can be set, while snacks and appetizers can be ordered monthly.

Using an Odoo ERP system allows for automated creation of orders based on minimum stock levels, streamlining management and avoiding errors.

---

## 2. **Inventory Control:**

Adequate inventory management makes it possible to keep the necessary products available, without accumulating excesses that may involve costs or loss due to expiration.

### Control Methods:
Using an ERP with an inventory module is essential for automated tracking of incoming and outgoing products.

The **FIFO (First In, First Out)** method can be applied, which ensures that the oldest products are sold first, especially relevant for snacks and foods that can expire.

### ERP Functionality:
- Set up alerts when a product's stock level is below a set minimum.
- Generate automatic reports on available inventory and products close to expiration.

---

## 3. **Demand Forecast:**

### Data for Forecasting:
Daily or monthly sales history is key to estimating future demand. For example, the ERP can analyze which days of the week or periods of the year (such as holidays or special events) show an increase in sales.

The ERP will allow an analysis of consumption trends at Bar Retina. For example, if beer sales are higher in summer, this indicates a need for larger orders during that period.

### Other Factors:
- The best-selling products can be prioritized in orders, and additional factors such as football matches can be considered, which often increase the demand for drinks.

---

## 4. **Stock Management to Avoid Wastage or Excesses:**

Balanced stock management is crucial to avoid wastage, which could mean loss of sales, or excesses, which would generate unnecessary costs or spoilage.

### Minimum and Maximum Stock:
Define a minimum and maximum stock level for each product according to its rotation. For example, it can be established that there are always at least 10 cases of beer in stock, but no more than 30 to avoid excess storage costs.

### Alert System:
- Set up alerts in the ERP to notify when the stock is below the established minimum. For example, if the cases of wine drop below 5, the ERP will send an alert to replenish.
- Alerts can also be defined for products approaching expiration, such as fresh snacks.

### Stock Rotation:
Knowing which products rotate faster (such as soft drinks or beer in summer) and which move more slowly (such as spirits) helps plan orders better. The ERP can provide automatic recommendations based on the historical rotation of each product.

---

## Web References:
- [Bgrup](https://www.bgrup.es/es/frutos-secos--aperitivos/f040-2)
- [MFI Cash & Carry](https://mficashandcarry.com/categoria/bebidas/refrescos/page/2/)
- [Oblanca](https://tienda.oblanca.es/carnes-y-aves/carnes/cerdo)

