
Welcome to the **fix-and-ride-backend** project wiki.

This document explains how to **build, deploy, and run the Spring Boot backend as a `systemd` service** on a **Debian-based Linux distribution** (Debian / Ubuntu / Raspberry Pi OS).

---

## 📌 Prerequisites

Ensure the following are installed on your system:

- Java 21 (OpenJDK)
- Maven 3.9.12
- Git
- systemd-based Linux OS

Verify:
```bash
java -version
mvn -version
git -v
```

---

## 🚀 Running Spring Boot as a systemd Service

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/nazmos-sakib/fix-and-ride-backend.git
```

### 2️⃣ Navigate to the Project Directory
```bash
cd fix-and-ride-backend
```

---

### 3️⃣ Build the Spring Boot JAR (one-time)
```bash
mvn clean package
```

Assumed output JAR:
`target/fix-and-ride-0.0.1-SNAPSHOT.jar`

---

### 4️⃣ Move the JAR to a Production Location (Best Practice)

```bash
sudo mkdir -p /opt/fix-backend-systemd

sudo mkdir -p /opt/fix-backend-systemd/database
```
```bash
sudo cp target/fix-and-ride-0.0.1-SNAPSHOT.jar /opt/fix-backend-systemd/fix-app.jar
```
```bash
sudo chown -R $USER:$USER /opt/fix-backend-systemd
```
---

## ⚙️ systemd Service Configuration

### 5️⃣ Create the systemd Service File
```bash
sudo nano /etc/systemd/system/fix-backend.service
```

Paste the following configuration:

```ini
[Unit]
Description=fix and ride - Spring Boot Application
After=network.target

[Service]
Type=simple
User=YOUR_LINUX_USER
WorkingDirectory=/opt/fix-backend-systemd
ExecStart=/usr/bin/java -jar /opt/fix-backend-systemd/fix-app.jar
SuccessExitStatus=143
Restart=always
RestartSec=5

StandardOutput=append:/var/log/fix-backend-service-output.log
StandardError=append:/var/log/fix-backend-service-error.log

[Install]
WantedBy=multi-user.target
```

🔧 Important: Replace `User=YOUR_LINUX_USER`    
to find out current user type:
```bash
whoami
```

---

## 🔄 systemd Commands
- Reload systemd.  
```bash
sudo systemctl daemon-reexec
```   
```bash   
sudo systemctl daemon-reload
``` 
- Start the service
```bash 
sudo systemctl start fix-backend
```
- Enable auto-start on boot
```bash 
sudo systemctl enable fix-backend
```   
- Verify status  
```bash 
systemctl status fix-backend
systemctl show -p MainPID --value fix-backend
```

---

## 📄 Logs

```bash
tail -f /var/log/fix-backend-service-output.log
journalctl -u fix-backend -f
```

---

## 🛑 Service Management

```bash
sudo systemctl stop fix-backend
sudo systemctl restart fix-backend
```

---

## 💥 Updating Deployment

```bash
sudo systemctl stop fix-backend
sudo cp target/f-0.0.1-SNAPSHOT.jar /opt/fix-backend-systemd/fix-app.jar
sudo systemctl start fix-backend
```
