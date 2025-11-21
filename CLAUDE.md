# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Next.js 15 dashboard application built as part of the Next.js App Router Course. It's a financial dashboard for managing invoices and customers, using PostgreSQL for data storage and Next.js App Router for routing.

## Development Commands

### Running the Application
```bash
# Development mode with Turbopack
npm run dev

# Production build
npm run build

# Start production server
npm start
```

### Database Seeding
```bash
# Seed the database (via HTTP endpoint)
# Navigate to http://localhost:3000/seed after starting dev server
# Or make a GET request to /seed route
```

## Architecture

### Tech Stack
- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript (strict mode enabled)
- **Styling**: Tailwind CSS with @tailwindcss/forms plugin
- **Database**: PostgreSQL via `postgres` package
- **Authentication**: NextAuth v5.0.0-beta.25
- **Validation**: Zod for schema validation
- **Icons**: Heroicons

### Project Structure

```
app/
├── lib/                    # Shared utilities and data layer
│   ├── data.ts            # Database queries (uses postgres package)
│   ├── definitions.ts     # TypeScript type definitions
│   ├── utils.ts           # Utility functions (formatCurrency, etc.)
│   └── placeholder-data.ts # Seed data
├── ui/                    # React components
│   ├── dashboard/         # Dashboard-specific components
│   ├── invoices/          # Invoice management components
│   └── customers/         # Customer management components
├── seed/                  # Database seeding route handler
├── query/                 # Query testing route handler
└── page.tsx              # Home page
```

### Data Layer Architecture

**Database Connection**: The postgres client is initialized in `app/lib/data.ts` using the `POSTGRES_URL` environment variable with SSL required.

**Type System**: All database types are manually defined in `app/lib/definitions.ts`. Types include:
- `User`, `Customer`, `Invoice`, `Revenue` - Core domain models
- `InvoicesTable`, `CustomersTableType` - Denormalized table views with joins
- `LatestInvoiceRaw` - Raw database format before formatting
- Form types like `InvoiceForm`, `CustomerField` - For form operations

**Data Fetching Pattern**: All data fetching functions are in `app/lib/data.ts` and follow this pattern:
- Async functions that use the postgres template literal syntax
- Error handling with console.error and thrown errors
- Data transformation (e.g., formatCurrency) happens after fetching
- Pagination uses `ITEMS_PER_PAGE = 6` constant with offset calculation

**Currency Handling**: Amounts are stored in the database as integers (cents) and converted to dollars using `formatCurrency()` in `app/lib/utils.ts` which divides by 100 and formats as USD.

### UI Component Organization

Components are organized by feature area:
- `app/ui/dashboard/` - Cards, charts, navigation for dashboard
- `app/ui/invoices/` - Forms, tables, pagination, status badges for invoices
- `app/ui/customers/` - Customer-related components
- `app/ui/` - Shared components (search, buttons, skeletons, login)

### Database Schema

The application uses four main tables:
- `users` - Authentication (id, name, email, password with bcrypt)
- `customers` - Customer records (id, name, email, image_url)
- `invoices` - Invoice records (id, customer_id, amount, status, date)
- `revenue` - Monthly revenue data (month, revenue)

All tables use UUID primary keys via the uuid-ossp extension.

### Environment Configuration

Required environment variables:
- `POSTGRES_URL` - PostgreSQL connection string with SSL support

### Path Aliases

TypeScript is configured with `@/*` path alias mapping to the root directory (see tsconfig.json).