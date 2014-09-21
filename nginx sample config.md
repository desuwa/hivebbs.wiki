```
upstream puma_hive {
  server unix:///var/www/hivebbs/tmp/puma.sock;
}

server {
  error_log   /var/log/nginx/hive.error.log;
  access_log  /var/log/nginx/hive.access.log;

  listen 80;

  server_name  bbs.neet.tv;

  root  /var/www/hivebbs/public;
  index  index.html;

  client_max_body_size 10M;

  gzip on;
  gzip_comp_level 5;
  gzip_min_length 1000;
  gzip_vary on;
  gzip_types  text/plain application/xml text/xml application/x-javascript
    application/rss+xml application/atom+xml text/css application/json;

  charset utf-8;

  add_header X-Frame-Options DENY;

  add_header Cache-Control public;

  location = /favicon.ico {
    access_log off;
    expires max;
  }

  location ~ \.(gif|png|jpg|webm|css|js)$ {
    access_log off;
    expires max;
  }

  expires epoch;

  try_files $uri @puma;

  location @puma {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass http://puma_hive;
  }
}
```