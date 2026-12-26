# School Management ERP

[Project index](README.md) · [GitHub profile](../README.md)

**School operations platform · December 2026 · Private source**

School Management ERP covers day-to-day academic and administrative workflows across multiple schools and branches. Each installation has its own PostgreSQL database. The TypeScript workspace includes a React frontend, a Fastify API, and a background worker.

## What the platform covers

- **Academic setup** · Academic years, classes, sections, subjects, and teaching assignments.
- **People and enrollment** · Student and guardian records, staff profiles, enrollment, transfers, and year-to-year progression.
- **Daily operations** · Attendance records, timetable scheduling, and role-scoped notices.
- **Assessment and reporting** · Exam setup, marks entry and publication, and reports filtered by school, branch, and academic year.

## Engineering decisions

- **Keep access scoped.** School and branch roles govern what people can view or change. Guardian and staff access follows their verified relationships.
- **Preserve historical records.** Enrollment changes, teacher reassignments, and corrections retain the context needed to report on past terms.
- **Check competing updates.** Integration checks cover scenarios such as duplicate requests, scheduling conflicts, and changes made while approvals are pending.

## Verification

Local verification exercised representative manager, teacher, staff, and guardian workflows using the React interface, Fastify API, and disposable PostgreSQL instances. Production acceptance is pending.

**Stack** · TypeScript, React, Fastify, PostgreSQL, Better Auth
