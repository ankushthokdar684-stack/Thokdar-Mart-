# THOKDAR MART — Website Starter

বাংলা + English storefront এবং Owner Admin Panel-এর প্রথম সংস্করণ।

## এখন কী আছে
- Public product catalogue (Supabase `products` table থেকে)
- Search ও category filter
- WhatsApp order link (7029055153)
- Owner email/password login
- Owner-only product add/edit/delete UI
- Responsive mobile layout

## 1. Supabase configuration
Project URL এবং Publishable Key `.env` ফাইলে বসাতে হবে। `.env.example` কপি করে `.env` বানাও:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
VITE_OWNER_EMAIL=your-owner-email@gmail.com
```

Supabase Dashboard → Project Settings / API Keys থেকে Project URL এবং `sb_publishable_...` key নাও। Secret key বা service_role key কখনো browser app-এ বসাবে না।

## 2. Install and run
Node.js 20+ লাগবে। Terminal-এ:

```bash
npm install
npm run dev
```

## 3. Security checklist — জরুরি
- Supabase Auth → Sign In / Providers-এ Email enabled রাখো।
- Supabase Auth → Users-এ Owner user তৈরি আছে কিনা নিশ্চিত করো।
- Public signups বন্ধ রাখো।
- `products` table-এ RLS enabled থাকতে হবে। Public SELECT policy থাকবে; INSERT/UPDATE/DELETE policy শুধু Owner email-কে অনুমতি দেবে।
- Owner email অবশ্যই `.env`-এর `VITE_OWNER_EMAIL` এবং Supabase policy-তে একই হবে।
- SQL Editor-এ আগের Owner policies চালানো হয়ে থাকলে সেগুলো Owner email-এর সঙ্গে মিলিয়ে নাও।

## 4. Product images
প্রথম সংস্করণে image URL field আছে। Supabase Storage bucket ও upload policies সেট না হওয়া পর্যন্ত public image upload UI নেই।

## 5. Deploy to Vercel
- ZIP extract করে GitHub repository-তে upload করো, অথবা Vercel-এ project import করো।
- Vercel Project → Settings → Environment Variables-এ `.env`-এর তিনটি variable যোগ করো।
- Deploy করো।
- Supabase Auth → URL Configuration-এ deployed website URL-টি Site URL এবং Redirect URL হিসেবে যোগ করো।

## সতর্কতা
এটি starter source; deploy ও Supabase credentials না বসানো পর্যন্ত live website নয়। Checkout/payment processing অন্তর্ভুক্ত নয়। WhatsApp order link ব্যবহার হয়।
