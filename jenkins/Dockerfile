# Jenkins LTS avec Java 17
FROM jenkins/jenkins:lts-jdk17

# Passer en root pour installer Maven et le client Docker
USER root

# Maven (pour construire BeeStore) et outils de base
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        maven \
        ca-certificates \
        curl \
    && rm -rf /var/lib/apt/lists/*

# Client Docker (sans le moteur Docker) depuis le dépôt officiel Docker
RUN install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/debian/gpg \
        -o /etc/apt/keyrings/docker.asc \
    && . /etc/os-release \
    && echo "deb [signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
$VERSION_CODENAME stable" \
        > /etc/apt/sources.list.d/docker.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends docker-ce-cli \
    && rm -rf /var/lib/apt/lists/*

# Installation des plugins Jenkins listés dans plugins.txt
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt

# Revenir à l'utilisateur Jenkins
USER jenkins