# Deliverable 1

## 1. What is a web server?

A web server is software that listens for requests from a web browser and sends back the files the browser asked for. When I type a website address in a browser, the browser sends a request over the network, and the web server finds the page, image, or other file and sends it back so the browser can show it.

## 2. What are some different web server applications?

There is more than one program that can do the job of a web server. They all listen for browser requests and send back files, but they are built in different ways, they run on different systems, and some are free while others are paid. Below are four common ones.

### Apache HTTP Server
![img](Apache.svg)
Apache is a free, open-source web server commonly used on Linux. It can host static websites and dynamic sites that use PHP. It supports virtual hosts, authentication, SSL/TLS, reverse proxying, and many optional modules.
[Application website](https://httpd.apache.org/)

**Commonly used with:**
- Linux
- PHP
- MySQL or MariaDB
- WordPress

### NGINX
![img](NGINX.png)
NGINX, pronounced “Engine X,” is a free web server known for handling many connections while using relatively few system resources. It can work as a web server, reverse proxy, content cache, and load balancer.
[Website link here](https://nginx.org/)

**Commonly used for:**
- Hosting websites
- Serving static files
- Sending requests to application servers
- Load balancing between multiple servers
- Reverse proxying

### Microsoft IIS
![img](Microsoft%20IIS.png)
MIcrosoft IIS means Internet Information Services. It is Microsoft’s web server and runs on Windows. It is often used to host ASP.NET and other Microsoft-based web applications. IIS has a graphical management interface called IIS Manager. Microsoft Learn
[Website](https://learn.microsoft.com/en-us/)

**Commonly used with:**
- Windows Server
- ASP.NET
- .NET applications
- Microsoft SQL Server

### Caddy
![img](Caddy.jpg)

Caddy is an open-source web server and reverse proxy. Its main advantage is that it can automatically obtain and renew HTTPS certificates. Its configuration file, called a Caddyfile, is designed to be simple to read.
[Caddy website link](https://caddyserver.com/)

**Commonly used for:**
- Simple website hosting
- Automatic HTTPS
- Reverse proxying
- Small servers and personal projects
- Container-based applications

## 3. What is virtualization?

Virtualization is software that lets create virtual versions of physical hardware or any software—like computers, servers, or networks—on a single real machine.

## 4. What is VirtualBox?

VirtualBox is a free virtualization software developed by Oracle that allows you to run multiple operating systems on a single physical computer using virtual machines (VMs).

For example, if our computer runs Windows 11, you can use VirtualBox to install and run Ubuntu, Debian, Kali Linux, or another operating system without removing Windows.


## 5. What is a virtual machine?

A virtual machine (VM) is a software-based computer that runs inside a physical computer. It has its own operating system, virtual CPU, RAM, storage, and network adapter. A hypervisor, such as VirtualBox, creates and manages virtual machines by allocating resources from the physical computer.

**Example:** We can use VirtualBox to run Ubuntu Linux inside a Windows computer without replacing Windows. The Ubuntu virtual machine operates like a separate computer.

## 6. In the context of virtualization, what does host machine and guest machine mean?
A host machine is the physical computer that provides hardware resources such as CPU, RAM, storage, and network connectivity to virtual machines.

A guest machine is a virtual computer that runs inside the host machine. It has its own operating system and uses the hardware resources allocated by the hypervisor.

**Example:** If we use VirtualBox to run Ubuntu on our Windows computer, our physical Windows computer is the host machine, and the Ubuntu virtual machine is the guest machine.

## 7. What is Debian?
**Debian** is a free and open-source Linux distribution used on personal computers, servers, and virtual machines. It is known for its stability, security, and reliability. Debian uses the APT package manager to install, update, and remove software. It is also the foundation for other Linux distributions, such as Ubuntu and Kali Linux.

## 8. What is a firewall?
A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules. It protects computers and networks by allowing authorized traffic and blocking unauthorized or potentially harmful traffic. A firewall can be hardware, software, or a combination of both.
![img](Firewall.webp)

## 9. What is SSH?
SSH (Secure Shell) is a network protocol that allows users to securely access and manage another computer or server remotely over a network. SSH encrypts communication, including passwords, commands, and transferred data, to protect it from unauthorized access. SSH uses TCP port 22 by default.
**Example**
Suppose we want to access a Debian server from another computer. We can use the following command:
`ssh admin@192.168.1.10`
**Common uses of SSH**
- Remotely managing Linux servers.
- Executing commands on another computer.
- Securely transferring files using SCP or SFTP.
- Installing and updating software remotely.
- Troubleshooting network devices.

## 10. What is an IP Address?
An IP address (Internet Protocol address) is a numerical address assigned to a device on a network. It identifies the device and allows it to communicate with other devices by sending and receiving data.
**Types of IP addresses:**
|Type	|Description	                                        |    Example
|-------|-------------------------------------------------------|-------------
|IPv4	|32-bit address	                                        |192.168.1.10
|IPv6	|128-bit address	                                    |2001:db8::1
|Private| IP	Used within a local network	                    |192.168.1.20
|Public |IP	Globally routable address used on the internet	    |8.8.8.8
|Static |IP	Manually assigned or fixed address	                |192.168.1.50
|Dynamic| IP	Automatically assigned, usually by DHCP	        |192.168.1.100

## 11. What is a network mask?
A network mask, also called a subnet mask, is a number that works together with an IP address to tell which part of the address is the network and which part is the host. It splits the address into two parts: the network part, which is the same for all devices on the same local network, and the host part, which is different for each device on that network. A common example is 255.255.255.0, which is also written as /24. With that mask, the first three numbers of an IPv4 address are the network part and the last number is the host part. For example, with the address 192.168.1.10 and the mask 255.255.255.0, the network is 192.168.1.0 and this computer is host 10 on that network.

## 12. What is a port? (in the context of networking/computers)
A port is a number that tells a computer which program or service a piece of network traffic is for. An IP address gets the traffic to the right computer, and the port number gets it to the right program inside that computer. For example, web traffic normally uses port 80 for plain HTTP and port 443 for HTTPS, SSH normally uses port 22, and DNS normally uses port 53. Ports go from 0 to 65535. A server can run many services at the same time on the same IP address because each service listens on a different port, so the computer can tell them apart.

## 13. What is port forwarding?
Port forwarding is a rule on a router or on VirtualBox that sends traffic arriving on one port to a different computer or virtual machine inside the private network. For example, in this project the host computer can forward port 8080 to port 80 on the Debian guest. Then when I open (http://localhost:8080) on the host, the request goes to the Apache server inside the guest, even though the guest is not directly reachable from outside. Port forwarding is useful for testing a server in a virtual machine without giving that virtual machine its own public IP address, and it is also used to let outside users reach a service that runs behind a home router.

## 14. What is localhost? (in the context of networking/computers)
Localhost is a name that always means "this computer I am using right now." When a program connects to localhost, it does not go out to the real network, it connects back to the same computer that made the request. It is used for testing, because I can run a web server on my own computer and open it in my own browser without needing the internet or another computer. Localhost is normally linked to the IP address 127.0.0.1.

## 15. What does this ip address represent 127.0.0.1?
The IP address 127.0.0.1 is the loopback address, and it means the same thing as localhost: this computer itself. It is a special address that never goes out to the network. When a program sends data to 127.0.0.1, the operating system sends it back to the same computer right away. It is used to test a web server on the same machine it runs on.

## 16. What is Git?
Git is a free and open-source version control system. It keeps track of changes to files over time, so I can save a version of my work, go back to an older version if I make a mistake, and see what changed and when. It is often used for code, but it works for any text files, including Markdown files for this project. The main Git commands are `git init` to start a project, `git add` to choose files to save, `git commit` to save them with a message, and `git push` to send them to a remote place like GitHub. Git was created by Linus Torvalds in 2005. It runs on Linux, Windows, and macOS. Its latest version is 2.56.1, released on November 10, 2026.

## 17. What is GitHub?
GitHub is a website that hosts Git repositories on the internet, so I can store my work online, share it with other people, and work on it from different computers. It is built on top of Git, but it adds a website where I can see my files, read Markdown files, track issues, and accept changes from other people through pull requests. In this class I am using regularly to put my Markdown files in a GitHub repository and submit the link to the file in Blackboard. GitHub also has free accounts for students and a desktop app for people who do not want to use the command line for every step. Its website is https://github.com.


