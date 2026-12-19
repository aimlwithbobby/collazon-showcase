# Architecture overview

Collazon separates public browsing, student activity and administrative review.

| Layer | Technology | Role |
| --- | --- | --- |
| Interface | Next.js, React, TypeScript, Tailwind CSS | Search, listing forms and dashboards |
| Server | Next.js server actions, Zod | Validate submissions and check permissions |
| Identity | Supabase Auth | Manage sessions and sign-in |
| Data | PostgreSQL, Supabase | Store listings, conversations and reports |
| Media | Supabase Storage | Store listing images |

## One listing, three views

A seller needs to see a pending submission. A moderator needs to decide whether to publish it. A visitor should see it only after approval. Server-side checks and PostgreSQL row-level security support those different views.

The same separation matters for messaging. A listing can be public while the conversation about it remains limited to its participants.
