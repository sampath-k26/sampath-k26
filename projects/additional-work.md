# Additional engineering projects

[Project index](README.md) · [GitHub profile](../README.md)

## School Management ERP

A school operations application designed around independent deployments. The architecture separates the React frontend, Fastify API, and background worker in a TypeScript workspace. Each deployment has its own PostgreSQL database, with organization, school, and branch boundaries modeled inside it.

**Stack** · TypeScript, React, Fastify, PostgreSQL  
**Source** · Private

[Read the full School Management ERP case study](school-management-erp.md).

## ThermoLab

A bilingual English and Telugu web application for appliance technology education. Learners can navigate component views, guided lessons, and virtual practice. A shared Next.js interface is driven by an appliance registry so new profiles reuse navigation and lesson layouts.

The static Progressive Web App (PWA) caches its shell and a bounded set of recently viewed frames. Browser storage preserves bookmarks, progress, and language preferences. Browser tests cover locale switching, persistence, slow-load fallbacks, and automated accessibility checks.

**Stack** · TypeScript, Next.js, React, service workers, Playwright

[Open the public ThermoLab site](https://appliance-views.vercel.app/). Source is private.
