# Dr. Vikas Gaur — Clinical AI & Digital Health Portfolio

A lightweight, responsive GitHub Pages portfolio focused on:

- Clinical Artificial Intelligence
- Digital Mental Health
- Medical Imaging
- Health Informatics
- Generative & Agentic AI
- Android / Mobile Health
- Research Technology

## Files

```text
.
├── index.html
├── styles.css
├── script.js
├── 404.html
├── .nojekyll
└── README.md
```

## Profile links already configured

The site is preconfigured with:

- Personal website: https://www.drvikasgaur.com
- GitHub: https://github.com/drvikasgaur/
- LinkedIn: https://www.linkedin.com/in/drvikasgaur/

You can additionally add:
- email
- ORCID
- Google Scholar
- ResearchGate
- downloadable CV

## Publish with GitHub Pages

### Option A — repository named `YOURUSERNAME.github.io`

1. Log into GitHub.
2. Create a new **public repository** called:

   `YOURUSERNAME.github.io`

3. Upload all the files in this folder to the repository root.
4. Commit the files.
5. Open:

   `Settings → Pages`

6. Under **Build and deployment**, select:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`

7. GitHub Pages will publish the site at:

   `https://YOURUSERNAME.github.io`

### Option B — ordinary repository

If your repository is named `clinical-ai-portfolio`, GitHub Pages will normally publish at:

`https://YOURUSERNAME.github.io/clinical-ai-portfolio/`

The current site uses relative asset links, so it works in either mode.

## Custom domain

You can later connect a custom domain in:

`Settings → Pages → Custom domain`

## Editing projects

Each project is an `<article class="project-card">` block in `index.html`.

To add another project, duplicate a project card and edit:

- project title
- subtitle
- status
- description
- technology tags
- `data-category`

Supported filters currently include:

- `mental-health`
- `imaging`
- `llm`
- `mobile`
- `research`

## Design

The site is deliberately dependency-light:
- plain HTML
- CSS
- minimal JavaScript
- no build system required

This makes it ideal for GitHub Pages and easy to maintain.
