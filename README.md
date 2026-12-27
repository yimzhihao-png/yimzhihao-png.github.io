# xathosi.si — Personal Homepage

Static homepage for **Zhi Hao Yim** (ITSM Change and Release Manager, Banking Computer Services (BCS), Singapore).

## Files
- `index.html` — Main page with SEO metadata and structured data (`Person` JSON-LD)
- `styles.css` — Light/dark editorial design system (Vanilla CSS)
- `script.js` — Theme toggle, LinkedIn QR modal, copy-to-clipboard, scroll reveal
- `assets/avatar.png` — Profile photo cropped from your LinkedIn business card
- `assets/linkedin-qr.png` — Scannable LinkedIn QR code
- `assets/hero-singapore.jpg` — Architectural hero image
- `favicon.svg` — Site monogram icon
- `CNAME` — Custom domain config for GitHub Pages
- `robots.txt` & `sitemap.xml` — Search engine indexing files

## Quick Deploy Options

### Option A: Cloudflare Pages (Recommended — Free + Fast HTTPS)
1. Sign up at [pages.cloudflare.com](https://pages.cloudflare.com).
2. Create a **Direct Upload** project and upload the entire `xathosi-site` folder.
3. Under **Custom domains**, add `xathosi.si` (and `www.xathosi.si`).
4. In **Hostinger hPanel → Domains → `xathosi.si` → DNS / Nameservers**, point the DNS record or switch nameservers to the values Cloudflare gives you.

### Option B: Netlify Drop (Fastest Upload — Free + Automatic HTTPS)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag in the `xathosi-site` folder.
2. In **Site settings → Domain management**, add `xathosi.si`.
3. Add the `A` and `CNAME` records Netlify shows you in **Hostinger hPanel → Domains → `xathosi.si` → DNS / Nameservers**.

### Option C: GitHub Pages (Free + Easy Updates)
1. Push these files to a public GitHub repository.
2. Go to **Settings → Pages → Build and deployment → Deploy from branch (`main` / root)**.
3. Enter `xathosi.si` under **Custom domain**.
4. In **Hostinger hPanel → Domains → `xathosi.si` → DNS / Nameservers**, delete any default parking `A` or `CNAME` records and add:
   - `A` `@` → `185.199.108.153`
   - `A` `@` → `185.199.109.153`
   - `A` `@` → `185.199.110.153`
   - `A` `@` → `185.199.111.153`
   - `CNAME` `www` → `<your-github-username>.github.io`
5. Once verified, enable **Enforce HTTPS**.

## Make It Searchable on Google
1. Open [Google Search Console](https://search.google.com/search-console).
2. Add domain property `xathosi.si` and add the TXT verification record in Hostinger DNS.
3. Submit `https://xathosi.si/sitemap.xml` under **Sitemaps**.
