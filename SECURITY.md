# Security notes — public portfolio

This site is a static page. There are no servers, databases, or auth on it.

## What's in it (by design)
- Your public GitHub username (`Omarinho12345`)
- Your own public contact email
- Descriptions of your work (no code, no credentials)
- Live data from public GitHub APIs only — no token, works logged-out

## What's deliberately NOT in it
- No API keys, tokens, session cookies, CSRF values, or passwords
- No embedded screenshots (`data:image`) — screenshots can leak window titles,
  paths, other people's info, and tokens
- No third-party emails or personal data of other people
- No links to private repos (they render as "request access" instead)
- No internal file paths from your machine
- No trackers or third-party scripts — inline JS only

## If a project becomes public later
1. Add its public repo URL to the `PROFILE.links` block in `index.html`
2. Change that project's entry from `private:true` to `url:"<public URL>"`
3. Re-run the checklist in `README.md` before pushing

## If something ever looks wrong after publishing
- GitHub Pages: repo → Settings → Pages → "Remove" (takes the site down in seconds)
- Vercel: dashboard → project → Settings → "Delete"
- Then fix the file and re-publish — don't debate it, just remove first
