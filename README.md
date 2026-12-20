# kahdo.com

Kahdo Eisen's personal site: portfolio, projects, and résumé.

It's plain HTML and CSS: no build step, nothing to install. Edit a file, commit, push, and the site updates.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site. Look for `<!-- EDIT -->` comments. |
| `css/style.css` | Colors, fonts, layout. Colors are at the top. |
| `assets/` | Images, favicon, résumé PDF. |
| `CNAME` | Tells GitHub Pages to serve the site at kahdo.com. Don't delete. |

## Editing

- **Add a project:** copy one `<article class="card">…</article>` block in the Projects section.
- **Add an image:** put it in `assets/`, then `<img src="assets/name.jpg" alt="what the picture shows">`. Always describe the picture in `alt`.
- **Preview locally:** open `index.html` in a browser.

## Hosting (GitHub Pages)

1. Repo → **Settings → Pages** → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
2. Custom domain: `kahdo.com`, then tick **Enforce HTTPS** once it's available.
3. At the domain registrar, point DNS at GitHub:
   - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record for `www` → `<github-username>.github.io`
4. Keep the email (`me@kahdo.com`) working: leave the existing `MX` records alone.

## Keeping it safe

This is a public site for a teenager. Don't put home address, school name, phone number, birthday, or a personal email on it. `me@kahdo.com` is the public contact address.
