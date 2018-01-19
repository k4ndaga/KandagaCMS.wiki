## NGINX Unicorn Configuration

Standard configuration for NGINX at `/etc/nginx/site-available/[default]`

### NGINX Unicorn for Development
```
upstream staging {
  server unix:/home/deploy/KandagaCMS.dev/current/tmp/sockets/unicorn-staging.socket fail_timeout=0;
}

server {
  listen 80;
  server_name dev.kandagacms.io;
  root /home/deploy/KandagaCMS.dev/current/public;

  client_max_body_size 300M;
  keepalive_timeout 120;
  send_timeout 120;
  underscores_in_headers on;

  error_page 500 /500.html;
  try_files /system/maintenance.html $uri/index.html $uri @unicorn;

  proxy_http_version 1.1;
  chunked_transfer_encoding off;
  proxy_buffering off;
  proxy_cache off;

  proxy_connect_timeout 43200000;
  proxy_read_timeout    43200000;
  proxy_send_timeout    43200000;

  location ~ ^/(assets)/ {
    root /home/deploy/KandagaCMS.dev/current/public;
    gzip_static on;
    expires 1y;
    add_header Cache-Control public;
    break;
  }

  location @unicorn {
    proxy_set_header X-Request-Start "t=${msec}000";
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass http://staging;
  }

  if ($http_user_agent ~* (EasouSpider) ) {
    return 403;
  }

}

server{
  listen 443;
  ssl on;
  ssl_certificate     /etc/ssl/star_kandagacms_io.pem;
  ssl_certificate_key /etc/ssl/kandagacms.key;

  server_name dev.kandagacms.io;
  root /home/deploy/KandagaCMS.dev/current/public;

  client_max_body_size 300M;
  keepalive_timeout 120;
  send_timeout 120;

  error_page 500 /500.html;
  try_files /system/maintenance.html $uri/index.html $uri @unicorn;

  proxy_http_version 1.1;
  chunked_transfer_encoding off;
  proxy_buffering off;
  proxy_cache off;

  proxy_connect_timeout 43200000;
  proxy_read_timeout    43200000;
  proxy_send_timeout    43200000;

  location ~ ^/(assets)/ {
    root /home/deploy/KandagaCMS.dev/current/public;
    gzip_static on;
    expires 1y;
    add_header Cache-Control public;
    break;
  }

  location @unicorn {
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Request-Start "t=${msec}000";
    proxy_set_header X-Forwarded-Forr $proxy_add_x_forwarded_for;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass http://staging;
  }

  if ($http_user_agent ~* (EasouSpider) ) {
    return 403;
  }

}
```

### NGINX for Unicorn Production
```
upstream production {
  server unix:/home/deploy/KandagaCMS/current/tmp/sockets/unicorn-production.socket fail_timeout=0;
}

server {
  listen 80;
  server_name kandagacms.io;
  root /home/deploy/KandagaCMS/current/public;

  client_max_body_size 300M;
  keepalive_timeout 120;
  send_timeout 120;
  underscores_in_headers on;

  error_page 500 /500.html;
  try_files /system/maintenance.html $uri/index.html $uri @unicorn;

  proxy_http_version 1.1;
  chunked_transfer_encoding off;
  proxy_buffering off;
  proxy_cache off;

  proxy_connect_timeout 43200000;
  proxy_read_timeout    43200000;
  proxy_send_timeout    43200000;

  location ~ ^/(assets)/ {
    root /home/deploy/KandagaCMS/current/public;
    gzip_static on;
    expires 1y;
    add_header Cache-Control public;
    break;
  }

  location @unicorn {
    proxy_set_header X-Request-Start "t=${msec}000";
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass http://production;
  }

  if ($http_user_agent ~* (EasouSpider) ) {
    return 403;
  }

}

server{
  listen 443;
  ssl on;
  ssl_certificate     /etc/ssl/star_kandagacms_io.pem;
  ssl_certificate_key /etc/ssl/kandagacms.key;

  server_name kandagacms.io;
  root /home/deploy/KandagaCMS/current/public;

  client_max_body_size 300M;
  keepalive_timeout 120;
  send_timeout 120;

  error_page 500 /500.html;
  try_files /system/maintenance.html $uri/index.html $uri @unicorn;

  proxy_http_version 1.1;
  chunked_transfer_encoding off;
  proxy_buffering off;
  proxy_cache off;

  proxy_connect_timeout 43200000;
  proxy_read_timeout    43200000;
  proxy_send_timeout    43200000;

  location ~ ^/(assets)/ {
    root /home/deploy/KandagaCMS/public;
    gzip_static on;
    expires 1y;
    add_header Cache-Control public;
    break;
  }

  location @unicorn {
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Request-Start "t=${msec}000";
    proxy_set_header X-Forwarded-Forr $proxy_add_x_forwarded_for;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass http://production;
  }

  if ($http_user_agent ~* (EasouSpider) ) {
    return 403;
  }

}
```

### Check Configuration (Test Validation)
```
sudo nginx -t                    ## or
sudo /etc/init.d/nginx -t
```

### Reload NGINX
```
sudo service nginx reload        ## or
sudo /etc/init.d/nginx reload
```

### Restart NGINX
```
sudo service nginx restart       ## or
sudo /etc/init.d/nginx restart
```

### Start | Stop NGINX
```
sudo service nginx start         ## or
sudo /etc/init.d/nginx start

sudo service nginx stop          ## or
sudo /etc/init.d/nginx stop
```