<div align="center">

# Gestión Urbana — Municipal Issue Reporting Portal

**Civic-tech web portal for reporting, tracking, and resolving urban infrastructure issues**, containerized with **PHP 8.3**, **MariaDB 11.4**, **Docker Compose**, and **Traefik** (automatic Let's Encrypt HTTPS).

[![Live Preview](https://img.shields.io/badge/Live_Preview-GitHub_Pages-38B2AC?style=for-the-badge&logo=github&logoColor=white)](https://fizsmx.github.io/gestion-urbana/)
[![PHP 8.3](https://img.shields.io/badge/PHP_8.3-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MariaDB](https://img.shields.io/badge/MariaDB_11.4-003545?style=for-the-badge&logo=mariadb&logoColor=white)](https://mariadb.org/)
[![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)](https://traefik.io/)

</div>

---

## Key Features

- **Citizen Issue Submission** — Submit urban reports (street lighting, roads, waste, public spaces) with validated image evidence uploads.
- **Report Tracking** — Citizens can look up report status and official municipal responses directly from the portal.
- **Role-Based Admin Panel** — Authenticated administrative session handling for reviewing reports, updating statuses, and uploading resolution evidence.
- **Production-Ready Container Stack** — Preconfigured `docker-compose.yml` with MariaDB healthchecks, UTF-8 (`utf8mb4`) configuration, PHP upload/memory tuning, and Traefik reverse proxy TLS labels.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Backend** | PHP 8.3 (Apache), MySQLi / PDO |
| **Database** | MariaDB 11.4 (`utf8mb4_unicode_ci`) |
| **Frontend** | Responsive HTML5 & CSS3 |
| **Infrastructure** | Docker Compose, Traefik Reverse Proxy + Let's Encrypt TLS |

---

## Running Locally with Docker

```bash
# 1. Clone the repository
git clone https://github.com/fizsmx/gestion-urbana.git
cd gestion-urbana

# 2. Define database credentials in a .env file
# DB_PASSWORD=your_secure_password
# DB_ROOT_PASSWORD=your_root_password

# 3. Start the containers
docker compose up -d
```

> **Note:** A static frontend preview is hosted on [GitHub Pages](https://fizsmx.github.io/gestion-urbana/), while full backend functionality (database persistence and admin workflows) runs via the PHP + MariaDB Docker stack.

---

<div align="center">
  Built by <a href="https://github.com/fizsmx"><strong>Fisbert Chavez (@fizsmx)</strong></a>
</div>
