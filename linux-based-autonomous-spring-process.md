Welcome to the fix-and-ride-backend wiki!

🚀 Spring Boot as a systemd Service (Debian / Ubuntu)

1️⃣ Build your Spring Boot JAR (once)
> `mvn clean package`

Assume the jar is: `target/fix-0.0.1-SNAPSHOT.jar`


2️⃣ Choose a proper location (best practice)

Move the jar to /opt (common for custom apps):

> `sudo mkdir -p /opt/fix-backend-systemd  `     
> `sudo cp target/myapp-0.0.1-SNAPSHOT.jar /opt/fix-backend-systemd/fix-app.jar `    
> `sudo chown -R $USER:$USER /opt/fix-backend-systemd   `


3️⃣ Create the systemd service file.       
> `sudo nano /etc/systemd/system/fix-backend.service`


Paste this exact configuration

```
[Unit]
Description=fix and ride - Spring Boot Application
After=network.target

[Service]
Type=simple
User=pi1
WorkingDirectory=/opt/fix-backend-systemd
ExecStart=/usr/lib/jvm/java-21-openjdk-arm64/bin/java -jar /opt/fix-backend-systemd/fix-app.jar
SuccessExitStatus=143
Restart=always
RestartSec=5

# Logging
StandardOutput=append:/var/log/fix-backend-service-output.log
StandardError=append:/var/log/fix-backend-service-error.log

[Install]
WantedBy=multi-user.target
```

🔧 Important:
Replace:

> `User=YOUR_LINUX_USER`

to find out current user type:

> `whoami`

4️⃣ Reload systemd.  
> `sudo systemctl daemon-reexec`     
> `sudo systemctl daemon-reload`


5️⃣ Start the service
> `sudo systemctl start fix-backend`

6️⃣ Enable auto-start on boot
> `sudo systemctl enable fix-backend`

7️⃣ Verify status
> `systemctl status fix-backend`

📄 View logs (real-time)     
> `tail -f /var/log/fix-backend-service-output.log`

Or using journald:   
> `journalctl -u fix-backend -f`

🛑 Stop / Restart       
> `sudo systemctl stop fix-backend`     
> `sudo systemctl restart fix-backend`    

💥 Update deployment (zero headache)   
> `sudo systemctl stop fix-backend`      
> `sudo cp target/fix-backend-0.0.1-SNAPSHOT.jar /opt/fix-backend-systemd/app.jar`    
> `sudo systemctl start myapp`