# Diego Guzmán

**Full-stack software engineer and co-founder of [PuroCode](https://www.purocode.com/) in Chile**

I build multi-tenant SaaS products and AI agents that work with business data. My work spans React interfaces, TypeScript APIs, PostgreSQL schemas, automated tests and deployment.

## AI engineering and agentic development

In Puragenda, I built the orchestration layer for Puri, an assistant that uses the OpenAI API to answer questions about bookings, availability and revenue. Its 14 read-only tools enforce business and branch permissions.

I also built an OAuth-protected Model Context Protocol (MCP) server and a custom skill for ChatGPT and Codex. An agent can prepare an appointment change, but the user must approve it in Puragenda before execution. Idempotency keys protect against duplicate bookings on retries.

[Engineering case study](./work/puragenda.md) · [Public integration guide in Spanish](https://www.puragenda.cl/integraciones/chatgpt)

## Technical skills

<img src="./assets/core-stack.svg" alt="TypeScript, React, Next.js, Node.js, PostgreSQL, and Docker" width="640">

I also have knowledge of **Go (Golang)** and want to apply it to backend services for payment reconciliation.

## Selected work

**[Óptica Stylo](./work/optica-stylo.md)**<br>
A three-branch retail platform with OpenAI-assisted prescription extraction and human review. [Source code](https://github.com/DiegoSalsa/OpticaStylo)

**[Puragenda](./work/puragenda.md)** · [Live site](https://www.puragenda.cl/)<br>
Bookings, deposits, calendar synchronization and an AI assistant for service businesses.

**[JuntAPP](./work/juntapp.md)** · [Live site](https://www.juntapp.cl/)<br>
Membership, dues and treasury workflows with Mercado Pago reconciliation. [Source code](https://github.com/DiegoSalsa/JuntAPP)

**[PuroCode](./work/purocode.md)** · [Company portfolio](https://www.purocode.com/)<br>
Custom web software and e-commerce built and maintained for clients.

## Engineering practices

- I use Codex to implement changes and review code, then check critical behavior with automated regression tests.
- I configure GitHub Actions to test application changes, audit dependencies and scan pull requests for secrets with Gitleaks.
- In Óptica Stylo, I automated unit, integration and Playwright end-to-end tests. The Vercel build checks Prisma migrations before deployment. [Quality workflow](https://github.com/DiegoSalsa/OpticaStylo/blob/main/.github/workflows/quality.yml)

In Puragenda, the booking service checks availability before it records a reservation.

<img src="./assets/booking-flow.svg" alt="A booking request passes through an availability check before a reservation is saved" width="640">

## Education

I defended my final project for the Computer Science and Informatics Engineering program (*Ingeniería de Ejecución en Computación e Informática*) at Universidad del Bío-Bío in December 2026. Administrative confirmation of the degree is pending.

## Contact

[LinkedIn](https://www.linkedin.com/in/diego-guzman-dev/) · [PuroCode](https://www.purocode.com/)

## Portfolio rights

Original portfolio content is published for reference. [All rights reserved](LICENSE).
