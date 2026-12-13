# Smart City Management System

Static website (single `index.html`). No build step.

## Deploy on GitHub Pages
1. Create a new public repository on GitHub (e.g. `smart-city`).
2. Upload `index.html` and `README.md` (Add file → Upload files → Commit).
3. Go to Settings → Pages → Source: "Deploy from a branch" → Branch `main`, folder `/ (root)` → Save.
4. After ~1 minute open `https://<your-username>.github.io/smart-city/`.

## Login
- Citizens: open "Login / Register" in the navbar (Report and My Dashboard need login; Home, Track, About, Contact are public). Register (name, email, 10-digit mobile, password 8+).
- Admin (demo): `admin@smartcity.gov` / `Admin@123`

## Important limitations
- Data is stored in the visitor's own browser (localStorage). Each browser/device has separate users and complaints; nothing is shared online.
- Login is client-side only, so it is suitable for a college demo, not for real citizen data.
- Demo complaints are marked DEMO.
- For a shared real database, connect Supabase/Firebase (replace the small storage layer at the top of `index.html`).
