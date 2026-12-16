\`\`\`markdown\
\# Install and Configure Nginx with Certbot on Ubuntu\
\
\## 1. Update Ubuntu Packages\
\
\`\`\`bash\
apt update && apt upgrade -y\
\`\`\`\
\
\## 2. Install Nginx\
\
\`\`\`bash\
apt install nginx -y\
\`\`\`\
\
Enable and start Nginx:\
\
\`\`\`bash\
systemctl enable nginx\
systemctl start nginx\
\`\`\`\
\
Check Nginx status:\
\
\`\`\`bash\
systemctl status nginx\
\`\`\`\
\
Check Nginx version:\
\
\`\`\`bash\
nginx -v\
\`\`\`\
\
\## 3. Install Certbot\
\
\`\`\`bash\
apt install certbot python3-certbot-nginx -y\
\`\`\`\
\
Verify Certbot installation:\
\
\`\`\`bash\
certbot --version\
\`\`\`\
\
\## 4. Generate SSL Certificate\
\
\`\`\`bash\
certbot --nginx -d panelwebhosting.com -d www\.panelwebhosting.com\
\`\`\`\
\
\## 5. Create Nginx Configuration File\
\
\`\`\`bash\
vim /etc/nginx/sites-available/odoo.conf\
\`\`\`\
\
Add the following configuration:\
\
\`\`\`nginx\
server {\
&#x20;   listen 443 ssl http2;\
&#x20;   server_name panelwebhosting.com www\.panelwebhosting.com;\
\
&#x20;   ssl_certificate /etc/letsencrypt/live/panelwebhosting.com/fullchain.pem;\
&#x20;   ssl_certificate_key /etc/letsencrypt/live/panelwebhosting.com/privkey.pem;\
&#x20;   ssl_trusted_certificate /etc/letsencrypt/live/panelwebhosting.com/chain.pem;\
\
&#x20;   \# Modern SSL configuration\
&#x20;   ssl_protocols TLSv1.2 TLSv1.3;\
&#x20;   ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;\
&#x20;   ssl_prefer_server_ciphers off;\
&#x20;   ssl_session_cache shared:SSL:10m;\
&#x20;   ssl_session_timeout 1d;\
&#x20;   ssl_stapling on;\
&#x20;   ssl_stapling_verify on;\
\
&#x20;   \# Security headers\
&#x20;   add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;\
&#x20;   add_header X-Frame-Options SAMEORIGIN;\
&#x20;   add_header X-Content-Type-Options nosniff;\
\
&#x20;   \# Odoo proxy settings\
&#x20;   proxy_read_timeout 720s;\
&#x20;   proxy_connect_timeout 720s;\
&#x20;   proxy_send_timeout 720s;\
&#x20;   client_max_body_size 100m;\
\
&#x20;   location / {\
&#x20;       proxy_pass http\://127.0.0.1:8069;\
&#x20;       proxy_set_header Host $host;\
&#x20;       proxy_set_header X-Real-IP $remote_addr;\
&#x20;       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;\
&#x20;       proxy_set_header X-Forwarded-Proto $scheme;\
&#x20;   }\
\
&#x20;   location /longpolling {\
&#x20;       proxy_pass http\://127.0.0.1:8072;\
&#x20;       proxy_set_header Host $host;\
&#x20;       proxy_set_header X-Real-IP $remote_addr;\
&#x20;       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;\
&#x20;       proxy_set_header X-Forwarded-Proto $scheme;\
&#x20;   }\
}\
\
server {\
&#x20;   listen 80;\
&#x20;   server_name panelwebhosting.com www\.panelwebhosting.com;\
&#x20;   return 301 https\://$host$request_uri;\
}\
\`\`\`\
\
\## 6. Enable Nginx Configuration\
\
Create a symbolic link:\
\
\`\`\`bash\
ln -s /etc/nginx/sites-available/odoo.conf /etc/nginx/sites-enabled/\
\`\`\`\
\
Remove the default Nginx configuration if enabled:\
\
\`\`\`bash\
rm -f /etc/nginx/sites-enabled/default\
\`\`\`\
\
\## 7. Test Nginx Configuration\
\
\`\`\`bash\
nginx -t\
\`\`\`\
\
Reload Nginx:\
\
\`\`\`bash\
systemctl reload nginx\
\`\`\`\
\
\## 8. Configure Firewall\
\
\`\`\`bash\
ufw allow 'Nginx Full'\
\`\`\`\
\
Check firewall status:\
\
\`\`\`bash\
ufw status\
\`\`\`\
\
\## 9. Test SSL Certificate Renewal\
\
\`\`\`bash\
certbot renew --dry-run\
\`\`\`\
\
\## 10. Verify Nginx Service\
\
\`\`\`bash\
systemctl status nginx\
\`\`\`\
\
Restart Nginx if required:\
\
\`\`\`bash\
systemctl restart nginx\
\`\`\`\
\
\## 11. Access Odoo\
\
Open your browser:\
\
\`\`\`text\
https\://panelwebhosting.com\
\`\`\`\
\
\*\*Note:\*\* Replace \`panelwebhosting.com\` with your actual domain. Ensure DNS points to your server and ports 80 and 443 are accessible. Odoo must be running on port 8069, with longpolling available on port 8072.\
\`\`\`