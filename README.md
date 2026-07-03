# Personal Website — Shakhana Muhil

My personal/professional website, created for **BBUS 330: Information Management
and Analysis (Project 1)** at the University of Washington.

Plain HTML, CSS, and JavaScript — no frameworks, no build step.

## Pages

| File | Page | Title |
|---|---|---|
| `index.html` | Home | Shakhana Muhil — Home |
| `about.html` | About / Personal | About — Shakhana Muhil |
| `resume.html` | Resume | Resume — Shakhana Muhil |
| `projects.html` | Projects / Portfolio | Projects — Shakhana Muhil |

## View it locally

Open `index.html` directly in a browser, or run a small local server:

```bash
cd ~/about-me
python3 -m http.server 8000
# then open http://localhost:8000
```

## Before you submit — TWO things to finish

### 1. Add your own photos (assignment requires 3 images you created)

The site currently shows placeholder images. Replace these three files in
`assets/images/` with **your own photos** (keep the same file names so you don't
have to edit any HTML):

- `assets/images/headshot.svg`  → a photo of you (used on the About page)
- `assets/images/campus.svg`    → a photo of you or campus (used on the Home page)
- `assets/images/project.svg`   → a screenshot of your work (used on the Projects page)

If you save your photos as `.jpg`/`.png` instead, update the matching
`<img src="...">` in the HTML to point at the new file name. Only use images you
created or took yourself (copyright-safe).

### 2. Fill in the `[[FILL IN: ...]]` placeholders

Search the four HTML files for `[[FILL IN` and replace each with your real
details: major, expected graduation year, coursework, hobbies, activities, and
optional GitHub/portfolio links. Confirm your name is spelled correctly in the
brand and footer (currently "Shakhana Muhil").

Do **not** add a phone number, home address, or date of birth (the assignment
warns against identity-theft-sensitive info).

## Publish it live (required — the instructor grades the public URL)

### Option A — GitHub Pages
```bash
cd ~/about-me
git init
git add .
git commit -m "Personal website for BBUS 330"
git branch -M main
# Create a new PUBLIC repo on your CURRENT GitHub account first, then:
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```
Then on GitHub: **Settings → Pages → Build and deployment → Deploy from a branch
→ `main` / root → Save.** Your site appears at
`https://<your-username>.github.io/<repo>/` within a minute or two.

### Option B — Netlify (no account setup needed)
Go to <https://app.netlify.com/drop> and drag the whole `about-me` folder onto
the page. You'll get an instant public URL you can submit.

**Final check:** open your published URL in a private/incognito window (logged
out) to confirm anyone — including your instructor — can see it.
