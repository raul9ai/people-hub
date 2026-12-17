# 👥 People Hub

**An HR web application that follows a person from first contact to employee: candidates, vacancies, interview feedback and hiring metrics in one place.**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

The user interface is in Spanish.

---

## ✨ Features

| Area | What it does |
|---|---|
| 🧑‍💼 **People** | Candidate and employee profiles, search and filters, duplicate email check, notes and activity timeline |
| 📌 **Vacancies** | Create, edit and close positions, assign candidates and move them between stages on a drag-and-drop board |
| 🔄 **Status workflow** | A person's status only changes through allowed transitions, validated on the server |
| 💬 **Feedback** | Managers and admins record interview evaluations with a recommendation |
| 📊 **Dashboard** | Content adapts to the role: hiring KPIs, pipeline funnel and time to hire for HR, own workload for recruiters |
| 🔔 **Notifications** | Emails when a candidate is assigned or feedback arrives, with per-user preferences |
| 🛡️ **Administration** | User accounts, roles and configurable status definitions |

---

## 🔄 Status workflow

```mermaid
stateDiagram-v2
    direction LR
    [*] --> lead
    lead --> applied
    applied --> screening
    screening --> interviewing
    interviewing --> finalist
    finalist --> offer
    offer --> hired
    hired --> active
    active --> probation
    probation --> active
    active --> on_leave
    on_leave --> active
    active --> terminated
    terminated --> [*]
```

A candidate can be `rejected` at any stage before being hired, and can withdraw from most of them. The full set of rules is in [`status-machine.ts`](src/components/features/people/status-machine.ts).

---

## 🔐 Roles

Every API route, except the health check and the OpenAPI document, checks the session, the role and whether the account is active.

| Action | Recruiter | Manager | HR Admin | Super Admin |
|---|:---:|:---:|:---:|:---:|
| Create and edit people, change status | ✅ | — | ✅ | ✅ |
| Create, edit and close vacancies | ✅ | — | ✅ | ✅ |
| List vacancies | All | Own only | All | All |
| Submit feedback | — | ✅ | ✅ | ✅ |
| Configure status definitions | — | — | ✅ | ✅ |
| Manage users and roles | — | — | — | ✅ |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U[Browser] --> M[Middleware<br/>session check]
    M --> P[Pages<br/>React Server Components]
    M --> A[API routes<br/>role check + Zod]
    P --> S[(Supabase<br/>Auth + PostgreSQL)]
    A --> S
    A --> R[Resend<br/>email]
```

| Path | Contents |
|---|---|
| `src/app/(dashboard)/` | Application pages |
| `src/app/api/` | API routes |
| `src/components/features/` | UI grouped by domain: people, positions, dashboard, users |
| `src/lib/schemas/` | Zod validation schemas |
| `src/lib/api/` | Role checks shared by the API routes |
| `src/lib/openapi/` | OpenAPI document definitions |
| `src/types/supabase.ts` | Types generated from the database |

---

## 🧪 Testing

**140 unit tests** with Vitest cover the rules where a mistake would do the most damage:

| Suite | Tests | What it protects |
|---|:---:|---|
| Authentication schemas | 50 | Login, registration and password rules |
| Status workflow | 42 | Allowed and forbidden status transitions |
| People schemas | 36 | Candidate and employee data validation |
| Notification preferences | 12 | Defaults and malformed settings |

Interactive elements carry `data-testid` attributes to support UI automation.

**Next step:** API and end-to-end coverage. The Playwright configuration exists, but there are no E2E specs yet.

---

## 🚀 Run it locally

You need [Bun](https://bun.sh) and a Supabase project. The database schema is not included in this repository: its structure can be seen in [`src/types/supabase.ts`](src/types/supabase.ts).

```bash
bun install
bun run dev      # http://localhost:3000
```

Create a `.env` file with these variables:

| Variable | Required | Purpose |
|---|:---:|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Supabase public key |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Server-side admin operations. Never expose it |
| `NEXT_PUBLIC_APP_URL` | No | Base URL, defaults to `http://localhost:3000` |
| `RESEND_API_KEY` | No | Email sending. Without it, emails are skipped |
| `EMAIL_FROM` | No | Sender address |

The unit tests need no configuration:

```bash
bun run test
```

With the development server running, the API reference is at `/api-docu`.

---

## 🙌 Credits

Built by [Raúl González Casado](https://github.com/raul9ai). The project started from the UPEX Galaxy AI-driven starter template, which provided the initial tooling in `cli/` and `templates/`.
