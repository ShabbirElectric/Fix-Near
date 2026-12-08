# FixNear – Vercel-ready static preview

This folder contains the 8 HTML screens exported from Google Stitch, arranged as a multi-page static website.

## Pages
- `/` – Customer homepage
- `/service-categories/` – Service categories
- `/technician-listing/` – Technician listing
- `/technician-profile/` – Technician profile
- `/booking-flow/` – Booking flow
- `/owner-customer-view/` – Owner/customer view
- `/about/` – About Us
- `/admin-dashboard/` – Admin dashboard

## Deploy with GitHub + Vercel

1. Create a new GitHub repository named `fixnear`.
2. Upload the **contents of this folder** to the repository root (so `index.html` is at the root).
3. In Vercel, choose **Add New → Project** and import the `fixnear` repository.
4. Framework Preset: **Other**.
5. Build Command: leave empty.
6. Output Directory: `.` (or leave the default if Vercel detects static HTML).
7. Click **Deploy**.

No build step is required for this static HTML preview.

## Important limitations
- This is a front-end prototype, not a production marketplace backend.
- Login, real customer accounts, technician onboarding, persistent bookings, payments, payouts and admin data are not connected to a database.
- Tailwind CSS and some visual assets load from external CDNs/URLs, so visitors need an internet connection.
- Some buttons and links are visual/demo interactions only.
- The admin dashboard is a UI screen and should be protected by real authentication before any production use.

## Before production
Connect a backend (for example Django + PostgreSQL), implement authentication and role permissions, booking APIs, payment verification/webhooks, file storage, notifications, and security controls. Never publish real customer or technician personal data in this prototype.
