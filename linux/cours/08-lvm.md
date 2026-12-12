# 8. LVM : un stockage souple

[⬅ Chapitre précédent](07-disques-et-systemes-de-fichiers.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](09-planification.md)

## Pourquoi LVM ?

Avec des partitions classiques, agrandir un système de fichiers plein est pénible : il faut de l'espace libre juste derrière la partition. LVM (*Logical Volume Manager*) ajoute une couche d'abstraction entre les disques et les systèmes de fichiers. On peut alors :

- regrouper plusieurs disques en un seul « réservoir » d'espace ;
- agrandir un volume **à chaud**, sans arrêter le service ;
- ajouter un disque et l'intégrer au réservoir en quelques commandes ;
- prendre des instantanés (*snapshots*) avant une opération risquée.

## Les trois couches

```mermaid
flowchart LR
    subgraph PV["Volumes physiques (PV)"]
        D1["/dev/vdb"]
        D2["/dev/vdc1"]
    end
    subgraph VG["Groupe de volumes (VG)"]
        G["vg_data<br/>= réservoir commun"]
    end
    subgraph LV["Volumes logiques (LV)"]
        L1["lv_web"]
        L2["lv_db"]
    end
    D1 --> G
    D2 --> G
    G --> L1
    G --> L2
    L1 --> F1["XFS monté sur /var/www"]
    L2 --> F2["XFS monté sur /var/lib/mysql"]
```

| Couche | Rôle | Créer | Lister |
|---|---|---|---|
| **PV** (*Physical Volume*) | déclare un disque entier, une partition, un volume RAID ou un LUN SAN comme utilisable par LVM | `pvcreate` | `pvs`, `pvdisplay` |
| **VG** (*Volume Group*) | agrège un ou plusieurs PV en un réservoir d'espace | `vgcreate` | `vgs`, `vgdisplay` |
| **LV** (*Logical Volume*) | « partition virtuelle » taillée dans le VG, sur laquelle on crée un système de fichiers | `lvcreate` | `lvs`, `lvdisplay` |

## Mise en place de bout en bout

```bash
pvcreate /dev/vdb /dev/vdc1                 # 1. déclarer les supports
vgcreate vg_data /dev/vdb /dev/vdc1         # 2. créer le réservoir
lvcreate -n lv_web -L 2G vg_data            # 3. tailler un volume de 2 Gio
mkfs.xfs /dev/vg_data/lv_web                # 4. formater
mkdir -p /var/www
mount /dev/vg_data/lv_web /var/www          # 5. monter (puis déclarer dans /etc/fstab)
```

## Agrandir un volume (le cas le plus fréquent)

```bash
vgs                                          # reste-t-il de l'espace libre (VFree) ?
lvextend -r -L +1G /dev/vg_data/lv_web       # +1 Gio, et -r agrandit aussi le système de fichiers
```

Si le réservoir est plein, on lui ajoute un disque :

```bash
pvcreate /dev/vdd
vgextend vg_data /dev/vdd
```

> **À retenir :** XFS peut s'agrandir à chaud mais **ne peut pas être réduit**. Si un volume doit pouvoir rétrécir, il faut choisir ext4.

## Autres commandes utiles

| Commande | Usage |
|---|---|
| `pvscan` | rechercher les PV présents sur les disques |
| `pvresize` | prendre en compte un disque agrandi (fréquent en VM) |
| `pvmove /dev/vdb` | déplacer les données d'un PV vers les autres PV du groupe, avant de retirer un disque |
| `vgreduce vg_data /dev/vdb` | retirer un PV vidé du groupe |
| `pvremove` | effacer l'étiquette LVM d'un support |
| `lvcreate -s` | créer un instantané d'un LV |

---

[⬅ Chapitre précédent](07-disques-et-systemes-de-fichiers.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](09-planification.md)
