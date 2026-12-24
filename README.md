# Sri Lakshmi Fancy Stores

## Supabase admin setup

Admin sign-in and account creation require a Supabase project. Admins created on one device can sign in on another device. Product listings and uploaded photos continue to be stored in the current browser.

The old admin credentials embedded in the page have been removed. Recreate admin access through the Supabase setup below.

1. Create a Supabase project and apply `supabase/migrations/20261224000000_admin_users.sql` in its SQL Editor.
2. Disable public sign-ups in Supabase Authentication settings. Create the first admin from the Supabase Auth users page with an email and a strong password. Copy that user's UUID.
3. In the SQL Editor, grant the first admin access:

   ```sql
   insert into public.admin_users (user_id)
   values ('PASTE_FIRST_ADMIN_USER_UUID_HERE');
   ```

4. Deploy the `create-admin` Edge Function. Supabase provides `SUPABASE_URL` and `SUPABASE_ANON_KEY` to Edge Functions; set the service-role key as a function secret:

   ```sh
   supabase secrets set SUPABASE_SERVICE_ROLE_KEY=YOUR_SERVICE_ROLE_KEY
   supabase functions deploy create-admin
   ```

5. In `index.html`, replace `SUPABASE_URL` and `SUPABASE_ANON_KEY` with the project's URL and publishable/anon key. The publishable/anon key is intended for browser use; never put the service-role key in `index.html`.

After setup, sign in with the first admin account and use **Add an Admin** to create more email-and-password accounts. Any signed-in admin can add another admin. New passwords must be at least 12 characters.
