## Reverse proxy:
- Bạn có thể sử dụng Nginx để reverse proxy cho ứng dụng nodejs của mình.
- Dễ cài đặt, hiệu xuất cao.
- Bạn có thể cài đặt bằng hướng dẫn sau: [Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04)
- Lưu ý khi khi cài đặt Nginx trước khi khởi động lại server bạn nên mở allow ssh `sudo ufw allow ssh` nếu không bạn sẽ bị chặn truy cập ssh vào máy chủ của mình.

> Sau đây là cấu hình cơ bản cho 1 ứng dụng Nodejs
```
map $sent_http_content_type $expires {
    "text/html"                 epoch;
    "text/html; charset=utf-8"  epoch;
    default                     off;
}

server {
    listen          80;             # the port nginx is listening on
    server_name     example.com;    # setup your domain here

    gzip            on;
    gzip_types      text/plain application/xml text/css application/javascript;
    gzip_min_length 1000;
    client_max_body_size 50M;

    location / {
        expires $expires;

        proxy_redirect                      off;
        proxy_set_header Host               $host;
        proxy_set_header X-Real-IP          $remote_addr;
        proxy_set_header X-Forwarded-For    $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto  $scheme;
        proxy_read_timeout          1m;
        proxy_connect_timeout       1m;
        proxy_pass                          http://127.0.0.1:4000; # set the address of the Node.js instance here
    }
}

```

## Database
> Chúng tôi sử dụng [Mongodb](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-20-04) cho ứng dụng của mình.
