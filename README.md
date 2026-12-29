AnimoraToon — Personal Free Beta

Your Imagination, Animated.

This is the first secure rebrand milestone for AnimoraToon. The current working generation workflow creates one image-to-video clip per request through fal.ai Kling V3 Standard.

Current working features

- Publicly viewable website.
- Supabase email/password sign-in and account creation.
- Backend owner authorization using the `OWNER_USER_ID` Edge Function secret.
- Owner-only video generation, status checks and MP4 download.
- PNG/JPG/WEBP scene image upload, maximum 10 MB.
- One 5-, 10- or 15-second image-to-video clip per request.
- Optional provider-generated audio.
- Generation status polling, video preview and authenticated MP4 download.
- Starter limit: maximum 3 generations per rolling 24 hours.

Not implemented yet

These are future development phases and are not represented as working features:

- Text-to-character reference image generation.
- Character library and identity consistency tools.
- Outfit reference management.
- Automatic story-to-scene breakdown.
- Multi-scene episode generation and stitching.
- Filipino/Tagalog voice generation and character voice profiles.
- Music and sound-effect library, timeline placement and audio mixing.
- Full video editor and final episode export up to 60 seconds.

Required services

1. GitHub Pages.
2. Supabase Auth, PostgreSQL, Storage and Edge Functions.
3. fal.ai account with available credits.

AI generation is not guaranteed to be free. The owner must approve each generation by pressing **Generate video**, and the provider may charge for successful or attempted jobs according to its pricing and terms.

Deployment without Node.js

A. Supabase database

The existing `schema.sql` remains compatible with this update. If the starter schema has already been executed successfully, **no SQL update is required**.

If setting up a new Supabase project, run `supabase/schema.sql` in **Supabase Dashboard → SQL Editor → New query**.

B. Create or identify the owner account

1. Open **Supabase Dashboard → Authentication → Users**.
2. Create the owner's account if one does not already exist, or identify the existing owner account.
3. Copy the owner's **User UID**. Do not use the email address as the UID.

Public visitors may sign in or create accounts, but accounts other than the UID configured below receive viewer-only access.

C. Configure Edge Function secrets

Open **Supabase Dashboard → Edge Functions → Secrets** and add:

- `FAL_KEY` — your fal.ai API key.
- `OWNER_USER_ID` — the exact User UID of the authorized owner from Authentication → Users.

Do not put either secret in `index.html`, GitHub, or a public repository.

D. Deploy the Edge Function

1. Open **Supabase Dashboard → Edge Functions**.
2. Open the existing function named `video-job`, or create one with that exact name.
3. Replace its complete source with `supabase/functions/video-job/index.ts`.
4. Save and deploy.
5. Keep JWT verification enabled.
6. Confirm the `FAL_KEY` and `OWNER_USER_ID` secrets are present.

The backend checks the signed-in user's Supabase identity and compares its UID with `OWNER_USER_ID`. Hiding the Generate button is only a user-interface convenience; the Edge Function performs the actual authorization.

E. Configure the website

1. Open `index.html` in a text editor.
2. Replace `PASTE_SUPABASE_PROJECT_URL` with the Supabase Project URL.
3. Replace `PASTE_SUPABASE_PUBLISHABLE_OR_ANON_KEY` with the project's publishable/anon key.
4. Save the file.

Only the publishable/anon key belongs in the browser. Never paste the service-role key or `FAL_KEY` into the HTML.

F. Upload to GitHub Pages

1. Open the AnimoraToon GitHub repository.
2. Upload the new `index.html` to the repository root, replacing the old file.
3. Commit the change.
4. Confirm GitHub Pages is publishing from the correct branch and root folder.
5. Open the published site and refresh it.

Recommended repository layout:

```text
/
├── index.html
├── README-SETUP.txt
└── supabase/
    ├── schema.sql
    └── functions/
        └── video-job/
            └── index.ts
```
Testing checklist

Public visitor
- Open the website while signed out.
- Confirm the website content is viewable.
- Sign in using a non-owner account.
- Confirm the page reports viewer-only access.
- Confirm the Generate button and generation inputs are disabled.
- If a non-owner manually calls the Edge Function's `submit`, `status` or `download` action, the backend must return HTTP 403.

Owner
- Sign in with the account whose UID matches `OWNER_USER_ID`.
- Confirm the page reports owner access verified.
- Upload a PNG, JPG or WEBP image under 10 MB.
- Submit a short test prompt and choose a 5-second clip first.
- Confirm the job is queued and status polling works.
- Confirm the completed video previews.
- Confirm MP4 download works through the Edge Function.
- Confirm the fourth request within a rolling 24-hour period is blocked by the starter quota.

Security
- Confirm `FAL_KEY` and the service-role key are absent from frontend source.
- Confirm `OWNER_USER_ID` is configured as an Edge Function secret.
- Keep JWT verification enabled.
- Do not treat this beta as production-ready until the full security, privacy, storage-retention and abuse-control review is complete.

Troubleshooting

- **Viewer access only:** check that `OWNER_USER_ID` exactly matches the owner's Supabase Auth User UID, then redeploy the function.
- **AI provider is not configured:** add `FAL_KEY` in Edge Function secrets.
- **Invalid or expired session:** sign out and sign in again.
- **Upload denied:** check the `scene-images` bucket and its owner-folder upload policy.
- **Generation fails:** check fal.ai account credits, model access and Edge Function logs.

Current milestone

AnimoraToon Personal Free Beta — Phase 1: branding and backend owner-only access.

This milestone does not yet provide the complete multi-scene, Filipino voice and 60-second video-production system.
