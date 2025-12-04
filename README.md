# Simple Cloud Webserver Project

## 📖 Overview
This project demonstrates how to deploy a **simple web server** on the cloud using **Amazon EC2**. We provisioned an EC2 instance and configured it to serve web content through the **Nginx web server**. The goal is to showcase a lightweight, scalable, and cost-effective way to host static or dynamic web applications in the cloud.

---

## ⚙️ Project Setup

### 1. Launch EC2 Instance
- Provisioned an **Amazon EC2 instance** from the AWS Management Console.  
- Selected a lightweight AMI (e.g., Ubuntu Server).  
- Configured **security groups** to allow inbound traffic on port **80 (HTTP)** and optionally **443 (HTTPS)**.  

### 2. Install Nginx
```bash
sudo apt update
sudo apt install nginx -y
systemctl status nginx

