---
title: "Upgrading the RAM on my Proxmox server"
date: 2026-02-19 23:01:00 -0800
categories: [labs]
tags: [homelab, proxmox, hardware, troubleshooting]
---

Recently, I've had the time to upgrade the RAM on my Proxmox server.

![Inside the Proxmox server during the RAM upgrade](/assets/img/posts/proxmox-ram-upgrade.jpg)

After the initial setup and deploying two Windows Server virtual machines, the performance dashboard showed the maximum memory on the host was 4 GB which was not enough for my purposes. To allow for future expansion, I decided that when I had the chance I will add more RAM. Installation was not seamless as originally thought. Following the installation, I was unable to access the Proxmox web GUI from my Windows machines on the same network.

## 🔧 What I did to troubleshoot

1. Check network connectivity by pinging the IP address of the server, using network scanner, checking network configurations of the computers and swapping network cables
2. Isolated the hardware components by powering down the server machine and testing individual RAM sticks.

## The fix
After some consideration, I believe it was not an issue with the installation of the RAM or network connection. I did a thorough inspection of the hardware and sure enough the SATA cable had been disconnected. After I reseated the cable, the server functioned normally with the new RAM installed.

*Originally posted on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7430506932379234304/).*
