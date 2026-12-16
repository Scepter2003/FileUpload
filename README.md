# Supabase Quick Drop

A minimalist, zero-build, single-file web utility for transferring files across devices using Supabase Auth and Supabase Storage, with an optional **delete-after-download** toggle.

## Features

- **Single-File Architecture:** Runs directly from one `index.html` file with embedded CSS and ES module JavaScript—no bundler, build step, or local server required.
- **Email & Password Sign-In:** Authenticates users via `supabase.auth.signInWithPassword()` and reuses active sessions via `getSession()`.
- **File Upload with Upsert:** Uploads selected files to a configured Supabase Storage bucket with `upsert: true`.
- **File Listing & Download:** Lists up to 100 root-level items in the bucket, displays file sizes in bytes, and triggers browser downloads via object URLs.
- **Delete After Download:** Optionally removes a file from storage (`storage.from(BUCKET).remove([name])`) right after download completes (enabled by default).
- **Responsive Dark UI:** Adapts cleanly to desktop and mobile viewports.

## Tech Stack

- **Frontend:** HTML5, CSS3 (CSS variables, Flexbox, responsive media queries), Vanilla JavaScript (ES Modules)
- **Backend / BaaS:** [Supabase](https://supabase.com/) (`@supabase/supabase-js` v2 loaded via `https://esm.sh/@supabase/supabase-js@2`)

## Prerequisites & Supabase Setup

1. **Create a Supabase Project** in your Supabase dashboard.
2. **Create a Storage Bucket** (default name in code: `drops`).
3. **Create an Auth User** (Email/Password provider enabled) for signing in.
4. **Configure Storage RLS Policies** on the `drops` bucket so authenticated users have permission to `SELECT` (list/download), `INSERT` (upload), and `DELETE` (remove) objects as needed.

## Configuration

Open the `<script type="module">` section in the HTML file and update these constants for your project:

```js
const SUPABASE_URL = "https://<your-project-ref>.supabase.co";
const SUPABASE_ANON_KEY = "<your-publishable-or-anon-key>";
const BUCKET = "drops";
