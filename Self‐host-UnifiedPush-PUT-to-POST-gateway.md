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