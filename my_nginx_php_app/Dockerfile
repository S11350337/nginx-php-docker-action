FROM ubuntu:24.04

LABEL maintainer="xm811190@gmail.com"

RUN apt-get update && apt-get install -y \
    nginx \
    php-fpm \
    php-cli \
 && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /var/www/html
RUN printf "<?php\n  date_default_timezone_set('Asia/Taipei');\n  echo '<h1>S11350337 陳冠杰</h1>';\n  echo '<p>現在時間：'.date('Y-m-d H:i:s').'</p>'; \n?>\n" \
    > /var/www/html/index.php

# ******** 修正後的單行 Nginx 設定 ********
RUN echo "server { listen 80 default_server; listen [::]:80 default_server; root /var/www/html; index index.php index.html index.htm; server_name _; location / { try_files \$uri \$uri/ =404; } location ~ \.php\$ { include snippets/fastcgi-php.conf; fastcgi_pass unix:/run/php/php8.3-fpm.sock; } location ~ /\.ht { deny all; } }" > /etc/nginx/sites-available/default
# ****************************************

WORKDIR /var/www/html
EXPOSE 80

RUN echo '#!/bin/bash\n\
service php8.3-fpm start\n\
nginx -g "daemon off;"\n' > /start.sh && chmod +x /start.sh

CMD ["/start.sh"]