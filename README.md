<div align="center">

# Café101 - Campus Food Ordering & Delivery Platform

**Order ahead. Pay online. Track it live. Rate the service.**

A full-stack ordering and delivery system for a university campus café, running on Microsoft Azure.

[![Live demo](https://img.shields.io/badge/%F0%9F%9A%80_Live_demo-Open_the_website-C49A52?style=for-the-badge)](https://ist-wst-group-26.azurewebsites.net/)

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![ASP.NET](https://img.shields.io/badge/ASP.NET_Web_Forms-512BD4?logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?logo=microsoftazure&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PayFast](https://img.shields.io/badge/PayFast-sandbox-555555)

</div>

---

## 👉 Try it

**Live site: <https://ist-wst-group-26.azurewebsites.net/>**

1. Open the site and browse the menu (no account needed).
2. Create a free customer account, add items to the cart, and place an order for **collection** or **delivery**.
3. Watch it appear on the **Track Order** page and in your notification bell.

> **Note:** the site is hosted in a university Azure environment, so availability can change. Online payments run in **PayFast's sandbox** - no real money is ever taken.

---

## What it is

Café101 started as a university group project (UKZN, *Applied Systems Implementation*) to replace a manual, walk-in-only café with a connected system. It has three parts that share **one SQL Server database**:

| Part | Who uses it | What it does |
|---|---|---|
| **Customer website** (this repo) | Students and staff ordering food | Browse, order, pay, track, review |
| **Management area** (this repo) | Manager / Owner | Dashboards, reports, menu, staff and customer management |
| **Delivery area** (this repo) | Delivery staff | Pick up and deliver orders |
| Staff desktop POS (separate C# WinForms app, *not in this repo*) | Cashier, kitchen | Take counter orders, run the kitchen, mark orders ready |

Because both apps use the same database, an order placed on the website shows up in the kitchen's desktop app, and when the kitchen marks it **Ready**, the customer is notified automatically.

---

## Features

### For customers
- **Menu** with live search, category filters, photos, item details and customer reviews
- **Instant shopping cart** - add, update quantity or remove without a page reload (AJAX), with live stock checks
- **Checkout** for collection or delivery, optional scheduled orders, welcome discount, and VAT-inclusive pricing
- **Payment** by cash, card, or **PayFast** online payment (sandbox)
- **Confirmation email** with an itemised summary, and **"your order is ready"** notifications by email and in-app
- **Order tracking**, order history and one-click reorder
- **Ratings** after an order: rate the **service**, the **delivery**, and the individual **items**
- **Help assistant** (chatbot) for FAQs and live order-status lookup
- Password reset by email, profile management

### For delivery staff
- Delivery queue with the customer's address
- Status flow: **Ready → Out for delivery → Delivered**, recorded against the delivery person
- One-time delivery codes to confirm the handover to the customer

### For managers and owners
- Dashboard with sales, active orders and low-stock alerts
- **Business-intelligence reports** - charts and tables for revenue, sales by category, payment methods, peak hours, online vs in-person orders, **delivery performance per driver**, and customer reviews
- Menu, employee and customer management
- A **mailbox** that collects customer messages from the Contact page, reviews and scheduled orders

### Platform
- **Role-based access control** - each page declares which roles may open it (Customer, Manager, Owner, Delivery staff on the web; Cashier and Head Chef on the desktop app)
- Branded **transactional emails** (reset, welcome, confirmation, ready, delivered) with automatic provider fallback
- Background watcher that detects orders marked Ready in the desktop app and notifies the customer exactly once
- Central error logging and friendly error messages

---

## Architecture

```mermaid
flowchart LR
    C[Customer browser] -->|HTTPS| W[ASP.NET Web Forms site<br/>Azure App Service]
    M[Manager / Delivery staff] -->|HTTPS| W
    W --> DB[(SQL Server<br/>single shared database)]
    P[Desktop POS<br/>C# WinForms] --> DB
    W -->|payment redirect + signed callback| PF[PayFast sandbox]
    W -->|Gmail SMTP / Brevo API| E[Email]
    W -.->|background watcher| DB
```

**Code layout**

```
Account/        Private pages: dashboards, reports, management screens
Code/           Data access, access control, email, payments, discounts, notifications
Content/        Site CSS, images and menu photos
Database/       Incremental SQL scripts
*.aspx          Public and customer pages (menu, cart, checkout, tracking, ...)
Site.Master     Shared layout, role-aware navigation, notification bell, help assistant
```

---

## Tech stack

| Area | Technology |
|---|---|
| Language | C# |
| Web framework | ASP.NET Web Forms (.NET Framework 4.7.2), master pages |
| Database | Microsoft SQL Server, ADO.NET with **parameterised queries** |
| Front end | HTML5, custom CSS theme, vanilla JavaScript (`fetch`/AJAX), Chart.js for reports |
| Payments | PayFast (sandbox) with signed server-to-server confirmation |
| Email | Gmail SMTP with Brevo API fallback, one branded HTML template |
| Hosting | Microsoft Azure App Service |
| Tooling | Visual Studio 2022, SQL Server Management Studio, Git |

---

## What this project demonstrates

- **Full-stack delivery** - UI, business logic, relational database and cloud deployment in one product
- **Integrating real services** - a payment gateway, transactional email and cloud hosting
- **Security basics** - role-based authorisation on every private page, parameterised SQL, hashed passwords, server-side and client-side validation, secrets kept out of source control
- **Multi-application design** - a web app and a desktop app sharing one database, kept consistent by design
- **Product thinking** - notifications, ratings, delivery performance and reports built around what the business actually needs
- **Working in a team of seven**, using branches and pull requests

---

## Run it locally

**Prerequisites:** Visual Studio 2022 (ASP.NET and web development workload), .NET Framework 4.7.2, SQL Server.

```bash
git clone https://github.com/sani-myandu-tech/Cafe101-Ordering-Website.git
```

1. Open `Cafe101Website.sln` in Visual Studio and restore NuGet packages.
2. In `Web.config`, replace the placeholder connection string (`YOUR_SERVER`, `YOUR_DATABASE`, `YOUR_USER`, `YOUR_PASSWORD`) with your own SQL Server details.
3. **Database:** the original schema was provisioned in the course database and is not included here. The scripts in `Database/` add the later changes (delivery tracking, service ratings, ready notifications, order-type constraints). Some of these are also applied automatically at start-up.
4. *(Optional, for emails)* copy `secrets.config.example` to `secrets.config` and fill in a Gmail App Password or a Brevo key. `secrets.config` is git-ignored — **never commit it**.
5. Press **F5**.

---

## Honest notes and next steps

Things I would improve with more time:

- Replace unsalted SHA-256 password hashing with a salted, slow algorithm (PBKDF2 or bcrypt)
- Add automated tests and a CI/CD pipeline (GitHub Actions) to deploy to Azure
- Move secrets to Azure Key Vault
- Export reports to PDF/CSV, and add SMS notifications
- Include a full, runnable database schema script

---

## My Team

Built by **Group 26 - Code Crafters**, a team of seven students at the University of KwaZulu-Natal.

*Development used AI-assisted tools; this was declared in the project report, as the course required.*

---

<div align="center">

**[🚀 Open the live site](https://ist-wst-group-26.azurewebsites.net/)**

</div>

