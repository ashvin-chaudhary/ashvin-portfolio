# Ashvin Chaudhary — portfolio

Live Cloudflare Pages site: https://ashvin-chaudhary.pages.dev/

## Local preview
Open the repository folder and start a local server:

```powershell
python -m http.server 8000
```

Open http://localhost:8000/ in Brave. All core styling, Font Awesome icons, and GSAP animation scripts are hosted locally. Google fonts are optional; system fallbacks are available. No development server is needed to publish.

## Update
- Edit profile text, education, projects, and links in `index.html`. Terminal outputs are in `script.js`.
- Resume links use the public, view-only [Google Drive PDF](https://drive.google.com/file/d/1PlFXzRT746ZFoRjIHpDX_fnCLoC6NSQM/view?usp=drivesdk). Update that PDF in Drive when the resume changes; preserve the private editable original. The checked-in PDF is a public fallback snapshot.
- For changes to Tailwind utility classes, run `npm ci`, then `npm run build:css`; commit the generated `assets/tailwind.min.css` too.
- Run `npm run check` before committing.
- Only publish verified certification/profile links, and don't publish private project data.

## Contact form
The existing Formspree endpoint is preserved. The website displays "Message sent" and launches the paper plane animation only after a confirmed successful HTTP response. Errors preserve the form draft, and a request timeout reports unconfirmed delivery. No automatic retries. Testing uses mocked service responses; never submit a real test message without authorization.

## Assets
Tailwind CSS 3.4.17 (generated, MIT), Font Awesome Free 6.5.2 (see assets/fa/LICENSE.txt), and GSAP/ScrollTrigger 3.12.5 (original distribution files with retained license headers). Their package versions are pinned in package.json.

## Cloudflare Pages deployment
The `Deploy portfolio to Cloudflare Pages` workflow deploys only public site files on pushes to `main`, after the repository Actions secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` are configured. Use a Cloudflare Pages Edit token limited to the owning account; never commit credentials. The workflow skips deployment with a warning until secrets are set. Run it manually from Actions after configuring secrets.
