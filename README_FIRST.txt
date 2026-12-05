KIDZEE RAMSHILA WEBSITE PACKAGE

FILES
- index.html: public school website + Supabase-connected admission form
- admin/index.html: private staff dashboard at /admin/
- privacy.html: draft privacy notice
- SETUP_ADMIN.sql: authorize an existing Supabase Auth user as staff

HOSTING
Netlify hosts BOTH the public website and /admin/ dashboard from this same folder/repository. Supabase hosts the database and handles staff login. The dashboard is not hosted on Supabase.

GITHUB / NETLIFY DEPLOY
1. Open https://github.com/Kabir-code-dotcom/Kidzee_ramshila_school on Android.
2. Add/upload the contents of this folder to the repository root. Keep the admin folder and its index.html nested exactly as shown.
3. Commit the upload to the main branch.
4. Netlify is already connected to the repository. It should automatically build/deploy the new commit. Publish directory should be / (repository root); build command can remain blank.
5. Open the Netlify site URL and test the form with dummy data only.

FIRST STAFF ACCOUNT SECURITY
1. An authorized adult at the school should own/administer the Supabase project and staff access. Do not use a minor's personal account as the school's long-term data controller.
2. Open Supabase Dashboard > Authentication > Users.
3. Create/invite the school's official staff email account. Use a unique password and enable MFA if available. Do not share the password in chat.
4. Copy the user's UUID from the Users list.
5. Open SQL Editor, paste SETUP_ADMIN.sql after replacing PASTE_AUTH_USER_UUID_HERE with that UUID, and run it.
6. Staff sign in at https://YOUR-NETLIFY-SITE.netlify.app/admin/ . There is no public signup link.
7. To remove access, set that user's admin_users.is_active to false using the SQL shown in SETUP_ADMIN.sql.

SECURITY NOTES
- The browser contains only the Supabase publishable key. This key is designed to be public; database access is controlled by Row Level Security.
- NEVER put a Supabase secret/service_role key, database password, or staff password in website files, GitHub, or chat.
- Parents can submit enquiries but cannot read other parents' records. Only active staff rows in admin_users can access enquiries and internal notes.
- Do not collect real child/parent data until the school authorizes the system and approves its privacy notice and retention process. Use dummy records while testing.
- This is a first deployment package. The live domain, email delivery, backup/retention policy, anti-spam/rate limiting and production security review still need to be confirmed before public launch.
