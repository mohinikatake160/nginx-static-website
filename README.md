
# Static Website on Nginx (Ubuntu)

A simple static website hosted on an Ubuntu server using Nginx.

## What this project demonstrates
- Launching and connecting to a Linux server (AWS EC2)
- Installing and configuring Nginx
- Serving static files with a custom server block
- Managing file permissions

## Tech stack
- Ubuntu 22.04
- Nginx
- HTML/CSS
- AWS EC2 (free tier)

## Project structure
```
site/index.html      # Website content
nginx/mysite.conf    # Nginx server block
```

## How to run it
1. Launch an Ubuntu server and SSH into it.
2. Install Nginx:
   ```bash
   sudo apt update && sudo apt install nginx -y
   ```
3. Copy the files:
   ```bash
   sudo mkdir -p /var/www/mysite
   sudo cp site/index.html /var/www/mysite/
   sudo cp nginx/mysite.conf /etc/nginx/sites-available/mysite
   ```
4. Enable the site and reload:
   ```bash
   sudo ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/
   sudo rm /etc/nginx/sites-enabled/default
   sudo nginx -t && sudo systemctl reload nginx
   ```
5. Open `http://<server-ip>` in your browser.

## Screenshot
![Website screenshot](screenshot.png)

## What I learned
- How Nginx server blocks work
- Why file ownership and permissions matter
- How to debug using `nginx -t` and error logs

## Future improvements
- Add HTTPS with Certbot
- Automate deployment with GitHub Actions
- Containerize with Docker

