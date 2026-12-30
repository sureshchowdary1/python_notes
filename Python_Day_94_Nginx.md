# Python Day 94 Notes: Nginx and Reverse Proxy

A **reverse proxy** receives public requests and forwards them to your app. It can handle HTTPS, static files and limits.
```nginx
server {
    listen 80;
    server_name example.com;
    client_max_body_size 5m;
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
Test with `nginx -t`, then reload.
**Practice:** serve your Angular build from `/`.
