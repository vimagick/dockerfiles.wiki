Welcome to the vimagick/dockerfiles wiki!
=========================================

Dockerfile Best Practices
-------------------------

- Have a fast internet
- Read this [article](https://docs.docker.com/engine/articles/dockerfile_best-practices/)
- Use `alpine` or `debian` as base image
- Avoid unnecessary softwares/layers
- Always `RUN set -xe && ...` to verbose
- Use `docker-compose` to manage
- Use official docker images
