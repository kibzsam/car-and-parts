# AutoParts AI ERP - Prototype PRD

## Vision

Build an AI-powered inventory, sales, and purchasing platform for
automotive spare parts shops in Kenya. The first goal is a polished demo
that can evolve into a SaaS product.

------------------------------------------------------------------------

# Demo Goal

The demo should convince the client that the platform can:

-   Track inventory
-   Process sales
-   Manage purchases
-   Produce reports
-   Accept MPESA payments (simulated)
-   Provide AI business insights

Focus on experience over completeness.

------------------------------------------------------------------------

# Tech Stack

## Frontend

-   Next.js
-   TypeScript
-   Tailwind CSS
-   shadcn/ui
-   TanStack Query

## Backend

-   NestJS
-   Prisma
-   SQLite (prototype)

## AI

-   OpenAI or Anthropic
-   Mock AI responses where necessary

------------------------------------------------------------------------

# Pages

## 1. Login

Simple login leading to the dashboard.

## 2. Dashboard

Cards: - Today's Sales - Today's Profit - Inventory Value - Low Stock
Items - Pending Orders

AI Insights: - Fast moving products - Low stock warnings - Dead stock -
Suggested purchases

------------------------------------------------------------------------

## 3. Inventory

Features: - Search - Filters - Add Part - Edit Part - Delete Part

Columns: - Image - SKU - Part Name - Vehicle - Brand - Buying Price -
Selling Price - Quantity - Status

------------------------------------------------------------------------

## 4. Sales (POS)

Workflow: 1. Search part 2. Add to cart 3. Select customer 4. Payment
method 5. Complete sale

Payment methods: - Cash - MPESA (simulate success) - Card

------------------------------------------------------------------------

## 5. Purchases

Create purchase order.

Receive stock.

Inventory increases automatically.

------------------------------------------------------------------------

## 6. Suppliers

Store: - Name - Contact - Phone - Email - Notes

------------------------------------------------------------------------

## 7. Reports

Charts: - Sales - Profit - Inventory Value - Top Selling Parts

------------------------------------------------------------------------

## 8. AI Assistant

Example prompts:

-   What should I reorder?
-   Why are sales down?
-   Show low stock items.
-   Find brake pads for Toyota Premio.

------------------------------------------------------------------------

# AI Features

## Inventory Agent

Answers stock questions.

## Sales Agent

Analyses sales trends.

## Purchasing Agent

Suggests reorder quantities.

## Forecast Agent

Predicts future demand.

------------------------------------------------------------------------

# Database Models

## Product

-   id
-   sku
-   name
-   brand
-   category
-   vehicleCompatibility
-   buyingPrice
-   sellingPrice
-   quantity
-   reorderLevel
-   image

## Sale

-   id
-   customer
-   total
-   paymentMethod
-   createdAt

## SaleItem

-   saleId
-   productId
-   quantity
-   price

## Purchase

-   id
-   supplier
-   total
-   createdAt

## Supplier

-   id
-   name
-   phone
-   email

------------------------------------------------------------------------

# Prototype Roadmap

## Day 1

-   Login
-   Dashboard
-   Inventory
-   Sales
-   Purchases

## Day 2

-   Reports
-   AI Chat
-   MPESA simulation

## Phase 2

-   Daraja integration
-   Real AI recommendations
-   Multi-branch support
-   SaaS subscriptions

------------------------------------------------------------------------

# Demo Script

1.  Login
2.  Show dashboard
3.  Search inventory
4.  Add a new product
5.  Complete a sale using MPESA
6.  Show stock reduction
7.  Ask the AI: "What should I reorder next week?"
8.  Show reports
9.  Close by explaining future features:
    -   OCR invoices
    -   Photo-based part recognition
    -   WhatsApp ordering
    -   Multi-branch inventory

------------------------------------------------------------------------

# SaaS Vision

Future modules:

-   Multi-tenant architecture
-   Branch management
-   Staff roles & permissions
-   Accounting
-   Customer loyalty
-   SMS & WhatsApp notifications
-   AI demand forecasting
-   AI pricing suggestions
-   AI purchase recommendations

Target customers: - Spare parts shops - Garages - Tyre centres - Auto
service centres - Vehicle dealerships
