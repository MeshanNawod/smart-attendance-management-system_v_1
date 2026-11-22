<div align="center">

# Smart Attendance Management System · v1

The first stage of **Sentinel Swarm**, a multi-modal attendance system for the University of Peradeniya.

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![License: GPL v2+](https://img.shields.io/badge/License-GPL_v2%2B-blue?style=flat-square)

</div>

> **Looking for the system itself?** It lives in **[smart-attendance-management-system_v_3](https://github.com/MeshanNawod/smart-attendance-management-system_v_3)** (complete system) and **[v2](https://github.com/MeshanNawod/smart-attendance-management-system_v_2)**.

## What's here

This repository holds the deployment pipeline used in the first version: a GitHub Actions workflow that copies the site to web hosting over FTP on every push to `main`.

| File | What it does |
|---|---|
| `.github/workflows/deploy.yml` | On push to `main`, checks out the code and syncs it to `public_html/` with [FTP-Deploy-Action](https://github.com/SamKirkland/FTP-Deploy-Action) |

## Using the workflow

Add these repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `FTP_SERVER` | Your host's FTP server address |
| `FTP_USERNAME` | FTP user name |
| `FTP_PASSWORD` | FTP password |

## Author

**Meshan Nawod**, Faculty of Science, University of Peradeniya · [Portfolio](https://meshannawod.github.io/)

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
