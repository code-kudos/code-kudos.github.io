# code-kudos.github.io

The Code Kudos website — a static site hosted with **GitHub Pages**.

Live at **https://code-kudos.github.io/** (GitHub org: [code-kudos](https://github.com/code-kudos))

## Structure

```
/                       Code Kudos home (intro + app showcase)
/video-trimmer/         Video Trimmer for WhatsApp Status — landing page
/video-trimmer/privacy/ Privacy policy (linked from the Google Play listing)
/assets/                shared stylesheet + images (logo.png is the brand logo)
```

Plain HTML and CSS — no build step. Edit a file, commit, and GitHub Pages
publishes it.

## Local preview

Just open `index.html` in a browser, or serve the folder:

```bash
# Python 3
python -m http.server 8000
# then visit http://localhost:8000
```

---

Made by Code Kudos.
