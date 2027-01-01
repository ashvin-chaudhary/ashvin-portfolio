# Ashvin Chaudhary — portfolio

Static GitHub Pages site: https://ashvin-chaudhary.github.io/ashvin-portfolio/

## Local preview
Open the repository folder and start a local server:

```powershell
python -m http.server 8000
```

Open http://localhost:8000/ in Brave. All core styling, Font Awesome icons, and GSAP animation scripts are hosted locally. Google fonts are optional; system fallbacks are available. No development server is needed to publish.

## Update
- Edit profile text, education, projects, and links in `index.html`. Terminal outputs are in `script.js`.
- Replace `Ashvin_Chaudhary_Resume.pdf` with the updated public résumé when needed.
- For changes to Tailwind utility classes, run `npm ci`, then `npm run build:css`; commit the generated `assets/tailwind.min.css` too.
- Run `npm run check` before committing.
- Only publish verified certification/profile links, and don't publish private project data.

## Contact form
The existing Formspree endpoint is preserved. The website displays "Message sent" and launches the paper plane animation only after a confirmed successful HTTP response. Errors preserve the form draft, and a request timeout reports unconfirmed delivery. No automatic retries. Testing uses mocked service responses; never submit a real test message without authorization.

## Assets
Tailwind CSS 3.4.17 (generated, MIT), Font Awesome Free 6.5.2 (see assets/fa/LICENSE.txt), and GSAP/ScrollTrigger 3.12.5 (original distribution files with retained license headers). Their package versions are pinned in package.json.
