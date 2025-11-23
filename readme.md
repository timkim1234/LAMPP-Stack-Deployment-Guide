# LAMPP Stack Deployment Guide

Complete guide for installing and configuring LAMPP (XAMPP for Linux) web server stack.

## Quick Overview

LAMPP provides an all-in-one package including:
- **Apache** - Web server
- **MysqlDB** - Database server
- **PHP** - Server-side scripting
- **phpMyAdmin** - Database management interface

## Installation

### Download LAMPP
```bash
cd /tmp
wget https://sourceforge.net/projects/xampp/files/XAMPP%20Linux/8.2.12/xampp-linux-x64-8.2.12-0-installer.run
chmod +x xampp-linux-x64-8.2.12-0-installer.run
sudo ./xampp-linux-x64-8.2.12-0-installer.run
```

### Verify Installation
```bash
ls -la /opt/lampp
```
![Verify Installation](screenshots/verify_installation.png)

## Managing LAMPP

### Start All Services
```bash
sudo /opt/lampp/lampp start
```
![Start Services](screenshots/start_services.png)

### Stop All Services
```bash
sudo /opt/lampp/lampp stop
```
![Stop Services](screenshots/stop_services.png)

### Check Status
```bash
sudo /opt/lampp/lampp status
```
![Check Status](screenshots/check_status.png)

### Restart Services
```bash
sudo /opt/lampp/lampp restart
```
![Restart Services](screenshots/restart_services.png)

### Control Individual Services
```bash
sudo /opt/lampp/lampp startapache    # Start Apache only
sudo /opt/lampp/lampp stopmysql      # Stop MySQL only
```


## Configuration

### Document Root
Default location for web files:
```
/opt/lampp/htdocs/
```

### Test Your Installation

Visit: `http://localhost/dashboard/phpinfo.php`  
![Test Installation](screenshots/test_installation.png)

### Access phpMyAdmin
```
http://localhost/phpmyadmin
```
Default username: `root` (no password initially)  
![phpMyAdmin](screenshots/phpmyadmin_dashboard.png)

## Database Management

### Connect to MySQL
```bash
/opt/lampp/bin/mysql -u root -p
```
![Connect MySQL](screenshots/connect_mysql.png)

### Secure MySQL
```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'YourPassword';
DELETE FROM mysql.user WHERE User='';
FLUSH PRIVILEGES;
```
![Secure MySQL](screenshots/secure_mysql.png)

### Create Database
```sql
CREATE DATABASE myapp_db;
CREATE USER 'myapp_user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON myapp_db.* TO 'myapp_user'@'localhost';
FLUSH PRIVILEGES;
```
![Create Database](screenshots/create_database.png)

## Security Setup

### Configure Firewall
```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```
![Firewall Setup](screenshots/firewall_setup.png)

### Set Proper Permissions
```bash
sudo chown -R daemon:daemon /opt/lampp/htdocs
sudo chmod -R 755 /opt/lampp/htdocs
```
![Set Permissions](screenshots/set_permissions.png)

## Important File Locations

| Component | Location |
|-----------|----------|
| Apache Config | `/opt/lampp/etc/httpd.conf` |
| PHP Config | `/opt/lampp/etc/php.ini` |
| MySQL Config | `/opt/lampp/etc/my.cnf` |
| Web Root | `/opt/lampp/htdocs/` |
| Error Log | `/opt/lampp/logs/error_log` |
| Access Log | `/opt/lampp/logs/access_log` |

## Troubleshooting

### Port 80 Already in Use
```bash
sudo netstat -tulpn | grep :80
sudo systemctl stop apache2
sudo /opt/lampp/lampp start
```
![Port 80 in Use](screenshots/port_80.png)

### Check Apache Configuration
```bash
sudo /opt/lampp/bin/apachectl configtest
```

### View Logs
```bash
sudo tail -f /opt/lampp/logs/error_log
```

---

**Access your site:** `http://localhost`  
![Access Site](screenshots/phpmyadmin.png)
