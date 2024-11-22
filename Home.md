# System for Bar and Restaurant Management

Welcome to the wiki for the **System for Bar and Restaurant Management** project. This project aims to create an integrated solution for managing bars and restaurants, allowing waitstaff to efficiently take customer orders, manage orders in the kitchen or bar, and process payments. The system consists of a **desktop** application for local management, a **mobile** application for waiters, and a central server with a MySQL database.

## Project Description

The Virtual POS system consists of several interconnected applications, including:

- **Desktop Application (JavaFX):** 
  - Graphical interface for managing orders.
  - Visualization of orders in the kitchen or bar.
  - Management of payments and billing.
  
- **Mobile Application (Waitstaff):**
  - Interface for waiters to take orders from tables.
  - Real-time communication with the server to register orders.

- **Server and Database (MySQL):**
  - Centralized database that stores all relevant information (products, orders, customers, payments, etc.).
  - XML files to load the available products into the system.

## Main Features

- **Real-time order management:**
  Waiters can record orders from the tables via the mobile app, which automatically syncs with the server and other applications.

- **Order visualization:**
  Kitchen or bar staff can access orders in real-time via the desktop app, facilitating the preparation of ordered items.

- **Billing and payments:**
  When customers finish their meals, the staff can generate the bill and process the payment through the desktop app.

- **XML files for products:**
  Products and their associated information (name, price, description, tags, etc.) are loaded into the system from XML files, making it easy to update the menu.

## Technologies Used

- **Programming Language:** Java
- **User Interface Framework:** JavaFX (for the desktop application)
- **Database:** MySQL
- **Mobile Interface:** Mobile app for waitstaff (based on compatible mobile technologies with the server)
- **Communication Protocols:** Websockets for communication between the mobile app, desktop app, and server.

## Project Structure

1. **Desktop Application (JavaFX)**
   - Graphical interface for managing the POS system.
   - Communication with the server for data synchronization.
   
2. **Mobile Application**
   - Interface for the waitstaff.
   - Connection to the server for real-time order management.

3. **Server**
   - MySQL database.
   - Websockets for communication between the desktop app, mobile app, and the database.

4. **MySQL Database**
   - Stores the information about orders placed.

## Additional Information

- [Application Colors](https://github.com/Zonoik09/Bar-Retina-DESKTOP/wiki/Colors)
- [Typography Used in Desktop](https://github.com/Zonoik09/Bar-Retina-DESKTOP/wiki/Typography)
- [Typography Used in Android](https://github.com/Komart21/Bar-Retina-APP/wiki/Typographys)
- [Desktop Wireframes](https://github.com/Zonoik09/Bar-Retina-DESKTOP/wiki/Wireframes)
- [Android Wireframes](https://github.com/Komart21/Bar-Retina-APP/wiki/Wireframes)
- [ERPs](https://github.com/Zonoik09/Bar-Retina-DESKTOP/wiki/ERPs)
- [MySQL Database](https://github.com/adriamartinez294/Bar-Retina-SRV/wiki/Database)

---

If you have any questions or need further information, feel free to check additional sections or contact the development team.
