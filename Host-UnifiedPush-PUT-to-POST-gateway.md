# Using Cloudflare Workers

This is totally free, since Cloudflare Workers Free tier gives you 100,000 requests per day, that should be enough for anybody for a private gateway.

To do that you need to register/login to https://www.cloudflare.com/, then you go to my [Cloudflare Workers Playground](https://workers.cloudflare.com/playground?name=p2p-gateway#LYVwNgLglgDghgJwgegGYHsHALQBM4RwDcABAEbogB2+CAngLzbPYDmApgMYDW6GWFarTq4ADKgCc7MhICsqACxkA7GQDMANlkSNE1ACYJ+9rgWo1y9nE4AuFiw48+mYIJqIR4qTPlLVm7V0DIxMzCytOAFgAKABhdCoIdkTsABEoAGcYdAyoaASbEn4cfEJSKjhgdgYAIigadgAPADoAKwya0lQoMGTK6rqGlvaamPjE5IhsABU6GHZCuBgYMChOAigE5Fa4ADc4DM4EWAgAamB0XHB2GJim7KQSXHZUOHAIEgBvaIBIA7oqJwiuwIJwABYACgQ7AAjiB2BkIABKL6-EgkKCoEhQ2HwxHNKoQMGXEgAQgYDBIAHIAAoAVWmVJR3x+P2hEBACCoJCo7AA7iQAEoI7JUDLsCFUcBgAA0qNZ6MRBBAGUKClEshlvx+isIHIy0yaEEKNQAsiDibgSAA5dAfACCYDA6D5JhqWtZAF8kUQ0SRPdF0X7MdjoXCERBmpxUM0DgB5BCsOBUKAALw2CTJFJINUNvVYCEqJHNGXFVA4CBqzO17M53N5AuFWQS4sl0rlLJ1JCV+rVojUHq7PZVhsaxpzADFMGQoLhnlR3drvb6uwGg13OC2PpywCRKQ2SHTBQAZHHh-E7pF+zdij64REAfR3e6eXEu7CPAEl4sBRZMITuzTwESFRVM0GSrJwEoAIxIj6gYkNeW4kNkiLCueHz7vyQq4hGEL3hAT4ILK8o-ISlqFLScYAMqMoOYJWM8CCqiQYZ4pGDFwExGSDhQuB0IUbERs0fF0B66LLghfq1lyJBwHycB5MCoKQqhEDoex8E-J6WoSUQMT2Mwji8MUbjCGIkjSHIigqOoWg6HohjGKY5iWNYYwJEkKTpM2uT5FQhTFHgBDEDy-S1ISXEhZ0RQ9H0VS1GQzpkKMcSeZMMxzAscnLJBGZUNsGQJLc0SfDUwCKVQD4XFcvQ1DYgzPMMHSegZhnGc4AiUO49AWd41l+HZgSOSELnhNYzAxEAA), press Deploy, set a short name (for example tg-p2p-gateway) and press Deploy.

Now you can just use the url shown after _Preview your Worker_ (for example: https://tg-p2p-gateway.your_username.workers.dev/) as _UnifiedPush PUT to POST gateway_ in _Notifications and Sounds_ Mercurygram settings.

Done!

# Self-hosted on VPS / server

Inside https://github.com/drizzt/Mercurygram/tree/Mercurygram/Gateways you can find 2 different UnifiedPush PUT to POST implementations.

If you are not a power user, I suggest you to start with Python implementation.

To use it on your server, you need to install the required python libraries and to run it via gunicorn.
The gateway also needs to listen to the a standard port (80 for http, 443 for https) and so a reverse proxy (like nginx) is usually needed.

So, to recap:

```
$ pip install gunicorn httpx starlette uvicorn[standard] uvloop
$ mkdir -p p2p-gateway
$ cd p2p-gateway
$ wget https://raw.githubusercontent.com/drizzt/Mercurygram/Mercurygram/Gateways/Python/main.py
$ chmod +x main.py
$ gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
```

Now you need to configure [nginx](https://wiki.archlinux.org/title/Nginx) or your reverse proxy server to point to 127.0.0.1:8000:

```
server {
  listen 80;
  listen [::]:80;
  server_name your_host_or_ip;

  location / {
    limit_except PUT POST {
        deny all;
    }

    proxy_pass http://127.0.0.1:8000;
    proxy_http_version 1.1;
  }
}
```

Test it by setting http://your_host_or_ip/ as P2P gateway and, if it works, just run gunicon as a daemon:

ctrl + c
```
$ gunicorn -D -w 4 -k uvicorn.workers.UvicornWorker main:app
```

Ideally you should use systemd or your init system to avoid run it manually each time.

For more information:

https://docs.gunicorn.org/en/stable/deploy.html  
https://www.uvicorn.org/deployment/