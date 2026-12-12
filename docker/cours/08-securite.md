# 8. Sécuriser Docker

[⬅ Chapitre précédent](07-reverse-proxy.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](09-swarm.md)

Ce chapitre s'appuie sur le guide de l'ANSSI : [Recommandations de sécurité relatives au déploiement de conteneurs Docker](https://www.ssi.gouv.fr/guide/recommandations-de-securite-relatives-au-deploiement-de-conteneurs-docker/).

## Le point faible de départ

Dans une installation classique, le démon `dockerd` **tourne en root**. Toute personne qui peut lui parler (membre du groupe `docker`, accès à la socket, API exposée) a donc, de fait, les droits root sur l'hôte.

Et comme les conteneurs **partagent le noyau de l'hôte**, une faille dans le noyau ou une configuration trop permissive peut permettre de « s'évader » d'un conteneur.

La sécurité repose donc sur **plusieurs lignes de défense** superposées.

```mermaid
flowchart TB
    A["Processus dans le conteneur"] --> B["Utilisateur non-root<br/>(--user, USER)"]
    B --> C["Capabilities réduites<br/>(--cap-drop ALL)"]
    C --> D["Profil seccomp<br/>(filtre les appels système)"]
    D --> E["Profil AppArmor / SELinux<br/>(contrôle d'accès obligatoire)"]
    E --> F["Namespaces + cgroups"]
    F --> G["Noyau de l'hôte à jour"]
```

## Les bonnes pratiques essentielles

### Hôte et démon

- **Mettre à jour** régulièrement le noyau Linux et Docker.
- **Ne pas exposer l'API Docker sur le réseau.** Par défaut, elle n'écoute que sur la socket Unix `/run/docker.sock` : surveiller ses droits.
  - Si une exposition est vraiment nécessaire : jamais en HTTP clair (port 2375), toujours en **TLS avec authentification par certificat** (port 2376), ou via un **tunnel SSH**.
- Limiter l'appartenance au groupe `docker`.

### Conteneurs

- **Ne pas exécuter en root** quand c'est possible : `docker run --user 1000:1000 ...` ou `USER` dans le Dockerfile. (Certaines applications l'exigent, malheureusement.)
- **Bannir `--privileged`** : ce mode lève toutes les protections.
- **Limiter les ressources** (CPU, RAM) pour éviter qu'un conteneur affame les autres.
- **Système de fichiers en lecture seule** (`read_only: true` dans Compose), avec des exceptions ciblées via `tmpfs`. Monter les volumes en `:ro` quand c'est possible.

### Réseau

- Ne placer sur un même réseau que les conteneurs **qui doivent réellement communiquer**.
- Désactiver la communication inter-conteneurs (ICC) quand elle n'est pas nécessaire :

```yaml
networks:
  appnet:
    driver_opts:
      com.docker.network.bridge.enable_icc: "false"
```

### Journalisation

- Les logs **disparaissent avec le conteneur** : les externaliser (syslog, ELK / Graylog, Fluentd, Loki...).
- Limiter la taille et le nombre des fichiers de logs pour ne pas saturer le disque.

### Images

- Utiliser des images **officielles ou maîtrisées**, avec des **tags précis** (pas `latest`).
- **Scanner les images** à la recherche de vulnérabilités connues, par exemple avec Trivy :

```bash
docker run --rm -v /run/docker.sock:/var/run/docker.sock aquasec/trivy image nginx:1.28
```

## Les lignes de défense du noyau

### Capabilities

Les droits de root sont découpés en une quarantaine de **capabilities** (`man capabilities`) : `NET_ADMIN` pour configurer le réseau, `CHOWN` pour changer un propriétaire, etc. Docker n'en accorde qu'une partie par défaut.

Bonne pratique : **tout retirer, puis n'ajouter que le nécessaire**.

```bash
docker run --rm -it --cap-drop ALL --cap-add NET_ADMIN busybox:1.36
```

### AppArmor / SELinux : le contrôle d'accès obligatoire

Ces modules de sécurité du noyau appliquent un modèle **MAC** (*Mandatory Access Control*) : des règles imposées par l'administrateur, que même root ne peut contourner. À l'inverse du modèle **DAC** classique (`chmod`, `chown`), où le propriétaire décide.

| Module | Distributions |
|---|---|
| SELinux | Red Hat, Rocky, Alma, Fedora |
| AppArmor | Debian, Ubuntu, SUSE |

Docker applique un profil AppArmor par défaut (`docker-default`). On peut écrire un profil sur mesure, par exemple pour un Nginx qui n'a le droit d'écrire que son fichier PID et à qui l'on interdit l'accès à un shell :

```text
profile docker-nginx flags=(attach_disconnected,mediate_deleted) {
  #include <abstractions/base>
  network inet tcp,
  deny network raw,
  file,
  deny /etc/** wl,
  deny /usr/** wl,
  /var/run/nginx.pid w,
  /usr/sbin/nginx ix,
  deny /usr/bin/sh mrwklx,
  deny /usr/bin/dash mrwklx,
  capability net_bind_service,
  capability setuid,
  capability setgid,
  deny mount,
  # ...
}
```

```bash
sudo apparmor_parser -r docker-nginx.profile     # charger le profil
sudo aa-status                                   # vérifier
docker run --security-opt apparmor=docker-nginx -d nginx:1.28
```

### Seccomp : filtrer les appels système

Seccomp autorise ou interdit des **appels système** précis. Le profil par défaut de Docker en bloque déjà une quarantaine parmi les plus dangereux ([liste](https://docs.docker.com/engine/security/seccomp/)).

Exemple de profil qui interdit la création de répertoires et l'ouverture de connexions réseau :

```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "syscalls": [
    { "names": ["mkdir", "mkdirat"], "action": "SCMP_ACT_ERRNO" },
    { "names": ["socket", "connect"], "action": "SCMP_ACT_ERRNO" }
  ]
}
```

```bash
docker run --rm -it --security-opt seccomp=profil.json alpine:3.21
```

## Aller plus loin : réduire les privilèges du démon

| Mode | Principe | Limite |
|---|---|---|
| **userns-remap** | Root dans le conteneur = utilisateur sans privilège sur l'hôte (plages définies dans `/etc/subuid`). Activé via `"userns-remap": "default"` dans `/etc/docker/daemon.json` | Le démon reste root |
| **Rootless** | Le démon lui-même tourne sous un utilisateur normal (`dockerd-rootless-setuptool.sh install`) | Quelques fonctionnalités réseau et de stockage limitées |

---

[⬅ Chapitre précédent](07-reverse-proxy.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](09-swarm.md)
