AnimoraToon — Starter MVP

This is the first working milestone: public website + user accounts + secure server-side fal.ai request + MP4 result link.

What it does now
- Email/password sign-up and sign-in (Supabase Auth)
- Upload a scene image (PNG/JPG/WEBP, max 10 MB)
- Submit an image-to-video request to Kling V3 Standard through fal.ai
- Poll generation status
- Preview and download the returned MP4 through an authenticated download proxy
- Starter quota: maximum 3 generations per user per rolling 24 hours

What it does not do yet
- Generate character images from text
- Automatically split a story into multiple scenes
- Merge multiple scene clips into one final MP4
Those are the next milestones. This MVP generates one clip per request.

Accounts/services required
1. GitHub account (static hosting)
2. Supabase project (Auth, database, storage, Edge Function)
3. fal.ai account with API credits

AI generation is paid per output. Check current model pricing before enabling public usage:
https://fal.ai/models/fal-ai/kling-video/v3/standard/image-to-video/api

Deployment without Node.js

### A. Create Supabase project
1. Create a project at https://supabase.com/dashboard
2. Open Project Settings > API. Copy the Project URL and publishable/anon key.
3. Open SQL Editor > New query. Paste `supabase/schema.sql` and Run.
4. In Authentication > Providers > Email, enable Email. For public launch, configure SMTP and email confirmation.
5. In Edge Functions, create a function named `video-job` and paste the contents of `supabase/functions/video-job/index.ts`.
6. In Edge Function secrets, add:
   - `FAL_KEY` = your fal.ai API key
   Supabase automatically provides `SUPABASE_URL`, `SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY` to Edge Functions in standard projects.
7. Keep JWT verification enabled for `video-job`.

B. Configure the website
1. Open `index.html` in a text editor.
2. Replace `PASTE_SUPABASE_PROJECT_URL` with your Supabase Project URL.
3. Replace `PASTE_SUPABASE_PUBLISHABLE_OR_ANON_KEY` with the publishable/anon key.
4. Save the file.

C. Upload to GitHub Pages
1. Create a new public repository, e.g. `sticky-ai-studio`.
2. Upload `index.html` to the repository root.
3. Commit message: `Add Sticky AI Studio MVP`.
4. In repository Settings > Pages, select Deploy from a branch, branch `main`, folder `/root`, then Save.
5. Wait for GitHub Pages to publish the site. Add a custom domain later if desired.

D. Test
1. Open the published website.
2. Create an account and confirm email if confirmation is enabled.
3. Sign in.
4. Upload a square or portrait scene image at least 300 x 300 pixels.
5. Enter an animation prompt and generate a 5-second clip first.
6. When complete, click Download MP4.

Security / public launch checklist
- Do not put `FAL_KEY` or Supabase service-role key in `index.html`.
- The Edge Function requires a signed-in user and checks ownership of each job.
- Current 3/day quota is a starter limit, not a full anti-abuse system. Add CAPTCHA, verified email, payment/credits, abuse reporting, storage cleanup and monitoring before promoting widely.
- The returned MP4 link is hosted by fal's media storage. For durable user libraries, add a server-side copy into a private Supabase Storage bucket with signed downloads.
- Review provider terms, content rules, privacy notice and retention policy before public launch.

Troubleshooting
- "AI provider is not configured": check the `FAL_KEY` Edge Function secret and redeploy.
- "Invalid or expired session": sign out and sign in again; keep JWT verification enabled.
- Upload denied: rerun the SQL and confirm the user is signed in.
- Generation fails: check fal.ai account credits, model access and provider error logs.
