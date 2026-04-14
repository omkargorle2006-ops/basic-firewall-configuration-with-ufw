# basic-firewall-configuration-with-ufw
Basic firewall configuration with **UFW**: *UFW is a simple command-line tool used to quickly set up and manage firewall rules on Linux systems to allow or block network traffic.*
Here’s a clean and simple **README file** for **Basic Firewall Configuration with UFW** 

---

#  Basic Firewall Configuration with UFW

##  Introduction

**UFW (Uncomplicated Firewall)** is a user-friendly tool used to manage firewall rules in Linux systems. It simplifies the process of controlling incoming and outgoing network traffic.

---

##  Prerequisites

* Linux system (Ubuntu/Debian recommended)
* Root or sudo privileges
* UFW installed (comes pre-installed in Ubuntu)

---

##  Installation
sudo apt update

# Install UFW:
 sudo apt install -y ufw

# Basic Commands
 sudo ufw allow ssh
 sudo ufw deny http
 sudo ufw enable

# Check Detailed Status
 sudo ufw status verbose

# Important Notes
 Always allow SSH before enabling UFW to avoid getting locked out.
 Use firewall rules responsibly.
 Do not block essential services.

# Conclusion
 This project provides a basic understanding of configuring a firewall using UFW. It is useful for beginners in cybersecurity and system administration.
