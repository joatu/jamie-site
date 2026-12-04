# Roommates Made Easy (jamieklinger.com)

This is Jamie's website. It's plain HTML files, with no build step and no server code.
GitHub Pages hosts it for free. **Whatever is on the `main` branch is what the site shows**,
usually within a minute or two of a change.

| File | What it is |
|---|---|
| `index.html` | Home page (intro, workshops, services, contact) |
| `values.html` | The Personal Values page |
| `assets/site.css` | All the styling |
| `assets/img/` | The pictures (each one comes in a few sizes) |
| `assets/bootstrap.bundle.min.js` | Library the menu needs. Leave it alone |
| `AGENTS.md` | Instructions for whichever AI helper edits this site |

## One-time setup (about 15 minutes)

1. On GitHub, click **+ → New repository**. Name it `jamie-site`, set it to **Public**
   (Pages is free for public repos), and tick **Add a README file**. Then click **Create repository**.
2. In the new repo, click **Add file → Upload files**. Drag in **everything inside** the unzipped
   `jamie-site` folder (the files *and* the `assets` folder; drag the contents, not the folder
   itself). Then click **Commit changes**. This replaces the placeholder README.
3. In the repo, go to **Settings → Pages**. Under "Build and deployment", pick
   **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, then **Save**.
4. On the same page, under **Custom domain**, type `jamieklinger.com` and **Save**.
5. Log in at **name.com → jamieklinger.com → DNS records**. Delete the old Solo records,
   then add these:

   | Type | Host | Answer |
   |---|---|---|
   | A | *(blank / @)* | `185.199.108.153` |
   | A | *(blank / @)* | `185.199.109.153` |
   | A | *(blank / @)* | `185.199.110.153` |
   | A | *(blank / @)* | `185.199.111.153` |
   | CNAME | `www` | `YOUR-GITHUB-USERNAME.github.io` |

   Keep your nameservers as they are; you don't need to change them.
6. Wait about 30 minutes for DNS to update, then tick **Enforce HTTPS** in Settings → Pages.

## Making changes, from easiest to most powerful

- **Small text fix:** open the file on github.com, click the ✏️ pencil, edit, then
  **Commit changes**. Done. The site updates by itself.
- **Bigger edits in the browser:** while viewing the repo, press `.` to open a full editor
  (github.dev). Commit from the left sidebar.
- **Have an AI do it:** open **Claude Code on the web** at https://claude.ai/code. It runs
  in your browser, so you don't need a terminal. Connect GitHub, pick `jamie-site`, and
  describe the change in plain English ("change the workshop price to $40", "add a FAQ
  section"). It reads `AGENTS.md`, makes the edit, and opens a pull request. Click
  **Merge** on GitHub and the site updates.
- **Undo a mistake:** on GitHub, open **Commits**, find the commit before things broke, and
  ask your AI helper to "revert the last commit". Nothing is ever lost.

## Things that are NOT done yet

- **The contact form doesn't send anything.** Solo used to handle it. Ask the AI to hook it
  up to a free form service (Formspree or Web3Forms; you make the account), or turn it into
  an "email me" link.
- **Your old form submissions** are in `contacts.csv` inside your original Solo export zip.
  They were left out of this repo on purpose because the repo is public. Never upload that file here.
