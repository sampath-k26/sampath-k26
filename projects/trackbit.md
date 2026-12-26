# Trackbit

[Selected projects](../README.md#selected-projects)

**Personal productivity and finance application · Private source**

## What I built

Trackbit brings habits, tasks, milestones, personal finance, and reminders into one workspace. The Next.js interface uses an Express.js API backed by PostgreSQL and Drizzle ORM.

## Engineering decisions

- **Scope data to the signed-in user.** Session authentication establishes the user for API requests. Data reads and writes use that user scope.
- **Keep related writes consistent.** Database transactions group updates that must succeed together. Edit-conflict checks detect stale writes when two requests update the same record.
- **Deliver reminders in a background worker.** A worker processes reminders independently of web requests. Deduplication protects against sending the same reminder twice.

## How I verified it

Tests cover user isolation, concurrent updates, and reminder deduplication. The integration suite uses synthetic records in a dedicated test database and a local mail service.

**Stack** · Next.js, TypeScript, Express.js, PostgreSQL, Drizzle ORM, Docker
