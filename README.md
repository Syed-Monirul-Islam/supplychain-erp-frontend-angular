# SupplyChain-ERP-Frontend-Angular 🛡️

<!-- Badges Grid -->
<p align="left">
  <img src="https://img.shields.io/badge/Angular%2021-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular 21">
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Bootstrap%205-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5">
  <img src="https://img.shields.io/badge/RxJS-B7178C?style=for-the-badge&logo=reactivex&logoColor=white" alt="RxJS">
</p>

---

## 📖 Project Overview

This repository contains the **Angular Frontend Application** for an enterprise-level Supply Chain and ERP system. Built with the latest **Angular 21** and **Standalone Components**, this project heavily focuses on **Admin Operations, Security, and Master Data Management (MDM)**. It provides a highly interactive and secure command center to configure the entire ecosystem of the ERP, ensuring seamless data flow to the interconnected backend services.

---

## 🚀 Core Modules & Features

* 🔑 **Role-Based Access Control (RBAC):** Comprehensive role management interface. Administrators can dynamically create roles and map permissions to restrict unauthorized access across the application utilizing Angular Route Guards (`CanActivate`).
* ⚙️ **Master Data Management (MDM):** Extensive CRUD interfaces for system-wide entities. Features robust management for Departments, Currencies, Unit Sets, and advanced Multi-step Product configurations.
* 📊 **Interactive Dashboard & Analytics:** Real-time data visualization providing key metrics, pending operations, and overall system health status at a glance.
* 📄 **Dynamic Reporting System:** Configurable reporting interfaces allowing management to generate, filter, and export critical business data.

---

## 📸 UI Showcases (Admin & Configuration)

> 💡 *Click on the dropdowns below to expand the application screenshots:*

<details>
<summary>📈 1. Admin Dashboard & Analytics</summary>
<br>
<img src="https://via.placeholder.com/800x450.png?text=Admin+Dashboard+Screenshot" alt="Admin Dashboard" width="100%">
</details>

<details>
<summary>🛡️ 2. Security & Role Management</summary>
<br>
<img src="https://via.placeholder.com/800x450.png?text=Security+Management+Screenshot" alt="Security Management" width="100%">
</details>

<details>
<summary>⚙️ 3. Master Data: Departments & Currencies</summary>
<br>
<img src="https://via.placeholder.com/800x450.png?text=Master+Data+Screenshot" alt="Master Data" width="100%">
</details>

<details>
<summary>📦 4. Product Configuration Form</summary>
<br>
<img src="https://via.placeholder.com/800x450.png?text=Product+Form+Screenshot" alt="Product Configuration Form" width="100%">
</details>

<details>
<summary>📋 5. System Reports</summary>
<br>
<img src="https://via.placeholder.com/800x450.png?text=System+Reports+Screenshot" alt="System Reports" width="100%">
</details>

---

## 📂 Project Architecture

The application follows a highly modular directory structure utilizing **lazy loading** and **core singletons** to maintain high performance and scalability:

```text
src/app/
├── core/             # Singleton services, Auth Interceptors, Route Guards
├── layout/           # Master layouts (Sidebar, Header, Protected Admin Area)
├── modules/          # Feature modules (Lazy Loaded)
│   ├── admin/        # Role Management, Users, Security
│   ├── dashboard/    # Admin metrics and charts
│   ├── master/       # MDM (Departments, Currencies, Products)
│   └── reports/      # System-wide reporting tools
├── shared/           # Reusable components, custom pipes, and directives
└── app.routes.ts     # Centralized routing configuration