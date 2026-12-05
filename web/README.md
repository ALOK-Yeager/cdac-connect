# Web Client

Single unified frontend built with **React**, **TypeScript**, **Vite**, and **Tailwind CSS**, serving both the member portal and role-guarded `/admin/*` governance views.

## Runtime Details

- **Port:** `5173`
- **API Targets:** `core-service` (`:8080`), `admin-service` (`:5100`), `payment-service` (`:8081`) — or single-origin `gateway` (`:5000`) when enabled.

## Directory Structure (`src/`)

| Path | Responsibility |
| :--- | :--- |
| `shared/api/` | Axios client with in-memory bearer injection and silent `/api/auth/refresh` interceptor |
| `shared/auth/` | `AuthContext`, `ProtectedRoute`, `VerifiedRoute`, `AdminRoute` |
| `shared/components/` | Reusable layout, navigation, form controls, safe Markdown renderer |
| `features/auth/` | Registration and login screens |
| `features/verification/` | Proof upload form and verification status banner |
| `features/profile/` | CDAC profile editor and public profile view |
| `features/directory/` | Filterable member directory (`centre`, `course`, `batchYear`, `batchMonth`) |
| `features/feed/` | My Feed, Explore Feed, structured interview experience composer, company stats |
| `features/referrals/` | Referral board, eligibility breakdown, application workflow |
| `features/mentorship/` | Mentor booking and Razorpay Checkout modal integration |
| `features/chat/` | *(Tier 3)* 1:1 DMs and cohort channels |
| `features/admin/` | Verification review queue, moderation cases, audit log UI |

## Security Constraints

- Access tokens are held strictly in React state/memory (never `localStorage` or `sessionStorage`).
- User-authored Markdown is rendered via `react-markdown` with raw HTML disabled.

## Build & Run (Once Initialized)

```bash
npm install
npm run dev
```
