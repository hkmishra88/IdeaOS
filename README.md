# IdeaOS Starter

A simple mobile-friendly first version of IdeaOS.

## Included
- Supabase email sign-up and sign-in
- Private idea capture and listing
- Edit saved ideas
- Automatic topic categories for every idea
- Meaning search: finds ideas by topic, even without the same words
- Keyword search
- Responsive mobile layout

## AI features
- Each idea gets one topic from 10 fixed categories: Work & Career, Business & Startup, Learning & Research, Technology & Tools, Money & Finance, Health & Wellbeing, Home & Life Admin, Creative Ideas, Personal & Goals, Other.
- Category chips above the list filter ideas by topic.
- Search ranks ideas by meaning and by matching words. A query also boosts ideas in the topic it is closest to.
- The AI model (all-MiniLM-L6-v2) runs fully in the browser with Transformers.js from a CDN. No AI key is needed, and ideas are not sent to an AI server.
- The first visit downloads about 25 MB of model files. The browser caches them.
- Categories and idea vectors are cached in the browser's localStorage for each account. They are rebuilt automatically on a new device.
- If the model cannot load (for example, offline), the app falls back to simple word matching.
- No database change is needed. The app uses only the existing `thoughts` table.

## Important setup
1. Publish this repository with GitHub Pages.
2. Open the published site and enter your Supabase Project URL and Publishable Key.
3. Never use a Supabase secret key or service_role key in this browser app.
4. In Supabase Authentication URL Configuration, add your published GitHub Pages URL to Site URL and Redirect URLs if email confirmation is enabled.
