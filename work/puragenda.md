# Puragenda

Service businesses use Puragenda to publish availability, accept bookings and deposits, and manage appointments from an administration panel. The booking page and widget let customers make appointments online. [Live product](https://www.puragenda.cl/)

## My contribution

I work on the booking flow, integrations and administration dashboard as a full-stack developer and co-founder of PuroCode. I use TypeScript, Next.js, PostgreSQL and Prisma.

## Answering a question about availability

A business owner asks which appointments are available tomorrow. Puri needs to identify the authorized branch, check the schedule and return the available slots in the right time zone.

I built a tool-calling loop using the OpenAI API. The standard assistant can call 14 read-only tools in up to four rounds. The backend rechecks permissions and builds answers from verified results. When a tool fails or access is denied, the assistant reports the limitation.

## Changing an appointment through MCP

I built a remote MCP server with OAuth and a custom skill for ChatGPT and Codex. The skill guides the client through the following sequence.

1. Check the connected account and query actual availability.
2. Prepare the requested change and return a summary and an approval link.
3. Let the user review and approve the change in Puragenda.
4. Execute with the original receipt. Recheck access and availability before committing the change.

Retries reuse the operation key and receipt. This lets the server recognize repeated requests and avoid duplicate bookings.

## Verification

I exercised 30 MCP tools over HTTPS with the SDK in an isolated environment. A separate ChatGPT trial covered 11 distinct tools, including availability, revenue summaries and appointment creation after user approval. I also tested tenant isolation, revoked access and repeated requests against PostgreSQL.

The [public setup guide](https://www.puragenda.cl/integraciones/chatgpt) describes the connection and approval flow. The connector was tested in a controlled environment with public bookings disabled by default.

## Booking architecture

- The multi-tenant architecture gives each business its own services, schedules, and bookings on a shared platform.
- Booking combines configured availability, optional deposits, and calendar synchronization. Customers can manage appointments through their booking links.
- Automated tests cover reservations, payments and access controls.

```mermaid
flowchart TD
    A[Booking page and widget] --> B[Scheduling service]
    C[Business dashboard] --> B
    B --> D[Business schedules and bookings]
    B --> E[Payment and calendar providers]
    B --> F[Reminders and appointment links]
```

The diagram shows the main product flows. The live site includes a public demo and feature documentation.
