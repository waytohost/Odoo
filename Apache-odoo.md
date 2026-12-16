# Apache Web Server Configuration for Odoo with SSL

refer doc : https://gist.github.com/syci/076dbedc2c7190fd55b5b20442917c0a

## 1. Install Apache

```bash
sudo apt update
sudo apt install apache2 -y
```

Check Apache status:

```bash
systemctl status apache2
```

Check listening ports:

```bash
netstat -ntlp
```

## 2. Enable Required Apache Modules

```bash
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_wstunnel
sudo a2enmod rewrite
sudo a2enmod headers
sudo a2enmod ssl
```

Restart Apache:

```bash
systemctl restart apache2
```

Verify:

```bash
systemctl status apache2
```

## 3. Install Certbot

```bash
sudo apt install certbot python3-certbot-apache -y
```

Generate SSL certificate:

```bash
sudo certbot --apache -d panelwebhosting.com
```

Check SSL certificate:

```bash
sudo certbot certificates
```

## 4. Configure Apache VirtualHost

Create the Apache configuration file:

```bash
vim /etc/apache2/sites-available/odoo.conf
```

Add the following configuration:

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>

    ServerAdmin webmaster@example.com
    ServerName panelwebhosting.com

    # =====================================
    # SSL Configuration
    # =====================================

    SSLEngine On

    SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1

    SSLCertificateFile /etc/letsencrypt/live/panelwebhosting.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/panelwebhosting.com/privkey.pem

    # =====================================
    # Security Headers
    # =====================================

    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Port "443"

    # =====================================
    # Canonical Domain Redirect
    # =====================================

    RewriteEngine On

    RewriteCond %{HTTP_HOST} !^panelwebhosting\.com$ [NC]
    RewriteRule ^ https://panelwebhosting.com%{REQUEST_URI} [R=301,L]

    # =====================================
    # Access Control
    # =====================================

    <Location "/">
        Require all granted
    </Location>

    <Location "/web/database/manager">
        Require ip 127.0.0.1 ::1
    </Location>

    <Location "/website/info">
        Require ip 127.0.0.1 ::1
    </Location>

    # =====================================
    # Reverse Proxy Configuration
    # =====================================

    ProxyRequests Off
    ProxyPreserveHost On
    ProxyTimeout 720

    # Odoo WebSocket
    ProxyPass /websocket ws://127.0.0.1:8072/websocket
    ProxyPassReverse /websocket ws://127.0.0.1:8072/websocket

    # Odoo Longpolling (legacy configurations)
    ProxyPass /longpolling/ http://127.0.0.1:8072/longpolling/ retry=0
    ProxyPassReverse /longpolling/ http://127.0.0.1:8072/longpolling/

    # Odoo Application
    ProxyPass / http://127.0.0.1:8069/ retry=0
    ProxyPassReverse / http://127.0.0.1:8069/

    # =====================================
    # Log Configuration
    # =====================================

    ErrorLog /var/log/apache2/panelwebhosting.com-ssl.error.log
    LogLevel warn

    CustomLog /var/log/apache2/panelwebhosting.com-ssl.access.log combined

</VirtualHost>
</IfModule>
```

## 5. Enable Apache VirtualHost

```bash
sudo a2ensite odoo.conf
```

Check enabled sites:

```bash
ls -l /etc/apache2/sites-enabled/
```

If the default Apache site is enabled and not required, disable it:

```bash
sudo a2dissite 000-default.conf
```

## 6. Configure HTTP to HTTPS Redirect

Create the HTTP configuration:

```bash
vim /etc/apache2/sites-available/odoo-http.conf
```

Add:

```apache
<VirtualHost *:80>

    ServerName panelwebhosting.com

    RewriteEngine On
    RewriteRule ^ https://panelwebhosting.com%{REQUEST_URI} [R=301,L]

</VirtualHost>
```

Enable the HTTP virtual host:

```bash
sudo a2ensite odoo-http.conf
```

## 7. Test Apache Configuration

```bash
apache2ctl configtest
```

Expected output:

```text
Syntax OK
```

Check virtual host configuration:

```bash
apache2ctl -S
```

Reload Apache:

```bash
systemctl reload apache2
```

## 8. Verify Apache Service

```bash
systemctl status apache2
```

Check listening ports:

```bash
netstat -ntlp
```

Check Apache error logs:

```bash
tail -50 /var/log/apache2/panelwebhosting.com-ssl.error.log
```

## 9. SSL Certificate Verification

```bash
sudo certbot certificates
```

Test SSL automatic renewal:

```bash
sudo certbot renew --dry-run
```

## 10. Final Access

Open the following URL:

https://panelwebhosting.com

Apache receives HTTPS traffic on port 443 and forwards requests to the Odoo application through the reverse proxy.

## Important Notes

- Use `privkey.pem` for the SSL private key.
- Keep the SSL certificate and private key paths correct.
- Ensure required Apache modules are enabled.
- Disable the default Apache virtual host if it conflicts with the Odoo site.
- Keep Odoo application ports restricted to localhost.
- Configure WebSocket and longpolling routes according to the installed Odoo version.
- Do not delete Certbot-managed certificate or renewal files.
