# SonarQube High Availability (HA) Setup with Docker & Nginx

This setup provides a **Highly Available SonarQube environment** using:
- 2 SonarQube containers (`sonarqube1`, `sonarqube2`)
- 1 PostgreSQL container (shared DB)
- 1 Nginx container (acting as load balancer)

---

## Setup Overview
- **Postgres** runs as the database backend.
- **SonarQube nodes** (`sonarqube1`, `sonarqube2`) connect to the same DB.
- **Nginx** load balances traffic between the two SonarQube nodes on port `9000`.

Access SonarQube via:
```
http://43.205.94.198:9000
```
(Default login: `admin / admin`)

---

## Verification Steps

### 1. Check Running Containers
```bash
docker ps
```
 Output:
- `nginx` running on port `9000`
- `sonarqube1` and `sonarqube2` running internally
- `postgres` running on port `5432`

<img width="1860" height="147" alt="Screenshot 2025-09-09 230406" src="https://github.com/user-attachments/assets/95240d2a-2588-4019-8c57-7153c9492f88" />

<img width="1319" height="133" alt="Screenshot 2025-09-09 230558" src="https://github.com/user-attachments/assets/237cf9a1-e85e-4cfb-9a17-67674ade30f0" />

### 2. Verify SonarQube Web Access
Open in browser:
```
http://43.205.94.198:9000
```
- We can see the SonarQube login page.
  <img width="1919" height="466" alt="Screenshot 2025-09-09 230420" src="https://github.com/user-attachments/assets/01bafcfc-a500-4071-ab38-b6a1eae91b2b" />


### 4. Failover Test
Stop one SonarQube instance:
```bash
docker stop sonarqube2
```
<img width="1833" height="181" alt="Screenshot 2025-09-09 231149" src="https://github.com/user-attachments/assets/eabe8370-2d29-42e3-8619-fddc0e5bcbd3" />

Now reload Sonarqube test page:

<img width="1863" height="477" alt="Screenshot 2025-09-09 231012" src="https://github.com/user-attachments/assets/6402279a-6ac7-47d6-9dc3-8559a4c7f415" />

SonarQube still work (served by `sonarqube1`).

Restart the node:
```bash
docker start sonarqube2
```

## High Availability Confirmed!
- Nginx successfully balances traffic.
- SonarQube stays available if one node goes down.
- PostgreSQL remains the single source of truth.

---

