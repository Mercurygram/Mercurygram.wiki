# Using Cloudflare Workers

This is totally free, since Cloudflare Workers Free tier gives you 100,000 requests per day, that should be enough for anybody for a private gateway.

To do that you need to register/login to https://www.cloudflare.com/, then you go to my [Cloudflare Workers Playground]( https://workers.cloudflare.com/playground#LYVwNgLglgDghgJwgegGYHsHALQBM4RwDcABAEbogB2+CAngLzbMutvvsDMA7AAwCM-ABydeAVgFCATMM4BOOQDZOnfpwAs6uULEAuDgcNseA2eMkyRC5ao1adAWABQAYXRUIAUw-YAIlABnGHQAqGh3XRIMLDwCYhIqOGBPBgAiKBpPAA8AOgArANTSVCgwbySU9MzcgtTnNw9vCGwAFToYT0i4GBgwKABjAih3ZDy4ADc4AP6EWAgAamB0XHBPZ2ds4KQSXE9UOHAIEgBvJwBIKboqfqjPCH6ACwAKBE8ARxBPAIgAShPzkgkKCoEgvd6fb45ZIQB7LEgAQgYDBIAHIAAoAVRaKL+pzOZ1eEBACCoCU8AHcSAAlL7BKgBTxPKjgMAAGn++MB3wIIACkXU4lZ5zOXMIRICLWyEEiqQAsndYbgSAA5dBHACCYDA6HJnlwqSF+IAvj8iACSEanIDzcDQa8Pl8IDl+qgclMAPIIADmcCoUAAXkN3AikSRUpKyl6EEkSPKAgyqF7PAhUrjhYTiaSqBTqbT3AymSz2XiRSRueL+bxOIbS+XeZKstKwwAxTBkKC4XZUA3Ck1m0uW62l-r5o7EsAkZHZykYqkAGTBDsh45+5pH9KOuG+AH1x5Odp4R7tZwBJNzAOlNJ7jnLwGGJZI5AJ9fqM-g-U1Wkhr0ckYLfGklyOKcc0AiEICeLcIF3BA2Q5M5oUVSJ0XdABlbEaweTw4F2BA+RIe1wJyLCcOTAIawoXA6EiQjHRySi6ENQE+y-c0MxJEg4HJOAwlue5nn-CAwMdT8ziNIVmKIZwjBkgwTEEERzGESx5CUFQ1E0bQxHqdwvB8fwghCMJhioSJohwfBCFIB9KmhHC4iKKJSnKZI0jIbUyDqVxdKaVp2k6TiehfIMqFGAJ3HWJxjlSYAeKobclhWMpUl0KpdhqQojWk2ScpYeSzAkZTZGsdS7C05hnCAA), press Deploy, set a short name (for example tg-p2p-gateway) and press Deploy.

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
    if ($request_method != PUT) {
      return 405;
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