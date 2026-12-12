QUR'AN HIFZ — IMPROVED FRONT-END PROTOTYPE

What's improved:
- Responsive, refreshed interface for phones, tablets and desktop.
- Existing daily plan, page/Surah-Ayah tracker, revision history, audio import (15 MB/file), and JSON export retained.
- Email/password registration and sign-in UI, Google OAuth UI, and Supabase client initialisation scaffold.
- Offline shell caching for the app files.

IMPORTANT — NOT YET PRODUCTION READY
1. config.js is prefilled with the Supabase project URL and public publishable key. Never use the service_role/secret key in a browser app.
2. The authentication UI can connect after that key is entered. Google OAuth redirect configuration and the deployed site's redirect URL still need testing.
3. This version does NOT yet sync memorisation/tasks/revision/audio records to the database. That needs a verified match between the app and the exact database schema/policies before enabling data writes.
4. Imported audio remains local to this browser. Large audio files should later use Supabase Storage rather than browser localStorage.
5. No verified Qur'an text, ayah/page mapping, or licensed recitation provider is bundled.
6. For production, deploy over HTTPS, set Supabase Site URL and allowed Redirect URLs to the real app domain, and test account recovery and Google OAuth.

To preview locally, serve this folder from a local web server. Opening index.html directly may prevent PWA/service-worker features.
