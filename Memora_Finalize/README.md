# Memora website starter

Includes a luxury-style public homepage, booking inquiry form, team login, content editor, visual hero editor, brand colors, event creation and guest upload pages. Supabase provides authentication, database and file storage.

## 1. Windows setup
Install Node.js LTS from https://nodejs.org/ and VS Code from https://code.visualstudio.com/. Extract this ZIP, open the `memora-website` folder in VS Code, then open Terminal → New Terminal.

Run:
```powershell
node -v
npm -v
npm install
npm run dev
```
Open the local URL Vite displays (usually http://localhost:5173). If `npm` is not recognized, restart VS Code or Windows after installing Node.js and check `node -v` again.

## 2. Connect Supabase
Create a project at https://supabase.com/. Copy the Project URL and the public anon/publishable key from the project API settings. Copy `.env.example` to a new file named `.env` and fill in:
```env
VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_OR_PUBLISHABLE_KEY
```
Do not put a service-role/secret key in this website. Restart `npm run dev` after editing `.env`.

## 3. Create tables and storage
In Supabase → SQL Editor, run all of `supabase/setup.sql`. In Authentication → Users, create your own user. Copy that user's UUID and run:
```sql
insert into public.memora_profiles(id,email,full_name,role)
values('PASTE-USER-UUID','you@example.com','Memora Owner','admin')
on conflict(id) do update set role='admin';
```
Now open the site, click the settings icon and sign in.

## 4. Add staff
Create each staff account in Supabase → Authentication → Users, then run this query with their email:
```sql
insert into public.memora_profiles(id,email,full_name,role)
select id,email,'Team Member','editor' from auth.users where email='staff@example.com'
on conflict(id) do update set role='editor';
```
Use separate logins. Admins manage all settings; editors can edit the website and events.

## 5. Use the editors
- Content editor: edit headings, descriptions, images, and contact details. Upload images or paste image URLs.
- Visual page editor: edit the hero text/image and see a live preview.
- Events: create an event and set status to Published. Its guest URL is `/event/your-event-slug`; the event list displays a QR code for that URL.
- Team access: instructions for inviting staff.
- Brand settings: edit the color palette.
- Packages: edit package names, prices, descriptions and features in the Content editor.

## 6. Important limitations before real launch
This is a starter MVP, not a production-audited service. The public guest upload page and inquiry form need rate limiting/CAPTCHA and abuse prevention. Add host gallery access, signed gallery links, QR image download, automated expiry/deletion, backups, customer retention controls, email notifications, and payment processing before commercial use. Test event privacy boundaries and upload failure cases. Define maximum file sizes/storage and retention; never promise unlimited storage. Prepare privacy notice, terms and consent language, and review applicable Philippine privacy requirements before collecting real guests' data.

## 7. Build for hosting
Run `npm run build`; output is in `dist`. Deploy to Vercel and add the same two environment variables in Vercel project settings.
