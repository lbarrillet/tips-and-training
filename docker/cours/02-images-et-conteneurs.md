# 2. Images et conteneurs : le cycle de vie

[⬅ Chapitre précédent](01-fondamentaux.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](03-reseaux.md)

## L'image : un modèle immuable

> Une image est à un conteneur ce qu'un exécutable est à un processus.

- On ne peut créer un conteneur que si l'image est disponible localement (Docker la télécharge si besoin).
- Une image est **immuable** : rien de ce qui se passe dans un conteneur ne la modifie.
- Elle est composée de **couches** (*layers*) superposées en lecture seule. Le conteneur ajoute au-dessus une fine couche en écriture, qui disparaît avec lui.

```mermaid
flowchart TB
    W["Couche d'écriture du conteneur<br/>(éphémère)"]
    L3["Couche 3 : configuration de l'application"]
    L2["Couche 2 : paquets installés"]
    L1["Couche 1 : système de base (ex. Debian, Alpine)"]
    W --- L3 --- L2 --- L1
    style W stroke-dasharray: 5 5
```

Ce mécanisme (OverlayFS) permet à plusieurs conteneurs de **partager les mêmes couches** : on économise disque et temps de téléchargement.

### Gérer les images

```bash
docker pull nginx:1.28                       # télécharger une image (nom:tag)
docker image ls                              # lister
docker image rm nginx:1.28                   # supprimer (alias : docker rmi)
docker image inspect nginx:1.28              # détails en JSON

# Exporter / importer une image (ex. pour une machine sans accès Internet)
docker image save nginx:1.28 -o nginx-1.28.tar
docker image load -i nginx-1.28.tar
```

`inspect` combiné à `jq` ou à `--format` permet d'extraire une information précise :

```bash
docker image inspect nginx:1.28 | jq -r '.[0].RootFS.Layers[]'     # liste des couches
docker image inspect busybox:1.28 --format '{{.Config.Cmd}}'       # commande lancée par défaut
```

### Choisir une image de base

Beaucoup d'images reposent sur une distribution complète (historiquement Debian). Inconvénients : **taille** et **surface d'attaque** (outils embarqués inutiles, donc vulnérabilités potentielles).

La tendance : préférer des bases **Alpine** (quelques Mo), voire **distroless** (uniquement l'application et ses dépendances, sans shell ni gestionnaire de paquets).

## Le conteneur : cycle de vie

```mermaid
stateDiagram-v2
    [*] --> Créé : docker create
    Créé --> EnCours : docker start
    [*] --> EnCours : docker run
    EnCours --> EnPause : docker pause
    EnPause --> EnCours : docker unpause
    EnCours --> Arrêté : docker stop / fin du processus
    Arrêté --> EnCours : docker start
    Arrêté --> [*] : docker rm
```

> Un conteneur vit tant que son **processus principal** tourne. Quand ce processus se termine, le conteneur s'arrête.

### Lancer un conteneur

```bash
docker run -d --name www --rm nginx:1.28
```

| Option | Effet |
|---|---|
| `-d` / `--detach` | Lance en arrière-plan |
| `--name` | Donne un nom choisi (sinon nom aléatoire) |
| `--rm` | Supprime le conteneur automatiquement à son arrêt |
| `-it` | Mode interactif avec terminal (pour un shell) |

On peut **remplacer la commande par défaut** de l'image en l'ajoutant après le nom de l'image :

```bash
docker run -d --name busy busybox:1.28 sleep infinity
```

### Observer et administrer

```bash
docker ps                      # conteneurs actifs
docker ps -a                   # tous, y compris arrêtés
docker ps -aq                  # uniquement les identifiants

docker logs -f www             # suivre les logs (ils disparaissent avec le conteneur)
docker exec www hostname       # exécuter une commande dans le conteneur
docker exec -it www bash       # ouvrir un shell

docker cp index.html www:/usr/share/nginx/html/      # copier vers le conteneur
docker cp www:/etc/nginx/conf.d/default.conf .       # copier depuis le conteneur

docker stop | start | restart | pause | unpause www
```

### Nettoyer

```bash
docker rm www                  # supprimer un conteneur arrêté (-f pour forcer)
docker container prune         # supprimer tous les conteneurs arrêtés
docker rm -f $(docker ps -aq)  # tout supprimer (à manier avec précaution)
```

### Figer un conteneur en image (à éviter en production)

```bash
docker commit www mon-nginx:1.0
```

Pratique pour tester, mais **non reproductible** : on ne sait plus comment l'image a été construite. La bonne méthode est le **Dockerfile** (chapitre 6).

---

[⬅ Chapitre précédent](01-fondamentaux.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](03-reseaux.md)
