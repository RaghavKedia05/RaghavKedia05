<div align="center">

# Hi, I'm Raghav Kedia 👋

<a href="#featured-projects">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2F81F7&center=true&vCenter=true&width=620&lines=Backend+%26+Data+Engineer;I+build+systems+that+stay+correct+under+real+traffic;Open+to+SDE+%2F+Backend+%2F+Data+roles" alt="Backend and data engineer. I build systems that stay correct under real traffic." />
</a>

**B.Tech, Data Science & Engineering @ MIT Manipal (2027)** · 2 internships · PRO Head of a 200+ member AI/DS club

[![Open to work](https://img.shields.io/badge/Open%20to-SDE%20%7C%20Backend%20%7C%20Data%20roles-2ea44f?style=for-the-badge)](#lets-talk)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/raghav-kedia-)
[![Email](https://img.shields.io/badge/Email-Say%20hi-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:raghavkedia2205@gmail.com)

**[⚡ At a glance](#at-a-glance) · [📌 Projects](#featured-projects) · [💼 Experience](#experience) · [🛠️ Tech stack](#tech-stack) · [📫 Contact](#lets-talk)**

</div>

---

## At a glance

<div align="center">

| 💳 **1,000+** | ⚡ **500+/hr** | ⏱️ **3–6 hrs** | 🚀 **63%** | ✅ **148** |
|:---:|:---:|:---:|:---:|:---:|
| students used my payment wallet | peak payments, zero double-spends | of manual work saved daily | faster pages after optimization | automated tests across 2 projects |

</div>

**What I'm good at:** concurrency-safe backends (transactions, locking) · role-based access control · REST APIs · data pipelines and dashboards

<sub>[⬆ Back to top](#hi-im-raghav-kedia-)</sub>

---

## Featured projects

> Click **How it works** under any project for the engineering details.

### 🤝 [ShareCircle](https://github.com/RaghavKedia05/Communtiy-Resourse-Sharing): community lending platform
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-109%20tests-0A9EDC?logo=pytest&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=black)

Neighbours lend and borrow items, from request to approval, handover and return. **No double bookings, even when people click at the same time.**

<details>
<summary><b>How it works</b></summary>

- **Table-driven state machine:** every legal move (and who may make it) lives in one table
- **Optimistic locking:** `UPDATE … WHERE status = ?`, so when two people act at once, exactly one wins
- **One-time 4-digit handover codes** with a 5-attempt lockout
- **63% faster pages** (1.6s → 0.6s) from connection pooling and N+1 query fixes
- **109 tests** running on both SQLite and PostgreSQL

</details>

### 🚗 [Apex Auto](https://github.com/RaghavKedia05/Car-Dealership): car dealership platform
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Tests](https://img.shields.io/badge/tests-39%20%C2%B7%2084.8%25%20coverage-2ea44f)

Showroom, reservations and an admin dashboard. **Describe the car you want in plain English and get ranked matches.**

<details>
<summary><b>How it works</b></summary>

- **Plain-English car finder:** rule-based by default; an optional LLM's output is validated and never becomes SQL
- **No overselling:** atomic stock updates inside transactions, with 24-hour reservations that expire automatically
- **Security:** JWT with logout revocation, Zod validation, Helmet and per-route rate limits
- **CI/CD (GitHub Actions):** tests, Trivy image scan, health check and a p95 load gate before publishing the image

</details>

### 🍔 Fest Food Coupon System: digital food wallet
![Django](https://img.shields.io/badge/Django%20REST-092E20?logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)

Replaced paper coupons at a college fest. **Used by 1,000+ students, with 500+ payments an hour at peak and zero double-spending.**

<details>
<summary><b>How it works</b></summary>

- **Row-level locks** (`select_for_update`) on the QR code and wallet inside one atomic transaction
- **Single-use, expiring QR codes** with frozen cart prices, so a code can't be replayed or charged twice
- **Live balances** pushed to students over WebSockets (Django Channels + Redis)
- **RBAC across 5 roles,** with an audit log of every payment and its before/after balance

</details>

### 🛂 Perm Portal: campus permission & gate verification
![Django](https://img.shields.io/badge/Django%20REST-092E20?logo=django&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)

Security staff scan a student ID and get an **allow/deny decision with a reason in seconds**.

<details>
<summary><b>How it works</b></summary>

- **RBAC across 8 roles,** enforced by the API (the UI only hides buttons)
- **Barcode verification** with manual fallback, including gate windows that cross midnight
- **Two-step approval** for high-impact changes and bulk CSV imports
- **Append-only audit logs,** and Docker images deployed to AWS by GitHub Actions

</details>

### 📊 Data & ML projects

| Project | What it does | Stack |
|---|---|---|
| **Distributed Loan Risk Pipeline** | Containerized 9-service pipeline from data ingestion to a prediction API | Spark, HDFS, FastAPI, Docker |
| **Financial News Signal Pipeline** | FinBERT + LSTM model reaching **72% directional accuracy** vs a 50% baseline | Python, TensorFlow, FinBERT |

<sub>[⬆ Back to top](#hi-im-raghav-kedia-)</sub>

---

## Experience

<details open>
<summary><b>💻 Software Development Intern · Global InfoCloud</b> · <i>May – Jul 2026</i></summary>

- Built a **multi-tenant SaaS HRMS** (CodeIgniter 4, MySQL) that provisions a **separate database for each company**
- Engineered a **15-state recruitment workflow** from requisition to onboarding, enforced on the server
- Enforced **RBAC across 5 roles** with company-scoped queries and transactional multi-table writes

</details>

<details open>
<summary><b>📈 Data Analytics Intern · Avaada Electro</b> · <i>Dec 2025 – Jan 2026</i></summary>

- Consolidated **50,000+ production records** from 5 inconsistent formats into one KPI model
- Built **7 automated Power BI dashboards** for plant leadership
- Cut daily reporting from **1–2 hours (3 people) to a few minutes**

</details>

<sub>[⬆ Back to top](#hi-im-raghav-kedia-)</sub>

---

## Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,java,cpp,js,ts,php&perline=6" alt="Python, Java, C++, JavaScript, TypeScript, PHP" /><br/>
<img src="https://skillicons.dev/icons?i=django,flask,fastapi,nodejs,express,react,nextjs&perline=7" alt="Django, Flask, FastAPI, Node.js, Express, React, Next.js" /><br/>
<img src="https://skillicons.dev/icons?i=postgres,mysql,redis,docker,githubactions,aws,git,linux,tensorflow&perline=9" alt="PostgreSQL, MySQL, Redis, Docker, GitHub Actions, AWS, Git, Linux, TensorFlow" />

<br/><br/>

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)
![Hadoop HDFS](https://img.shields.io/badge/HDFS-66CCFF?logo=apachehadoop&logoColor=black)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter%204-EF4223?logo=codeigniter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927)

</div>

<details>
<summary><b>📈 GitHub stats</b></summary>
<br/>
<div align="center">
<img height="160" src="https://github-readme-stats.vercel.app/api?username=RaghavKedia05&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=RaghavKedia05&layout=compact&hide_border=true" alt="Top languages" />
</div>
</details>

<sub>[⬆ Back to top](#hi-im-raghav-kedia-)</sub>

---

## Let's talk

<div align="center">

**I'm looking for internship and entry-level roles in software, backend or data engineering.**
If my work fits your team, I'd love to hear from you.

[![Email me](https://img.shields.io/badge/Email-raghavkedia2205%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:raghavkedia2205@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-raghav--kedia-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/raghav-kedia-)

</div>
