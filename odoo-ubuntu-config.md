# Configure Odoo on Ubuntu
refer doc : https://www.cybrosys.com/blog/how-to-install-odoo-19-on-ubuntu-24-lts-server

refer doc : https://phoenixnap.com/kb/install-odoo-ubuntu

## 1. Update the system

``` bash
apt update && sudo apt upgrade -y
```

## 2. Install  Python, Git, and dependencies

``` bash
sudo apt install -y python3-venv
apt-get install -y python3-pip
apt-get install -y git
sudo apt install -y build-essential wget curl git python3-dev python3-venv python3-pip python3-wheel python3-setuptools node-less libfreetype6-dev libxml2-dev libxslt1-dev libzip-dev libldap2-dev libsasl2-dev libpq-dev libjpeg-dev zlib1g-dev libssl-dev libffi-dev liblcms2-dev libwebp-dev libharfbuzz-dev libfribidi-dev libxcb1-dev libopenjp2-7-dev
```

## 3. Install npm and LESS

``` bash
sudo apt-get install -y npm
sudo ln -s /usr/bin/nodejs /usr/bin/node
sudo npm install -g less less-plugin-clean-css
```

## 4. Create the Odoo system user

``` bash
sudo useradd -m -d /opt/odoo -U -r -s /bin/bash odoo
```

## 5. Install PostgreSQL and create the Odoo database user

``` bash
apt install postgresql -y

su - postgres

createuser --createdb --username postgres --no-createrole --superuser --pwprompt odoo
sudo -u postgres psql -d postgres -c 'ALTER ROLE "odoo" WITH NOSUPERUSER CREATEDB'

exit
```

## 6. Install wkhtmltopdf

``` bash
cd /tmp

wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-2/wkhtmltox_0.12.6.1-2.jammy_amd64.deb

sudo apt install ./wkhtmltox_0.12.6.1-2.jammy_amd64.deb
```

## 7. Download Odoo and install Python requirements

``` bash
sudo -u odoo -s

git clone https://www.github.com/odoo/odoo --depth 1 --branch master --single-branch

python3 -m venv odoo-venv
source odoo-venv/bin/activate
pip3 install wheel
pip3 install -r odoo/requirements.txt

deactivate

mkdir /opt/odoo/odoo-custom-addons

exit
```

## 8. Install additional packages

``` bash
wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2_amd64.deb
dpkg -i libssl1.1_1.1.1f-1ubuntu2_amd64.deb
apt-get install -y xfonts-75dpi
```

## 9. Create the Odoo configuration file

``` bash
vim /etc/odoo.conf
```

Add the following configuration:

``` ini
[options]
; Database operations password:
admin_passwd = odoo123
db_host = localhost
db_port = 5432
db_user = odoo
db_password = odoo123
addons_path = /opt/odoo/odoo/addons,/opt/odoo/odoo-custom-addons
http_interface = 0.0.0.0
http_port = 8069
proxy_mode = True
```

## 10. Create the Odoo systemd service

``` bash
vim /etc/systemd/system/odoo.service
```

Add the following service configuration:

``` ini
[Unit]
Description=Odoo
Requires=postgresql.service
After=network.target postgresql.service

[Service]
Type=simple
SyslogIdentifier=odoo
PermissionsStartOnly=true
User=odoo
Group=odoo
ExecStart=/opt/odoo/odoo-venv/bin/python3 /opt/odoo/odoo/odoo-bin -c /etc/odoo.conf
StandardOutput=journal+console

[Install]
WantedBy=multi-user.target
```

## 10. Restart systemd service

``` bash
systemctl start odoo
```

