References:
- https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
- https://github.com/OWASP/Docker-Security/blob/main/dist/owasp-docker-security.pdf ([viewer](https://docs.google.com/viewer?url=https://github.com/OWASP/Docker-Security/raw/main/dist/owasp-docker-security.pdf))

Tools:
- https://github.com/OWASP/DockSec

## Image Vulnerability

### Docker Hub

Docker Hub have [static vulnerability scanning](https://docs.docker.com/docker-hub/repos/manage/vulnerability-scanning/#static-vulnerability-scanning) (enabled on official images and some others). This shows if any of the installed package versions are vulnerable.

[<img width="914" height="472.5" alt="image" src="https://github.com/user-attachments/assets/a583aa2b-8883-47c6-9b68-93c66a1136fa" />](https://hub.docker.com/layers/library/python/3.11-alpine/images/sha256-e1373832994419c3dd378d91e6ea71829bda4d486226d652d0d395b53b8b1d0a)

The vulnerable package can be fixed by updating the package on the Dockerfile.

Because of how Docker Hub allow [mutable tags](https://docs.docker.com/docker-hub/repos/manage/hub-images/immutable-tags/#enable-immutable-tags) by default, rebuilding a Dockerfile sometimes in the future might update the base image to the one that already have the vulnerability fix. But we might want to pin the [image digest](https://docs.docker.com/reference/dockerfile/#from) using `<image>@sha256:<digest>`.

## Networking

### Limit Internet Access

The simplest way is to disable networking altogether using the [`none`](https://docs.docker.com/engine/network/drivers/none/) network.

```console
$ docker run --rm --network none alpine:3.24.1
```

Checking

```console
$ # internet access allowed
$ docker run --rm alpine:3.24.1 nc -zv hub.docker.com 443
hub.docker.com (172.64.144.69:443) open
$ sudo docker run --rm alpine:3.24.1 nc -zv 8.8.8.8 443
8.8.8.8 (8.8.8.8:443) open

$ # internet access disabled
$ docker run --rm --network none alpine:3.24.1 nc -zv hub.docker.com 443
nc: bad address 'hub.docker.com'
$ docker run --rm --network none alpine:3.24.1 nc -zv 8.8.8.8 443
nc: 8.8.8.8 (8.8.8.8:443): Network unreachable
```