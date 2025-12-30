
---

# THREE-TIER WEB APPLICATION SETUP

(**Web Server + App Server + Database Server**)

---

## 🧱 ARCHITECTURE OVERVIEW

```
+--------------------+         +--------------------+         +--------------------+
|    Web Server      |  --->   |    App Server      |  --->   |    DB Server       |
|  (Flask Frontend)  |         | (Flask + SQLAlchemy|         |    (MySQL DB)      |
|  Port: 5000        |         |  + JWT Auth)5001   |         |  Port: 3306        |
+--------------------+         +--------------------+         +--------------------+
```

---

# 🌐 WEB SERVER – FRONTEND APPLICATION (WINDOWS VM)

### Role

* Hosts **Flask Web UI**
* Forwards requests to **App Server**
* Publicly accessible

---

## STEP 1: CREATE VM

* OS: **Windows**
* Public IP: ✅ Yes
* Note Public & Private IP

---

## STEP 2: INSTALL PYTHON 3.9

Download:

```
https://www.python.org/downloads/release/python-390/
```

* ✔ Add Python to PATH
* ✔ Install

Verify:

```powershell
python --version
```

---

## STEP 3: COPY WEB SERVER FILES

Path example:

```
D:\web_server
```

---

## STEP 4: CREATE & ACTIVATE VENV

```powershell
cd D:\web_server
python -m venv venv
venv\Scripts\activate
```

---

## STEP 5: INSTALL DEPENDENCIES

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## STEP 6: RUN WEB APP

```powershell
python app.py
```

Local:

```
http://127.0.0.1:5000
```

---

## STEP 7: ALLOW & RUN PUBLIC

```powershell
netsh advfirewall firewall add rule name="Flask5000" dir=in action=allow protocol=TCP localport=5000
python app.py --host=0.0.0.0 --port=5000
```

Access:

```
http://<WEB_PUBLIC_IP>:5000
```

---

# ⚙️ APP SERVER – BACKEND APPLICATION (WINDOWS VM)

### Role

* Flask **REST APIs**
* Business logic
* Connects to MySQL DB

---

## STEP 1: CREATE VM

* OS: Windows
* Public IP: ❌ No
* Same VNet as Web & DB

---

## STEP 2: INSTALL PYTHON 3.9

(Repeat same Python steps)

---

## STEP 3: COPY APP SERVER FILES

```
D:\app_server
```

---

## STEP 4: CREATE & ACTIVATE VENV

```powershell
cd D:\app_server
python -m venv venv
venv\Scripts\activate
```

---

## STEP 5: INSTALL DEPENDENCIES

```powershell
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

---

## STEP 6: SET DATABASE ENV VARIABLES

```powershell
$env:DATABASE_URL="mysql+pymysql://appuser:StrongPassword123!@<DB_PRIVATE_IP>:3306/three_tier_db"
$env:SECRET_KEY="change-this-secret"
```

---

## STEP 7: CREATE TABLES (MYSQL)

```powershell
python - <<'PY'
from app import app
from models import db
with app.app_context():
    db.create_all()
    print("Tables created")
PY
```

---

## STEP 8: RUN APP SERVER

```powershell
python -u app.py --host=0.0.0.0 --port=5001
```

---

## STEP 9: ALLOW ACCESS FROM WEB VM ONLY

```powershell
New-NetFirewallRule `
-DisplayName "Allow_App_From_Web" `
-Direction Inbound `
-Action Allow `
-Protocol TCP `
-LocalPort 5001 `
-RemoteAddress <WEB_PRIVATE_IP>
```

---

# 🗄️ DB SERVER – DATABASE (WINDOWS VM)

### Role

* Stores application data
* MySQL only
* No Flask / Python app

---

## STEP 1: CREATE VM

* OS: Windows
* Public IP: ❌ No
* Same VNet

---

## STEP 2: INSTALL MYSQL

Download:

```
https://dev.mysql.com/downloads/installer/
```

* Choose **Server Only**
* Set root password

---

## STEP 3: LOGIN & CREATE DB

```powershell
mysql -u root -p
```

```sql
CREATE DATABASE three_tier_db;
CREATE USER 'appuser'@'%' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON three_tier_db.* TO 'appuser'@'%';
FLUSH PRIVILEGES;
EXIT;
```

---

## STEP 4: ALLOW MYSQL FROM APP SERVER ONLY

```powershell
New-NetFirewallRule `
-DisplayName "Allow_MySQL_From_App" `
-Direction Inbound `
-Action Allow `
-Protocol TCP `
-LocalPort 3306 `
-RemoteAddress <APP_PRIVATE_IP>
```

---

# 🔍 VERIFICATION CHECKS

### Web → App

```powershell
curl http://<APP_PRIVATE_IP>:5001/api/health
```

### App → DB

```powershell
mysql -h <DB_PRIVATE_IP> -u appuser -p three_tier_db
```
RESULT SCREENSHOT
---
<img width="2003" height="1426" alt="application registration Pages-success " src="https://github.com/user-attachments/assets/6f866432-cc93-4f48-8716-a4e5da14974e" />
<img width="2164" height="1291" alt="application -login sucess" src="https://github.com/user-attachments/assets/b87ebfdc-8980-4b7a-b30c-3c2a005bec7a" />




