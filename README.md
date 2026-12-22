# CleanCity

### A Smart Waste Collection Marketplace

CleanCity is a web-based waste collection marketplace that connects customers with independent waste collectors through an intelligent matching system.

The platform simplifies waste collection by allowing customers to request collection services, receive centrally defined prices, and get matched automatically with suitable collectors.

CleanCity aims to make waste collection more accessible, organized, transparent, and convenient.

---

## Problem Statement

Traditional waste collection can be difficult to coordinate. Customers may struggle to find reliable collectors, compare service prices, and arrange convenient collection times.

Independent waste collectors may also have difficulty finding customers and managing collection requests efficiently.

CleanCity addresses these challenges by providing a centralized digital marketplace where customers and independent collectors can connect.

## Project Objectives

- Simplify the process of requesting waste collection services.
- Connect customers with suitable independent waste collectors.
- Establish transparent and standardized customer-facing prices.
- Improve coordination between customers and collectors.
- Support both cash and online payment options.
- Provide a centralized platform for managing marketplace activities.

## Key Features

### Customer
- Account registration and authentication.
- Create waste collection requests.
- Specify collection location and waste details.
- Receive centrally calculated service prices.
- Automatic matching with suitable collectors.
- Track collection request status.
- Pay using cash or online payment.
- Rate and review collectors.

### Waste Collector
- Register and submit verification information.
- Manage profile and service information.
- Set availability and service areas.
- Receive collection offers.
- Accept or decline collection requests.
- Update collection progress.
- View collection history and ratings.

### Administrator
- Manage customer and collector accounts.
- Verify collector registrations.
- Configure standard service pricing.
- Monitor collection requests and assignments.
- Manage complaints and feedback.
- Monitor marketplace activities.

## How CleanCity Works

1. A customer registers and submits a waste collection request.
2. The system calculates the service price using centrally configured pricing rules.
3. The matching system identifies eligible collectors based on location, availability, service type, and capacity.
4. A suitable collector receives a collection offer.
5. Once accepted, the collection is assigned.
6. The collector completes the collection and updates its status.
7. The customer pays using the selected payment method and can submit feedback.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js, TypeScript |
| Database | PostgreSQL |
| ORM | Prisma |
| Real-time communication | Socket.IO |
| Background jobs | Redis, BullMQ |
| Validation | Zod |
| Data fetching | TanStack Query |

## System Architecture

CleanCity will initially follow a modular monolithic architecture.

The backend will be organized into independent modules responsible for:

- Authentication and authorization
- User and collector management
- Collection requests
- Pricing
- Collector matching
- Job assignments
- Payments
- Notifications
- Feedback and complaints
- Administration

This structure will help keep the application maintainable and make future expansion easier.

## Planned Project Structure

```text
CleanCity/
├── frontend/
├── backend/
├── docs/
│   ├── CleanCity_SRS_v1.0.docx
│   └── CleanCity_TDD_v0.1.docx
├── .gitignore
└── README.md
```

## Installation and Setup

Installation instructions will be added as the frontend and backend applications are configured.

The planned development environment requires:

- Node.js
- npm
- PostgreSQL
- Git

## Project Documentation

Detailed project documentation is available in the `docs/` directory:

- **Software Requirements Specification (SRS):** Defines the functional and non-functional requirements.
- **Technical Design Document (TDD):** Describes the proposed technical architecture and implementation design.

## Project Status

**Status:** Initial documentation and project setup completed. Development is planned.

## Future Improvements

- Advanced collector matching and optimization.
- Real-time collection tracking.
- Online payment gateway integration.
- Analytics and reporting dashboard.
- Improved service coverage and scalability.

---

**CleanCity — Making Waste Collection Smarter and More Accessible.**