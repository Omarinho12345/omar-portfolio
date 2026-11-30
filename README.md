# Omar — Portfolio Site (public-safe)

Single-file static site. Everything it needs is inside `index.html`.
No build step, no dependencies, no secrets.

## Deploy (2 options, pick one)

**Option A — GitHub Pages (free):**
1. Create a public repo named `<username>.github.io` (e.g. `Omarinho12345.github.io`)
2. Copy this folder's `index.html` into it as the root file
3. Repo → Settings → Pages → Source: `main` / `(root)` → Save
4. Live in ~1 minute at `https://Omarinho12345.github.io`

**Option B — Vercel (free):**
1. `npx vercel` inside this folder → it serves `index.html` as-is
2. Or import the GitHub repo into Vercel (Framework Preset: Other)

## How it works
- Contribution graph: fetched live from the public GitHub contributions API
  (`github-contributions-api.jogruber.de`). No API key, no token, no login.
- Project cards: edit the `CATS` array at the bottom of `index.html`.
  - `url:"https://..."` → shows "View on GitHub ↗" (only for genuinely public repos/PRs)
  - `private:true` → shows "Private — request access" (no dead link, no leak)
- `PROFILE` block at the top of the `<script>` holds the only public identifiers
  (GitHub username + your own public contact email).

## Publish checklist (run before every push)
- [ ] `grep -R -i "token\|csrf\|secret\|password\|api_key\|apikey\|BEGIN " .` returns nothing
- [ ] No `data:image` blobs (screenshots can leak anything) — this site uses none
- [ ] No cookies, sessions, local paths (`C:\`, `/home/`, users' names), or third-party emails
- [ ] Only your own public email is on the page — that's intentional, it's your contact
- [ ] Private projects use `private:true` — never link a private repo URL
- [ ] Re-run the grep after saving; don't "fix" a hit by just renaming it

## What "real projects" means here
Public links point to repos/PRs that actually exist in public (e.g. merged PRs
upstream). Everything else is shown as private-by-request. If you make a project
public later, flip its entry from `private:true` to `url:"<public repo URL>"`
and re-run the checklist above.
