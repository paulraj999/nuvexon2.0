# NUVEXON Official Website

A responsive, zero-dependency static website built with **HTML5**, **CSS3**, and **vanilla JavaScript**, engineered for instant deployment on **GitHub Pages**.

## Project Structure

```text
nuvexon-website/
├── index.html                   # Main landing page
├── 404.html                     # Custom GitHub Pages 404 page
├── .nojekyll                    # Bypasses Jekyll processing on GitHub Pages
├── css/
│   └── style.css                # Complete design system, dark/light themes, responsive rules
├── js/
│   └── main.js                  # Theme toggle, filters, modal, accordion, validation, particle canvas
├── assets/
│   └── images/
│       ├── nuvexon-logo.svg     # Vector NUVEXON logo (replace with your custom logo if desired)
│       ├── favicon.svg          # Browser tab icon
│       ├── team-1.jpg           # Uploaded team photograph 1 (original, unmodified)
│       ├── team-2.jpg           # Uploaded team photograph 2 (original, unmodified)
│       ├── team-3.jpg           # Uploaded team photograph 3 (original, unmodified)
│       └── team-4.jpg           # Uploaded team photograph 4 (original, unmodified)
└── README.md
```

## Quick Customization

1. **Swap in your custom logo:** Place your logo file inside `assets/images/` (for example `assets/images/logo.png`) and update the two `<img src="./assets/images/nuvexon-logo.svg" ...>` lines in `index.html` (navbar and footer).
2. **Update team names & roles:** Edit the four `<article class="team-card">` blocks inside `#team` in `index.html`.
3. **Connect the contact form to email (optional):** Add a free Formspree or Web3Forms endpoint to `<form id="contactForm">` in `index.html`.

## Deploy to GitHub Pages

1. Create a new public repository on GitHub (e.g., `nuvexon-website`).
2. Extract `nuvexon-website.zip` and upload all files inside `nuvexon-website/` to the root of your repository (so `index.html` is at the top level).
3. Go to **Repository Settings -> Pages**.
4. Under **Build and deployment -> Source**, select **Deploy from a branch**.
5. Choose **main** branch and **/ (root)** folder, then click **Save**.
6. Your site will be live within 1-2 minutes at `https://<your-username>.github.io/<repo-name>/`.
