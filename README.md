<div align="center">

# The Clinic

### Multi-page medical clinic website · React 18 · React Router · Bootstrap 5

A React single-page app modelled on the website of Joele Clinics, a dental and dermatology clinic group: services, doctors, offers, a booking form and branch contact pages. Built for practice in January 2023.

[![React](https://img.shields.io/badge/React-18.2-149ECA?logo=react&logoColor=white)](https://react.dev)
[![React Router](https://img.shields.io/badge/React_Router-6-CA4245?logo=reactrouter&logoColor=white)](https://reactrouter.com)
[![Create React App](https://img.shields.io/badge/Create_React_App-build-09D3AC?logo=createreactapp&logoColor=white)](https://create-react-app.dev)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.2.2-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![jQuery](https://img.shields.io/badge/jQuery-3.6.1-0769AD?logo=jquery&logoColor=white)](https://jquery.com)
[![Font Awesome](https://img.shields.io/badge/Font_Awesome-5.15.4-528DD7?logo=fontawesome&logoColor=white)](https://fontawesome.com)
<br>
[![Live on GitHub Pages](https://img.shields.io/badge/Live_on-GitHub_Pages-222222?logo=githubpages&logoColor=white)](https://eslamraafat1.github.io/The-Clinic/)

**[Live demo](https://eslamraafat1.github.io/The-Clinic/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Home page: navigation bar, hero photo and medical specialties" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="Home page on an iPhone 13 viewport"></td>
    <td width="67%">
      <img src="docs/screenshots/book.jpg" alt="Book Now page with personal and reservation fields"><br><br>
      <img src="docs/screenshots/people.jpg" alt="Our doctors page with Derma and Dental filters">
    </td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>Book Now page · Our doctors page</sub></td>
  </tr>
</table>

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Pages](#pages)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Known issues](#known-issues)
- [Deployment](#deployment)
- [Author](#author)

## Overview

**The Clinic** is a practice project from my 2022–2023 front-end training. It recreates the structure and content of the Joele Clinics website (branches in Yanbu, Al Rawdah and Al Hamra) as a React single-page app, to practise building a larger multi-page site with routing.

It is a UI recreation for learning purposes. It is **not** an official site and is not affiliated with Joele Clinics; the names, photos and social links belong to their owners.

What I practised:

- Splitting a large site into React components (one component per page, plus a shared layout and navbar).
- Client-side routing with React Router 6 (`createHashRouter`, nested routes, `NavLink` active states, a 404 route).
- Responsive layouts with the Bootstrap 5 grid, navbar and carousel.
- Deploying a Create React App build to GitHub Pages.

## Features

- **Shared layout:** responsive Bootstrap navbar (collapses into a hamburger menu on mobile) with **Latest offers** and **Book Now** buttons, plus a "Quick Access" footer on every page.
- **Home page:** hero image, medical specialties, Derma and Dental service cards, a doctors carousel (Bootstrap carousel) and links into every section.
- **Doctors:** "Our doctors" grid with **All Doctors / Derma / Dental** buttons, and individual doctor profile pages ("About Doctor", "Services").
- **Booking form:** personal data (name, mobile, branch, doctor) and reservation data (date, time) with a "Pay at Clinic" option. Front-end only, not connected to a back end.
- **Contact page:** the three branches with embedded Google Maps, and a review form with a rating field.
- **Offers:** "Latest Offers" and a branch offers page.
- **Floating WhatsApp button** and social links (Facebook, X/Twitter, Instagram, YouTube, Snapchat) that open in a new tab.
- **Hash-based routing** (`#/book`, `#/people`…), so deep links work on GitHub Pages without server rewrites.

## Tech stack

| Layer | Tools |
| --- | --- |
| UI | React 18.2 (function components, hooks) |
| Routing | React Router 6 (`createHashRouter` + `RouterProvider`) |
| Styling | Bootstrap 5.2.2, custom CSS |
| Other libraries | jQuery 3.6.1, axios, jwt-decode |
| Icons | Font Awesome 5.15.4 (CDN) |
| Tooling | Create React App (webpack build) |
| Hosting | GitHub Pages |

## Pages

| Route | Page |
| --- | --- |
| `#/` , `#/home` | Home |
| `#/about` | About |
| `#/movies` | Services (Derma) |
| `#/people` | Our doctors |
| `#/tv` | Medical blog |
| `#/studio` | Joele's studio (video) |
| `#/call` | Call us: branches, maps and review form |
| `#/book` | Book Now form |
| `#/latest`, `#/offers` | Latest offers, branch offers |
| `#/derma`, `#/gum`, `#/implant`, `#/causes`, `#/table` | Service and treatment pages |
| `#/khamis`, `#/talal`, `#/maher` | Doctor profiles |
| `*` | Not found |

Some route names (`movies`, `tv`, `people`) come from the movie-app starter the project was built on and were kept when the pages were turned into clinic pages.

## Project structure

This repository holds the **production build** that GitHub Pages serves. The React source (`src/`) is not committed here.

```text
.
├── index.html              # CRA entry page (title "joele clinics")
├── static/
│   ├── js/                 # bundled React app (main.*.js, chunk)
│   ├── css/                # bundled styles (Bootstrap + custom CSS)
│   └── media/              # images imported by components
├── images/                 # photos referenced by relative path (doctors, banners)
├── asset-manifest.json     # CRA build manifest
├── manifest.json · robots.txt · favicon.ico · logo192.png · logo512.png
└── docs/screenshots/       # README images
```

## Getting started

The build is static, so any static file server works:

```bash
git clone https://github.com/Eslamraafat1/The-Clinic.git
cd The-Clinic
npx serve .        # then open the printed URL
```

## Known issues

- Every page is wrapped in a `ProtectedRouter` left over from the starter app. It only renders the page when a `token` key exists in `localStorage`, so on a first visit the live demo shows the navbar with an empty page. The screenshots above were taken with a token set in the browser.
- The "medical blog", "Services" and "Our doctors" pages still request data from TheMovieDB API, left over from the starter project.

## Deployment

Deployed with **GitHub Pages** from the `master` branch: [eslamraafat1.github.io/The-Clinic](https://eslamraafat1.github.io/The-Clinic/).

## Author

**Eslam Raafat** — Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)
