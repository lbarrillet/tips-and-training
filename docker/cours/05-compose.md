# 5. Infrastructure as Code avec Docker Compose

[⬅ Chapitre précédent](04-stockage.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](06-dockerfile.md)

## Pourquoi passer à l'Infrastructure as Code ?

Après quelques TP en ligne de commande, les limites sont évidentes :

- des commandes `docker run` **longues, peu lisibles et difficiles à maintenir** ;
- pour changer un paramètre, il faut **supprimer et recréer** le conteneur en retapant tout ;
- aucune trace de l'état voulu de l'infrastructure.

L'**Infrastructure as Code** (IaC) consiste à **décrire l'infrastructure dans un fichier texte** : services (conteneurs), réseaux, volumes, secrets. Ce fichier se versionne avec Git, se relit, se partage et se rejoue à l'identique.

Docker Compose, aujourd'hui intégré à Docker sous forme de plugin (`docker compose`), utilise le format **YAML**.

## Le YAML en 30 secondes

YAML (*YAML Ain't Markup Language*) décrit des structures de données. **L'indentation (en espaces, jamais en tabulations) a un sens.**

```yaml
# Scalaire
formation: Docker

# Liste
participants:
  - Alice
  - Bob
participants_bis: [Alice, Bob]   # écriture compacte équivalente

# Dictionnaire (paires clé/valeur)
session:
  titre: Docker initiation et approfondissement
  jours: 5
```

## Anatomie d'un fichier Compose

Fichier par défaut : `compose.yml` (ou `docker-compose.yml`). Un autre nom se précise avec `-f`.

```yaml
name: cache-dev                 # nom du projet

services:
  redis:
    image: redis:8.0-alpine
    container_name: redis
    hostname: redis
    volumes:
      - redis-data:/data        # volume
      - ./conf:/mnt:ro          # montage bind
    ports:
      - "6379:6379"
    environment:
      - REDIS_ARGS=--appendonly yes
    networks:
      appnet:
        ipv4_address: 172.30.0.150
    restart: unless-stopped

volumes:
  redis-data:

networks:
  appnet:
    driver_opts:
      com.docker.network.bridge.name: appnet1
    ipam:
      config:
        - subnet: 172.30.0.0/16
          gateway: 172.30.0.254
```

## Les commandes essentielles

```bash
docker compose config          # valide le fichier et affiche le résultat final
docker compose up -d           # crée et démarre toute la stack
docker compose ps              # conteneurs de la stack
docker compose logs -f         # logs de tous les services
docker compose down            # arrête et supprime conteneurs + réseaux
docker compose down -v         # ⚠️ supprime AUSSI les volumes, donc les données
docker compose ls              # liste des stacks Compose sur la machine
```

> 💡 Un répertoire = un projet Compose. Garder un seul fichier Compose par répertoire évite les mauvaises surprises.

## Variabiliser : le fichier `.env`

Les valeurs qui changent d'un environnement à l'autre (versions, adresses, ports, mots de passe) ne doivent pas être écrites en dur. On les place dans un fichier `.env`, à côté du `compose.yml`, lu automatiquement :

```bash
# .env
NGINX_TAG=1.28
WWW_PORT=8080
```

```yaml
# compose.yml
services:
  www:
    image: nginx:${NGINX_TAG}
    ports:
      - "${WWW_PORT}:80"
```

> 🔒 Le fichier `.env` contient souvent des secrets : il est ajouté au `.gitignore` et on versionne à la place un `.env.example` avec des valeurs factices.

## Surcharger : `compose.override.yml`

S'il existe, `compose.override.yml` est lu **automatiquement** après `compose.yml` et vient compléter ou remplacer ses valeurs. Exemple typique : le fichier principal décrit la production, l'override ajoute ce qui sert en développement (ports de debug, montage du code source).

## Variables d'environnement des conteneurs

Beaucoup d'images se configurent par **variables d'environnement** (la liste figure dans leur documentation sur Docker Hub). Par exemple, MariaDB refuse de démarrer sans mot de passe administrateur :

```bash
docker run -d --name db \
  -e MARIADB_ROOT_PASSWORD=<mot_de_passe> \
  -e MARIADB_DATABASE=app \
  mariadb:11.4

# ou depuis un fichier
docker run -d --name db --env-file db.env mariadb:11.4
```

## Limiter les ressources

Par défaut, un conteneur peut consommer **tout** le CPU et toute la RAM de l'hôte. Un seul conteneur défaillant peut donc pénaliser tous les autres.

```bash
docker stats                       # consommation en temps réel
docker update --cpus 0.2 load      # limiter à 20 % d'un CPU à chaud
```

Dans Compose :

```yaml
services:
  app:
    image: busybox:1.36
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 100M
```

---

[⬅ Chapitre précédent](04-stockage.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](06-dockerfile.md)
