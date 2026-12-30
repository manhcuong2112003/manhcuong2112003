<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Hi%2C+I'm+Manh+Cuong+%F0%9F%91%8B;Full-stack+%26+Cloud+Developer;Building+Web+Apps%2C+Workers+%26+Automation" alt="Typing SVG" />

</div>

---

### 🧑‍💻 About Me

- 🔭 Đang phát triển các ứng dụng web, hệ thống quản lý và công cụ tự động hóa trên nền tảng cloud.
- 🌱 Công nghệ sử dụng chính: **TypeScript, JavaScript, Python, Java, Cloudflare Workers, Docker**.
- ⚡ Quan tâm đến kiến trúc hệ thống, tối ưu quy trình triển khai và kiểm thử tự động (E2E).

---

### 🛠️ Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,py,java,cloudflare,docker,mysql,git,github" alt="Tech Stack Icons" />
</p>

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

---

### 🚀 Featured Projects

| Project | Description | Tech |
| :--- | :--- | :--- |
| **SDRK** *(Private)* | Hệ thống Portal CDN, DoH Sinkhole, AI Filter Proxy/Bot & Photobooth 2K Server | `Cloudflare Workers/Pages` `FastAPI` `Docker` |
| [**warehouse_manager**](https://github.com/manhcuong2112003/warehouse_manager) | Hệ thống quản lý kho (WMS), hỗ trợ QR code và báo cáo tồn nguyên liệu | `NestJS` `Fastify` `PostgreSQL 17` `Redis` `Docker` |
| [**Homestay**](https://github.com/manhcuong2112003/Homestay) | Ứng dụng đặt phòng Homestay kiến trúc 5 tầng kèm kiểm thử tự động Selenium E2E | `Java 17` `Spring Boot` `MySQL 8` `Python` |
| [**server-vincent-oci-oracle**](https://github.com/manhcuong2112003/server-vincent-oci-oracle) | Hệ thống tự động săn & bảo mật VPS Oracle Cloud qua Telegram & Cron | `Python` `Cloudflare Workers` `GitHub Actions` |
| [**raycing-2d**](https://github.com/manhcuong2112003/raycing-2d) | Dự án game đua xe 2D | `Python` |

---

### 🏗️ System Component Diagrams

#### 1. SDRK — Edge, Proxy & Photobooth 2K Architecture *(Private)*
```mermaid
flowchart LR
    Client["Mobile / Web Client"] --> Pages["Cloudflare Pages (Portal & CDN)"]
    Client --> DoH["Pages Function (/dns-query DoH)"]
    Client --> Worker["Cloudflare Workers (AI Filter, Proxy & Bot)"]
    Worker --> Render["Render / VPS (Docker + FastAPI Photobooth 2K)"]
```

#### 2. warehouse_manager (WMS) — Modular Monolith
```mermaid
flowchart LR
    Web["React + Ant Design (LAN HTTPS)"] --> API["NestJS + Fastify (/api/v1)"]
    API --> PG["PostgreSQL 17 (Docker)"]
    API --> Redis["Redis Cache / Test"]
```

#### 3. Homestay — 5-Layer Spring Boot Architecture
```mermaid
flowchart LR
    UI["Web UI & Selenium E2E"] --> Ctrl["Controller Layer"]
    Ctrl --> Svc["Service Layer"]
    Svc --> Repo["Repository Layer"]
    Repo --> MySQL["MySQL 8.0"]
```

#### 4. server-vincent-oci-oracle — Cloud Automation
```mermaid
flowchart LR
    TG["Telegram Bot"] --> CF["Cloudflare Worker + KV (Webhook & Cron)"]
    CF --> GHA["GitHub Actions (github_runner.py)"]
    GHA --> OCI["Oracle Cloud API (LaunchInstance + UFW/Fail2ban)"]
```

---

### 📊 GitHub Activity

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=manhcuong2112003&theme=tokyonight" alt="Profile Details" height="180" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=manhcuong2112003&theme=tokyonight" alt="Repos per Language" height="180" />
</div>
