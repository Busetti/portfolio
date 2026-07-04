# Gurunath Busetti — Portfolio

A fast, responsive, single-page portfolio website. No build step — pure HTML, CSS and vanilla JavaScript.

## Structure

```
index.html   # markup & content
styles.css   # dark theme, layout, animations
script.js    # nav, mobile menu, scroll reveal
```

## Run locally

Just open `index.html` in a browser, or serve it:

```bash
npx serve .
# or
python3 -m http.server 3000
```

## Deploy to Vercel

```bash
# from this folder
vercel          # preview deploy
vercel --prod   # production deploy
```

Or connect the folder/repo at https://vercel.com/new (framework preset: **Other**).

## Editing your content

All text lives in `index.html` — update the hero, about, skills, experience,
blog, credentials and contact sections directly. Colors are CSS variables at the
top of `styles.css` (`--accent`, `--bg`, etc.).

The **Blog** section links out to recent LinkedIn posts; update the
`urn:li:activity:...` post URLs in the `#blog` section to feature new writing.
