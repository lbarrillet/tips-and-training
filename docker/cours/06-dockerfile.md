# 6. Construire ses images : le Dockerfile

[⬅ Chapitre précédent](05-compose.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](07-reverse-proxy.md)

## Deux façons de créer une image

| Méthode | Reproductible ? | Usage |
|---|---|---|
| `docker commit` | ❌ Non, on ne sait pas comment l'image a été obtenue | Dépannage, expérimentation |
| `docker build` + **Dockerfile** | ✅ Oui, la recette est un fichier texte versionné | Toujours |

```bash
docker build -t mon-image:0.1 .                     # "." = contexte de build (répertoire)
docker build -t mon-image:0.1 -f autre.Dockerfile .
```

## Les instructions principales

| Instruction | Rôle |
|---|---|
| `FROM` | Image de base sur laquelle on construit |
| `RUN` | Exécute une commande pendant la construction (installation de paquets...) |
| `COPY` | Copie des fichiers du contexte de build vers l'image |
| `ADD` | Comme `COPY`, mais accepte une URL et décompresse les archives tar. Préférer `COPY` sauf besoin précis |
| `WORKDIR` | Définit le répertoire courant (le crée si besoin) |
| `ENV` | Définit une variable d'environnement, présente aussi à l'exécution |
| `ARG` | Variable disponible **uniquement pendant le build**, passée par `--build-arg` (valeur par défaut possible : `ARG VERSION=1.0`) |
| `EXPOSE` | Documente le port sur lequel écoute le service (ne publie rien) |
| `USER` | Utilisateur qui exécutera les commandes suivantes et le conteneur |
| `HEALTHCHECK` | Commande de vérification de l'état de santé |
| `ENTRYPOINT` | Programme lancé au démarrage du conteneur |
| `CMD` | Commande par défaut, ou arguments par défaut de l'`ENTRYPOINT` s'il existe |

### `ENTRYPOINT` ou `CMD` ?

- **`CMD` seul** : commande par défaut, entièrement remplacée si on en passe une à `docker run`.
- **`ENTRYPOINT` + `CMD`** : `ENTRYPOINT` fixe le programme, `CMD` fournit ses arguments par défaut, remplaçables.

```dockerfile
ENTRYPOINT ["ping"]
CMD ["-c", "3", "localhost"]
# docker run mon-ping              -> ping -c 3 localhost
# docker run mon-ping 1.1.1.1      -> ping 1.1.1.1
```

## Couches et optimisation

Chaque instruction `RUN`, `COPY` ou `ADD` crée une **couche**. Pour une image légère et rapide à construire :

- **regrouper les commandes** liées dans un même `RUN` et **nettoyer dans la même couche** (un fichier supprimé dans une couche suivante occupe toujours de la place) ;
- placer en premier ce qui change rarement (installation des paquets), en dernier ce qui change souvent (le code), pour profiter du **cache** ;
- choisir une base minimale (Alpine, distroless).

```dockerfile
# ❌ 3 couches, cache apt conservé dans l'image
RUN apt update
RUN apt -y install openssh-server
RUN rm -rf /var/lib/apt/lists/*

# ✅ 1 couche, propre
RUN apt-get update \
 && apt-get install -y --no-install-recommends openssh-server \
 && rm -rf /var/lib/apt/lists/*
```

L'outil open source **dive** permet de visualiser les couches d'une image et ce que chacune contient :

```bash
docker run --rm -it -v /run/docker.sock:/run/docker.sock wagoodman/dive mon-image:0.1
```

## Sondes de santé (healthcheck)

Par défaut, Docker considère qu'un conteneur démarré est en bonne santé, même si l'application à l'intérieur ne répond plus. Un **healthcheck** exécute régulièrement une commande de vérification : le conteneur passe alors à l'état `healthy` ou `unhealthy`.

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl -fs http://localhost/ || exit 1
```

Ou dans Compose :

```yaml
services:
  www:
    image: nginx:1.28
    healthcheck:
      test: ["CMD", "curl", "-fs", "http://localhost/"]
      interval: 30s
      retries: 3
```

L'état apparaît dans `docker ps`, et Compose peut s'en servir pour ordonner les démarrages (`depends_on` avec `condition: service_healthy`).

👉 Exemple complet : [`tp/image-ssh/`](../tp/image-ssh/)

---

[⬅ Chapitre précédent](05-compose.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](07-reverse-proxy.md)
