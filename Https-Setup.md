Follow these instructions

https://certbot.eff.org/lets-encrypt/debianstretch-other

and use the `--standalone` install

Nginx config
```nginx
server {
    listen              443 ssl;
    ssl_certificate     /etc/letsencrypt/live/justbiapi.diduno.education/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/justbiapi.diduno.education/privkey.pem;

    location / {
        proxy_pass http://localhost:3000;
    }
}
```