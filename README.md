# BayManager

BayManager is a web-based vehicle service and garage management system. It brings customers, mechanics and garage admins into one place, replacing the manual record-keeping that makes bookings, repair work and billing hard to track.

## What it does

A customer books a service for their vehicle. The admin turns the booking into a job card and assigns it to a mechanic. Once the work is done, the admin raises an invoice, the customer pays online and then rates the service.

```mermaid
flowchart LR
    A[Customer books a service] --> B[Admin creates a job card and assigns staff]
    B --> C[Staff completes the work]
    C --> D[Admin generates an invoice]
    D --> E[Customer pays online]
    E --> F[Customer leaves feedback]
```

## Who uses it

**Admins** manage customers, vehicles, staff and bookings, create and assign job cards, generate invoices, review feedback, and view revenue and service reports.

**Staff** see the job cards assigned to them, update their progress and check their ratings.

**Customers** add their vehicles, book services, track progress, pay invoices and give feedback.

## Highlights

- Separate dashboards and permissions for each role
- Live updates as bookings and job cards change
- Email when a booking is confirmed and when the service is completed
- Online card payments through Stripe (test mode)
- Ratings for both the garage and the mechanic

## How it is built

The front end is a React app styled with Tailwind CSS. It talks to a Node.js and Express REST API backed by MongoDB. Sign-in uses JSON Web Tokens, live updates use Socket.IO and payments use Stripe.
