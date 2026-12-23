# Subradeep Das — Portfolio

[![Website](https://img.shields.io/website?url=https%3A%2F%2Ftrek2terminal.github.io&label=portfolio&logo=github)](https://trek2terminal.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-trek2terminal-181717?logo=github)](https://github.com/trek2terminal)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Subradeep%20Das-0A66C2?logo=linkedin)](https://www.linkedin.com/in/subradeepdas02/)

A responsive, accessible personal portfolio for **Subradeep Das**, an AI/ML engineer and technical project coordinator based in Agartala, India.

**Live website:** https://trek2terminal.github.io/

## Overview

The portfolio presents Subradeep's professional profile, technical skills, projects, certifications, experience, education, and contact options in a single-page experience. It combines applied AI/ML case studies with project delivery and research engineering work.

## Highlights

- Dark and light themes with persistent user preference
- Responsive desktop and mobile layouts
- Animated section reveals and career statistics
- Mobile navigation, accordions, swipe rails, and bottom navigation
- Live public GitHub profile and repository statistics
- GitHub API response caching with stale-data fallback
- Downloadable resume and supporting certificates
- Structured data for person, website, profile, and featured projects
- SEO metadata, canonical URL, Open Graph, Twitter cards, robots, and sitemap
- Contact form integration through Formspree
- Privacy-friendly Plausible analytics
- Accessible controls, keyboard focus states, and reduced-motion support

## Featured Work

| Project | Summary | Technologies |
| --- | --- | --- |
| Field Operations Analytics Tools | Excel/CSV reports converted into KPIs, charts, and data comparison tools | JavaScript, Chart.js, SheetJS |
| Attendance, Leave & Payroll ERP | Client project for attendance, leave, payroll, and notification workflows | Node.js, PostgreSQL, PWA |
| [Online Examination System](https://github.com/trek2terminal/exam_system) | Timed tests, CSRF protection, real-time proctoring, and PDF reports | Flask, SQLAlchemy, Socket.IO |
| [Bot Detection & Train Search Prototype](https://github.com/trek2terminal/IRCTC_Bot_Detection_And_Demand_Prediction) | CAPTCHA and behavioural-signal bot detection with train-search forecasting features | TensorFlow, Flask |
| Higher-Order Chebyshev Filter | 7th-order Mach-Zehnder filter research and fabrication-aware analysis | Lumerical, KLayout, SOI/EBL, Monte Carlo analysis |

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- GitHub REST API
- Google Fonts
- Plausible Analytics
- Formspree

There is no package manager or build step. The site runs directly in a browser and can be hosted by any static web server.

## Project Structure

```text
.
├── index.html       # Page structure, SEO metadata, and structured data
├── style.css        # Theme tokens, layout, components, and responsive styles
├── main.js          # Navigation, theme, animations, GitHub API, and interactions
├── robots.txt       # Search engine crawler rules
├── sitemap.xml      # Website sitemap
├── assets/          # Images, logos, resume, and certificates
└── public/
    └── assets/      # Public copy of the resume
```

## Run Locally

### Option 1: VS Code Live Server

1. Open the project folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

### Option 2: Python HTTP server

Python 3:

```powershell
python -m http.server 8000
```

Open http://localhost:8000 in a browser.

### Option 3: Node HTTP server

If Node.js is available:

```powershell
npx serve .
```

## Deploy to GitHub Pages

This repository is structured for GitHub Pages deployment:

1. Push changes to the `main` branch.
2. Open the repository on GitHub.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder.
6. Save and wait for the Pages deployment to finish.

The site will be available at:

https://trek2terminal.github.io/

## Customization

### Profile and content

Update personal details and section content directly in `index.html`.

Key areas include:

- Meta title, description, social preview metadata, and JSON-LD
- Hero introduction and career highlights
- Skills and expertise
- Project case studies
- Experience and education
- Certificates and contact details

### Theme and visual design

Theme colors and design tokens are defined near the top of `style.css` under `:root` and `[data-theme="light"]`.

### Interactions

Behavioral features are implemented in `main.js`, including:

- Theme preference
- Animated counters and role rotation
- Section reveal and active navigation
- Mobile accordions and swipe rails
- Copy-to-clipboard actions
- GitHub statistics
- Form submission handling
- Analytics events

### External integrations

- Replace the Formspree endpoint in `index.html` to route the contact form to a different account or service.
- Replace `trek2terminal` in `main.js` and `index.html` if the GitHub username changes.
- Replace the Plausible `data-domain` value if the site moves to another domain.
- Update `robots.txt` and `sitemap.xml` if the canonical URL changes.

## SEO and Search

The site includes:

- Semantic page structure
- Canonical metadata
- Open Graph and Twitter card metadata
- Schema.org `Person`, `WebSite`, `ProfilePage`, and `ItemList` structured data
- `robots.txt`
- `sitemap.xml`

For a new deployment domain, update all references to `https://trek2terminal.github.io/` consistently across `index.html`, `robots.txt`, and `sitemap.xml`.

## Browser Support

Designed for current versions of:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Apple Safari
- Mobile browsers

## Contact

- Email: [subradeepdas24@gmail.com](mailto:subradeepdas24@gmail.com)
- GitHub: https://github.com/trek2terminal
- LinkedIn: https://www.linkedin.com/in/subradeepdas02/

## License

No license has been specified for this repository. Copyright remains with the repository owner unless a separate license is added.
