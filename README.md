# Dashboard Portfolio Vito

A private admin dashboard used to manage portfolio **experiences** (create, edit, delete) stored in MongoDB.

---

## ✨ Features

- List all experiences in a table
- Add a new experience with a multi-step form
- Edit an existing experience
- Delete an experience
- Upload and manage images with Cloudinary
- Dark/light mode support
- Simple PIN-based authentication (`nip`) for protected actions

---

## 🧱 Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Database:** MongoDB
- **ORM:** Prisma
- **UI:** Tailwind CSS + shadcn/ui + Radix UI
- **Forms/Validation:** React Hook Form + Zod
- **Table:** TanStack React Table
- **Image Uploads:** next-cloudinary
- **Notifications:** sonner

---

## 📁 Project Structure

```txt
app/
  api/auth/route.ts          # PIN auth API endpoint
  auth/login/page.tsx        # Login page (enter 4-digit PIN)
  auth/logout/page.tsx       # Logout page
  add-experience/page.tsx    # Create experience page
  [experienceId]/page.tsx    # Edit experience page
  columns.tsx                # Table column definitions + row actions
  data-table.tsx             # Generic table component
  layout.tsx                 # Root layout + navbar + theme provider
  page.tsx                   # Home page (list experiences)

actions/
  auth.ts                    # Server auth helper (cookie vs env PIN)
  experience.ts              # Server actions: add, update, delete

data/
  experience.ts              # Read-only DB queries

components/
  form-add-experience.tsx    # Main add/edit form
  image-upload.tsx           # Cloudinary upload widget wrapper
  navbar.tsx                 # Top navigation
  ui/*                       # shadcn/ui primitives

schemas/
  index.ts                   # Zod schema for experience form

prisma/
  schema.prisma              # DB schema + enums

lib/
  prismadb.ts                # Prisma client singleton
  utils.ts                   # Utility helpers (className merge)
```

---

## ✅ Prerequisites

- Node.js 18+ (recommended: Node 20)
- pnpm
- MongoDB database
- Cloudinary account (for image uploads)

---

## ⚙️ Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL="mongodb+srv://<user>:<password>@<cluster>/<db>?retryWrites=true&w=majority"
VITO_DASHBOARD_NIP="1234"
```

> `VITO_DASHBOARD_NIP` is the 4-digit PIN used for login.

---

## 🚀 Getting Started

Install dependencies:

```bash
pnpm install
```

Generate Prisma client (also runs automatically on postinstall):

```bash
pnpm prisma generate
```

Run in development:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## 🔐 Authentication Flow

- User goes to `/auth/login` and enters 4-digit PIN.
- `POST /api/auth` validates PIN against `VITO_DASHBOARD_NIP`.
- If valid, a `nip` cookie is set for 2 weeks.
- Server actions (`addExperience`, `updateExperience`, `deleteExperience`) verify auth before writing to DB.

---

## 🗃️ Data Model

Main model: `Experience`

- `thumbnailTitle: string`
- `thumbnailImage: string`
- `experienceCategory: postproduction | evenementiel | composition`
- `experienceType: professionelle | personnelle | scolaire`
- `title: string`
- `description: string`
- `competences: string[]`
- `liensYoutube: string[]`
- `images: { url: string }[]`

Defined in `prisma/schema.prisma`.

---

## 🧪 Useful Scripts

```bash
pnpm dev        # Start dev server
pnpm build      # Build production app
pnpm start      # Run production server
pnpm lint       # Run ESLint
```

---

## 🛠️ Notes for Contributors

- Keep form validation in sync between:
  - `schemas/index.ts` (Zod)
  - `actions/experience.ts` (server parsing/transforms)
  - `prisma/schema.prisma` (DB shape)
- If you add new image domains, update `next.config.mjs`.
- UI components under `components/ui` are generated/adapted from shadcn/ui.

---

## 📌 Next Improvements (Suggested)

- Replace PIN auth with full user/session auth (NextAuth/Auth.js, Clerk, etc.)
- Add tests for server actions and validation
- Add pagination/search/sorting to the experiences table
- Improve error handling and remove debug logs in production

