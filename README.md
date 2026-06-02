# MAKTBA — Mini-ERP Library Management System

MAKTBA is a robust, full-stack enterprise web application designed to automate and streamline core library operations, tracking, and user engagements. Built during an intensive 2-week team sprint, the system implements rigorous architectural patterns, concurrent workflow management, and strict role-based access controls to deliver a reliable, end-to-end management ecosystem.

---

## 🏗️ System Architecture

The application is engineered using a classic **3-Tier Layered Architecture**, strictly separating concerns to ensure long-term codebase maintainability, testability, and decoupled scalability.

1. **Presentation Layer (ASP.NET Core MVC):** Handles the UI rendering, client-side interactions, and HTTP request routing via clean MVC Controllers and responsive Razor Views.
2. **Business Logic Layer (Services):** Encapsulates all domain-specific workflows, data transformations, evaluation metrics, and core library business rules, completely isolated from infrastructural dependencies.
3. **Data Access Layer (DAL):** Driven by **Entity Framework Core (Code-First Approach)**, utilizing the **Repository Pattern** and **Unit of Work** lifecycle management to unify atomic transaction execution and abstract database queries.

---

## ⚡ Core Domain Features

*   **Catalog & Inventory Engine:** Complete multi-entity CRUD workflows for managing books and categorized structural inventories, coupled with optimized server-side search algorithms and multi-attribute data filtering.
*   **Circulation Ledger (Borrow & Return):** An automated tracking system managing the operational lifecycle of book issues, real-time status updates, and transaction logging with enforceable, dynamic due dates.
*   **Automated Reservation Waiting Queue:** Implements advanced queueing business logic to manage high-demand, unavailable books safely. Members are enqueued into a chronological waiting list and systematically notified/promoted when the asset is checked back into the system.
*   **Responsive Administrative Dashboard:** A comprehensive operational panel offering full analytical visibility, transaction oversight, and global system configuration capabilities for managing membership levels.

---

## 🔒 Security & User Role Management

Authentication and access control are anchored by **ASP.NET Core Identity**, enforcing rigid **Role-Based Access Control (RBAC)** across three distinct system access tiers:

| Role | Access Privileges & Responsibilities |
| :--- | :--- |
| **Admin** | Possesses global system-wide ownership, comprehensive administrative overrides, system configuration, and complete data visibility. |
| **Librarian** | Responsible for day-to-day catalog maintenance, inventory ingestion, circulation ledger updates, and manual borrowing process overrides. |
| **Member** | Client-facing portal access permitting asset catalog browsing, customized profile status tracking, and automated book reservation requests. |

---

## 🛠️ Tech Stack & Tooling

*   **Backend Framework:** ASP.NET Core MVC & C#
*   **Object-Relational Mapper:** Entity Framework Core (Code-First)
*   **Database Management System:** Microsoft SQL Server
*   **Security & Identity Framework:** ASP.NET Core Identity
*   **Design Patterns:** Repository Pattern & Unit of Work Lifecycle Management
*   **Frontend Interfaces:** Bootstrap 5, Vanilla JavaScript (ES6+), jQuery / AJAX
