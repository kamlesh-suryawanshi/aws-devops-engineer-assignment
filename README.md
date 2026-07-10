# AWS DevOps Engineer Intern Assignment

## Project Overview

This project demonstrates the deployment of a simple HTML website on an AWS EC2 Ubuntu instance using the Nginx web server. The website was created locally using Visual Studio Code, uploaded to GitHub, and deployed on an AWS EC2 instance.

---

## AWS Services Used

- Amazon EC2 (Ubuntu 26.04 LTS)
- Security Group
- Elastic IP (Bonus)

---

## Project Workflow

1. Launched an Ubuntu EC2 instance.
2. Created and configured a Security Group.
3. Allowed inbound traffic on:
   - SSH (Port 22)
   - HTTP (Port 80)
4. Connected to the EC2 instance using SSH.
5. Updated system packages.
6. Installed and configured the Nginx web server.
7. Created a simple HTML webpage.
8. Created a GitHub repository and uploaded the project files.
9. Cloned the repository on the EC2 instance.
10. Replaced the default Nginx webpage with the custom HTML page.
11. Reloaded Nginx and verified the website using the EC2 Public IP.
12. Attached an Elastic IP to the EC2 instance (Bonus Task).

---

# Screenshots

## 1. SSH Login

Successfully connected to the Ubuntu EC2 instance using SSH.

![SSH Login](screenshots/ssh-login.png)

---

## 2. Security Group Configuration

Inbound rules allowing SSH (22) and HTTP (80).

![Security Group](screenshots/security-group.png)

---

## 3. Nginx Installation

Installing the Nginx web server.

![Nginx Installation](screenshots/nginx-install.png)

---

## 4. Nginx Running Status

Verifying that the Nginx service is active and running.

![Nginx Status](screenshots/nginx-status.png)

---

## 5. Linux Commands

Executed Linux commands to check:

- Disk Usage (`df -h`)
- Memory Usage (`free -h`)
- Running Processes (`ps aux`)

![Linux Commands](screenshots/linux-commands.png)

---

## 6. Default Nginx Welcome Page

The default page displayed after successfully installing Nginx.

![Default Nginx Page](screenshots/default-nginx-page.png)

---

## 7. Custom Website Hosted on AWS EC2

The default Nginx page was replaced with a custom HTML webpage.

![Website](screenshots/website.png)

---

## 8. Bonus - Elastic IP Attached

Successfully attached an Elastic IP address to the EC2 instance.

![Elastic IP](screenshots/elastic-ip.png)

---

# Linux Commands Used

## Update Packages

```bash
sudo apt update
sudo apt upgrade -y
```

## Install Nginx

```bash
sudo apt install nginx -y
```

## Check Nginx Status

```bash
sudo systemctl status nginx
```

## Restart Nginx

```bash
sudo systemctl restart nginx
```

## Reload Nginx

```bash
sudo systemctl reload nginx
```

## Check Disk Usage

```bash
df -h
```

## Check Memory Usage

```bash
free -h
```

## Check Running Processes

```bash
ps aux
```

## Clone GitHub Repository

```bash
git clone https://github.com/kamlesh-suryawanshi/aws-devops-engineer-assignment.git
```

## Deploy Website

```bash
sudo cp ~/aws-devops-engineer-assignment/index.html /var/www/html/index.html
sudo systemctl reload nginx
```

---

# Project Structure

```text
aws-devops-engineer-assignment/
│── index.html
│── README.md
└── screenshots/
    ├── ssh-login.png
    ├── security-group.png
    ├── nginx-install.png
    ├── nginx-status.png
    ├── linux-commands.png
    ├── default-nginx-page.png
    ├── website.png
    └── elastic-ip.png
```

---

# Technologies Used

- AWS EC2
- Ubuntu Linux
- Nginx
- HTML5
- Git
- GitHub
- Visual Studio Code

---

# Author

**Kamlesh Suryawanshi**

Computer Science Engineering

SSBT's College of Engineering & Technology

GitHub: https://github.com/kamlesh-suryawanshi
