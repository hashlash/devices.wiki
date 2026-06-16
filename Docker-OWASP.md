## Image Vulnerability

### Docker Hub

Docker Hub have [static vulnerability scanning](https://docs.docker.com/docker-hub/repos/manage/vulnerability-scanning/#static-vulnerability-scanning) (enabled on official images and some others). This shows if any of the installed package versions are vulnerable.

[<img width="914" height="472.5" alt="image" src="https://github.com/user-attachments/assets/a583aa2b-8883-47c6-9b68-93c66a1136fa" />](https://hub.docker.com/layers/library/python/3.11-alpine/images/sha256-e1373832994419c3dd378d91e6ea71829bda4d486226d652d0d395b53b8b1d0a)

The vulnerable package can be fixed by updating the package on the Dockerfile.

Because of how Docker Hub allow [mutable tags](https://docs.docker.com/docker-hub/repos/manage/hub-images/immutable-tags/#enable-immutable-tags) by default, rebuilding a Dockerfile sometimes in the future might update the base image to the one that already have the vulnerability fix. But we might want to pin the [image digest](https://docs.docker.com/reference/dockerfile/#from) using `<image>@sha256:<digest>`.