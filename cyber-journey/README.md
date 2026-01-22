🛡️ IT & Cybersecurity Fundamentals — Learning Journal

Your name:
GitHub:
Email:
Date started:
Focus: Operating Systems, Networking, Security Fundamentals

📘 Table of Contents

Introduction

Operating Systems

Windows

Linux

macOS

Comparison

OS Hardening

Virtualization & Containers

Networking Fundamentals

OSI Model

TCP, UDP, QUIC

IPv4 & IPv6

Subnetting

Common Protocols & Services

Linux Command Line Essentials

Security Mindset Fundamentals

References & Next Steps

🔰 Introduction

This repository documents core IT basics and cybersecurity foundations I’ve learned — with explanations, examples, security relevance, and best practices. Topics include operating systems, networking, protocols, command line, virtualization, and security mindset.

🪟 Operating Systems
🪟 Windows

Architecture & Components
Windows uses a hybrid kernel with User mode and Kernel mode. It loads with UEFI/BIOS, manages hardware via drivers, and provides services like file systems (NTFS) and system APIs.

Security Model

Users ➝ Standard vs Administrator

UAC (User Account Control)

ACLs (Access Control Lists)

Defender, Firewall, etc.

Strengths & Weaknesses

Strengths: Wide compatibility, enterprise support

Weaknesses: Large attack surface, legacy code

🐧 Linux

What is Linux?
Linux is an open-source OS based on the Linux kernel. Many distributions (Ubuntu, Fedora, Kali) exist.

Security Model

Users + root

sudo for privilege escalation

Permissions: Owner, Group, Others

Example:

-rwxr-xr--


Strengths & Weaknesses

Strengths: Customizable, secure by design

Weaknesses: Steeper learning curve

🍎 macOS

What is macOS?
Apple’s UNIX-based OS running on Apple hardware.

Security Model

Gatekeeper

SIP (System Integrity Protection)

Sandbox restrictions

⚖️ OS Comparison
Feature	Windows	macOS	Linux
Source	Proprietary	Proprietary	Open source
Customization	Medium	Low	Very high
Malware target	High	Medium	Low
Terminal power	Medium	High	Very high
🔒 OS Hardening

Core Hardening Principles

Least privilege

Disable unused features

Secure defaults

Patch regularly

Examples

Windows Hardening

Enable-WindowsDefender
Set-ExecutionPolicy AllSigned


Linux Hardening

sudo ufw enable
sudo usermod -aG sudo <username>


macOS Hardening

sudo spctl --master-enable
fdesetup enable

🐋 Virtualization & Containers
🔹 Virtualization

Virtualization allows running multiple virtual machines (VMs) on a host.

Hypervisors

Type 1: Bare metal (VMware ESXi)

Type 2: Hosted (VirtualBox)

Security Importance: Isolation, safe testing, labs.

🔹 Containers

Containers run applications in isolated environments.

Docker Concepts

Image: Blueprint

Container: Running instance

Docker Desktop: GUI + engine (Windows/macOS)

Security Practices

Use trusted images

Avoid root inside containers

Scan for vulnerabilities

🌐 Networking Fundamentals
🧠 OSI Model

The OSI Model outlines how data flows in a network:

Application – Apps

Presentation – Encryption/format

Session – Connections

Transport – TCP/UDP

Network – Routing/IP

Data Link – MAC/Switches

Physical – Cables

Security zones map to OSI layers.

🧩 TCP / UDP / QUIC
Protocol	Meaning	Reliability	Use case
TCP	Transmission Control Protocol	Reliable	Web, email
UDP	User Datagram Protocol	Unreliable	Streaming, DNS
QUIC	Quick UDP Internet Connections	Reliable + encrypted	HTTP/3
🌐 IPv4 & IPv6

IPv4

32-bit addresses

~4.3B addresses

Example: 192.168.1.1

IPv6

128-bit addresses

Vast address space

Example: 2001:db8::1

📊 Subnetting

Subnetting divides networks into smaller segments.

CIDR notation:

192.168.1.0/24


Security Benefits

Network segmentation

Access control

🌍 Common Protocols & Services
Protocol	Meaning	Port	Use
HTTP	HyperText Transfer Protocol	80	Web pages
HTTPS	HTTP Secure	443	Secure web
FTP	File Transfer Protocol	21	File transfer
SSH	Secure Shell	22	Secure remote login
DNS	Domain Name System	53	Name resolution
DHCP	Dynamic Host Config Protocol	67/68	IP assignment
🐧 Linux Command Line Essentials
Navigation
pwd    # current directory
ls     # list files
cd     # change directory

File Management
mkdir folder
touch file.txt
cp file1 file2
mv old new
rm file

Viewing Files
cat file
less file
head file
tail file

Permissions & Ownership
chmod 755 file
chown user:group file

Networking
ip a
ss -tuln
ping 8.8.8.8

SSH
ssh user@ip

Package Management
sudo apt update && sudo apt upgrade

🔐 Security Mindset Fundamentals

Security isn’t about tools — it’s about thinking:

Least privilege

Defense in depth

Logging & monitoring

Patching & updates

Secure configuration

📚 References

Use these to continue learning:

The Linux Command Line (Book)

OWASP (Web security)

TCP/IP Guide

Docker Documentation

📈 Next Steps

After mastering these basics, focus on:

Firewalls & IDS/IPS

Active Directory fundamentals

Secure coding basics

Virtual labs with Kali Linux

Packet analysis with Wireshark

