# AWS EC2 Web Server Deployment Guide

*A quick reference guide tracking your journey from launching an Amazon Linux 2023 instance to serving a live static website.*

---

## 🏗️ 1. Infrastructure Setup

Before diving into commands, you successfully configured an **AWS EC2 Instance**:

* **AMI:** Amazon Linux 2023 (Red Hat/Fedora family).
* **Security Guard:** Configured an SSH Key Pair (`.pem` format) for secure cryptographic login instead of passwords.
* **Firewall (Security Group):** Opened **Inbound Port 80 (HTTP)** from `0.0.0.0/0` (Anywhere) to allow web traffic into the server.

---

## ⌨️ 2. Step-by-Step Command History

### Step 1: Elevate Privileges (Become Root)

```bash
sudo su -
```

**Explanation:**

* `sudo` = Run command as administrator.
* `su` = Switch user.
* `-` = Load the root user's environment.

Verify:

```bash
whoami
```

Expected output:

```text
root
```

---

### Step 2: Update Installed Packages

```bash
dnf update -y
```

**Explanation:**

* `dnf` = Package manager for Amazon Linux 2023.
* `update` = Update installed packages.
* `-y` = Automatically answer "yes".

---

### Step 3: Install Apache HTTP Server (httpd)

```bash
dnf install httpd -y
```

Verify installation:

```bash
httpd -v
```

Example output:

```text
Server version: Apache/2.4.x
```

---

### Step 4: Start Apache Service

```bash
systemctl start httpd
```

Check status:

```bash
systemctl status httpd
```

Expected output:

```text
active (running)
```

---

### Step 5: Enable Apache at Boot

```bash
systemctl enable httpd
```

**Purpose:**

Ensures Apache starts automatically whenever the EC2 instance reboots.

Verify:

```bash
systemctl is-enabled httpd
```

Expected output:

```text
enabled
```

---

### Step 6: Navigate to Apache Web Root

```bash
cd /var/www/html
```

Check current directory:

```bash
pwd
```

Expected output:

```text
/var/www/html
```

---

### Step 7: Create Website Files

Create the main webpage:

```bash
nano index.html
```

Example content:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First AWS Website</title>
</head>
<body>
    <h1>Hello from Amazon EC2!</h1>
    <p>Apache HTTP Server is working successfully.</p>
</body>
</html>
```

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

---

### Step 8: Verify File Contents

```bash
cat index.html
```

**Purpose:**

Displays the contents of the file in the terminal.

---

### Step 9: Test the Website

Open a browser and visit:

```text
http://YOUR_PUBLIC_IP
```

Example:

```text
http://54.123.45.67
```

Expected result:

Your custom webpage appears.

---

## 🔧 3. Useful Apache Commands

### Check Apache Status

```bash
systemctl status httpd
```

---

### Restart Apache

```bash
systemctl restart httpd
```

Use after modifying configuration files.

---

### Stop Apache

```bash
systemctl stop httpd
```

---

### Start Apache

```bash
systemctl start httpd
```

---

### Reload Configuration

```bash
systemctl reload httpd
```

---

## 📁 4. Important Directories

### Website Files

```text
/var/www/html
```

Contains:

```text
index.html
css/
js/
images/
```

---

### Apache Configuration

```text
/etc/httpd/conf/httpd.conf
```

---

### Log Files

Access Log:

```text
/var/log/httpd/access_log
```

Error Log:

```text
/var/log/httpd/error_log
```

View logs:

```bash
tail -f /var/log/httpd/access_log
```

```bash
tail -f /var/log/httpd/error_log
```

---

## 🌐 5. Uploading Website Files

Copy files from local machine to EC2:

```bash
scp -i mykey.pem index.html ec2-user@PUBLIC_IP:/home/ec2-user
```

Move them to Apache web root:

```bash
mv index.html /var/www/html/
```

---

## 🔒 6. Security Group Requirements

To host a website, ensure:

| Type  | Port | Source    |
| ----- | ---- | --------- |
| SSH   | 22   | Your IP   |
| HTTP  | 80   | 0.0.0.0/0 |
| HTTPS | 443  | 0.0.0.0/0 |

---

## 🚀 7. Deployment Workflow Summary

```text
Launch EC2
      ↓
Connect via SSH
      ↓
sudo su -
      ↓
dnf update -y
      ↓
dnf install httpd -y
      ↓
systemctl start httpd
      ↓
systemctl enable httpd
      ↓
cd /var/www/html
      ↓
Create index.html
      ↓
Open Public IP in Browser
      ↓
Website Live
```

---

## 📚 Key Concepts Learned

* AWS EC2
* Amazon Linux 2023
* SSH Authentication
* Security Groups
* Linux Terminal Commands
* Apache HTTP Server (httpd)
* Web Root Directory
* Service Management (`systemctl`)
* Static Website Hosting
* HTTP Protocol

---

## 🎯 Final Result

```sudo nano /var/www/html/index.html
override the block and force Linux to open the editor with full administrator privileges. This ensures you can save (Ctrl + O) and exit (Ctrl + X) without getting the "Permission denied" error.

You successfully:

✅ Launched an EC2 instance
✅ Connected via SSH
✅ Installed Apache HTTP Server
✅ Started and enabled the service
✅ Created a webpage
✅ Served a live website over HTTP
