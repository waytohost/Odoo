# Install and Configure Nginx with Certbot on Ubuntu

refer doc : https://deploymonkey.com/blog/odoo-ssl-letsencrypt

refer doc : https://github.com/bithabib/nginx_setup_in_odoo

## 1. Update Ubuntu Packages

```bash
apt update && apt upgrade -y
```

## 2. Install Nginx

```bash
apt install nginx -y
```

Enable and start Nginx:

```bash
systemctl enable nginx
systemctl start nginx
```

Check Nginx status:

```bash
systemctl status nginx
```

Check Nginx version:

```bash
nginx -v
```

## 3. Install Certbot

Install Certbot and the Nginx plugin:

```bash
apt install certbot python3-certbot-nginx -y
```

Verify Certbot installation:

```bash
certbot --version
```

## 4. Generate SSL Certificate

Generate an SSL certificate for your domain:

```bash
certbot --nginx -d panelwebhosting.com -d www.panelwebhosting.com
```

Follow the prompts to complete SSL configuration.

## 5. Create Nginx Configuration File

Create the Nginx configuration file:

```bash
vim /etc/nginx/sites-available/odoo.conf
```

Add the following configuration:

```nginx
server {
    listen 443 ssl http2;
    server_name panelwebhosting.com www.panelwebhosting.com;

    ssl_certificate /etc/letsencrypt/live/panelwebhosting.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/panelwebhosting.com/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/live/panelwebhosting.com/chain.pem;

    # Modern SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_stapling on;
    ssl_stapling_verify on;

    # Security headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Frame-Options SAMEORIGIN;
    add_header X-Content-Type-Options nosniff;

    # Odoo proxy settings
    proxy_read_timeout 720s;
    proxy_connect_timeout 720s;
    proxy_send_timeout 720s;
    client_max_body_size 100m;

    location / {
        proxy_pass http://127.0.0.1:8069;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /longpolling {
        proxy_pass http://127.0.0.1:8072;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name panelwebhosting.com www.panelwebhosting.com;
    return 301 https://$host$request_uri;
}
```

## 6. Enable Nginx Configuration

Create a symbolic link:

```bash
ln -s /etc/nginx/sites-available/odoo.conf /etc/nginx/sites-enabled/
```

Remove the default Nginx configuration if enabled:

```bash
rm -f /etc/nginx/sites-enabled/default
```

## 7. Test Nginx Configuration

Check the Nginx configuration for syntax errors:

```bash
nginx -t
```

Reload Nginx:

```bash
systemctl reload nginx
```

## 8. Configure Firewall

Allow HTTP and HTTPS traffic through UFW:

```bash
ufw allow 'Nginx Full'
```

Check firewall status:

```bash
ufw status
```

## 9. Test SSL Certificate Renewal

Test automatic SSL certificate renewal:

```bash
certbot renew --dry-run
```

## 10. Verify Nginx Service

Check Nginx service status:

```bash
systemctl status nginx
```

Restart Nginx if required:

```bash
systemctl restart nginx
```

## 11. Access Odoo

Open your browser:

```text
https://panelwebhosting.com
```

**Note:**
- Replace `panelwebhosting.com` with your actual domain.
- Ensure your domain DNS points to your server IP.
- Make sure ports 80 and 443 are allowed.
- Odoo must be running on port 8069.
- The longpolling service must be available on port 8072.
- The SSL certificate must exist before loading the HTTPS Nginx configuration.
