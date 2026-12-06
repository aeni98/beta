# OrderFlow Dashboard

A lightweight order-management dashboard deployed on Vercel with Supabase email/password authentication.

**Live website:** https://order-dashboard-demo-aeni98s-projects.vercel.app

## Features

- Login and account registration through Supabase Auth
- Persistent user sessions and sign-out
- Dummy order data and key performance indicators
- Weekly activity and status charts (Chart.js)
- Search and status filtering
- CSV export and dark mode

## Stack

- Static HTML, CSS and JavaScript
- Supabase JavaScript client, loaded from a CDN
- Chart.js, loaded from a CDN
- Vercel static hosting

## Run locally

From the repository root:

```sh
python -m http.server 3000
```

Open http://localhost:3000. The project does not require a package installation or build step.

## Configure Supabase Auth

The current `index.html` initializes Supabase with its **public** project URL and publishable key. Never add a Supabase secret/service-role key to browser code.

1. Open your Supabase project's **Authentication → Providers → Email** page. Enable email signups and set the confirmation policy.
2. Under **Authentication → URL Configuration**, set the Site URL to `https://order-dashboard-demo-aeni98s-projects.vercel.app`.
3. Add the same URL to Allowed Redirect URLs. For local development also add `http://localhost:3000/**`.
4. Configure a custom SMTP provider before opening email signup widely.

## Deploy to Vercel

Import this GitHub repository as a new Vercel project or connect it to the existing project. Use the **Other** framework preset, no build command and the repository root as output. Git integration is **not** configured merely by uploading the files to GitHub.

## Important security notes

This is a **demo dashboard**. Order data is fictitious and stored directly in browser JavaScript. The client-side dashboard visibility control is *not* server-side access control and must not be used to protect sensitive information. Before storing real orders or user data, add server-side authorization and Supabase Row Level Security policies. The `public` schema currently has no application tables.
