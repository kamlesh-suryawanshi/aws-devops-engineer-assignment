# AWS DevOps Engineer Intern Assignment

## Project Overview

This project demonstrates the deployment of a simple HTML website on an AWS EC2 Ubuntu instance using the Nginx web server.

---

## AWS Services Used

- Amazon EC2
- Security Groups

---

## EC2 Setup

1. Launched an Ubuntu EC2 instance.
2. Created a Security Group.
3. Allowed inbound traffic on:
   - SSH (Port 22)
   - HTTP (Port 80)
4. Connected to the instance using SSH.

---

## Linux Commands Used

### Update Packages

```bash
sudo apt update
sudo apt upgrade -y
```

### Install Nginx

```bash
sudo apt install nginx -y
```

### Check Nginx Status

```bash
sudo systemctl status nginx
```

### Restart Nginx

```bash
sudo systemctl restart nginx
```

### Disk Usage

```bash
df -h
```

### Memory Usage

```bash
free -h
```

### Running Processes

```bash
ps aux
```

---

## Website Deployment

The default Nginx web page was replaced with a custom HTML page containing:

- Name
- College
- Branch
- University
- Email
- Current Date

The website was successfully hosted using the EC2 Public IP.

---

## Project Files

- index.html
- README.md

---

## Author

Kamlesh Suryawanshi