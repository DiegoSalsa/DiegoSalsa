# Puragenda

Service businesses use Puragenda to publish availability, accept bookings and deposits, and manage appointments from an administration panel. The booking page and widget let customers make appointments online. [Live product](https://www.puragenda.cl/)

## My contribution

As a full-stack developer and co-founder at PuroCode, I work on the booking flow, integrations, and the administration experience. I contribute to feature delivery and maintenance with TypeScript, Next.js, PostgreSQL, and Prisma.

## Engineering decisions

- The multi-tenant architecture gives each business its own services, schedules, and bookings on a shared platform.
- Booking combines configured availability, optional deposits, and calendar synchronization. Customers can manage appointments through their booking links.
- Reminders and the Puri assistant support routine scheduling tasks. Tests cover reservation and payment workflows.

```mermaid
flowchart TD
    A[Booking page and widget] --> B[Scheduling service]
    C[Business dashboard] --> B
    B --> D[Business schedules and bookings]
    B --> E[Payment and calendar providers]
    B --> F[Reminders and appointment links]
```

The diagram shows the main product flows. The live site includes a public demo and feature documentation.
