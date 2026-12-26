![ClassTrack, attendance that is hard to cheat](docs/banner.webp)

# ClassTrack

**A Mobile System for Student Performance Monitoring and QR-Based Attendance**

[![GitHub Pages](https://img.shields.io/badge/Live%20Site-GitHub%20Pages-15376b?style=flat-square&logo=github)](https://hosamdyab.github.io/ClassTrack/)
[![MTI University](https://img.shields.io/badge/University-MTI%20University-F47920?style=flat-square)](https://www.mti.edu.eg/)
[![Academic Year](https://img.shields.io/badge/Year-2025%2F2026-blue?style=flat-square)](https://github.com/HosamDyab/ClassTrack)
[![License](https://img.shields.io/badge/License-Academic%20Project-lightgrey?style=flat-square)](https://github.com/HosamDyab/ClassTrack)

Graduation project - Faculty of Computers and Artificial Intelligence, [MTI University](https://www.mti.edu.eg/) (Modern University for Technology and Information).

ClassTrack is an end-to-end mobile platform built for Egyptian universities. It replaces paper roll-calls with **cryptographically expiring QR tokens** verified by **facial recognition**, unifies grades and attendance in one secure database, and applies **predictive analytics** to flag at-risk students weeks before the midterm.

---

## Table of Contents

- [Live Demo](#live-demo)
- [One Lecture in 16 Seconds](#one-lecture-in-16-seconds)
- [The App in Pictures](#the-app-in-pictures)
- [How It Works](#how-it-works)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Interactive Tutorial](#interactive-tutorial)
- [Validation and Results](#validation-and-results)
- [Team](#team)
- [Contact](#contact)
- [Local Development](#local-development)
- [Deployment](#deployment)
- [License](#license)

---

## Live Demo

| Resource | Link |
|----------|------|
| Project website | [hosamdyab.github.io/ClassTrack](https://hosamdyab.github.io/ClassTrack/) |
| Android APK | [Download on Google Drive](https://drive.google.com/uc?export=download&id=1TaLYGdnQyw1M7j2IPiaUg3SCQdIGWr0y) |
| Graduation thesis (PDF) | [ClassTrack-Graduation-Project.pdf](assets/docs/ClassTrack-Graduation-Project.pdf) |
| Mobile app source code | Private repository, available on request |

---

## One Lecture in 16 Seconds

![Animated tour: the lecturer shows a QR code, the student scans it and passes the liveness check](docs/tour.webp)

## The App in Pictures

### Student

| Sign in | Register once | Scan | Prove it | Look ahead |
|:---:|:---:|:---:|:---:|:---:|
| <img src="docs/screens/s-verify.webp" width="170" alt="Sign in: Fingerprint or face"> | <img src="docs/screens/s-face.webp" width="170" alt="Register once: Five photos"> | <img src="docs/screens/s-scan.webp" width="170" alt="Scan: The code of the lecturer"> | <img src="docs/screens/s-live.webp" width="170" alt="Prove it: Liveness check"> | <img src="docs/screens/s-grade.webp" width="170" alt="Look ahead: Predicted grade"> |
| Fingerprint or face | Five photos | The code of the lecturer | Liveness check | Predicted grade |

### Lecturer

| Start | Show | Close | Export | Grade |
|:---:|:---:|:---:|:---:|:---:|
| <img src="docs/screens/f-start.webp" width="170" alt="Start: Course and duration"> | <img src="docs/screens/f-qr.webp" width="170" alt="Show: New code every 10 seconds"> | <img src="docs/screens/f-end.webp" width="170" alt="Close: List is complete"> | <img src="docs/screens/f-report.webp" width="170" alt="Export: PDF or Excel"> | <img src="docs/screens/f-weights.webp" width="170" alt="Grade: Weights are visible"> |
| Course and duration | New code every 10 seconds | List is complete | PDF or Excel | Weights are visible |

### Administration

| Manage | Understand | Plan |
|:---:|:---:|:---:|
| ![Admin dashboard](docs/screens/a-home.webp) | ![Students by major and level](docs/screens/a-majors.webp) | ![Staff overview](docs/screens/a-staff.webp) |

## How It Works

### Attendance

```mermaid
sequenceDiagram
    actor L as Lecturer
    participant S as Supabase
    actor T as Student
    participant F as Face service
    L->>S: Start session
    loop Every 10 seconds
        S-->>L: New signed QR token
    end
    T->>L: Scan the code
    T->>F: Live face with a challenge
    F-->>T: Same person, and alive
    T->>S: Token and proof
    alt Token valid and face verified
        S-->>L: Present
    else Expired or wrong face
        S-->>T: Rejected
    end
```

### Architecture

```mermaid
flowchart LR
    subgraph App[Flutter app]
        U[Student, lecturer, assistant] --> O[(Encrypted SQLite queue)]
    end
    A[Admin portal] --> B
    O -->|sync| B[Supabase]
    B --> D[(PostgreSQL with Row-Level Security)]
    U --> F[Flask: YOLOv8 and FaceNet-512]
    B --> G[Flask: grade prediction]
```

---

## Key Features

- **Dynamic QR attendance** - Session-specific tokens refresh every 10 seconds (HMAC-signed), preventing screenshot sharing and replay attacks
- **Facial recognition gate** - YOLOv8 face detection + FaceNet-512 embedding comparison with liveness challenges (SMILE, BLINK, head turn)
- **Grade prediction engine** - Linear Regression model (R-squared = 0.847) estimates final grades from partial data, enabling outreach from Week 3
- **Unified grade management** - Structured entry plus validated Excel/CSV bulk import across assignments, quizzes, practicals, and exams
- **Offline-first architecture** - Attendance and grade writes queue in encrypted SQLite and sync automatically on reconnect (100% recovery verified)
- **Role-based access control** - Supabase Row-Level Security across students, faculty, teaching assistants, and administrators

---

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| Mobile app | Flutter, Dart, BLoC, SQLite, ML Kit |
| Backend and database | Supabase, PostgreSQL, Row-Level Security |
| AI services | Flask REST API, YOLOv8-Face, FaceNet-512, scikit-learn |
| Project website | HTML, CSS, vanilla JavaScript (this repository) |
| Deployment | GitHub Pages via GitHub Actions |

---

## Repository Structure

```
ClassTrack/
├── index.html                      # Main project landing page
├── README.md                       # Project overview and setup guide
├── SECURITY.md                     # Security policy and reporting
├── .nojekyll                       # GitHub Pages Jekyll bypass
├── assets/
│   ├── css/
│   │   ├── base.css                # Layout, typography, and sections
│   │   └── components.css          # Cards, tables, and UI components
│   ├── js/
│   │   ├── site.js                 # Navigation, animations, and site UX
│   │   ├── tutorial.js             # Interactive tutorial controls
│   │   └── tutorial-data.js        # Tutorial screen metadata
│   ├── icons/
│   │   └── sprite.svg              # SVG icon sprite
│   ├── images/
│   │   ├── brand/                  # Logo and favicon
│   │   ├── hero/                   # Hero section imagery
│   │   ├── screens/                # 128 app screenshots for the tutorial
│   │   │   ├── student/            # 39 student screens
│   │   │   ├── faculty/            # 65 faculty and T.A. screens
│   │   │   └── admin/              # 24 admin portal screens
│   │   └── team/                   # Team member photos
│   └── docs/
│       └── ClassTrack-Graduation-Project.pdf
├── scripts/
│   ├── build-tutorial-data.py      # Regenerate tutorial data from screenshots
│   ├── screen-copy.json            # Screen titles, descriptions, and tags
│   └── README.md                   # Script usage guide
└── .github/
    └── workflows/
        └── static.yml              # GitHub Pages deployment workflow
```

---

## Interactive Tutorial

The website includes a **128-screen interactive walkthrough** of the live ClassTrack app:

- **39** student mobile screens
- **65** faculty and T.A. mobile screens
- **24** admin desktop portal screens

Select a role on the [Tutorial section](https://hosamdyab.github.io/ClassTrack/#tutorial), then navigate with **Previous / Next**, **Auto-play tour**, or arrow keys.

To regenerate tutorial data after screenshot updates, see [scripts/README.md](scripts/README.md).

---

## Validation and Results

ClassTrack was developed using OOAD methodology and validated through **47 system test cases**. A live UAT pilot ran during **File Organization and Processing** practical sections at MTI University - supervised by Prof. Dr. Hanafy Mahmoud Ismail with T.A. Gina Hamdy and assistants.

| Metric | Result |
|--------|--------|
| System test cases passed | 47 / 47 |
| Cross-role data leaks | 0 |
| Offline sync recovery (72h test) | 100% |
| Unit test code coverage | 83.2% |
| Face verification true acceptance | 94.3% |

---

## Team

**Faculty of Computers and Artificial Intelligence - Class of 2026**

| Developer | |
|-----------|---|
| Hossam Khaled Bahnasy | [LinkedIn](https://www.linkedin.com/in/hosamdyab) |
| Malak Magdy Zahran | [LinkedIn](https://www.linkedin.com/in/malak-magdy-9bb61a289) |
| Ahmed Gaber Abd El-Gawad | [LinkedIn](https://www.linkedin.com/in/ahmed-jaber-ahmed-779360258) |
| Hazem Mohamed Labib | [LinkedIn](https://www.linkedin.com/in/hazem-mohamed-zaki) |
| Eslam Ahmed Elsayed | [LinkedIn](https://www.linkedin.com/in/eslam-ahmed-8005512a5) |
| Ahmed Awad Hamed | [LinkedIn](https://www.linkedin.com/in/ahmed-awad-4b6a97383) |
| Abd El-Rahman Ayman Khairy | [LinkedIn](https://www.linkedin.com/in/abdelrahman-ayman-996b2528a) |
| Ahmed Ehab Raouf | |

**Supervised by** Prof. Dr. Hanafy Mahmoud Ismail - with T.A. Gina Hamdy, T.A. Nayra Mostafa, T.A. Bassant Ehab, T.A. Shahd Mostafa, and T.A. Esraa Salah

---

## Contact

Interested in purchasing ClassTrack or piloting it at your institution?

**Email:** [hosamdyabb@gmail.com](mailto:hosamdyabb@gmail.com?subject=ClassTrack%20-%20Institutional%20Inquiry)

---

## Local Development

No build step is required to view the site. Serve the project folder with any static file server:

```bash
# Python
python -m http.server 8080

# Node.js (if npx is available)
npx serve .
```

Then open `http://localhost:8080` in your browser.

---

## Deployment

Pushes to the `main` branch automatically deploy to GitHub Pages via [`.github/workflows/static.yml`](.github/workflows/static.yml).

After the first successful deployment, enable **GitHub Pages** in your repository settings (source: **GitHub Actions**) if it is not already active.

If the deploy workflow fails with `Get Pages site failed`, open **Settings - Pages**, set **Build and deployment - Source** to **GitHub Actions**, save, then re-run the workflow from the **Actions** tab.

---

## License

This repository contains the ClassTrack graduation project website and documentation. The mobile application source code is maintained in a separate private repository. For licensing or institutional deployment inquiries, contact the team.

---

<p align="center">
  <strong>Built at MTI University. Ready for wider deployment.</strong><br>
  &copy; 2025/2026 ClassTrack Team - MTI University
</p>
