# 4. Persistance des données : volumes et montages bind

[⬅ Chapitre précédent](03-reseaux.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](05-compose.md)

## Le problème

Tout ce qui est écrit dans un conteneur est **perdu à sa suppression**, puisque l'image n'est jamais modifiée. Or il faut souvent :

- **conserver des données** (une base de données, des fichiers déposés par les utilisateurs) ;
- **fournir des fichiers** au conteneur dès son démarrage (configuration, pages web).

Docker propose deux mécanismes.

```mermaid
flowchart LR
    subgraph HOST["Hôte Docker"]
        V[("Volume Docker<br/>géré par Docker<br/>/var/lib/docker/volumes/...")]
        B["Répertoire choisi<br/>ex. ./html, ./conf"]
    end
    subgraph C["Conteneur"]
        D1["/var/lib/mysql"]
        D2["/usr/share/nginx/html"]
    end
    V -->|"volume"| D1
    B -->|"montage bind"| D2
```

## Les volumes

Un volume est un **objet Docker** : Docker décide où le stocker et fournit les commandes pour le gérer.

```bash
docker volume create dbdata
docker volume ls
docker volume inspect dbdata
docker volume prune                   # supprime les volumes inutilisés

# Syntaxe courte
docker run -d --name db -v dbdata:/var/lib/mysql mariadb:11.4

# Syntaxe longue, plus explicite
docker run -d --name db --mount type=volume,src=dbdata,dst=/var/lib/mysql mariadb:11.4
```

- ✅ Idéal pour des **données produites par l'application** (bases de données, caches).
- ⚠️ Moins pratique pour **fournir** des fichiers au conteneur.
- ⚠️ Une faute de frappe dans le nom crée **silencieusement un nouveau volume** vide.

## Les montages bind

Un montage bind associe simplement **un répertoire de l'hôte, choisi librement**, à un répertoire du conteneur. Ce n'est pas un objet Docker.

```bash
docker run -d --name www \
  -v ./html:/usr/share/nginx/html:ro \
  -v ./conf:/etc/nginx/conf.d:ro \
  nginx:1.28
```

- ✅ Idéal pour **fournir** configuration et contenus, et pour le développement (une modification sur l'hôte est visible immédiatement).
- 💡 Le suffixe `:ro` monte en **lecture seule** : le conteneur ne peut pas modifier les fichiers. Bonne pratique de sécurité.
- 💡 Créer le répertoire à l'avance permet de maîtriser ses droits d'accès.

## Comment choisir ?

| Besoin | Mécanisme |
|---|---|
| Données d'une base, persistantes | **Volume** |
| Fichiers de configuration, pages web | **Montage bind** (`:ro`) |
| Données partagées entre plusieurs serveurs | **Volume NFS** (voir chapitre 9) |

---

[⬅ Chapitre précédent](03-reseaux.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](05-compose.md)
