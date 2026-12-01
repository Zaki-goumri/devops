FROM jenkins/jenkins:2.580.2-lts-jdk21
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl gnupg \
 && install -m 0755 -d /etc/apt/keyrings \
 && curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc \
 && echo "deb [signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo $VERSION_CODENAME) stable" > /etc/apt/sources.list.d/docker.list \
 && apt-get update \
 && apt-get install -y --no-install-recommends docker-ce-cli docker-buildx-plugin gettext-base \
 && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL https://github.com/digitalocean/doctl/releases/download/v2.5.2/doctl-2.5.2-linux-amd64.tar.gz | tar -xz -C /usr/local/bin doctl
