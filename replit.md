# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It provides an integrated suite of tools including an executive dashboard, advanced workspace features (Notion-style with rich editing and database functionalities), and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), and PWA support with push notifications. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations.

## User Preferences
No specific user preferences were provided in the original `replit.md` file.

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching and caching, React Router DOM for main routing, Wouter for sub-application routing.
-   **UI/UX:** Emphasizes a professional appearance, supports PWA installation and push notifications, and includes biometric authentication. Automatically detects mobile vs desktop for appropriate UI rendering.
-   **Routing:** Utilizes a dual-router system: React Router DOM for primary routes (e.g., `/formulario/*`) and Wouter for sub-application routing within the Formulários Platform (e.g., `/formulario/admin/formularios`).

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based authentication.
-   **Architecture:** Multi-tenant design for isolated data and configurations.
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Forms System:** All forms functionality is handled through `server/routes/formularios-complete.ts`, integrating with Supabase for forms and submissions.

**CPF Compliance Consultant System:**
-   **Architecture:** Employs a dual Supabase setup: "Supabase Cliente" for forms/workspace data and "Supabase Master" for a global, multi-tenant CPF compliance cache.
-   **Features:** Multi-tenant isolation, intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption (SHA-256 hash + AES-256 encryption), 60-day cache validity, and automatic cost tracking.
-   **Implementation:** Frontend (`/consultar-cpf`) provides tabs for new queries and historical data. Backend (`server/routes/compliance.ts`) handles query logic, cache management, and BigDataCorp API integration.

**Deployment & Development:**
-   **Environment:** Node.js 20 on Replit with built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).

## External Dependencies
The project integrates with several third-party services and APIs:

-   **Supabase Cliente:** Used for synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated Supabase instance for multi-tenant CPF compliance cache, storing `datacorp_checks`, `tenants_registry`, `compliance_audit_log`, and `form_submissions_compliance_tracking`.
-   **BigDataCorp API:** Integrated for Brazilian CPF compliance and judicial process queries, utilizing an intelligent cache system.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.
-   **JWT_SECRET:** Essential for authentication.
-   **SESSION_SECRET & DATABASE_URL:** Auto-configured by Replit.
-   **CPF Compliance Consultant Secrets (Required):** `SUPABASE_MASTER_URL`, `SUPABASE_MASTER_SERVICE_ROLE_KEY`, `CHAVE_TOKEN` (BigDataCorp API key), `TOKEN_ID` (BigDataCorp token ID), `ENCRYPTION_KEY` (AES-256 for CPF data).