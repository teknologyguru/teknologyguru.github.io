# Pre-Deploy Checklist

Purpose: before anything is published, deployed, or shared, enumerate what
becomes reachable by strangers and decide on purpose. Applies to this site
and to any future site, repo, shared doc, or API key.

Placement: append this to `DEPLOY_GUIDE.md` (already excluded from the
deployed site by `.assetsignore`). If kept as its own file, add
`PRE_DEPLOY_CHECKLIST.md` to `.assetsignore`, or it will be served at
`https://djvc.net/PRE_DEPLOY_CHECKLIST.md`.

## 1. Inventory: what gets uploaded?

- [ ] What is the assets directory? (`assets.directory` in `wrangler.jsonc`)
- [ ] Is it a dedicated folder (`./public`) or the repo root (`./`)?
      A dedicated folder is an allowlist; the repo root is a denylist and
      needs `.assetsignore` to stay safe.
- [ ] List every file in that directory. Each one is public at
      `https://<domain>/<path>`.
- [ ] Check hidden files (dotfiles) and files added by tools or editors.
- [ ] Check `_headers`, `_redirects`, and similar config: is each one
      meant to be public, or only meant to be read by Cloudflare?

## 2. Classify: is anything in that set sensitive?

- [ ] Secrets: API tokens, keys, passwords, `.env`, `.dev.vars`, private
      keys, anything that belongs in Bitwarden instead.
- [ ] Personal data: home address, phone number, family names, aliases
      that map to real inboxes, photo metadata (EXIF GPS).
- [ ] Internal details: hostnames, IPs, tunnel names, NAS or Plex
      addresses, account IDs, network layout, deployment notes.
- [ ] Config and docs about the setup itself (`wrangler.jsonc`,
      `README.md`, `DEPLOY_GUIDE.md`, `.git`). Usually not harmful alone,
      but they describe your infrastructure.
- [ ] Files that should be public on purpose: verification files (Keybase,
      HIBP), favicon, robots.txt. Confirm these are still present.

## 3. Two separate exposures: site and repo

- [ ] Repo visibility: public or private? A public repo exposes everything
      committed, including full history, regardless of what the site serves.
- [ ] Git history: was a secret ever committed and later deleted? Deleted
      files remain in history. If so, rotate the secret; do not rely on
      deletion.
- [ ] Are secret scanning and push protection enabled in the repo's
      security settings?

## 4. Fix: shrink the exposed set

- [ ] Prefer moving site files into `public/` and pointing
      `assets.directory` at it.
- [ ] Otherwise, add non-site files to `.assetsignore` (same syntax as
      `.gitignore`, placed in the assets directory root).
- [ ] Keep secrets out of the repo entirely; use Worker secrets or
      Bitwarden, never committed files.

## 5. Verify after deploy

- [ ] Request a few paths that must NOT load and confirm a 404:
      `/wrangler.jsonc`, `/README.md`, `/DEPLOY_GUIDE.md`, `/.git/config`,
      `/.env`.
- [ ] Request a few paths that MUST load: `/`, `/style.css`, `/keybase.txt`,
      `/have-i-been-pwned-verification.txt`.
- [ ] Open the deployed version in the Cloudflare dashboard (Deployments
      tab) and confirm it matches the commit you expected.

## 6. Record the decision

- [ ] Note in `DEPLOY_GUIDE.md` what is intentionally public and why, so
      the next change starts from a known baseline.

## Known baseline for djvc.net (as of last review)

- Worker: `djvc-dot-net`, static assets only, no Worker code, no bindings.
- Deployed by Workers Builds on push to `master`.
- Intentionally public: site files, icons, images, `keybase.txt`,
  `have-i-been-pwned-verification.txt`.
- Intentionally public: `pose1.jpg`, `pose2.jpg` (not referenced in `index.html`).
