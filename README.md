# LogicVault NXS – Website

Static website (HTML/CSS/JS, no build step) for GitHub Pages. Works on phones, tablets and PCs.
Opens in the bright theme; visitors can switch to dark with the moon button.

## Files
- `index.html`: the whole site
- `assets/logo.png`: LogicVault NXS logo
- `assets/favicon.png`: browser tab icon
- `.nojekyll`: tells GitHub Pages to serve files as they are

## Edit content
Open `index.html` and find the block marked `EDIT YOUR DATA HERE`:
- `EMAIL`: contact email (info@logicvault.in)
- `DOWNLOADS`: one link per product. Software buttons say **Download trial**, devices and IC products say **Datasheet**.
  Paste the link between the quotes, e.g. a GitHub Releases URL. While a link is empty the button shows "coming soon".
- `COMMON`: system requirements, installation steps, licence-validation steps and troubleshooting shared by every software product
- `SOFTWARE`: one object per product, using the PRODUCT TEMPLATE
  (overview, specs, features, configuration, use, analysis, report steps, report contents)
- `DEVICES`, `ICS`: under-development hardware and IC-based products
- `FAQ`: questions and answers

### Add a new software product
Copy one object in `SOFTWARE`, give it a new `id`, and fill in its fields. Its product information page
is generated automatically (also add its name to `DOWNLOADS`; it appears in the enquiry form list automatically) at `index.html#p-<id>` with the same 10 standard sections:
Overview → System requirements → Installation → Licence validation → Configuration →
Using the software → Analysis & plots → Report generation → Troubleshooting → Demo & support.

### Mark a device or IC product as available later
Move it into `SOFTWARE` with a full template, or change its status text in the `devCard` function.

## Publish on GitHub Pages
1. Create a new repository on github.com, e.g. `logicvault-website`.
2. Upload all files from this folder, including the `assets` folder and `.nojekyll`.
3. Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
4. After 1–2 minutes the site is live at `https://<your-username>.github.io/logicvault-website/`.

### Custom domain (e.g. www.logicvault.in)
Settings → Pages → Custom domain → enter the domain. At your domain registrar add a CNAME record
`www` → `<your-username>.github.io`. Tick "Enforce HTTPS" once available.
