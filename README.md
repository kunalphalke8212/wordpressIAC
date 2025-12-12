# Automated WordPress Deployment with Vagrant

This project provides a fully automated setup for deploying a complete WordPress environment using **Vagrant**, **VirtualBox**, **Ubuntu 22.04 (Jammy)**, **Apache**, **MySQL**, and **PHP**.  
The included `Vagrantfile` provisions a virtual machine, installs all required packages, configures Apache, sets up a WordPress installation, and initializes the database automatically.

---

## 🚀 Features

- Automated VM creation using **Vagrant + VirtualBox**
- Installs and configures:
  - Apache2
  - MySQL Server
  - PHP & required extensions
- Auto-downloads and installs the latest WordPress build
- Auto-creates MySQL database, user, and assigns privileges
- Configures Apache VirtualHost for WordPress
- No manual steps required — *just run `vagrant up`*

---

## 🛠 Requirements

Make sure you have the following installed on your host machine:

| Tool | Version |
|------|---------|
| **Vagrant** | ≥ 2.x |
| **VirtualBox** | ≥ 6.x |
| (Optional) Git | for cloning the repo |

---

## 📦 Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/wordpress-vagrant-auto.git
cd wordpress-vagrant-auto

2. Start the virtual machine
vagrant up


Vagrant will:

Download the Ubuntu box (if not already available)

Install Apache, PHP, and all necessary modules

Download and extract WordPress

Create and configure the wp-config.php

Create MySQL database & user

Configure Apache site and reload server

🌐 Accessing WordPress

After provisioning completes, visit:

http://192.168.84.14


(Or whichever IP you configured under private_network.)

You will then see the standard WordPress installation screen to finalize site setup.

📁 Project Structure
/
├─ Vagrantfile
└─ README.md


All WordPress files are stored inside the VM at:

/srv/www/wordpress

⚙ Configuration Details
MySQL Credentials
Key	Value
Database	wordpress
User	wordpress
Password	Admin

🔒 Reminder: For production use, change the database password.

🧹 Useful Vagrant Commands
Command	Description
vagrant up	Start and provision the VM
vagrant reload	Restart VM & re-apply config
vagrant ssh	Connect to VM via SSH
vagrant halt	Shut down VM
vagrant destroy	Completely remove VM
📝 Notes

Apache is configured to serve WordPress from /srv/www/wordpress

The default Apache config is disabled automatically

WordPress is installed under the www-data user for security

You can customize the IP in the Vagrantfile:

config.vm.network "private_network", ip: "192.168.84.14"

📬 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.