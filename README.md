# Lumina Review

Next.js + local MySQL app that lets users **log in**, **generate Google review QR codes**, and track **scan/click counts**. Admins manage **users**, **pricing plans**, and **scans-per-QR** limits.

## Flow

1. **User** registers / logs in → `/dashboard` → creates a QR for a Place ID  
2. **Guest** scans `/q/[code]` → scan is counted → Groq drafts a review → paste on Google  
3. **Admin** signs in at the same `/login` page → lands on `/admin` → manages users, QRs, plans, scan limits  

When a QR hits its plan scan limit, further scans are blocked until the plan is upgraded.

## Setup

```bash
npm install
cp .env.example .env.local
```

Fill `.env.local`:

| Variable | Required | Notes |
| --- | --- | --- |
| `MYSQL_HOST` | No | Default `127.0.0.1` |
| `MYSQL_PORT` | No | Default `3306` |
| `MYSQL_USER` | No | Default `root` |
| `MYSQL_PASSWORD` | No | Default empty |
| `MYSQL_DATABASE` | No | Default `lumina_review` (auto-created) |
| `AUTH_SECRET` | Yes | Random string (≥16 chars) |
| `GROQ_API_KEY` | Yes | From [console.groq.com](https://console.groq.com) |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Yes (admin) | Admin login is verified from these env vars only |
| `NEXT_PUBLIC_APP_URL` | Prod | Public origin |

Run the app:

```bash
npm run dev
```

Make sure MySQL is running locally, then initialize tables + seed admin (also **Init MySQL** in the admin UI):

```bash
curl -X POST http://localhost:3000/api/setup
```

Open:

- Login (users + admins): [http://localhost:3000/login](http://localhost:3000/login)  
- Admin dashboard (after admin login): [http://localhost:3000/admin](http://localhost:3000/admin)  

## Stack

- Next.js App Router (Node API routes)  
- Local MySQL (`mysql2`)  
- JWT sessions (`jose`) + `bcryptjs`  
- Groq chat completions for review drafts  
- `qrcode` for PNG generation  

## Notes

- QR landing URLs use `/q/[code]` so each code is tracked independently.  
- Assigning a plan to a user updates that user’s active QR `scan_limit` values.  
- Change the default admin password after first setup.
