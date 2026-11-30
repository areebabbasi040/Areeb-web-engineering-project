# SMIU Events Portal

A responsive, modern front-end web portal built for the **Office of Student Affairs, Sindh Madressatul Islam University (SMIU), Karachi**. The portal enables students to discover upcoming university events, search and filter activities by title and category, inspect full event schedules and speaker details, join student societies, register for events online, and contact the Student Affairs Office.

---

## Technologies Used

- **HTML5** — Semantic structure (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), accessible labels, and structured headings
- **CSS3** — Custom properties (`:root`), heritage color palette, custom typography (`Outfit` & `Plus Jakarta Sans`), hover transitions, card shadows, and responsive breakpoints in `css/style.css`
- **Bootstrap 5.3.3 & Bootstrap Icons 1.11.3** — Official CDN components including Navbar, Carousel, Responsive Grid, Cards, Badges, Accordion, Modal, Striped & Hoverable Table, Alerts, and Forms
- **Vanilla JavaScript (ES6)** — Real-time event search, category filtering, consistent dynamic event details loading, and client-side validation across all modal and standalone forms (`js/main.js`, `js/events.js`, `js/forms.js`)
- **Git & GitHub** — Feature branch workflow, pull requests, peer code reviews, CSS merge conflict resolution, and GitHub Pages hosting

---

## Group Members & Two-Part Feature Ownership

> **Note for Students:** Replace the placeholder names, roll numbers, and GitHub usernames below (and in `contact.html`) with your actual university details before final classroom submission. Ensure lab instructor **Hassan-Raza0** (`https://github.com/Hassan-Raza0`) is added as a collaborator.

| Member | Full Name | Roll Number | GitHub Username | Assigned Part & Responsibilities |
| :--- | :--- | :--- | :--- | :--- |
| **Student 1** | *Student One (Update Name)* | *BSE-23S-001 (Update)* | `@student1-username` | **Part 1 — Portal Core & Events Discovery:** `index.html`, `events.html`, `event-details.html`, `js/main.js`, `js/events.js`, Shared Base + Part 1 rules in `css/style.css` |
| **Student 2** | *Student Two (Update Name)* | *BSE-23S-002 (Update)* | `@student2-username` | **Part 2 — Societies, Forms & Office Contact:** `societies.html`, `register.html`, `contact.html`, `js/forms.js`, Part 2 rules in `css/style.css` |

---

## Website Features

1. **Home (`index.html`)**
   - Consistent responsive Bootstrap navbar with active-page highlighting
   - Custom hero section with campus backdrop, call-to-action buttons, and featured spotlight card
   - Interactive Bootstrap carousel showcasing three featured university events
   - Four upcoming event cards synchronized with the Events directory
   - *Why Join Our Events* highlight grid with Bootstrap Icons and animated campus statistics (`45+` total events, `8+` active societies, `3,200+` participants)
2. **Events Directory (`events.html`)**
   - 10 university event cards arranged in a responsive grid (1 column on mobile `360px`, 2 columns on tablet `768px`, 4 columns on desktop `1200px`)
   - Real-time JavaScript title search, category select dropdown, and quick filter pills
   - Empty-state alert with one-click reset when no events match
   - Striped and hoverable Bootstrap Master Event Schedule table
3. **Event Details (`event-details.html`)**
   - Large event banner, full description, and structured metadata tiles (date, time, venue, organizer, registration fee)
   - Consistent URL-driven event loading (`?id=<event-id>`) plus quick event switcher
   - Bootstrap accordion for Event Schedule, Speakers & Jury, and Participation Rules
   - *Register Now* button triggering a validated Bootstrap registration modal
4. **Student Societies (`societies.html`)**
   - Bootstrap membership announcement alert
   - 8 responsive student society cards with category and member-count badges
   - *Join Society* button opening a pre-selected Bootstrap modal with client-side validation and confirmation banner
5. **Event Registration (`register.html`)**
   - Two-column desktop / one-column mobile responsive Bootstrap grid form
   - Includes Full Name, University Roll Number, Email, Phone Number, Department dropdown, Event Selection dropdown, Academic Year radio buttons, Areas of Interest checkboxes, Additional Message textarea, and Terms checkbox
   - Vanilla JS validation blocking incomplete/invalid submissions with inline feedback and detailed confirmation receipt
