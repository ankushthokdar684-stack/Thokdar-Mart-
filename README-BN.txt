THOKDAR STORE — Website source

Included:
- Responsive Bengali/English shop catalogue
- Grocery, aluminium utensils, kitchenware, gift categories
- Aluminium utensils use price_type=by_weight and display 'ওজন অনুযায়ী দাম'
- Fixed-price and WhatsApp-enquiry products
- Search/category filters and WhatsApp enquiry
- Owner email/password admin login; add/edit/delete product
- Supabase database integration

IMPORTANT:
1) This is the complete source package, not a deployed/live URL.
2) Supabase URL is prefilled in .env.example. Add your own Supabase Publishable Key as VITE_SUPABASE_ANON_KEY. Never use service_role/secret key and never send the key in chat.
3) Set VITE_OWNER_EMAIL to the same owner email used by the Supabase RLS policies.
4) Check/upgrade table columns using supabase_setup.sql. Do not run duplicate policy creation blindly if your project already has conflicting policies; review existing policies first.
5) Deploy the project to Vercel with Framework Vite, Build Command `npm run build`, Output Directory `dist`. Add all three environment variables in Vercel Project Settings -> Environment Variables, then redeploy.
6) Add the deployed URL to Supabase Authentication -> URL Configuration (Site URL and Redirect URLs).
7) Product image upload in this version uses an image URL field. A secure direct image-upload bucket can be added later.
