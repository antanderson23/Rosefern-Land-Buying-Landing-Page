# Sell Your Land — Rosefern Homes

Static single-page landing for the Rosefern Homes land-acquisition campaign. Plain HTML and CSS, no build step, no dependencies.

## Files

```
index.html            The landing page
assets/home.png       Hero image (brick townhouse at sunset)
assets/rosefern-logo.png   Logo used in nav and footer
README.md             This file
.gitignore            Ignores macOS cruft
```

## Preview locally

Double-click `index.html`, or open it in any browser. Nothing to install.

## Deploy with GitHub Pages

This is the simplest path. Cost is zero, and the site is live in about one minute.

1. Create a new repo on GitHub. Any name, for example `rosefern-sell-your-land`.
2. From inside this folder, run:

   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/rosefern-sell-your-land.git
   git push -u origin main
   ```

3. In the repo on GitHub, go to **Settings → Pages**. Set **Source** to **Deploy from a branch**, **Branch** to `main`, and folder to `/ (root)`. Save.
4. Within a minute the site will be live at `https://YOUR_USERNAME.github.io/rosefern-sell-your-land/`.

## Use a custom domain (optional but recommended)

Something like `landoffer.rosefernhomes.co.nz` looks far more professional than a github.io URL, and helps with trust on a lead-capture page.

1. In your DNS provider, add a `CNAME` record for the subdomain pointing to `YOUR_USERNAME.github.io`.
2. In **Settings → Pages**, enter the custom domain. GitHub will verify the DNS and issue an SSL certificate automatically.
3. Tick **Enforce HTTPS** once the cert is issued.

## Common edits

All changes happen in `index.html`. You can edit it in any text editor.

**Change the receiving email address**: find-and-replace `ant@rosefernhomes.co.nz` across the file. There are three instances, one per CTA.

**Change the phone number**: find-and-replace `0800 223 777` (the display text) and `+64800223777` (the `tel:` link). Both should be updated together.

**Swap the hero image**: replace `assets/home.png` with a different photo. The page uses `object-fit: cover`, so any landscape photo at a reasonable resolution will look fine. Keep the filename the same, or update the two references to it in `index.html`.

**Swap the logo**: replace `assets/rosefern-logo.png`. The nav logo uses a CSS filter to tint it forest-green to match the cream background. If you drop in a logo that is already the correct colour, you can remove the `style="filter: ..."` attribute from the nav `<img>` tag to stop the tint being applied twice.

**Change copy**: the headlines, body text and CTA labels are all in plain HTML near the top of the `<body>` section. Easy to find with a text search.

## Alternative deploys

If you want faster previews on every branch, branch-based staging links, or form handling later, consider Netlify or Cloudflare Pages instead. Both connect to the GitHub repo directly. Build command is empty, publish directory is the root. Same files, same outcome, slightly better tooling. GitHub Pages is fine as a starting point.

## Notes

**CTAs (mobile vs desktop)**: the three primary call-to-action buttons (nav, hero, final section) use `mailto:` with a prefilled subject and body. On mobile the viewer's default email app opens instantly. On desktop, a small inline script rewrites the `mailto:` links to `https://www.rosefernhomes.co.nz/contact` on page load, so desktop users go straight to the full contact form on your main site instead of hitting a broken `mailto:` (which is common on desktops without a default mail client). Detection uses the `(hover: hover) and (pointer: fine)` media query, which is the cleanest way to distinguish mouse-and-keyboard devices from touch-primary ones. To change the desktop target URL, search for `CONTACT_URL` at the bottom of `index.html`.

**Logos are clickable**: both the nav logo and the footer logo link to `https://www.rosefernhomes.co.nz/`, so visitors can navigate to the main Rosefern Homes site without hunting for a link.

**Phone numbers**: standard `tel:` links. They open the dialer on mobile and on desktops that have a softphone or macOS Facetime configured.

**Analytics**: not included. If you want to measure visits, drop a Plausible, Fathom or Google Analytics snippet into the `<head>` of `index.html`.
