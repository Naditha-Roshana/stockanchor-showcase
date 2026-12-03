<div align="center">

# 📦 StockAnchor

### Cloud inventory & stock management for small businesses

*Powerful underneath. Simple on the surface.*

![Status](https://img.shields.io/badge/version-v1%20(Basic%20Plan)-blue)
![Type](https://img.shields.io/badge/type-multi--tenant%20SaaS-purple)
![Frontend](https://img.shields.io/badge/frontend-React%20%2B%20TypeScript-61DAFB?logo=react&logoColor=white)
![Backend](https://img.shields.io/badge/backend-Node.js%20%2B%20Fastify-339933?logo=nodedotjs&logoColor=white)
![Database](https://img.shields.io/badge/database-MySQL%208-4479A1?logo=mysql&logoColor=white)
![ORM](https://img.shields.io/badge/ORM-Prisma-2D3748?logo=prisma&logoColor=white)

**[🌐 Live Demo](#-live-demo)** · **[✨ Features](#-main-features)** · **[🏗️ Architecture](#%EF%B8%8F-system-architecture)** · **[📬 Contact](#-contact--project-inquiries)**

</div>

> 🔒 **Showcase repository.** This repository presents the StockAnchor project: what it does, how it is built, and what I contributed. The source code is maintained in a private repository.

---

## 📖 Introduction

**StockAnchor** is a cloud-based inventory and stock management platform designed for small businesses. It lets a business record every stock movement, track suppliers and customers, understand stock value at a glance, and export reports, without the complexity of enterprise ERP software.

It is built as a **multi-tenant SaaS**: each business works in its own isolated workspace, with team members assigned role-based access (Owner, Admin, Staff).

---

## 🔎 Project Overview

| | |
|---|---|
| **Product** | StockAnchor: inventory & stock management |
| **Release** | v1 – Basic Plan |
| **Model** | Multi-tenant SaaS |
| **Front end** | React + TypeScript (Vite, Tailwind CSS v4, shadcn-style components on Radix) |
| **Back end** | Node.js (Fastify) REST API + Prisma ORM |
| **Database** | MySQL 8 |
| **Structure** | npm-workspaces monorepo with a shared validation/types package |
| **Runtime** | Node.js 22+ |

---

## 🎯 Problem Statement

Small businesses often track stock in spreadsheets or paper notebooks. Counts drift, nobody can tell *who* changed a quantity or *why*, low stock is noticed too late, and producing a clean report takes manual work.

Enterprise inventory tools solve these problems but are usually too heavy and expensive for a small team.

**StockAnchor aims to close that gap:** a focused, easy-to-learn system with a reliable audit trail, clear dashboards, and simple reporting, at a level of complexity a small business can actually adopt.

---

## ✨ Main Features

### 📦 Inventory & Stock
| Feature | Description |
|---|---|
| **Products** | Maintain the product catalogue, organised by **categories** |
| **Stock In / Stock Out** | Record incoming and outgoing stock |
| **Adjustments** | Correct stock levels when counts differ |
| **Tamper-proof Stock History** | A trustworthy history of stock movements |
| **Barcode-scanner-ready entry** | Stock entry designed to work with barcode scanners |

### 🤝 Business Relationships
| Feature | Description |
|---|---|
| **Suppliers** | Manage the suppliers you buy from |
| **Customers** | Manage the customers you sell to |

### 📊 Insights & Reporting
| Feature | Description |
|---|---|
| **Dashboard** | Stock value, low-stock and out-of-stock items, trends, and top movers, with a 14-day stock in vs out chart and quick actions |
| **8 Reports** | Built-in reports with **PDF and CSV export** |

### 👥 Team & Experience
| Feature | Description |
|---|---|
| **Team roles** | Owner / Admin / Staff access levels |
| **Light / Dark mode** | Plus **5 accent colours** |
| **Command palette** | Quick navigation with `Ctrl/⌘ + K` |
| **Account recovery** | Password-reset flow |
| **Responsive layout** | Designed to work on phone, tablet and desktop |

---

## 🧰 Technologies Used

| Layer | Technology |
|---|---|
| **Front end** | React, TypeScript, Vite, Tailwind CSS v4, Radix UI primitives (shadcn-style components) |
| **Back end** | Node.js, Fastify, TypeScript |
| **Database & ORM** | MySQL 8, Prisma (schema + migrations) |
| **Validation & shared types** | Zod schemas shared between front end and back end |
| **Testing** | API integration tests |
| **Quality tooling** | Strict TypeScript across all packages, automated WCAG AA colour-contrast check |
| **Tooling** | npm workspaces monorepo |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    U["👤 Users<br/>Owner / Admin / Staff"] --> W["🖥️ Web App<br/>React + TypeScript"]
    W -->|REST API| A["⚙️ API<br/>Node.js + Fastify"]
    A --> P["🔷 Prisma ORM"]
    P --> D[("🗄️ MySQL 8")]
    S["📦 Shared package<br/>Zod schemas · enums · permissions · plan limits · API types"]
    S -.-> W
    S -.-> A
```

### 📁 Project Structure

```
stockanchor/
├── apps/
│   ├── api/        Fastify REST API, Prisma schema & migrations, integration tests
│   └── web/        React app (Vite, Tailwind v4, shadcn-style components on Radix)
├── packages/
│   └── shared/     Zod schemas, enums, permission map, plan limits, API types
└── docs/           Architecture, API, security review, deployment
```

The `shared` package is the single source of truth for validation rules, permissions, and plan limits, so the web app and the API always agree.

---

## 📸 Screenshots & UI Previews

### 🖥️ Dashboard
*Stock value, product and unit counts, low / out-of-stock indicators, today's movements, a 14-day stock in vs out chart, and a "Needs attention" list, with quick actions and a `Ctrl + K` search.*

![StockAnchor dashboard](assets/screenshots/dashboard.png)

### 🔐 Sign-in
*Clean split-screen sign-in with a link to create a business account and a password-reset option.*

![StockAnchor sign-in page](assets/screenshots/login.png)

<!--
  Want to show more? Add images to assets/screenshots/ (products, stock entry,
  stock history, reports, light mode) and reference them here.
  Tip: never show real customer data, emails, or credentials in screenshots.
-->

---

## ⚙️ How the System Works

1. **Register your business.** A new business creates its own isolated workspace, with the registering user as **Owner**.
2. **Set up the basics.** Add categories, products, suppliers, and customers. Invite team members as Admin or Staff.
3. **Record stock movements.** Use **Stock In**, **Stock Out**, or **Adjustments**, optionally with a barcode scanner. Every movement is written to the **Stock History**.
4. **Monitor the business.** The **Dashboard** surfaces stock value, low and out-of-stock items, trends, and top movers.
5. **Report and export.** Run any of the 8 reports and export to **PDF** or **CSV**.

---

## 💡 Key Technical Highlights

| Highlight | Why it matters |
|---|---|
| 🏢 **Multi-tenant design** | Multiple businesses share one platform, each with its own workspace |
| 🔐 **Role-based permissions** | A central permission map (Owner / Admin / Staff) shared by API and UI |
| 🧾 **Tamper-proof stock history** | Builds trust in stock numbers and supports accountability |
| 🔗 **End-to-end type safety** | Zod schemas and API types shared across front end and back end |
| 🧪 **Integration-tested API** | Automated API tests run against a real MySQL database |
| 🧱 **Strict TypeScript** | Strict type-checking across every package |
| ♿ **Accessibility-minded theming** | Automated WCAG AA contrast check for every accent colour × light/dark mode |
| ⚡ **Productivity UX** | Command palette and barcode-scanner-ready stock entry |
| 🗃️ **Versioned database migrations** | Schema changes are managed through Prisma migrations |
| 💸 **Low-cost deployment** | Documented approach for running on a single low-cost server |
| 📚 **Documented** | Architecture, API reference, security review, and deployment docs |

---

## 🌐 Live Demo

<!-- Fill in ONE of the options below and delete the others. Do not publish demo credentials here. -->

- **Live demo:** `[Add URL here]`
- **Video walkthrough:** `[Add link here]`
- **Demo access:** *Available on request, see [Contact](#-contact--project-inquiries).*

---

## 👨‍💻 My Role & Contributions

<!--
  The original README doesn't say who built what. Please complete this section
  honestly. Keep only the lines that apply to you.
-->

**Role:** `[e.g. Full-Stack Developer / Solo Developer / Team Member]`

| Area | My contribution |
|---|---|
| **Product & design** | `[e.g. Defined features, UI/UX]` |
| **Front end** | `[e.g. React + TypeScript app, theming, command palette]` |
| **Back end** | `[e.g. Fastify REST API, role-based access]` |
| **Database** | `[e.g. Prisma schema, migrations]` |
| **Reports** | `[e.g. PDF/CSV export]` |
| **Testing & quality** | `[e.g. Integration tests, accessibility checks]` |
| **Deployment & docs** | `[e.g. Deployment guide, documentation]` |

---

## 🚀 Future Improvements

<!-- Edit to reflect your real roadmap. Remove anything you don't plan to do. -->

The current release is the **Basic Plan (v1)**. Ideas under consideration:

- [ ] Additional subscription plans beyond Basic
- [ ] `[Add your own planned feature]`
- [ ] `[Add your own planned feature]`

---

## 📬 Contact / Project Inquiries

Interested in StockAnchor, a demo, or working together? Get in touch:

| | |
|---|---|
| 👤 **Name** | `[Your name]` |
| 📧 **Email** | `[your.email@example.com]` |
| 💼 **LinkedIn** | `[LinkedIn URL]` |
| 🐙 **GitHub** | `[GitHub profile URL]` |

---

<div align="center">

⭐ *Thanks for taking a look at StockAnchor.*

© `[Year]` `[Your name]`. All rights reserved. The source code is private and not licensed for reuse.

</div>
