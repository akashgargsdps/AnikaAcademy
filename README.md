<div align="center">

# 🎓 Anika Academy

**Full-Stack Educational & Coaching Institute Web Application**

*An animated React landing experience paired with an Express + Nodemailer inquiry backend for student outreach and course discovery.*

🚀 **Deployed Live:** [anikaacademy.netlify.app](https://anikaacademy.netlify.app/)

<p>
  <a href="https://anikaacademy.netlify.app/">
    <img src="https://img.shields.io/badge/Live_Demo-anikaacademy.netlify.app-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" alt="Live Site on Netlify" />
  </a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Framer_Motion-12-0055FF?style=for-the-badge&logo=framer&logoColor=white" alt="Framer Motion" />
  <img src="https://img.shields.io/badge/Express-4.21-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Nodemailer-SMTP-22B573?style=for-the-badge" alt="Nodemailer" />
</p>

[Live Site](https://anikaacademy.netlify.app/) • [Architecture](#-architecture) • [Courses & Sections](#-courses--sections) • [Project Structure](#-project-structure) • [Setup](#-local-setup)

</div>

---

## 🧭 Architecture

```mermaid
flowchart LR
    User["Student / Parent Browser"] --> UI["React Frontend (anika-academy/)"]
    UI -->|Smooth Scroll & Motion| Sections["Hero • About • Courses • Testimonials • Contact"]
    UI -->|POST /send-email| API["Express API (backend-anika-academy/server.js)"]
    API -->|Nodemailer| SMTP["SMTP / Mailtrap Transport"]
```

---

## 📚 Courses & Sections

- **Deployed on Netlify:** Live at [https://anikaacademy.netlify.app/](https://anikaacademy.netlify.app/).
- **Hero & Navigation (`Navbar.js`, `Hero.js`):** Smooth-scrolling section navigation (`react-scroll`) and animated hero call-to-action.
- **About & Testimonials (`About.js`, `Testimonials.js`):** Academy overview and student/parent feedback.
- **Featured Course Tracks (`Courses.js`):**
  - 📐 **Math & Science**
  - 🌍 **English & French**
  - 📊 **Commerce & Economics**
- **Inquiry & Contact (`Contact.js`):** Interactive contact form wired via `axios` to the Express mail endpoint (`POST /send-email`).
- **SEO & Analytics:** Configured with `react-helmet` and Google Analytics (`react-ga4`).

---

## 🗂️ Project Structure

```text
AnikaAcademy/
├── anika-academy/            # React 19 + Framer Motion + React Router frontend
│   └── src/components/       # Navbar, Hero, About, Courses, Testimonials, Contact
└── backend-anika-academy/    # Express + Nodemailer API server (port 5000)
    └── server.js             # POST /send-email handler
```

---

## 🚀 Local Setup

### 1. Start the Backend (`backend-anika-academy`)

```bash
cd backend-anika-academy
npm install
# Configure MAILTRAP_USER and MAILTRAP_PASS in .env
node server.js
```

### 2. Start the Frontend (`anika-academy`)

```bash
cd anika-academy
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser while the backend listens on port `5000`.

---

<div align="center">
<sub>Live at <a href="https://anikaacademy.netlify.app/">anikaacademy.netlify.app</a> • Anika Academy • React & Express</sub>
</div>
