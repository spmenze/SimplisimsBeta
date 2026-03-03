# Simplism — Jesus's Minimalism

A production-ready static website for **Simplism**, a theological-economic framework by **Bongani Menze**.

This project is built with:
- HTML5
- CSS3
- Vanilla JavaScript

No frameworks or build tools are required.

## Project Structure

```text
simplism-website/
├── index.html
├── about.html
├── manifesto.html
├── economics.html
├── africa.html
├── practice.html
├── contact.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
└── README.md
```

## Features

- Responsive layout for desktop and mobile
- Fixed top navigation with mobile menu toggle
- Smooth scrolling and subtle fade-in animations
- Semantic and accessible HTML structure
- Thoughtful theological-economic content
- SEO-ready metadata and Open Graph tags on each page

## Deploy to GitHub Pages

1. **Create a new repository** on GitHub (for example: `simplism-website`).
2. **Upload all files** from this folder to the repository root.
3. Ensure your default branch is named **`main`**.
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, set:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
6. Save settings. GitHub Pages will publish the site.
7. Your site will go live at:
   - `https://<your-username>.github.io/<repository-name>/`

## Local Preview

Open `index.html` directly in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/simplism-website/`.

## License

License to be added.

## Author

**Bongani Menze**
