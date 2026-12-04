# Deliverable 2

## 1. What are the server hardware specifications (virtual machine settings)? 
![img](vm-Setting.png)
## 2. What is the Debian Login Screen?
![img](Debian-login.png)

## 3. What is the IP address of your Debian Server Virtual Machine?
![img](ip.png)

## 4. How do you work with the Firewall in Debian? (Type and explain what each command does)
In Debian I use UFW. UFW is a simple firewall tool. It controls which ports are open and which are blocked.

* a.How do you check if the Firewall is running?
  By using the command `sudo ufw status`

* b.How do you disable the Firewall?
  By using the command `sudo ufw disable`

* c.How do you add Apache to the Firewall?
    By using the command `sudo ufw  allow 'Apache Full'`

## 5. What different commands do we use to work with Apache?

* a.What is the command you use to check if Apache is running?
  The command is `sudo systemctl status apache2`
  ![img](Apache-RUnning.png)

* b.What is the command you use to stop Apache?
  The command is `sudo systemctl stop apache2`

* c.What is the command you use to restart Apache?
  The command is `sudo systemctl restart apache2`
  ![img](Start-Stop-Restart.png)

* d.What is the command used to test Apache configuration?
  The command is `sudo apache2ctl configtest`
  ![img](Apache2-Config.png)

* e.What is the command used to check the installed version of Apache?
  Using Command `Sudo apache2 -v`
  ![img](Apache-version.png)

* f.What are some common configuration files for Apache?
  ![img](Common-Config.png)
  To display the main Apache configuration directory: `ls /etc/apache2`
  To display the available website configurations: `ls /etc/apache2/sites-available`
  To shows the website configurations that are currently enabled: `ls /etc/apache2/sites-enabled`
  Shows all available website configuration files: `ls /etc/apache2/sites-available`

* g.Where does Apache store logs?
  Apache normally stores its log files in: /var/log/apache2/
  Command is: `sudo ls -l /var/log/apache2`
  ![img](Store-Log.png)
  
* h.What are some basic commands we can use to review logs?
  Here are basic commands for reviewing Apache logs:
  Displays the entire access log `sudo cat /var/log/apache2/access.log`
  Displays the first 10 lines `sudo head /var/log/apache2/access.log`
  Displays the last 10 lines `sudo tail /var/log/apache2/access.log`

