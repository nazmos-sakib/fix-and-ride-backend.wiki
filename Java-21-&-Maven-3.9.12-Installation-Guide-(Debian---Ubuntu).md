
This document provides a modern, step-by-step guide to installing Java
21 (OpenJDK) and Apache Maven 3.9.11 on Debian-based Linux distributions
such as Ubuntu.

------------------------------------------------------------------------

## 📋 System Requirements

-   Debian-based OS (Ubuntu 20.04+ recommended)
-   sudo privileges
-   Internet access

------------------------------------------------------------------------

## ☕ Step 1: Install Java 21 (OpenJDK)

``` bash
sudo bash -c "apt update && apt install -y openjdk-21-jdk"
```

------------------------------------------------------------------------

## ✅ Step 2: Verify Java Installation

``` bash
java -version
```

Expected output:

    openjdk version "21"

------------------------------------------------------------------------

## ⚙️ Step 3: Configure JAVA_HOME (User-Specific)

``` bash
nano ~/.bashrc
```

Add the following lines at the end:

``` bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export JAVA_HOME=$(dirname $(dirname $(readlink -f $(which java))))
export PATH=$JAVA_HOME/bin:$PATH
```
Save the file (Ctrl+O, Enter, Ctrl+X), then apply the changes by running command: 

``` bash
source ~/.bashrc
```

Verify:

``` bash
echo $JAVA_HOME
```

------------------------------------------------------------------------

## 📦 Step 4: Install Apache Maven 3.9.12

``` bash
wget https://dlcdn.apache.org/maven/maven-3/3.9.12/binaries/apache-maven-3.9.12-bin.tar.gz
```
``` bash
sudo tar xzvf apache-maven-3.9.12-bin.tar.gz -C /opt
``` 
```bash
sudo ln -s /opt/apache-maven-3.9.12 /opt/maven
```

------------------------------------------------------------------------

## 🛠️ Step 5: Configure Maven Environment

``` bash
nano ~/.bashrc
```

Add these lines at the end (if not already there):

``` bash
export MAVEN_HOME=/opt/maven
export PATH=$MAVEN_HOME/bin:$PATH
```
Save the file (Ctrl+O, Enter, Ctrl+X), then apply the changes by running command: 

``` bash
source ~/.bashrc
```

------------------------------------------------------------------------

## 🔍 Step 6: Verify Maven Installation

``` bash
mvn -version
```

Expected: - Apache Maven 3.9.11 - Java 21

------------------------------------------------------------------------

🎉 Installation complete.
