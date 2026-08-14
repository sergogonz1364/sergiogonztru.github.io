# Portfolio

Personal portfolio site, live via GitHub Pages. One file, no build step.

## Editing

Everything lives in `index.html`. Open it in any text editor (or right on GitHub) and edit:

- **Hero tagline** — the sentence under your name
- **About bio & photo** — the paragraph and headshot in the "01 · ABOUT" section
- **Research** — the two cards under "02 · RESEARCH" (current + past)
- **Skills** — each `data-fill` value (0–100) under "03 · SKILLS" — these are a rough self-rating, adjust freely
- **Coursework** — the table rows under "04 · COURSEWORK"
- **Contact** — the four pins under "05 · CONTACT" (email, phone, LinkedIn, resume)

Save, commit, push — GitHub Pages redeploys automatically within a minute or two.

## Note on the headshot

The photo currently hotlinks to your old Wix site's image URL. That works today, but if you ever take the Wix site down, the image will break. For reliability, download the headshot and add it to this repo (e.g. as `headshot.jpg`), then update the `src` in the `.about-photo img` tag to `"headshot.jpg"`.
