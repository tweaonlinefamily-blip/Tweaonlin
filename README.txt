TWEAONLINEFAMILY — STATIC HTML WEBSITE STARTER

This package contains separate static HTML pages, shared CSS and JavaScript, and an admin folder.

IMPORTANT
1. Supabase URL and publishable key are configured in assets/js/app.js. The publishable key is intended for browser use. Never add a service_role key to this website.
2. Supabase database tables and Row Level Security must remain enabled. Browser-side page hiding is not security.
3. Public content pages expect published rows in devotionals, sunday_school_lessons, sermons and products, with a status column set to 'published'. Adjust field names in app.js if your database schema differs.
4. Prayer requests are inserted into prayer_requests. Member login and registration use Supabase Auth.
5. The first administrator must be promoted securely by the project owner in Supabase SQL Editor after registering that account. Do not allow users to choose their own admin role. Example (replace the email):
   UPDATE public.profiles
   SET role = 'admin'
   WHERE id = (SELECT id FROM auth.users WHERE email = 'YOUR-ADMIN-EMAIL');
6. Giving/payment processing is not configured. Do not accept payments until a trusted provider and verified account details are added.
7. Live TV currently links to https://www.youtube.com/@TweaonlineTV rather than assuming a channel ID for embedding.
8. Upload the folder contents to a Vercel static project. index.html is the homepage.
9. Before launch, test registration, email confirmation, login, prayer form, public content and admin permissions.

PAGES
index.html, about.html, pastor.html, devotionals.html, devotional-details.html,
sunday-school.html, sermons.html, live-tv.html, prayer-request.html, store.html,
giving.html, contact.html, login.html, register.html, member-dashboard.html
Admin pages are in /admin.
