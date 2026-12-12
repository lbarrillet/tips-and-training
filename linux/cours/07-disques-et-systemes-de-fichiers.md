# 7. Disques, partitions, systèmes de fichiers et swap

[⬅ Chapitre précédent](06-paquets.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](08-lvm.md)

## Le parcours d'un disque, du matériel au dossier

```mermaid
flowchart LR
    A["Disque brut<br/>/dev/vdb"] --> B["Partition<br/>/dev/vdb1"]
    B --> C["Système de fichiers<br/>(xfs, ext4) ou swap"]
    C --> D["Point de montage<br/>/srv/data"]
    D --> E["Persistant via<br/>/etc/fstab"]
```

## Nommage des périphériques

Un périphérique « bloc » est un fichier spécial de `/dev` qui donne accès à un support de stockage. Son nom dépend du pilote :

| Type de stockage | Nom |
|---|---|
| SATA, SAS, USB, ou disque virtuel virtio-scsi | `/dev/sda`, `/dev/sdb`… |
| Disque virtuel virtio-blk (VM KVM) | `/dev/vda`, `/dev/vdb`… |
| SSD NVMe | `/dev/nvme0n1`, partitions `/dev/nvme0n1p1`… |
| Carte SD / eMMC | `/dev/mmcblk0`… |

## Deux notions de « bloc »

- Le **secteur** du disque : la plus petite unité que le matériel sait lire, généralement 512 octets.
- Le **bloc** du système de fichiers : l'unité d'allocation choisie au formatage, généralement 4 Kio.

```bash
cat /proc/partitions                                 # partitions connues du noyau, avec leur taille en blocs
cat /sys/block/nvme0n1/queue/physical_block_size     # taille physique d'un secteur
```

## Faire l'état des lieux

```bash
lsblk                # arborescence disques → partitions → volumes, avec points de montage
lsblk -fp            # idem + type de système de fichiers et UUID
df -h                # espace utilisé / libre par système de fichiers monté
du -sh /var/log      # place occupée par un dossier
mount                # tout ce qui est monté, avec les options
findmnt /            # détail d'un point de montage précis
```

Exemple de `lsblk` sur une VM avec trois disques de données vierges :

```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda    252:0    0   20G  0 disk
├─vda1 252:1    0    1G  0 part /boot
└─vda2 252:2    0   19G  0 part /
vdb    252:16   0    5G  0 disk
vdc    252:32   0    5G  0 disk
vdd    252:48   0    5G  0 disk
```

## Partitionner avec `parted`

`parted` affiche par défaut des tailles en puissances de 10 (Mo, Go). L'option `unit` permet de choisir : `s` (secteurs), `B` (octets), `MiB`/`GiB` (puissances de 2) ou `MB`/`GB` (puissances de 10).

En mode non interactif, idéal pour les scripts :

```bash
parted /dev/vdb mklabel gpt                         # nouvelle table de partitions GPT
parted /dev/vdb mkpart data xfs 1MiB 2GiB           # partition de données
parted /dev/vdb mkpart swap1 linux-swap 2GiB 2.5GiB # partition de swap
parted /dev/vdb print                               # vérifier
udevadm settle                                      # attendre que /dev/vdb1, /dev/vdb2 apparaissent
```

> Démarrer la première partition à 1 Mio garantit un bon alignement sur les secteurs physiques, et donc de bonnes performances.

## Formater et monter

```bash
mkfs.xfs /dev/vdb1                   # créer un système de fichiers XFS
mkdir -p /srv/data
mount /dev/vdb1 /srv/data            # monter (non persistant)
umount /srv/data                     # démonter : impossible si un processus utilise le dossier
```

Deux remarques :

- Si le dossier de montage contient déjà des fichiers, ils sont **cachés** (pas supprimés) tant que le montage est actif.
- Pour savoir qui bloque un démontage : `lsof /srv/data` ou `fuser -vm /srv/data`.

## Rendre le montage permanent : `/etc/fstab`

On identifie la partition par son **UUID** plutôt que par son nom : un nom comme `/dev/vdb1` peut changer si on ajoute un disque, l'UUID jamais.

```bash
lsblk -fp /dev/vdb1          # récupérer l'UUID
```

```
# périphérique                              point de montage  type  options   dump fsck
UUID=<uuid-de-la-partition>                 /srv/data         xfs   defaults  0    0
```

Puis :

```bash
systemctl daemon-reload      # systemd régénère ses unités de montage à partir de fstab
mount -a                     # monter tout ce qui est déclaré : si une erreur apparaît ici, elle apparaîtrait au redémarrage
```

> **Mon réflexe :** toujours lancer `mount -a` après avoir touché à `/etc/fstab`. Une ligne fautive peut empêcher le serveur de redémarrer normalement.

## Ajouter de la mémoire d'échange (swap)

```bash
mkswap /dev/vdb2                     # préparer la partition
swapon /dev/vdb2                     # l'activer immédiatement
swapon --show                        # vérifier
```

Dans `/etc/fstab`, l'option `pri=` fixe une priorité : le noyau utilise d'abord l'espace de swap de priorité la plus haute.

```
UUID=<uuid-swap-1>   swap   swap   pri=10   0 0
UUID=<uuid-swap-2>   swap   swap   pri=20   0 0
```

`swapon -a` active toutes les entrées de swap déclarées.

## Dépannage : le serveur ne démarre plus à cause de fstab

Symptôme : le démarrage s'arrête en mode urgence (*emergency mode*), la racine est montée en **lecture seule**.

```bash
mount | grep ' / '               # confirme : (ro, …)
mount -o remount,rw /            # repasser la racine en lecture/écriture
mount -a                         # repérer la ligne fautive
#   mount: /ancien-point: mount point does not exist.
vim /etc/fstab                   # corriger ou commenter la ligne
systemctl daemon-reload
mount -a                         # plus aucune erreur
systemctl reboot
```

Pour un montage non critique (disque externe, partage réseau), l'option `nofail` évite ce blocage : le démarrage continue même si le périphérique est absent.

## Copie bas niveau avec `dd`

`dd` copie des blocs bruts d'une source vers une destination, sans se soucier du contenu. Utile pour cloner un disque ou créer une clé USB amorçable.

```bash
dd if=/dev/sdX of=/dev/sdY bs=4M status=progress
```

> ⚠️ `dd` n'a aucun garde-fou : une inversion entre `if` (entrée) et `of` (sortie) écrase le disque source. Je vérifie toujours avec `lsblk` avant de valider.

Pour les informations détaillées d'un système de fichiers : `xfs_info` (XFS) ou `dumpe2fs -h` (ext4).

---

[⬅ Chapitre précédent](06-paquets.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](08-lvm.md)
