# JuntAPP

Neighborhood associations use JuntAPP to manage their membership register, track dues, and share treasury activity with their community. [Live product](https://www.juntapp.cl/)

## My contribution

I worked on full-stack features supporting member records, dues, and treasury. That work includes role-aware interfaces, access rules, and the platform’s Next.js frontend.

## Engineering decisions

- Directors, treasurers, and residents have different workflows and access levels. Access rules are enforced in the application and in the Supabase/PostgreSQL data layer.
- The treasury distinguishes financial entries and dues from member-facing summaries. The member portal can show the information relevant to the resident’s own organization.
- Next.js and TypeScript support the dashboard and member experience. The data layer keeps organizations separate within the same platform.

The public product site shows a sample treasury view and describes the member and director workflows.
