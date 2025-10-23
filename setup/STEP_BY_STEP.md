# ICT171 Cloud Server Project - Step-by-Step Setup Documentation  
**Student:** Mariyamma Abbas  
**Student ID:** 35403567  
**Project:** SMJ Boutique Cloud Website  

---

## Overview
This document explains how I built, configured, and deployed my **cloud-hosted WordPress server** for my boutique website, **SMJ Boutique**, hosted on an **Amazon EC2 (IaaS)** instance.

The goal was to create an online storefront for a small business selling clothing and specialty items from Thailand and East Asia. The website allows visitors to view products, fill out order forms, and contact the shop.

---

## Step A: Cloud Server Setup (Infrastructure as a Service)

### 1. Launch EC2 Instance
- Platform: **Amazon AWS EC2**
- OS: **Ubuntu 22.04 LTS (Free Tier)**
- Instance type: **t2.micro**
- Key Pair: saved on device 
- Security Group Rules:
  - HTTP → Port 80 (open)
  - HTTPS → Port 443 (open)
  - SSH → Port 22 (restricted to my IP)

### 2. Connect to Instance
```bash
ssh -i ~/Downloads/Key.pem ubuntu@<IP_ADDRESS>

### 3. Basic Packages Installation
sudo apt update && sudo apt upgrade -y
sudo apt install nginx php php-fpm php-mysql mysql-server unzip -y


## Step B: WordPress Installation

### 1. Download and Configure WordPress
cd /var/www/
sudo wget https://wordpress.org/latest.zip
sudo unzip latest.zip
sudo mv wordpress thaiboutique
sudo chown -R www-data:www-data thaiboutique


### 2. Configured Nginx

sudo nano /etc/nginx/sites-available/thaiboutique


## Step C: Domain and SSL Setup

###1. Domain (GoDaddy)
-Domain purchased: smjboutique.shop

- Added A Record pointing to EC2 Elastic IP

### 2. SSL (HTTPS with Let's Encrypt)
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d smjboutique.shop -d www.smjboutique.shop

## Step D: WordPress Configuration

### 1. Access Site

Visit: http://smjboutique.shop

Site Title: SMJ Boutique

Admin user created for configuration

Active Theme: Twenty Twenty

2. Upload Custom PHP Pages

Uploaded templates to theme folder:

/var/www/thaiboutique/wp-content/themes/twentytwenty/


Files:

welcome.php → Homepage

catalogue.php → Product Catalogue

### 3. Assign Templates

Created two Pages in WordPress:

Welcome → Template: Welcome Page

Catalogue → Template: Catalogue Page

Set “Welcome” page as Home Page in Settings → Reading.

## Step E: Catalogue & Order System

The catalogue.php page:

Displays product images, prices, and allows multiple selections.

Checkout form collects:

Customer name, email, contact, address

Delivery and payment method

Orders are stored as a CSV file inside:

/wp-content/uploads/orders/orders.csv


Confirmation message is shown after checkout.

(Optional Feature)

Email confirmation (wp_mail()) and order notifications can be added using WP Mail SMTP plugin.
I decided not to configure SMTP due to time, but left full code support for future setup.