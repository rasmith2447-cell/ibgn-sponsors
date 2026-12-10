# IBGN sponsor page

Static web version of the Itty Bitty Gaming News sponsorship deck.
`index.html` + `assets/`. No build step: GitHub Pages serves it as-is.

## Put it online with GitHub Pages
1. Create a new public repo on GitHub (for example `ibgn-sponsors`).
2. Upload `index.html`, `README.md` and the `assets` folder (Add file › Upload files, drag them in, Commit).
3. Repo Settings › Pages › Build and deployment: Source = "Deploy from a branch", Branch = `main`, folder = `/ (root)`, Save.
4. After a minute the page is live at `https://<your-github-username>.github.io/ibgn-sponsors/`.

## Optional: your own address (e.g. sponsors.ittybittygamingnews.com)
1. In Settings › Pages › Custom domain, enter `sponsors.ittybittygamingnews.com` and Save.
2. At your domain registrar, add a DNS record: type `CNAME`, name `sponsors`, value `<your-github-username>.github.io`.
3. Wait for the DNS check to pass, then tick "Enforce HTTPS".

Figures are as of Nov 30, 2026.
