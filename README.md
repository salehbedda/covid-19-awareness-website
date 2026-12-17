# COVID-19 Awareness Website

A static, responsive front-end project exploring the design of a COVID-19-themed informational landing page using HTML, CSS, Bootstrap and vanilla JavaScript.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

> **Educational UI prototype, not a health resource.** The page contains historical statistics, placeholder text and unverified health-related content. It is not maintained as a source of current medical or public health advice.

## Overview

This early web development project focuses on responsive layouts, navigation, reusable visual components and client-side interaction. Its content is presented as a design exercise rather than a live information service.

## Features

- Single-page layout with section-based navigation.
- Responsive grids and layouts using Bootstrap and custom CSS media queries.
- Collapsible navigation and back-to-top interaction.
- FAQ tabs and accordion components.
- Illustrated information sections and blog-style cards.
- Custom styling, icons and typography.

The site does not use a backend, database or live health data API.

## Project structure

```text
.
├── index.html        # Page structure and static content
├── css/              # Bootstrap, icon styles and custom CSS
├── js/               # Bootstrap, icon assets and custom interactions
├── imgs/             # Illustrations and other visual assets
└── README.md
```

## Run locally

```bash
git clone https://github.com/salehbedda/covid-19-awareness-website.git
cd covid-19-awareness-website
```

Open `index.html` in a web browser. Alternatively, from the repository directory, serve it locally with Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. No package installation or build process is needed. Google Fonts may require an internet connection.

## Limitations and future work

- Replace placeholder copy and historical statistics with clearly labeled demo content before public deployment.
- Add an explicit educational-demo notice directly to the website.
- Review navigation, keyboard accessibility, alternative text and responsive behavior across browsers.
- Verify third-party image, font and library attribution and license terms.

The original source is preserved. This documentation was prepared by inspecting the source; browser testing and deployment verification have not been performed.

## Author

Saleh Gamal Bedda · [GitHub](https://github.com/salehbedda) · [LinkedIn](https://www.linkedin.com/in/salehbedda/)
