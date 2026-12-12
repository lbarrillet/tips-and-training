# 9. Orchestration avec Docker Swarm

[⬅ Chapitre précédent](08-securite.md) · [Sommaire](../README.md) · [La pratique ➡](../tp/README.md)

## Pourquoi un orchestrateur ?

Avec un seul hôte Docker :

- l'hôte est un **point de panne unique** (SPOF) ;
- **pas de mise à l'échelle** : impossible de répartir la charge sur plusieurs machines ;
- **pas de tolérance de panne** : un conteneur qui tombe n'est pas relancé ailleurs ;
- **pas de stratégie de mise à jour** (déploiement progressif, retour arrière).

Un **orchestrateur** répond à ces besoins : il pilote un **cluster** de machines et garantit en permanence que l'état réel correspond à l'état demandé (« je veux 4 répliques de ce service »).

Principaux orchestrateurs : **Kubernetes** (le standard du marché), OpenShift, **Docker Swarm** (intégré à Docker, plus simple), Nomad.

## Architecture d'un cluster Swarm

Un cluster est composé de **nœuds** (machines physiques ou virtuelles) de deux types :

- **managers** : administrent le cluster et gardent son état ;
- **workers** : exécutent les conteneurs. Dans Swarm, un manager est aussi un worker (contrairement à Kubernetes).

```mermaid
flowchart TB
    ADM["Administrateur"] -->|"docker service / stack"| M1
    subgraph CLUSTER["Cluster Swarm (3 nœuds)"]
        M1["swarm-1<br/>manager (leader)"]
        M2["swarm-2<br/>manager"]
        M3["swarm-3<br/>manager"]
        M1 <-->|"Raft<br/>port 2377"| M2
        M2 <-->|"Raft"| M3
        M3 <-->|"Raft"| M1
    end
    M1 -.->|"réseau overlay<br/>VXLAN, port 4789"| M2
    M2 -.-> M3
```

### Le quorum

Les managers se mettent d'accord grâce à l'algorithme **Raft**. Pour fonctionner, le cluster a besoin d'une **majorité** de managers disponibles : le **quorum** = (N / 2) + 1.

| Managers | Quorum | Pannes tolérées |
|---|---|---|
| 1 | 1 | 0 |
| 3 | 2 | **1** |
| 4 | 3 | 1 (aucun gain par rapport à 3) |
| 5 | 3 | **2** |
| 7 | 4 | **3** |

👉 On choisit un **nombre impair** de managers, et rarement plus de 7.

## Mise en place

Prérequis : des hostnames distincts, Docker installé sur chaque nœud, et les ports **2377/tcp** (gestion), **7946/tcp+udp** (découverte) et **4789/udp** (réseau overlay VXLAN) ouverts entre les nœuds.

```bash
# Sur le premier nœud
docker swarm init --advertise-addr <ip-swarm-1>
# -> affiche la commande "docker swarm join ..." à lancer sur les autres nœuds

docker swarm join-token worker     # retrouver la commande d'ajout
docker node ls                     # état du cluster
docker node promote swarm-2 swarm-3   # passer de 1 à 3 managers
```

> Les commandes d'administration du cluster ne s'exécutent que **sur un manager**.

## Services : l'unité de gestion de Swarm

On ne lance plus des conteneurs mais des **services**. Swarm se charge de créer les conteneurs (*tâches*) et de les répartir.

```bash
docker service create --name whoami -p 80:80 traefik/whoami
docker service ls
docker service ps whoami            # où tournent les répliques
docker service scale whoami=4       # mise à l'échelle
docker service rm whoami
```

Le **routing mesh** rend le port publié accessible depuis **n'importe quel nœud**, qui redirige vers une réplique disponible. Vérification de la répartition de charge :

```bash
$ for i in {1..100}; do curl -s http://<ip-swarm-2>; done | grep Hostname | sort | uniq -c
     25 Hostname: 06c72eb86d7b
     25 Hostname: 13305caf1e8c
     25 Hostname: 43e560f4e860
     25 Hostname: 5202d881eab5
```

Les 100 requêtes sont réparties équitablement entre les 4 répliques.

### Répliqué ou global ?

- **replicated** (par défaut) : l'administrateur fixe le nombre de répliques ;
- **global** : exactement une réplique par nœud (agents de supervision, collecteurs de logs...).

### Stateless ou stateful ?

- Une application **stateless** (serveur web) a des répliques identiques et interchangeables : idéale pour Swarm.
- Une application **stateful** (base de données) a des répliques non interchangeables. **Ne pas la répliquer** naïvement : Swarm n'est pas conçu pour ça.

## Stacks : Compose à l'échelle du cluster

Une **stack** est à Swarm ce que Compose est à Docker : on la décrit dans un fichier au format Compose et on la déploie avec :

```bash
docker stack deploy -c stack.yml lemp
docker stack ls
docker stack services lemp
docker stack ps lemp
```

Différences avec Compose : `container_name`, `depends_on`, `restart` (remplacé par `deploy.restart_policy`) ou les IP fixes ne sont pas pris en charge, et le fichier `.env` n'est pas lu automatiquement.

## Stockage partagé : NFS

Un volume Docker est **local à un nœud**. Si un conteneur est relancé sur un autre nœud, il ne retrouve pas ses fichiers. Une solution simple : un **partage NFS** accessible par tous les nœuds.

```yaml
volumes:
  html:
    driver_opts:
      type: nfs
      o: addr=<ip-serveur-nfs>,vers=4.2
      device: ":/html"
```

## Secrets

Un **secret** est un objet Swarm qui stocke une donnée sensible (mot de passe, clé) **chiffrée** dans le cluster. Il n'est transmis qu'aux services qui en ont besoin, sous forme de fichier en mémoire dans `/run/secrets/<nom>`.

```bash
read -rsp "Mot de passe : " pw && printf '%s' "$pw" | docker secret create db_root_password -
```

```yaml
services:
  db:
    image: mariadb:11.4
    environment:
      MARIADB_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
    secrets:
      - db_root_password

secrets:
  db_root_password:
    external: true
```

C'est bien plus sûr qu'une variable d'environnement, visible avec `docker inspect`.

## Gérer les nœuds

```bash
docker node update --availability pause swarm-2    # plus de nouvelles tâches, l'existant continue
docker node update --availability drain swarm-2    # tâches déplacées ailleurs (maintenance)
docker node update --availability active swarm-2   # retour à la normale

docker swarm leave                                 # (sur le nœud) quitter le cluster
docker node rm swarm-2                             # (sur un manager) le retirer
```

### Contraintes de placement

Pour choisir où tournent les conteneurs : par nom de nœud, par rôle ou par **label**.

```bash
docker node update --label-add disk=ssd swarm-2
```

```yaml
deploy:
  placement:
    constraints:
      - node.role == worker
      - node.labels.disk == ssd
```

---

[⬅ Chapitre précédent](08-securite.md) · [Sommaire](../README.md) · [La pratique ➡](../tp/README.md)
