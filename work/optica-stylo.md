# Óptica Stylo

An optical retailer needs to keep sales, stock, appointments, and clinical work coordinated across branches. This project brings those workflows into one platform alongside the online storefront.

## My contribution

I worked on the application from requirements and data modeling through implementation, automated testing, and deployment. The platform became my final engineering project at Universidad del Bío-Bío, which I defended in December 2026.

## Engineering decisions

- A modular Next.js application keeps storefront, point-of-sale, scheduling, inventory, and clinical workflows in one deployment. PostgreSQL and Prisma back the operational data model.
- The storefront includes a virtual frame try-on using Three.js and face tracking. The prescription workflow extracts information from an image and presents it for human review.
- Server-side authorization is part of the design for branch and staff workflows. Automated tests cover important access and sales scenarios, and Docker provides a repeatable deployment package.

The result is a deployed platform covering online purchases and day-to-day branch operations. Clinical records and internal screens are omitted from this case study.
