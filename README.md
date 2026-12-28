# InvoiceFlow — Professional Billing & Tax Portal

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)

![Tested with Thunder Client](https://img.shields.io/badge/Tested%20with-Thunder_Client-732cf5?style=for-the-badge&logo=thunder-client&logoColor=white)
![Made with VS Code](https://img.shields.io/badge/Made%20with-VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)



### **Supporting Tools**

![Made with Perplexity](https://img.shields.io/badge/Made%20with-Perplexity-black?style=for-the-badge&logo=perplexity&logoColor=white)
![Made with Antigravity](https://img.shields.io/badge/Made%20with-Antigravity-blueviolet?style=for-the-badge&logo=google&logoColor=white)

---

**InvoiceFlow** is a modern, high-performance billing portal designed specifically for freelancers, Kirana stores, and small businesses in India. It simplifies financial management with a premium UI and full compliance with Indian tax regulations.

---

## 🚀 Key Features

### 🏢 Multi-Workspace Management
*   **Dual Profile Support**: Switch seamlessly between **Business** and **Freelance** profiles.
*   **Data Isolation**: Complete separation of clients, invoices, and analytics per workspace.
*   **Real-time Switcher**: Update your entire dashboard context with a single click.

### 🇮🇳 Indian Tax Compliance
*   **GST & HSN/SAC Support**: Built-in fields for GSTIN and HSN/SAC codes for every line item.
*   **Conditional GST Mode**: Automatically hides tax fields for unregistered businesses to keep things simple.
*   **PAN Integration**: Mandatory PAN tracking for business compliance.

### 📄 Professional Invoicing
*   **Tax Invoice Print View**: A clean, industry-standard A4 print layout mirroring traditional Indian tax invoices.
*   **Number-to-Words**: Automatic conversion of grand totals into Indian Rupee words (e.g., *INR Eleven Thousand Eight Hundred Only*).
*   **Smart Print Logic**: Hides portal UI automatically during printing for a pristine physical document.

### 📊 Business Intelligence
*   **Dynamic Dashboard**: Track total revenue, pending payments, and client growth.
*   **Status Tracking**: Manage the lifecycle of invoices from Draft to Paid/Overdue.
*   **Payment History**: Record and track partial or full payments with ease.

---

## 🛠️ Tech Stack & Architecture

### Frontend
- **React.js (React 18):** Component-based frontend development.
- **Tailwind CSS:** Responsive UI styling and layout.
- **React Router DOM (v6):** Client-side navigation and protected routes.
- **Axios:** Communication between frontend and backend APIs.
- **React Context API:** Shared application state and authentication context.

### Backend
- **PHP 8.x:** Backend API development and business logic.
- **PHP Data Objects (PDO):** Database connectivity and prepared SQL statements.
- **PHP Sessions:** User authentication and session management.

### Database
- **MySQL:** Relational database for users, clients, invoices, invoice items, and payments.

### Development Tools
- Visual Studio Code
- XAMPP
- Git and GitHub
- Thunder Client (API testing)

---

## 🚀 API Testing & Validation

During development, backend API endpoints were tested using Thunder Client.

Testing covered:

- **GET:** Retrieving client, invoice, payment, and dashboard information.
- **POST:** User authentication, client creation, invoice creation, and payment operations.
- **PUT/PATCH:** Updating existing records, where supported by the API.
- **DELETE:** Removing records, where supported by the API.

Testing focused on:

- Authentication and session validation.
- Database operations and CRUD functionality.
- Invoice calculations and payment updates.
- Frontend and backend API communication.
- Error handling and response validation.
---

## ⚙️ Installation & Comprehensive Setup

### **1. Database Setup (PHPMyAdmin)**
1.  Open your XAMPP Control Panel and start **Apache** and **MySQL**.
2.  Open your browser and navigate to `http://localhost/phpmyadmin`.
3.  Click on the **"New"** tab in the left sidebar to create a new database.
4.  Enter the name: **`invoice_billing_portal`** and click **Create**.
5.  Select your new database, click the **"Import"** tab.
6.  Choose the `database/schema.sql` file from this project and click **Go** at the bottom.

### **2. Backend Configuration**
1.  Move the project folder to your local server root (e.g., `C:\xampp\htdocs\invoice-billing-portal`).
2.  Open `backend/config/database.php` and verify your MySQL credentials:
    ```php
    private $username = "root";
    private $password = ""; // Default XAMPP password is empty
    ```

### **3. Frontend Setup (React App)**
1.  Open your terminal and navigate to the `frontend` folder:
    ```bash
    cd frontend
    ```
2.  Install all necessary dependencies:
    ```bash
    npm install
    ```
3.  Launch the development server:
    ```bash
    npm start
    ```
4.  The application will automatically open at `http://localhost:3000`.


---

## 📸 Preview

### 🔐 Modern Login Experience
![Login Screen](./screenshots/login.png)

### 📊 Comprehensive Dashboard
![Dashboard](./screenshots/dashboard.png)

### 👥 Client Directory
![Clients](./screenshots/clients.png)

### 🧾 Invoice Management
![Invoices](./screenshots/invoices.png)

### 💰 Payment Records & Tracking
![Payments](./screenshots/payments.png)

### ⚙️ Workspace, App, Profile, and Business Profile Settings
![Settings](./screenshots/settings.png)

---

#### 🛠️ Built By

**Darshan R** – Full-Stack Developer

InvoiceFlow was developed as a practical full-stack web development project to simplify invoice billing and business management.

The project involved designing and developing a responsive React frontend, building PHP backend APIs, integrating a MySQL database, implementing user authentication, and developing invoice, client, and payment management functionality.

### Supporting Development Tools

- **Visual Studio Code:** Code development and debugging.
- **XAMPP:** Local PHP and MySQL development environment.
- **Thunder Client:** Backend API testing and validation.
- **Git & GitHub:** Source code management and version control.
- **AI Development Tools:** Used for development assistance and technical research, where applicable.

### Software Engineering Concepts

- Frontend and backend separation.
- REST API integration.
- Relational database design.
- Authentication and session management.
- CRUD operations.
- Responsive web design.
- Git version control.
---

## 📜 License
This project is licensed under the Apache-2.0 License - see the [LICENSE](LICENSE) file for details.