6. **Contact & Team (`contact.html`)**
   - Validated Student Affairs inquiry form with confirmation ticket feedback
   - Campus office address, clearly marked sample email/phone details, and interactive city campus map card
   - *Meet the Team* cards displaying member photo, full name, roll number, GitHub link, and project ownership

---

## Project Folder Structure

```text
smiu-events-portal/
│
├── index.html
├── events.html
├── event-details.html
├── societies.html
├── register.html
├── contact.html
│
├── css/
│   └── style.css
│
├── js/
│   ├── main.js
│   ├── events.js
│   └── forms.js
│
├── images/
│   ├── events/
│   ├── societies/
│   └── team/
│
├── screenshots/
│   ├── home-desktop.png
│   ├── home-mobile.png
│   ├── events-desktop.png
│   ├── event-details-desktop.png
│   ├── societies-desktop.png
│   ├── register-desktop.png
│   └── contact-desktop.png
│
└── README.md
```

---

## Instructions to Run the Website

1. Clone or download the repository:
   ```bash
   git clone https://github.com/<your-username>/smiu-events-portal-<groupname>.git
   cd smiu-events-portal-<groupname>
   ```
2. Open `index.html` directly in Chrome/Edge, **or** launch a local server for clean relative URL & query-parameter testing:
   ```bash
   # Using Python
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000` in your browser (or use the **Live Server** extension in VS Code).

---

## Screenshots

### Homepage — Desktop (`1200px`) & Mobile (`360px`)

| Desktop (`1200px`) | Mobile (`360px`) |
| :---: | :---: |
| ![Homepage Desktop](screenshots/home-desktop.png) | ![Homepage Mobile](screenshots/home-mobile.png) |

### Key Pages

| Events Directory (`events.html`) | Event Details (`event-details.html`) |
| :---: | :---: |
| ![Events Directory](screenshots/events-desktop.png) | ![Event Details](screenshots/event-details-desktop.png) |

| Student Societies (`societies.html`) | Event Registration (`register.html`) |
| :---: | :---: |
| ![Student Societies](screenshots/societies-desktop.png) | ![Event Registration](screenshots/register-desktop.png) |

| Contact & Team (`contact.html`) |
| :---: |
| ![Contact Page](screenshots/contact-desktop.png) |

---

## GitHub Teamwork Process

1. **Repository Setup:** One member creates `smiu-events-portal-<groupname>` on GitHub, adds the partner and lab instructor **Hassan-Raza0** (`https://github.com/Hassan-Raza0`) as collaborators.
2. **Branching Strategy (Two-Part Split):**
   - **Student 1** works on `feature/part1-home-events` (`index.html`, `events.html`, `event-details.html`, `js/main.js`, `js/events.js`, Part 1 CSS).
   - **Student 2** works on `feature/part2-societies-forms` (`societies.html`, `register.html`, `contact.html`, `js/forms.js`, Part 2 CSS).
3. **Atomic Commits:** Each member commits incremental, descriptive updates (e.g., `Add responsive homepage hero and carousel`, `Implement event search and category filtering`, `Add society join modal and validation`).
4. **Pull Requests & Peer Review:** Each member opens a Pull Request targeting `main`. The teammate inspects the diff, leaves constructive review comments (checking accessibility labels, responsive breakpoints, and form validation), approves requested refinements, and merges into `main`.

---

## Merge Conflict Explanation & Resolution

- **What caused the conflict?**  
  Both Student 1 (`feature/part1-home-events`) and Student 2 (`feature/part2-societies-forms`) modified the shared stylesheet `css/style.css` simultaneously around the card styling and responsive media query block (`@media (max-width: 767.98px)`). After Student 1's Pull Request was merged into `main`, Student 2's Pull Request encountered a Git merge conflict on `css/style.css`.
- **Which files were affected?**  
  `css/style.css`
- **How did the team resolve it?**  
  Student 2 pulled the latest `main` into `feature/part2-societies-forms` (`git pull origin main`), opened `css/style.css` in VS Code to inspect the `<<<<<<<`, `=======`, and `>>>>>>>` markers, preserved both Student 1's event-banner mobile adjustments and Student 2's form-surface mobile padding rules under separate commented blocks, removed conflict markers, verified all pages in Chrome DevTools, and pushed the resolved commit to complete the Pull Request merge.
- **What did the team learn?**  
  Separating shared CSS into clearly commented sections (Shared Foundation, Part 1, Part 2), pulling `main` frequently before opening Pull Requests, and carefully reviewing conflict markers prevents accidental deletion of a teammate's work.
