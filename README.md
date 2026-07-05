# Matteo Lupinacci — Personal Website

Simple, professional static website based on my CV. Designed to be hosted on GitHub Pages.

## Tech Stack

- **HTML5** — semantic markup
- **CSS3** — custom styles, CSS variables, responsive grid/flexbox layouts
- **Vanilla JavaScript** — navbar toggle, scroll effects, IntersectionObserver for active nav highlighting
- **Font Awesome 6** — icons (via CDN)

## Sections

- **Hero** — name, title, brief intro, social links
- **About** — personal summary
- **Research** — current research areas
- **Experience** — professional timeline
- **Education** — degrees
- **Publications** — academic papers with DOIs
- **Contact** — email + social links

## Local Development

No build step required. Open `index.html` directly in a browser:

```bash
cd personal-site
open index.html   # macOS
```

Or serve via any static server:

```bash
# Python
python3 -m http.server 8080

# Node
npx serve . -p 8080
```

## Deploy to GitHub Pages

### Option 1: GitHub Pages (recommended)

1. Create a new GitHub repository (e.g. `username/username.github.io` or any repo name)
2. Push the contents:

```bash
cd personal-site
git init
git add .
git commit -m "Initial commit: personal website"
git branch -M main
git remote add origin git@github.com:MatteoLupinacci/personal-site.git
git push -u origin main
```

3. Go to **Settings → Pages → Source → Deploy from a branch**
4. Select the `main` branch and `/ (root)` folder
5. Your site will be live at `https://matteolupinacci.github.io/personal-site/`

### Option 2: Custom domain

Add a `CNAME` file with your domain (e.g. `matteolupinacci.dev`), then configure DNS with your domain registrar.

## Customization

- **Colors**: Edit CSS variables in `styles.css` (`:root`)
- **Content**: All CV data lives in `index.html` — straightforward to update
- **Fonts**: The site uses system fonts. To customize, add a `@font-face` or Google Fonts import in `styles.css`
