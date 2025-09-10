# SonarQube High Availability (HA) Setup with Docker & Nginx

This setup provides a **Highly Available SonarQube environment** using:
- 2 SonarQube containers (`sonarqube1`, `sonarqube2`)
- 1 PostgreSQL container (shared DB)
- 1 Nginx container (acting as load balancer)

---

## ⚙️ Setup Overview
- **Postgres** runs as the database backend.
- **SonarQube nodes** (`sonarqube1`, `sonarqube2`) connect to the same DB.
- **Nginx** load balances traffic between the two SonarQube nodes on port `9000`.

Access SonarQube via:
```
http://<Public-IP>:9000
```
(Default login: `admin / admin`)

---

## 🔎 Verification Steps

### 1. Check Running Containers
```bash
docker ps
```
Expected output:
- `nginx` running on port `9000`
- `sonarqube1` and `sonarqube2` running internally
- `postgres` running on port `5432`

### 2. Verify SonarQube Web Access
Open in browser:
```
http://<Public-IP>:9000
```
- You should see the SonarQube login page.
- Default credentials: `admin / admin`

### 3. Verify Load Balancer (Nginx)
Check Nginx logs:
```bash
docker logs -f nginx
```
Refresh the browser multiple times.  
You should see requests being forwarded alternately to **sonarqube1** and **sonarqube2**.

### 4. Failover Test
Stop one SonarQube instance:
```bash
docker stop sonarqube1
```
Now reload:
```
http://<Public-IP>:9000
```
✅ SonarQube should still work (served by `sonarqube2`).

Restart the node:
```bash
docker start sonarqube1
```

### 5. Check Database Health
Ensure PostgreSQL is healthy and connected:
```bash
docker logs postgres | tail -n 20
```
Look for `database system is ready to accept connections`.

---

## ✅ High Availability Confirmed!
- Nginx successfully balances traffic.
- SonarQube stays available if one node goes down.
- PostgreSQL remains the single source of truth.

---

## 🧹 Cleanup (Optional)
To remove all containers:
```bash
docker-compose down -v
```
