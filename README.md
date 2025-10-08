---

# template-deanery

This repository hosts the **Journey Of Life** Deanery website template—built on Bitrix24 CRM Sites & Stores—to accelerate deployment of GDPR-compliant, multilingual deanery sites with event management, resource sharing, clergy profiles, and donation workflows.

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Features](#features)  
3. [Architecture & Tech Stack](#architecture--tech-stack)  
4. [Getting Started](#getting-started)  
   - [Prerequisites](#prerequisites)  
   - [Installation](#installation)  
   - [Configuration](#configuration)  
   - [Local Development](#local-development)  
5. [Directory Structure](#directory-structure)  
6. [Deployment](#deployment)  
7. [Contributing](#contributing)  
8. [Security & Compliance](#security--compliance)  
9. [License](#license)  
10. [Contact & Support](#contact--support)  

---

## Project Overview

The **gyvenimo-kelias-template-deanery** repository provides a turnkey website template tailored for deaneries. It includes global layouts, shared components, and a tenant-onboarding dashboard within Bitrix24. Key use cases include managing deanery-level events, sharing resources among parishes, profiling clergy, and facilitating donations in Lithuanian, English, and Russian.

---

## Features

- **Key Pages**  
  - Home with hero message and CTA  
  - Deanery Overview & Mission  
  - Resource Library & Downloads  
  - Events & Schedule with registration  
  - Clergy Profiles & Bios  
  - Parish Directory & Navigation  
  - Secure Donation Flow via Bitrix24  
  - Blog / News Feed  
  - FAQ & Help Center  
  - Contact & Location (Google Maps)  

- **Core Modules**  
  - Donation / Online Giving  
  - Event Calendar / Ticketing  
  - Blog / News Integration  
  - Image Gallery & Media  
  - Staff / Leadership Profiles  
  - Social Media Integration  
  - Testimonials & Reviews  
  - FAQ / Support Articles  

- **Design & Branding**  
  - Colors: Deep Blue (#1A237E), Gold (#FFD700), White (#FFFFFF)  
  - Typography: Montserrat (headings), Roboto (body)  
  - SVG iconography with warm-tone photography  

---

## Architecture & Tech Stack

| Layer                  | Technology                                    |
|------------------------|-----------------------------------------------|
| Frontend               | Bitrix24 Site Builder, Semantic HTML5, SASS   |
| Shared Components      | SASS variables, SVG icon library              |
| CMS                    | 1C-Bitrix Multi-Site                          |
| CRM & E-Commerce       | Bitrix24 CRM Online Store Enterprise          |
| Middleware (optional)  | Django REST Framework, API Gateway            |
| Database               | PostgreSQL (structured), MongoDB (analytics)  |
| CI/CD                  | GitHub Actions, Docker                        |
| Hosting                | Linux Home Server / Google Cloud (hybrid)     |
| Containerization       | Kubernetes (optional scaling)                 |

---

## Getting Started

### Prerequisites

- Git 2.20+  
- Node.js 14+ & npm or Yarn  
- Access to Bitrix24 Sites & CRM modules  
- Docker (optional for local containers)  

### Installation

```bash
git clone https://github.com/gyvenimo-kelias/gyvenimo-kelias-template-deanery.git
cd gyvenimo-kelias-template-deanery
npm install          # or yarn install
```

### Configuration

1. Copy `.env.example` to `.env`  
2. Populate environment variables:
   ```
   BITRIX24_WEBHOOK_URL=
   TEMPLATE_ID=DEANERY
   DEFAULT_LANGUAGE=lt
   ```
3. Import the template ZIP via Bitrix24 admin and map pages.

### Local Development

```bash
npm run dev
```

Preview at `http://localhost:3000`. Customize SASS in `src/styles/variables.scss`.

---

## Directory Structure

```
/
├── .github/                  # CI/CD workflows
├── src/
│   ├── pages/                # Templates (home, events, resources...)
│   ├── components/           # Shared UI components
│   ├── styles/               # SASS partials, variables, mixins
│   └── assets/               # Images, SVG icons
├── .env.example
├── package.json
└── docker-compose.yml        # Optional local containers
```

---

## Deployment

1. Build production assets:
   ```bash
   npm run build
   ```
2. Package as a Bitrix24-compatible ZIP file.  
3. Import via Bitrix24 Sites → Templates → Import.  
4. Assign to deanery tenant subdomain.

---

## Contributing

1. Fork this repository  
2. Create a feature branch:
   ```bash
   git checkout -b feature/XYZ
   ```
3. Commit changes with clear messages  
4. Push branch and open a Pull Request  
5. Ensure all CI checks pass  

Refer to [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

---

## Security & Compliance

- GDPR-compliant data handling and privacy notices  
- Cookie banner & Privacy Policy via Bitrix24 modules  
- Role-based access control enforced in frontend and backend  
- Regular dependency vulnerability scans

---

## License

This template is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

## Contact & Support

For assistance or questions:

- **Lead Architect:** Gintaras Kazlauskas  
- **Email:** gintaras.kazlauskas@gyvenimo-kelias.lt  
- **GitHub Issues:** https://github.com/gyvenimo-kelias/gyvenimo-kelias-template-deanery/issues
