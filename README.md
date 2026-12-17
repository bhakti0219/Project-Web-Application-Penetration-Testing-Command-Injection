# Project-Web-Application-Penetration-Testing-Command-Injection

## 1. Project overview
Project title: Web Application Penetration Testing – Command Injection Using DVWA

### Objective : 
Identify and understand how an attacker could execute unauthorized operating-system commands through an insecure web application.

#### Tools required
| Tool | Purpose |
|---|---|
| Kali Linux | Testing Environent |
| DVWA | Vulnerable web application |
| Apache | Web server |
| MySQL/MariaDB | Database |
| Burp Suit | Intercept HTTP request |
| Firefox | Access DVWA |

## 2. Project architecture

#### - Kali Linux

Penetration testing machine

#### - Burp Suite / Firefox

HTTP request and response testing

#### - DVWA Web Application

Command Injection vulnerability lab

#### - Local Linux Environment

Controlled command execution

## 3. Install and configure DVWA
The recommended method is Docker because it installs DVWA and its database together.

### Step 1: Open Kali Linux terminal.

#### Update packages:
sudo apt update

### Step 2: Install Git and Docker.
sudo apt install git docker.io docker-compose-v2 -y

### Step 3: Start Docker.
sudo systemctl enable --now docker

Check Docker:
docker --version
docker compose version

### Step 4: Download DVWA.
git clone https://github.com/digininja/DVWA.git

### Step 5: Open the DVWA directory.
cd DVWA

### Step 6: Start DVWA.
sudo docker compose up -d

Wait for the containers to start.

Check:
sudo docker compose ps

### Step 7: Open Firefox.

Enter:
http://localhost:4280

You should see the DVWA login page.
