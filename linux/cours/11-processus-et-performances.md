# 11. Processus, tâches de fond et performances

[⬅ Chapitre précédent](10-journaux.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](12-selinux.md)

## Qu'est-ce qu'un processus ?

Un processus est un programme **en cours d'exécution**. Le noyau lui attribue :

- une zone de mémoire qui lui est propre ;
- une identité (utilisateur et groupe) qui détermine ce qu'il a le droit de faire ;
- un ou plusieurs fils d'exécution (*threads*) ;
- un environnement : variables, fichiers ouverts, ports réseau utilisés ;
- un état.

### Les identifiants

| Sigle | Signification |
|---|---|
| **PID** | numéro unique du processus |
| **PPID** | PID du parent, celui qui l'a lancé |
| **PGID** | groupe de processus (par ex. toutes les commandes d'un même pipeline) |
| **SID** | session, généralement rattachée au shell du terminal |

```bash
ps aux                   # tous les processus, format BSD
ps -ef --forest          # avec l'arborescence parent / enfant
pstree -p                # arbre complet avec les PID
pgrep -a nginx           # trouver un processus par son nom
```

## Les états d'un processus

```mermaid
stateDiagram-v2
    direction LR
    [*] --> R : création
    R --> S : attend une ressource
    S --> R : ressource disponible
    R --> D : E/S matérielle
    D --> R
    R --> T : SIGSTOP / Ctrl+Z
    T --> R : SIGCONT
    R --> Z : fin du programme
    Z --> [*] : le parent récupère le code retour
```

| Lettre | État | En pratique |
|---|---|---|
| `R` | *Running* | sur le processeur, ou prêt à y aller |
| `S` | *Sleeping* | en attente d'un événement (réseau, saisie…) : l'état normal de la plupart des services |
| `D` | *Uninterruptible sleep* | en attente d'une entrée/sortie matérielle, n'obéit pas aux signaux. Beaucoup de `D` = souvent un problème de disque ou de stockage réseau |
| `I` | *Idle* | thread du noyau inactif, non compté dans la charge |
| `T` | *Stopped* / *Traced* | suspendu, ou mis en pause par un débogueur |
| `Z` | *Zombie* | terminé, mais le parent n'a pas encore lu son code retour. Ne consomme plus rien, sauf une entrée dans la table des processus |

## Envoyer des signaux

```bash
kill PID                 # SIGTERM par défaut
kill -9 PID              # SIGKILL
killall nom              # tous les processus portant ce nom
pkill -u alice           # tous les processus d'un utilisateur
```

| Signal | N° | Effet | Quand l'utiliser |
|---|---|---|---|
| `SIGTERM` | 15 | demande polie de s'arrêter, le programme peut faire le ménage | **toujours en premier** |
| `SIGKILL` | 9 | arrêt immédiat par le noyau, impossible à intercepter | en dernier recours (risque de fichiers incohérents) |
| `SIGHUP` | 1 | historiquement « terminal fermé », aujourd'hui souvent « relis ta configuration » | recharger un démon |
| `SIGINT` | 2 | interruption, envoyée par `Ctrl+C` | |
| `SIGQUIT` | 3 | comme `SIGINT` mais avec génération d'un fichier *core*, envoyée par `Ctrl+\` | débogage |
| `SIGSTOP` | 19 | suspend le processus (non interceptable) | |
| `SIGTSTP` | 20 | suspension demandée par `Ctrl+Z` | |
| `SIGCONT` | 18 | reprend un processus suspendu | |
| `SIGCHLD` | 17 | prévient le parent qu'un enfant s'est terminé | |
| `SIGUSR1` / `SIGUSR2` | 10 / 12 | à la libre interprétation de l'application | |
| `SIGPIPE` | 13 | écriture dans un tube que plus personne ne lit | |
| `SIGALRM` | 14 | une minuterie programmée a expiré | |

`kill -l` affiche la liste complète.

## Premier plan et arrière-plan

```bash
sleep 600 &              # lancer directement en arrière-plan
jobs                     # lister les tâches du terminal courant
fg %1                    # ramener la tâche 1 au premier plan
# Ctrl+Z                 # suspendre la tâche au premier plan
bg %1                    # la relancer en arrière-plan
```

> Une tâche de fond est liée au terminal : si la session se ferme, elle peut être tuée. Pour un traitement long sur un serveur distant, j'utilise `nohup`, `tmux` ou, mieux, une unité systemd.

## Charge du système

```bash
$ uptime
 10:42:01 up 3 days,  2 users,  load average: 0.85, 1.20, 1.05
```

Les trois nombres sont la charge moyenne sur 1, 5 et 15 minutes : le nombre moyen de processus qui utilisent ou attendent le processeur (ou une entrée/sortie disque). Pour l'interpréter, on la **divise par le nombre de cœurs** (`nproc`) : au-delà de 1 par cœur, des processus font la queue.

La tendance compte autant que la valeur : `0.85, 1.20, 1.05` indique une charge qui redescend.

## `top` : surveiller en temps réel

| Touche | Action |
|---|---|
| `h` ou `?` | aide |
| `P` / `M` | trier par processeur / par mémoire |
| `1` | détail par cœur |
| `u` | filtrer sur un utilisateur |
| `H` | afficher les threads |
| `k` | envoyer un signal à un PID |
| `r` | changer la priorité (*nice*) d'un PID |
| `f` | choisir les colonnes affichées et la colonne de tri |
| `l`, `t`, `m` | masquer / afficher les lignes de charge, de tâches et de mémoire |
| `s` | changer la fréquence de rafraîchissement |
| `W` | enregistrer la disposition pour la prochaine fois |
| `q` | quitter |

## Optimiser selon l'usage avec `tuned`

`tuned` applique des **profils** de réglages système (processeur, disques, réseau, énergie) adaptés au rôle de la machine.

| Profil | Pour quoi ? |
|---|---|
| `balanced` | compromis économie d'énergie / performances |
| `powersave` | consommation minimale |
| `throughput-performance` | débit maximal (serveurs de calcul, bases de données) |
| `latency-performance` | temps de réponse minimal, au prix de la consommation |
| `network-throughput` / `network-latency` | variantes des deux précédents, avec réglages réseau en plus |
| `virtual-guest` | machine virtuelle |
| `virtual-host` | hyperviseur hébergeant des VM |
| `desktop` | poste de travail, réactivité des applications |
| `hpc-compute` | calcul haute performance |

```bash
tuned-adm active                     # profil en cours
tuned-adm recommend                  # profil conseillé pour cette machine
tuned-adm list                       # profils disponibles
tuned-adm profile virtual-guest      # changer de profil
```

Les profils fournis sont dans `/usr/lib/tuned/`, les profils personnalisés dans `/etc/tuned/`.

---

[⬅ Chapitre précédent](10-journaux.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](12-selinux.md)
