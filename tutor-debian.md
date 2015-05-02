Installing From Zero (Debian)
====================

> Tested on Debian versi 7.8 (wheezy)

1. Update Apt-Get
-----------------
```
apt-get update
```
2. Install MySQL
----------------
```
apt-get install mysql-server
```
tunggu sampai diminta memasukan Password, seperti gambar. **Ingat" passwordnya jangan sampai lupa**

![mysql_password_prompt](https://assets.digitalocean.com/articles/LEMP_Debian7/img1.png "MySQL Password Prompt")

setelah selesai jalankan perintah ini

```
mysql_secure_installation
```

nanti muncul seperti, tinggal masukkan password yang tadi.
```
Enter current password for root (enter for none):
```
Lanjut, muncul seperti
```
Change the root password? [Y/n]
```
balas <kbd>Y</kbd> kalau merasa pengen rubah password yang tadi, balas <kbd>N</kbd> kalau merasa tidak perlu,
selanjutnya tinggal <kbd>Y</kbd> aja terus sampe selesai.

Terakhir kasih hak akses untuk MySQL
```
chown -R mysql:mysql /var/lib/mysql/
chmod -R 755 /var/lib/mysql/
```

3. Install Nginx + PHP
----------------------
sedikit copas dari [sini](https://blog.jualssh.com/2013/04/debian-tutorial-install-nginxphp-fpm-di-port-81/)

```
apt-get install nginx php5 php5-fpm php5-cli php5-mysql php5-mcrypt
```
setelah selesai ganti config nginx + fpm-php nya, jalankan perintahnya.
```
rm /etc/nginx/sites-enabled/default
rm /etc/nginx/sites-available/default
mv /etc/nginx/nginx.conf /etc/nginx/nginx.conf.old
curl http://script.jualssh.com/nginx.conf > /etc/nginx/nginx.conf
curl http://script.jualssh.com/vps.conf > /etc/nginx/conf.d/vps.conf
sed -i 's/cgi.fix_pathinfo=1/cgi.fix_pathinfo=0/g' /etc/php5/fpm/php.ini
sed -i 's/listen = \/var\/run\/php5-fpm.sock/listen = 127.0.0.1:9000/g' /etc/php5/fpm/pool.d/www.conf
```
AddUser + Directory untuk Web Root
```
useradd -m vps
mkdir -p /home/vps/public_html
```
untuk testing
```
echo "<?php phpinfo() ?>" > /home/vps/public_html/info.php
```
beri hak akses
```
chown -R www-data:www-data /home/vps/public_html
chmod -R g+rw /home/vps/public_html
```

restart nginx + fpm-php
```
service php5-fpm restart
service nginx restart
```

sampai sini install webserver sudah selesai, tinggal test pake browser
```
http://ip-server:81/info.php
````
klo muncul seperti gambar, berarti **Success**, bisa lanjut ke step berikutnya

![php_info](http://s13.postimg.org/9gj1l3r13/Capture.png "PHP Info")

4. Install OCS Panels
---------------------
**1. Upload Project OcsPanels**

Biar simple kita pake Git untuk Clone project langsung Github
```
apt-get install git
```
setelah kita clone master project nya
```
cd /home/vps/public_html
git init
git remote add origin https://github.com/adenvt/OcsPanels.git
git pull origin master
```
**2. Membuat Database**

login ke MySQL
```
mysql -u root -p
```
membuat Database, `OCS_PANEL` boleh diganti sesuai selera
```
CREATE DATABASE IF NOT EXISTS OCS_PANEL;EXIT;
```

**3. Install OcsPanels**

Buka lewat Browser, alamat
```
http://ip-server:81/
```
dan ikuti langkah - langkahnya sampe selesai.

setelah selesai tinggal hapus folder `installation/`
```
rm -R /home/vps/public_html/installation
```

**Important** lock config.ini & route.ini
```
chmod 600 /home/vps/public_html/config
chmod 600 /home/vps/public_html/config/config.ini
chmod 600 /home/vps/public_html/config/route.ini
```