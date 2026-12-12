# 3. Réseaux Docker

[⬅ Chapitre précédent](02-images-et-conteneurs.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](04-stockage.md)

## Les réseaux par défaut

À l'installation, Docker crée trois réseaux :

```bash
$ docker network ls
NAME      DRIVER    SCOPE
bridge    bridge    local
host      host      local
none      null      local
```

| Réseau | Fonctionnement | Usage |
|---|---|---|
| **bridge** | Réseau privé interne (172.17.0.0/16 par défaut), NAT vers l'extérieur. Réseau par défaut des conteneurs. | Tests rapides |
| **host** | Le conteneur partage directement la pile réseau de l'hôte, sans isolation | Besoin de performances réseau ou d'outils réseau |
| **none** | Seule l'interface `lo` est présente | Conteneur totalement isolé |

### Les limites du bridge par défaut

1. **Pas de résolution DNS** : les conteneurs ne peuvent pas se joindre par leur nom.
2. **Pas d'adresse IP fixe** : l'adresse change à chaque recréation.
3. **Pas d'accès depuis l'extérieur** de l'hôte Docker.

Les deux premiers points se règlent avec un **réseau utilisateur**, le troisième avec la **publication de ports**.

## Publier un port

La publication associe un port de l'hôte à un port du conteneur, ce qui rend le service accessible depuis l'extérieur.

```bash
docker run -d --name www -p 8080:80 nginx:1.28          # statique : hôte:8080 -> conteneur:80
docker run -d --name www -p 80 nginx:1.28               # dynamique : port hôte choisi par Docker
docker run -d --name www -p 40000-45000:80 nginx:1.28   # dynamique dans une plage
```

> **Limite :** un port de l'hôte ne peut être publié **qu'une seule fois**. Pour exposer plusieurs services web sur le port 80, il faut un **reverse-proxy** (chapitre 7).

## Les réseaux utilisateurs

```bash
docker network create appnet \
  --subnet 172.25.0.0/16 \
  --gateway 172.25.0.254 \
  -o com.docker.network.bridge.name=appnet0      # nom de l'interface côté hôte

docker run -d --name www --network appnet --ip 172.25.0.80 nginx:1.28

docker network connect appnet autre-conteneur    # brancher un conteneur existant
docker network disconnect bridge autre-conteneur # le débrancher
docker network inspect appnet                    # détails + conteneurs rattachés
docker network prune                             # supprimer les réseaux inutilisés
```

Ce qu'apporte un réseau utilisateur :

- **un DNS interne** : chaque conteneur est joignable par son nom ;
- **des IP fixes**, à condition d'avoir défini un `--subnet` à la création ;
- **la segmentation** : Docker bloque par défaut (règles iptables) les échanges entre deux réseaux différents.

```mermaid
flowchart LR
    EXT["Client externe"] -->|"port 80 publié"| HOST
    subgraph HOST["Hôte Docker"]
        subgraph N1["Réseau frontnet"]
            WWW["www<br/>(nginx)"]
            PHP["php<br/>(php-fpm)"]
        end
        subgraph N2["Réseau backnet"]
            PHP2["php"]
            DB[("db<br/>(mariadb)")]
        end
    end
    WWW -->|"résolution DNS : php"| PHP
    PHP2 -->|"résolution DNS : db"| DB
    PHP -.-|"même conteneur,<br/>2 réseaux"| PHP2
```

Dans cet exemple de segmentation, le serveur web ne peut pas joindre la base de données directement : seul PHP est connecté aux deux réseaux.

> **À savoir :** un conteneur peut appartenir à plusieurs réseaux, mais avec `docker run` on ne lui en donne qu'un au lancement. On ajoute les autres ensuite avec `docker network connect`. (Docker Compose, lui, gère ça directement.)

### Rappel : plages d'adresses privées (RFC 1918)

| Plage | Notation |
|---|---|
| 10.0.0.0 à 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 à 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 à 192.168.255.255 | 192.168.0.0/16 |

---

[⬅ Chapitre précédent](02-images-et-conteneurs.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](04-stockage.md)
