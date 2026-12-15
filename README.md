# P.E. ERECTORS — Boiler Project Drawing Portal

Public drawing library: search, department filters, public view/download, PDF/image preview, and admin-only upload/delete.

## Setup
1. Create a **new Supabase project** for this portal. Do not reuse the existing Boiler Management project.
2. Run all SQL in `supabase/schema.sql` in the new project's SQL Editor.
3. In Supabase Authentication → Users, create your admin email/password user.
4. Copy that user's UUID and run: `insert into public.portal_admins(user_id) values ('YOUR-AUTH-USER-UUID');`
5. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` from the new project's API settings. Never use the service-role key in frontend code.
6. Install and run: `npm install` then `npm run dev`.

## Deploy
Vite static site: build command `npm run build`, publish directory `dist`. Configure the same two environment variables in the host settings.

PDF/JPG/PNG preview in browser. DWG/DXF are downloadable and require CAD software to open. Upload limit is 50 MB.
