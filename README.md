# Pavlov Lab website

A static website for GitHub Pages. There is no build step: the HTML files are the site.

## Files

- `index.html`: home page, with the lab's research and #EEGManyLabs
- `publications.html`: all publications, grouped by year, with a link to Google Scholar
- `people.html`: lab members
- `join.html`: information for prospective graduate students
- `404.html`: shown for addresses that don't exist
- `about.html`: forwards the old Google Sites address `/about` to the home page
- `research.html`: forwards the former research page to the home page
- `CNAME`: the site's address, www.pavlovlab.org; GitHub created it, keep it
- `css/site.css`: all styles; colors are set once at the top
- `fonts/`: the Schibsted Grotesk typeface, served from the site itself (license in `fonts/OFL.txt`)
- `images/yuri-pavlov.jpg`: portrait
- `.nojekyll`: tells GitHub Pages to serve the files as they are; keep it

## Put the site on GitHub Pages

1. On github.com, create a new public repository, for example `pavlovlab-website`.
2. On the repository page, choose **Add file → Upload files**, drag in everything inside this folder (including the `css`, `fonts` and `images` folders), and commit.
   The `.nojekyll` file is hidden on most computers; if it doesn't upload, create an empty file with that name in the repository.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/pavlovlab-website/`.

## Move www.pavlovlab.org to the new site

Do this once you're happy with the GitHub version.

1. In **Settings → Pages → Custom domain**, enter `www.pavlovlab.org` and save. GitHub adds a `CNAME` file to the repository.
2. Where your domain's DNS is managed, remove the records that point to Google Sites, then add:
   - a `CNAME` record for `www` pointing to `<your-username>.github.io`
   - four `A` records for the bare domain `pavlovlab.org`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. When GitHub shows the DNS check as successful, tick **Enforce HTTPS**.
4. In Google Sites, remove the custom domain from the old site so it stops claiming the address.

DNS changes can take up to a day to reach everyone.

## Update the site

- **Add a publication:** in `publications.html`, copy one `<li class="pub"> … </li>` block, paste it at the top of the right year, and change the title, authors, journal and links. Update the count near the top of the page.
- **Add a lab member:** in `people.html`, copy the `<div class="person large"> … </div>` block and change the photo, name, role and text. Put the photo in `images/`.
- **Change colors:** edit the values at the top of `css/site.css`.

Commit and push the changed files from your local copy of the repository (for example with GitHub Desktop), or edit them on github.com; the live site updates within a few minutes.
