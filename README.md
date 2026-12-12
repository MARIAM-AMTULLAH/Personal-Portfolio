# Mariam Amtullah — Portfolio Website

🌐 **Live site:** https://mariam-amtullah.github.io/Personal-Portfolio/

My personal portfolio: a responsive, three-page website built from scratch with **HTML, CSS and plain JavaScript** (no frameworks). It presents my projects in full-stack development and software test automation.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Pages

| Page | Contents |
|---|---|
| `index.html` | Intro, featured projects with GitHub links, skills preview |
| `about.html` | Education, skills, internships, training, interests |
| `contact.html` | Email, GitHub and LinkedIn links, plus a contact form |

## Features

- **Dark / light theme** switch, remembered between visits with `localStorage` (wrapped in `try/catch` so the page still works if storage is blocked)
- **Responsive layout** using CSS Grid and Flexbox, with a mobile navigation menu
- **Accessible markup**: semantic HTML5 landmarks, `aria-label` / `aria-expanded` on controls, an `aria-live` status message on the form, and visible focus states
- **Contact form** with HTML5 validation that opens the visitor's email app with the message already filled in (no backend needed)
- **Theme colours as CSS custom properties**, so both themes share one stylesheet
- Footer year updated automatically

## Structure

```
Personal-Portfolio/
├── index.html
├── about.html
├── contact.html
├── css/style.css      All styles, theme variables, responsive breakpoints
├── js/script.js       Theme switch, mobile menu, contact form
└── images/profile.svg Profile illustration
```

## Run locally

No build step. Open `index.html` in a browser, or use the VS Code **Live Server** extension.

## Featured projects on the site

- [DentaFlow](https://github.com/MARIAM-AMTULLAH/DentaFlow): full-stack clinic management system (React, Express, SQL Server) with 59 API tests
- [SauceDemo Playwright](https://github.com/MARIAM-AMTULLAH/saucedemo-playwright): E2E tests with CI/CD and a [live report](https://mariam-amtullah.github.io/saucedemo-playwright/)
- [OrangeHRM Selenium + Pytest](https://github.com/MARIAM-AMTULLAH/orangehrm-selenium-pytest): 70 UI tests with the Page Object Model
- [CodeAlpha Java projects](https://github.com/MARIAM-AMTULLAH/Code-Alpha)

## Contact

[LinkedIn](https://www.linkedin.com/in/mariam-amtullah/) · [GitHub](https://github.com/MARIAM-AMTULLAH)
