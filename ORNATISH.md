# Avto narxlar: serverga o'rnatish

Kod GitHub'da: `abdumalik23102003/avto-narxlar-backend` (yopiq, collaborator kira oladi).
Bu zipda kodda yo'q narsalar bor: baza (narx tarixi bilan), mashina suratlari, shourum kadrlari.

## Kerak bo'ladi

- Linux VPS (Ubuntu yoki Debian), Nginx, HTTPS uchun domen
- PHP **8.4** yoki yangiroq: `fpm`, `cli`, `sqlite3`, `gd` (WebP bilan), `curl`, `mbstring`, `xml`, `intl`, `zip`
- Composer, Node 20.19+ yoki 22.12+ (faqat yig'ish uchun)

Vercel, Netlify va diski vaqtinchalik serverlar to'g'ri kelmaydi: baza bitta faylda (SQLite) turadi.

## O'rnatish

Quyida sayt `/var/www/avto` da, zip esa `/root/avto-narxlar-server.zip` da deb olingan.

```bash
git clone git@github.com:abdumalik23102003/avto-narxlar-backend.git /var/www/avto
cd /var/www/avto
unzip -o /root/avto-narxlar-server.zip      # fayllar o'z joyiga tushadi

composer install --no-dev --optimize-autoloader
npm ci && npm run build

cp .env.example .env
```

`.env` da shularni o'zgartiring:

```
APP_NAME="Avto narxlar"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://DOMEN
```

Keyin:

```bash
php artisan key:generate --force
php artisan migrate --force        # migrate:fresh ISHLATMANG: bazani o'chiradi
php artisan storage:link
php artisan optimize
chown -R www-data:www-data storage bootstrap/cache database
```

`database` papkasining o'zi ham `www-data` niki bo'lishi shart, SQLite yonida vaqtinchalik fayl ochadi.

## Nginx

PHP versiyasiga qarab `fastcgi_pass` ni moslang.

```nginx
server {
    listen 80;
    server_name DOMEN;
    root /var/www/avto/public;
    index index.php;
    charset utf-8;

    location / { try_files $uri $uri/ /index.php?$query_string; }
    location = /sw.js { add_header Cache-Control "no-cache"; }
    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
    location ~ /\.(?!well-known) { deny all; }
}
```

HTTPS: `certbot --nginx -d DOMEN`. HTTPS bo'lmasa, internetsiz rejim va telefonga o'rnatish ishlamaydi.

## Avtomatik yangilanish

`crontab -u www-data -e` ga:

```
* * * * * cd /var/www/avto && php artisan schedule:run >> /dev/null 2>&1
```

Narxlar har oy, yangi mashina suratlari har kuni tekshiriladi. Jurnali: `storage/logs/scrape.log`.

## Tekshirish

- `https://DOMEN/` ochiladi, katalogda mashinalar suratlari bilan chiqadi
- `https://DOMEN/api/cars` JSON qaytaradi
- `https://DOMEN/.env` ochilmaydi

## Kod yangilanganda

```bash
cd /var/www/avto && git pull
composer install --no-dev --optimize-autoloader && npm ci && npm run build
php artisan migrate --force && php artisan optimize
chown -R www-data:www-data storage bootstrap/cache database
```

Zipni qayta ochmang: u serverdagi yangi bazani eskisi bilan almashtirib yuboradi.

## Zaxira

Har kuni bazadan nusxa oling, narx tarixini qayta yig'ib bo'lmaydi:

```bash
sqlite3 /var/www/avto/database/database.sqlite ".backup /root/avto-$(date +%F).sqlite"
```

## Bilib qo'ying

- Surat fonini kesish faqat Mac'da ishlaydi. Serverda yangi mashinaning fonli surati fonligicha qoladi.
- Rasmiy saytlar server IP'sini to'sib qo'yishi mumkin. Xatolar `storage/logs/laravel.log` da.
- Ayrim 3D modellar va ulardan olingan kadrlar notijorat (NC) litsenziyada: saytdan pul ishlashdan oldin tekshiring.
