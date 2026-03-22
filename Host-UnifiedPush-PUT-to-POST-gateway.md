# Using Cloudflare Workers

This is totally free, since Cloudflare Workers Free tier gives you 100,000 requests per day, that should be enough for anybody for a private gateway.

To do that you need to register/login to https://www.cloudflare.com/, then you go to my [Cloudflare Workers Playground](https://workers.cloudflare.com/playground#LYVwNgLglgDghgJwgegGYHsHALQBM4RwDcABAEbogB2+CAngLzbPYDmApgMYDW6GWFarToA2dgE4ADKnEjJcLgCYA7IoAsAZgAccSZJEBWZWrKTx2g7IBcLFhx59MwQTUSiJ02fKWrNOvYbGpuZaliIAsABQAMLoVBDs8dgAIlAAzjDoaVDQcVYk-Dj4hKRUcMDsDABEUDTsAB4AdABWaVWkqFBgieWVNXVNrVVRsfGJENgAKnQw7PlwMDBgUJwEUHHIzXAAbnBpnAiwEADUwOi44OxRUQ2ZSCS47Khw4BAkAN6RAJB7dFScBXYEE4AAsABQIdgARxA7DSEAAlB9viQSFBUCQIdDYfDGhUICDziQAIQMBgkADkAAUAKqTClIz5fL6QiAgBBUEhUdgAdxIACU4ZkqGl2GCqOAwAAaZHM1HwgggNL5NSSAxS75feWENlpSYNCD5KoAWSBhNwJAAcug3gBBMBgdA89i4Koa5kAXwRRBRJA9kVRvvRmMhMLhEEanFQjT2AHkEKw4FQoAAvNZxElkkhVfXdVgIcokU1pUVUDgIKqMzWs9mc7l8wUZOKi8WSmVMrUkBW6lWSDTuzvdpX6+qG7MAMUwZCguEeVDdmq9Ps7-sDnc4zbe7LAJHJ9ZINP5ABksWHcduEb6NyK3rh4QB9be7h5cc7sQ8ASViwGF4zB28aeACTKCpGjSZZODFABGBFvQDEgr03EhMnhQUzzePdeQFbFwzBO8IEfBBpVlL58XNfJqVjABlekBxBdg4EeBBlRIUMcQjejGPYZiBwoXA6HyNjw0aPi6HdVEl3g30aw5Eg4B5OAckBYFwRQiA0PYuCvg9DUJKIKJbGYexeEKFxhDEKQZDkBROBUdRtF0fQjBMMwLFkEY4gSJJUibbJciofJCjwAhiC5XpqnxRiQvaAouh6CpqjIR0yGGGJPPGKYZjmOTFgg9MqE2NI4muSJ3iqYBFKoe8zguboqisfpHkGNoPQMwzjMcARKFcegLM8ayfHs-wnKCVzQlkZgoiAA), press Deploy, set a short name (for example tg-p2p-gateway) and press Deploy.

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