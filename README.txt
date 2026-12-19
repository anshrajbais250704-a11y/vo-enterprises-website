# V O Enterprises Website

A responsive static website for V O Enterprises.

## Included
- `index.html` — website content
- `styles.css` — responsive corporate styling
- `script.js` — mobile navigation and footer year
- `assets/favicon.svg` — browser icon

## Before publishing
1. Confirm that the phone number `9303003275` is correct and can receive WhatsApp messages.
2. Confirm the business location wording: `Shivpuri, Madhya Pradesh, India`.
3. Product photos load from Unsplash and require an internet connection.
4. The website does not claim certifications, delivery coverage, prices, stock, or business history that have not been provided.

## Preview on Android
Extract the ZIP in your phone's Files app. Open `index.html` with Chrome if your file manager supports it. For a reliable public website, upload the files to a static hosting provider.

## Publish with GitHub Pages (free hosting)
1. Create/sign in to a GitHub account.
2. Create a public repository named `vo-enterprises-website`.
3. Upload `index.html`, `styles.css`, `script.js`, and the `assets` folder to the repository root.
4. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site.

## Connect `voenterprises.online` in BigRock
1. In GitHub Pages settings, add custom domain `voenterprises.online` and save.
2. In BigRock, open the domain's DNS management.
3. Add the DNS records currently shown in GitHub Pages documentation/settings for the apex domain. GitHub commonly uses four A records for `@`:
   - 185.199.108.153
   - 185.199.109.153
   - 185.199.110.153
   - 185.199.111.153
4. For `www`, add a CNAME pointing to your GitHub Pages hostname (for example `YOUR-USERNAME.github.io`). Replace this with your actual GitHub username.
5. Remove conflicting old A/AAAA/CNAME records for the same host only if you understand they conflict with the GitHub Pages setup.
6. Wait for DNS propagation. Then enable Enforce HTTPS in GitHub Pages when available.

DNS interfaces and GitHub requirements can change. Follow the values shown in your GitHub Pages settings and current official documentation.

## Updating the site
Edit the files in the GitHub repository and commit the changes. GitHub Pages republishes automatically.

## Contact links
WhatsApp link is configured for +91 93030 03275.
