<div align="center">

# CampusConnect — Institutional Student Recruitment & Placement Intelligence Portal

[![React](https://img.shields.io/badge/Frontend-React_19-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js_Express_4-339933?style=flat-square&logo=node.js)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/Database-Supabase_PostgreSQL-336791?style=flat-square&logo=postgresql)](https://www.postgresql.org/)
[![Socket.IO](https://img.shields.io/badge/Realtime-Socket.IO_4.8-010101?style=flat-square&logo=socketdotio)](https://socket.io/)
[![Gemini AI](https://img.shields.io/badge/ATS_AI-Google_Gemini-4285F4?style=flat-square&logo=google)](https://ai.google.dev/)
[![Tailwind CSS](https://img.shields.io/badge/UI-Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Internship](https://img.shields.io/badge/Internship-Neura_Global-8b5cf6?style=flat-square&logo=shield&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-Proprietary_%2F_Permission_Required-red?style=flat-square)](LICENSE.md)

> [!NOTE]
> **Neura Global Full Stack Internship Flagship Project**  
> Architected and engineered by **Tharunkumar K** during his **Full Stack Development Internship** at **Neura Global** (Internship Certificate ID: `NG/SIP/2026/015`, Period: 01.06.2026 to 30.06.2026).

**CampusConnect** is a comprehensive full-stack institutional placement and campus recruitment portal built with **React 19**, **Vite 6**, **Express 4**, **Socket.IO 4.8**, **Supabase PostgreSQL (19 tables)**, **Google Gemini ATS resume analysis**, **Google OAuth 2.0**, and **2FA Email OTP**, designed to manage university career placement drives, student resume indexing, eligibility filtering, and interview stage tracking.


</div>

---

## 1. 📌 Problem Statement & Context

College placement offices face massive administrative friction during annual recruitment seasons:
- **Eligibility Filter Complexity**: Manually filtering thousands of students across CGPA thresholds, backlogs, department branches, and placement history is error-prone and time-consuming.
- **Communication Breakdown**: Students miss interview notifications, drive schedules, and offer letter submission deadlines when relying on WhatsApp groups and notice boards.
- **Data Inconsistency**: Disorganized student resume updates and lack of automated ATS scoring make screening slow and inconsistent.

---

## 2. 🔍 Existing Solutions & Critical Gaps

| Traditional Placement Office | CampusConnect Platform |
| :--- | :--- |
| Manual Excel spreadsheets with student rows | Dynamic multi-criteria eligibility filtering (`POST /api/jobs/*`, TPO approval queues) |
| WhatsApp announcements with frequent message burial | Real-time Socket.IO `notification` pushes & transactional OTP/alert emails (Resend / SendGrid / SMTP) |
| Disconnected resumes stored across personal Google Drives | Centralized Cloudinary CDN storage (with `/uploads` fallback) + Gemini ATS resume scoring |

---

## 3. 💡 Proposed Solution & Architectural Innovation

CampusConnect provides a **Unified Placement Management System**:
- **Automated Eligibility & ATS Engine**: Placement officers configure job criteria and review pending drives, while `/api/ats/scan` extracts PDF/DOCX resumes (`pdf-parse` & `mammoth`) and scores ATS readiness using `@google/generative-ai`.
- **Granular 4-Role RBAC Portals**: Dedicated, isolated workspaces for `admin`, `tpo` (Training & Placement Officer), `hr` (Corporate Recruiter), and `student` candidates.
- **Drive Lifecycle & Socket.IO Tracker**: Tracks recruitment stages from applications to scheduled interviews and formal offers with real-time Socket.IO notification streams (`server/socket.ts`).
- **Dual-Factor Auth & Google SSO**: Combines `httpOnly` JWT session cookies (7-day expiry), Google OAuth 2.0 ID-token verification (`oauth2.googleapis.com/tokeninfo`), email 2FA OTP verification, Same-Origin CSRF guards, and Express rate limiting.

---

## 4. ⚙️ Technical Approach & System Architecture

```mermaid
flowchart TD
    Admin["System Admin"] --> AdminPortal["Admin Governance & Audit Logs Portal"]
    Officer["TPO Officer"] --> TpoPortal["TPO Approval & Cohort Portal"]
    Recruiter["Corporate HR"] --> HrPortal["HR Drive & Applicant Manager"]
    Student["Student Candidate"] --> StudentPortal["Student Portal & ATS Scanner"]

    AdminPortal --> API["Express.js REST + Socket.IO Gateway"]
    TpoPortal --> API
    HrPortal --> API
    StudentPortal --> API

    API --> Auth["JWT Cookie + CSRF Guard + 2FA OTP / Google OAuth"]
    Auth --> Services["Placement Routes, ATS Gemini Engine & Notification Push"]
    Services --> DB[("Supabase PostgreSQL — 19 Tables")]
    Services --> Media["Cloudinary CDN / Local Uploads"]
```

### 📐 High-Level Architectural Flowchart:

1. **Auth, OAuth & Security Middleware (`server/routes/auth.ts`, `server/utils/sendOtp.ts`)**: Issues signed `httpOnly` JWT cookies (`7d`), validates Google OAuth tokens against `oauth2.googleapis.com/tokeninfo`, dispatches email OTPs via Resend/SendGrid/Nodemailer SMTP, and protects mutations with Same-Origin checks, `helmet`, and `express-rate-limit`.
2. **Gemini ATS & Document Pipeline (`api/ats/*`, `api/documents/*`)**: Accepts uploaded PDF/DOCX resumes via `multer`, extracts raw text with `pdf-parse` and `mammoth`, stores validated media via Cloudinary (`cloudinary` v2 with local `/uploads` fallback), and evaluates ATS fit with Google Gemini (`@google/generative-ai`).
3. **Real-Time Recruitment Telemetry (`server/socket.ts`, `server/lib/postgresql.ts`)**: Authenticates Socket.IO handshakes via JWT, pushes live interview and offer `notification` events, and persists 19 normalized tables in Supabase PostgreSQL (`SUPABASE_SCHEMA.sql`).

---

## 5. 📈 Quantifiable Impact & Measurable Benefits

- **Streamlined Drive Approval & Shortlisting**: Replaces ad-hoc spreadsheets with structured TPO job moderation (`tpo/jobs/pending`) and recruiter applicant pipelines (`hr/jobs/:id/applicants`).
- **Automated Resume Quality Feedback**: Gives student candidates direct ATS compatibility analysis inside `/api/ats/my-score` prior to placement drives.
- **Instant Candidate & Coordinator Alerts**: Delivers interview, offer, and approval updates live over authenticated Socket.IO connections alongside transactional email alerts.

---

## 6. 🚀 Feasibility, Operational Viability & Scalability

- **Tech Stack**: Built on React 19, Vite 6, React Query (`@tanstack/react-query`), Tailwind CSS v4, Express 4, Socket.IO 4.8, and Supabase PostgreSQL (`render.yaml` & `run.bat` ready).
- **Security**: Passwords hashed with `bcryptjs`, `httpOnly` JWT cookies, in-memory `node-cache`, parameterized Supabase queries, and HTTP security headers via `helmet`.

---

## Author & Engineering Credentials
<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🔍 <b>FINDORA AI</b> — 6-Signal Campus Lost &amp; Found Intelligence Network &amp; Telegram Bot &nbsp;<a href="https://github.com/Tharun4743/findora-ai"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://findoravsbec.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🧠 <b>TK-Vault (AURA)</b> — Sovereign Document Intelligence &amp; Air-Gapped Local RAG Engine &nbsp;<a href="https://github.com/Tharun4743/TK-Vault"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a><br/>
        • 🛡️ <b>SecureMailScope</b> — AI-Assisted Cryptographic Email Security Posture Engine &amp; MV3 Extension &nbsp;<a href="https://github.com/Tharun4743/SecureMailScope"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>
      </p>
      <p>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>
