# 13. Démarrage, mot de passe root perdu et dépannage

[⬅ Chapitre précédent](12-selinux.md) · [Sommaire](../README.md)

## Les cibles systemd

Une **cible** (*target*) est un ensemble d'unités à démarrer ensemble. Elle définit dans quel « mode » le système fonctionne.

| Cible | Mode |
|---|---|
| `graphical.target` | multi-utilisateur avec interface graphique |
| `multi-user.target` | multi-utilisateur, texte seulement : **la cible normale d'un serveur** |
| `rescue.target` | mono-utilisateur, système de fichiers monté, minimum de services : pour réparer |
| `emergency.target` | le strict minimum, racine en lecture seule : quand même `rescue` ne démarre pas |

```bash
systemctl list-units --type=target --all     # toutes les cibles
systemctl get-default                        # cible au démarrage
systemctl set-default multi-user.target      # la changer (crée un lien /etc/systemd/system/default.target)
systemctl isolate multi-user.target          # basculer immédiatement, sans redémarrer
```

`isolate` arrête tout ce dont la nouvelle cible n'a pas besoin et démarre ce qui lui manque. Seules les cibles qui contiennent `AllowIsolate=yes` peuvent être isolées (vérifiable avec `systemctl cat nom.target`).

## Intervenir sur le démarrage depuis GRUB

Plusieurs dépannages commencent de la même manière : modifier **pour un seul démarrage** la ligne de commande du noyau.

```mermaid
flowchart LR
    A["Redémarrer"] --> B["Interrompre le menu GRUB<br/>(toute touche sauf Entrée)"]
    B --> C["Sélectionner l'entrée<br/>puis touche e"]
    C --> D["Aller à la ligne<br/>qui commence par linux"]
    D --> E["Ajouter le paramètre"]
    E --> F["Ctrl+X pour démarrer"]
```

| Paramètre ajouté | Effet |
|---|---|
| `systemd.unit=rescue.target` | démarrer en mode secours |
| `systemd.unit=emergency.target` | démarrer en mode urgence |
| `rd.break` | s'arrêter avant même que le vrai système prenne la main (voir ci-dessous) |
| `systemd.debug-shell` | ouvrir un shell root sur la console `tty9` (`Ctrl+Alt+F9`) pendant le démarrage |

Rien n'est enregistré : au redémarrage suivant, tout redevient normal.

## Réinitialiser un mot de passe root perdu

Principe : on interrompt le démarrage alors que seul le mini-système de démarrage (*initramfs*) est chargé. Le vrai système est alors monté en lecture seule sous `/sysroot`.

1. Dans GRUB, choisir l'entrée de secours (*rescue*), appuyer sur `e` et ajouter `rd.break` à la ligne `linux`, puis `Ctrl+X`.
2. Valider avec `Entrée` pour obtenir le shell de maintenance.
3. Puis :

```bash
mount -o remount,rw /sysroot     # rendre le système accessible en écriture
chroot /sysroot                  # faire de /sysroot la racine
passwd root                      # nouveau mot de passe
touch /.autorelabel              # demander un réétiquetage SELinux au prochain démarrage
exit                             # sortir du chroot
exit                             # sortir du shell initramfs : le démarrage reprend
```

> **Pourquoi `/.autorelabel` ?** `passwd` a réécrit `/etc/shadow` à un moment où SELinux n'était pas actif : le fichier n'a plus la bonne étiquette, et plus personne ne pourrait se connecter. Ce fichier force un réétiquetage complet (le démarrage est plus long, et la machine redémarre une fois de plus).

> **Sécurité :** cette procédure montre qu'un accès physique ou console à une machine équivaut à un accès root. D'où l'intérêt de protéger GRUB par un mot de passe et de chiffrer les disques sur les postes exposés.

## Le shell de débogage

Pour diagnostiquer un démarrage qui bloque, on peut obtenir un shell root très tôt :

- ponctuellement, avec le paramètre GRUB `systemd.debug-shell` ;
- ou en l'activant comme service : `systemctl enable debug-shell.service`.

Dans les deux cas, il est disponible sur `tty9` (`Ctrl+Alt+F9`).

> ⚠️ Ce shell est **root et sans authentification** pour quiconque a accès à la console. Je le désactive dès que le diagnostic est terminé : `systemctl disable debug-shell.service`.

Depuis ce shell, on identifie ce qui bloque :

```bash
systemctl list-jobs          # tâches de démarrage en attente : celle qui ne finit jamais retient les autres
```

---

[⬅ Chapitre précédent](12-selinux.md) · [Sommaire](../README.md)
