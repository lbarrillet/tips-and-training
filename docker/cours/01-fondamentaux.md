# 1. Fondamentaux : conteneurs, VM et architecture Docker

[⬅ Sommaire](../README.md) · [Chapitre suivant ➡](02-images-et-conteneurs.md)

## Qu'est-ce qu'un conteneur ?

Un conteneur est un **environnement isolé** qui embarque une application avec toutes ses dépendances (bibliothèques, configuration, outils). Il est créé à partir d'une **image**, un modèle figé et réutilisable.

Ce découpage favorise l'approche **micro-services** : un conteneur = un service (un serveur web, une base de données, un interpréteur PHP...).

## Conteneur ou machine virtuelle ?

La différence essentielle : **une VM virtualise du matériel et embarque son propre noyau, un conteneur partage le noyau du système hôte.**

```mermaid
flowchart TB
    subgraph VM["Virtualisation"]
        direction TB
        VA["App A"] --- GA["OS invité complet<br/>(noyau + système)"]
        VB["App B"] --- GB["OS invité complet<br/>(noyau + système)"]
        GA --- HV["Hyperviseur"]
        GB --- HV
        HV --- HW1["Matériel"]
    end
    subgraph CT["Conteneurisation"]
        direction TB
        CA["App A + dépendances"] --- DE["Moteur de conteneurs"]
        CB["App B + dépendances"] --- DE
        DE --- K["Noyau Linux de l'hôte<br/>(partagé)"]
        K --- HW2["Matériel"]
    end
```

| | Machine virtuelle | Conteneur |
|---|---|---|
| Noyau | Un par VM | Partagé avec l'hôte |
| Démarrage | Dizaines de secondes | Moins d'une seconde |
| Poids | Plusieurs Go | Quelques Mo à quelques centaines de Mo |
| Isolation | Forte (matérielle) | Logique (assurée par le noyau) |
| Cas d'usage | Systèmes hétérogènes, isolation forte | Déploiement rapide et reproductible d'applications |

Conséquence directe : les processus d'un conteneur sont de **simples processus de l'hôte**, visibles et gérés par son noyau.

## Ce qui rend les conteneurs possibles : le noyau Linux

Docker n'invente pas l'isolation, il **assemble des fonctionnalités du noyau Linux** :

| Mécanisme | Rôle |
|---|---|
| **Namespaces** | Donnent à chaque conteneur sa propre vue du système : PID (processus), réseau, utilisateurs, hostname (UTS), points de montage, IPC, cgroup, time |
| **Cgroups** | Limitent et mesurent les ressources consommées (CPU, RAM, I/O) |
| **OverlayFS** | Superpose des couches de fichiers en lecture seule et une couche d'écriture (voir chapitre 2) |
| **chroot / montages bind** | Changent la racine visible et montent un répertoire sur un autre |
| **Netfilter (iptables / nftables)** | Gère le NAT, la publication de ports et le cloisonnement entre réseaux |
| **Capabilities, AppArmor / SELinux, seccomp** | Restreignent ce qu'un processus a le droit de faire (voir chapitre 8) |

## L'écosystème des conteneurs

Docker est le plus connu, mais pas le seul. Les briques ont été standardisées (OCI) et découplées :

- **Outils de conteneurisation :** Docker, Podman (Red Hat), LXC, nerdctl
- **Orchestrateurs :** Kubernetes (CNCF), OpenShift (Red Hat), Docker Swarm, Nomad (HashiCorp)
- **Moteurs (container engines) :** `containerd` (CNCF, utilisé par Docker), CRI-O. Ils gèrent le cycle de vie des conteneurs.
- **Runtimes :** `runc`, `crun`. Brique de plus bas niveau, qui crée réellement le conteneur en appelant le noyau.

## Architecture de Docker : client et démon

Docker fonctionne en mode **client / serveur** :

- le **client** `docker` est la commande que l'on tape ;
- le **démon** `dockerd` (le service `docker`) fait le travail, en s'appuyant sur `containerd` puis `runc`.

```mermaid
flowchart LR
    U["Administrateur"] --> C["Client<br/>docker"]
    C -->|"API REST via socket Unix<br/>/run/docker.sock<br/>(ou TCP, à configurer)"| D["Démon<br/>dockerd"]
    D --> CD["containerd"]
    CD --> R["runc"]
    R --> K["Noyau Linux<br/>(namespaces, cgroups)"]
    D <-->|"docker pull / push"| REG[("Registre d'images<br/>(Docker Hub...)")]
```

Par défaut, le client et le démon communiquent par la **socket Unix** `/run/docker.sock`. Une communication réseau (TCP) est possible mais doit être configurée et sécurisée (voir chapitre 8).

## Installation et premières commandes

Installation sur Debian (dépôt officiel Docker, voir la [documentation](https://docs.docker.com/engine/install/debian/)), puis vérifications :

```bash
docker version             # versions du client ET du serveur
systemctl status docker    # état du service
docker info                # configuration détaillée (stockage, plugins, mode Swarm...)
```

Pour utiliser Docker sans `sudo`, on ajoute l'utilisateur au groupe `docker` (puis on se reconnecte) :

```bash
sudo usermod -aG docker $USER
```

> ⚠️ Appartenir au groupe `docker` revient, en pratique, à avoir des droits **root** sur la machine. C'est à réserver aux administrateurs.

## Les quatre objets Docker

| Objet | Rôle | Lister |
|---|---|---|
| **Image** | Modèle figé à partir duquel on crée des conteneurs | `docker image ls` |
| **Conteneur** | Instance en cours d'exécution d'une image | `docker container ls` (`docker ps`) |
| **Volume** | Stockage persistant géré par Docker | `docker volume ls` |
| **Réseau** | Réseau virtuel reliant des conteneurs | `docker network ls` |

Toutes les familles d'objets partagent les mêmes actions de base : `ls` (lister), `inspect` (détailler, en JSON), `rm` (supprimer), `prune` (nettoyer les objets inutilisés).

---

[⬅ Sommaire](../README.md) · [Chapitre suivant ➡](02-images-et-conteneurs.md)
