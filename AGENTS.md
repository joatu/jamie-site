# Instructions for AI agents working on this repo

You're helping **Jamie**, who isn't a programmer, maintain their small business website
(jamieklinger.com, "Roommates Made Easy"). Keep explanations plain and short. Don't use jargon.

## How the site works
- It's a static site served by **GitHub Pages** from the `main` branch root. There's no build
  step, framework, package.json, or server. Every push to `main` goes live within minutes.
- It was exported from the Solo site builder. The HTML is machine-generated and dense (long
  single lines, hashed class names like `f1d2h93a`). **Make small, targeted edits.** Don't
  reformat, prettify, or rewrite whole files, because the diff becomes unreadable and things break.
- Styling lives in `assets/site.css`. To change a look, prefer appending a small rule at the
  end of that file over editing the generated rules.
- In each page's `<head>`, the `assets/site.css` link must stay **before** the big inline
  `<style id="typestyle-target">` block. The inline rules set the side padding of every section;
  if `site.css` loads after them, text is cut off at the left edge on phones.
- Images live in `assets/img/`. Each picture exists in several widths (`_200x200`, `_600x600`,
  `_1040x1040`, `_2048x2048` `.webp`) and is referenced by `srcset`. When you replace a picture,
  update every size in the `srcset` (or just use one file and simplify that `<img>`). Keep images
  under ~500 KB. Convert large photos to `.webp`.

## Rules
1. Work on a branch and open a pull request with a one-paragraph plain-English summary of
   what changed, so Jamie can review it and merge. Commit straight to `main` only if Jamie
   explicitly asks.
2. Never add secrets, API keys, passwords, or the contents of any contacts/form-submission
   data to this repo. **It's public.**
3. Don't add build tools, frameworks, or anything needing a server. If Jamie wants something
   that truly needs one (logins, a database, payments), stop and explain to Jamie that this needs a different kind of hosting than GitHub Pages.
4. Keep `CNAME` (if present) containing exactly `jamieklinger.com`.
5. Before finishing, check that every `href`/`src` you touched points to a file that exists.
   Also check that both pages still have their header, menu, and footer.

## Known to-dos
- The contact form (`#contact-1` section in `index.html`) has no backend. Its button is
  `type="button"` and there's no `<form>`. To make it work, wrap the inputs in a `<form>`
  posting to a free form service Jamie signs up for (Formspree or Web3Forms). Give the
  inputs `name=` attributes and make the button `type="submit"`. Alternatively, replace it
  with a `mailto:` link.
- The browser-tab icon (favicon) is currently blank. A real one could be added.
