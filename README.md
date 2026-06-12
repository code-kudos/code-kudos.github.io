# codekudos.github.io

The Code Kudos website — a static site hosted with **GitHub Pages**.

Live at **https://codekudos.github.io/**

## Structure

```
/                       Code Kudos home (intro + app showcase)
/video-trimmer/         Video Trimmer for WhatsApp Status — landing page
/video-trimmer/privacy/ Privacy policy (linked from the Google Play listing)
/assets/                shared stylesheet + images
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
