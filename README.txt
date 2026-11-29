SaveBite AI - school project prototype

Files:
- index.html : website structure
- style.css  : green/white/yellow responsive design and animations
- app.js     : demo interactions and browser Local Storage
- logo.png   : supplied SaveBite AI logo

Run on Replit:
1. Create an HTML/CSS/JS project.
2. Upload all four files into the same project folder.
3. Open index.html and press Run.

Demo limitations:
- Login is simulated. The entered password is not authenticated.
- Data is stored locally in the current browser and grouped by the store name on that device.
- It is NOT a central database and does NOT sync between different devices/users in real time.
- Forecasts are simple sample estimates, not a trained AI model.
- Privacy Policy, Cookie Consent, Consent Log and rights-request screens are educational UI examples, not a complete PDPA compliance implementation.

For a real multi-user system, connect Supabase Auth + PostgreSQL + Row Level Security (RLS), with store_id on every restaurant record, and enforce owner/staff permissions on the server. Never put a Supabase service_role key in browser code. Store consent logs and process data-subject requests securely on the server.
