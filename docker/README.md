# 🐳 Docker : de l'initiation à l'orchestration


> **Environnement de travail :** VM Debian en local, puis cluster de 3 VM pour la partie Swarm
> **Fil rouge :** déployer pas à pas une stack web **LEMP** (Linux, Nginx, MariaDB, PHP), d'abord à la main, puis en *Infrastructure as Code*, puis en cluster

---


| Domaine | Compétences |
|---|---|
| **Fondamentaux** | Expliquer la différence conteneur / VM, le rôle du noyau Linux (namespaces, cgroups), l'architecture client / démon |
| **Exploitation** | Gérer images, conteneurs, logs, `exec`, copies de fichiers, nettoyage (`prune`) |
| **Réseau** | Créer des réseaux dédiés avec adressage fixe et DNS interne, publier des ports, segmenter les flux |
| **Stockage** | Persister des données avec volumes et montages *bind*, partager un stockage en cluster via NFS |
| **Infrastructure as Code** | Décrire une stack complète en YAML avec Docker Compose, la variabiliser (`.env`), la surcharger |
| **Construction d'images** | Écrire un Dockerfile optimisé (couches, cache, `CMD` / `ENTRYPOINT`, healthcheck) |
| **Exposition** | Mettre en place un reverse-proxy (Traefik) pour router par nom de domaine |
| **Sécurité** | Appliquer les recommandations ANSSI : utilisateur non-root, *capabilities*, AppArmor, seccomp, scan d'images, mode *rootless* |
| **Orchestration** | Monter un cluster Docker Swarm à 3 nœuds, déployer des stacks, gérer réplicas, secrets et contraintes de placement |

---

## Le fil rouge en un schéma

Chaque étape répond à une limite de l'étape précédente. 

```mermaid
flowchart LR
    A["1. Conteneurs lancés<br/>à la main"] -->|"Pas de DNS,<br/>IP qui changent"| B["2. Réseau dédié<br/>IP fixes + DNS"]
    B -->|"Fichiers perdus<br/>à chaque recréation"| C["3. Volumes et<br/>montages bind"]
    C -->|"Commandes longues,<br/>peu maintenables"| D["4. Docker Compose<br/>(IaC)"]
    D -->|"Un port par service"| E["5. Reverse-proxy<br/>Traefik"]
    E -->|"Un seul serveur =<br/>point de panne unique"| F["6. Cluster<br/>Docker Swarm"]
```

---

## Sommaire

### Le cours

1. [Fondamentaux : conteneurs, VM et architecture Docker](cours/01-fondamentaux.md)
2. [Images et conteneurs : le cycle de vie](cours/02-images-et-conteneurs.md)
3. [Réseaux Docker](cours/03-reseaux.md)
4. [Persistance des données : volumes et montages bind](cours/04-stockage.md)
5. [Infrastructure as Code avec Docker Compose](cours/05-compose.md)
6. [Construire ses images : le Dockerfile](cours/06-dockerfile.md)
7. [Exposer ses services : le reverse-proxy Traefik](cours/07-reverse-proxy.md)
8. [Sécuriser Docker](cours/08-securite.md)
9. [Orchestration avec Docker Swarm](cours/09-swarm.md)

### La pratique

- Synthèse des travaux pratiques : la stack LEMP, du `docker run` au cluster
  - [`tp/lemp/`](tp/lemp/) : la stack LEMP en Compose, variabilisée, derrière Traefik
  - [`tp/image-ssh/`](tp/image-ssh/) : construction d'une image personnalisée
  - [`tp/lemp-swarm/`](tp/lemp-swarm/) : la même stack déployée sur un cluster Swarm, avec secret et stockage NFS

---

## Références

- [Recommandations de sécurité relatives au déploiement de conteneurs Docker (ANSSI)](https://www.ssi.gouv.fr/guide/recommandations-de-securite-relatives-au-deploiement-de-conteneurs-docker/)
- [Documentation officielle Docker](https://docs.docker.com/)
- [Référence du format Compose](https://docs.docker.com/reference/compose-file/)
