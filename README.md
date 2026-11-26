<div align="center">

# Gestión Urbana — Municipal Issue Reporting Portal

**Civic-tech web portal for reporting, tracking, and resolving urban infrastructure issues**, containerized with **PHP 8.3**, **MariaDB 11.4**, **Docker Compose**, and **Traefik** (automatic Let's Encrypt HTTPS).

[![Live Preview](https://img.shields.io/badge/Live_Preview-GitHub_Pages-38B2AC?style=for-the-badge&logo=github&logoColor=white)](https://fizsmx.github.io/gestion-urbana/)
[![PHP 8.3](https://img.shields.io/badge/PHP_8.3-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MariaDB](https://img.shields.io/badge/MariaDB_11.4-003545?style=for-the-badge&logo=mariadb&logoColor=white)](https://mariadb.org/)
[![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)](https://traefik.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-38B2AC?style=for-the-badge)](./LICENSE)

</div>

---

## Deployment Architecture

```mermaid
flowchart LR
  User["Citizens & Municipal Admins (HTTPS)"] --> Traefik["Traefik Reverse Proxy (Let's Encrypt TLS)"]
  Traefik --> Web["PHP 8.3 + Apache Container"]
  Web -->|"SQL (utf8mb4)"| DB["MariaDB 11.4 Container (init.sql + Healthcheck)"]
  Web --> Uploads["Persistent Evidence Uploads Volume"]
```

---

## Key Features

- **Citizen Issue Submission** — Submit urban reports (street lighting, roads, waste, public spaces) with validated image evidence uploads and unique tracking codes.
- **Report Tracking** — Citizens can query report status and official municipal responses directly from the portal.
- **Role-Based Admin Panel** — Authenticated administrative sessions for reviewing reports, updating resolution statuses, and uploading resolution evidence.
- **Production-Ready Container Stack** — Preconfigured `docker-compose.yml` with automated schema initialization (`init.sql`), MariaDB healthchecks, UTF-8 (`utf8mb4`), PHP upload/memory tuning, and Traefik TLS labels.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Backend** | PHP 8.3 (Apache), MySQLi / PDO |
| **Database** | MariaDB 11.4 (`utf8mb4_unicode_ci`, initialized via `init.sql`) |
| **Frontend** | Responsive HTML5 & CSS3 |
| **Infrastructure** | Docker Compose, Traefik Reverse Proxy + Let's Encrypt TLS |

---

## Running Locally with Docker

```bash
# 1. Clone the repository
git clone https://github.com/fizsmx/gestion-urbana.git
cd gestion-urbana

# 2. Configure database credentials
cp .env.example .env

# 3. Start the containers (auto-imports init.sql)
docker compose up -d
```

> **Note:** A static frontend preview is hosted on [GitHub Pages](https://fizsmx.github.io/gestion-urbana/), while full backend persistence and admin workflows run via the PHP + MariaDB Docker stack.

---

## License

Released under the [MIT License](./LICENSE).

<div align="center">
  Built by <a href="https://github.com/fizsmx"><strong>Fisbert Chavez (@fizsmx)</strong></a>
</div>
