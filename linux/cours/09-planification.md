# 9. Planifier des tâches : at, cron et anacron

[⬅ Chapitre précédent](08-lvm.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](10-journaux.md)

| Besoin | Outil |
|---|---|
| Lancer **une fois**, plus tard | `at` |
| Lancer **régulièrement**, à heure fixe | `cron` |
| Lancer régulièrement **même si la machine était éteinte** à l'heure prévue | `anacron` |

## Une tâche ponctuelle avec `at`

Nécessite le service `atd` (`systemctl enable --now atd`).

```bash
echo "tar czf /tmp/etc.tgz /etc" | at now +10 minutes   # dans 10 minutes
echo "systemctl restart httpd" | at 23:30              # ce soir à 23h30
atq                     # tâches en attente (numéro, date, file, propriétaire)
at -c 4                 # voir le script complet de la tâche n° 4
atrm 4                  # l'annuler
```

## Des tâches récurrentes avec `cron`

### Crontab d'un utilisateur

| Commande | Effet |
|---|---|
| `crontab -e` | éditer ses tâches |
| `crontab -l` | les lister |
| `crontab -r` | **toutes** les supprimer (attention, pas de confirmation) |
| `crontab fichier` | remplacer ses tâches par le contenu d'un fichier |
| `crontab -u alice -l` | (root) agir sur la crontab d'un autre utilisateur |

### Lire une ligne cron

```
┌───────── minute (0-59)
│ ┌─────── heure (0-23)
│ │ ┌───── jour du mois (1-31)
│ │ │ ┌─── mois (1-12 ou jan, feb…)
│ │ │ │ ┌─ jour de la semaine (0-7, 0 et 7 = dimanche, ou sun, mon…)
│ │ │ │ │
* * * * *  commande
```

| Syntaxe | Sens | Exemple |
|---|---|---|
| `*` | toutes les valeurs | `*` en heure = chaque heure |
| `x-y` | plage incluse | `1-5` en jour de semaine = du lundi au vendredi |
| `x,y` | liste | `0,30` en minute = à l'heure pile et à la demie |
| `*/n` | tous les `n` | `*/15` en minute = toutes les 15 minutes |

Exemples :

```
30 2 * * *     /usr/local/bin/sauvegarde.sh       # chaque nuit à 2h30
*/10 8-18 * * 1-5  /usr/local/bin/check.sh        # toutes les 10 min, de 8h à 18h, en semaine
0 0 1 * *      /usr/local/bin/rotation.sh         # le 1er de chaque mois à minuit
```

> **Piège :** dans une commande cron, un `%` non échappé est interprété comme un saut de ligne. Il faut écrire `date +\%F` et non `date +%F`.

### Tâches système

Pour les tâches de la machine elle-même, je crée un fichier dédié dans `/etc/cron.d/` plutôt que de modifier `/etc/crontab`, qui peut être remplacé lors d'une mise à jour. Dans ces fichiers, une colonne supplémentaire indique l'utilisateur qui exécute la commande :

```
# /etc/cron.d/sauvegarde
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root

30 2 * * *   root   /usr/local/bin/sauvegarde.sh
```

Il existe aussi des dossiers où il suffit de déposer un **script exécutable** (pas une ligne cron) : `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, `/etc/cron.monthly/`.

## Ne rien rater avec `anacron`

Si un serveur est éteint à 2h30, la tâche cron de 2h30 est tout simplement sautée. `anacron`, configuré dans `/etc/anacrontab`, retient la dernière exécution des tâches quotidiennes, hebdomadaires et mensuelles et les rattrape au démarrage suivant. C'est lui qui pilote les dossiers `cron.daily`, `cron.weekly` et `cron.monthly`.

---

[⬅ Chapitre précédent](08-lvm.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](10-journaux.md)
