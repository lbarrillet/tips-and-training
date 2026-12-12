# Image de démonstration : un serveur SSH sur base Debian.
# Objectif pédagogique : pratiquer les instructions du Dockerfile et l'optimisation des couches.

FROM debian:12

# Une seule couche : mise à jour, installation et nettoyage du cache apt
RUN apt-get update \
 && apt-get install -y --no-install-recommends openssh-server \
 && rm -rf /var/lib/apt/lists/* \
 && mkdir -p /run/sshd \
 && date > /tmp/date-install.log

# Documente le port d'écoute (ne le publie pas)
EXPOSE 22

# Vérifie que le démon SSH écoute bien
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD bash -c '</dev/tcp/127.0.0.1/22' || exit 1

# sshd en avant-plan (-D) : il devient le processus principal du conteneur
CMD ["/usr/sbin/sshd", "-D"]
