# 1. Le shell au quotidien : aide, motifs, fichiers et variables

[⬅ Sommaire](../README.md) · [Chapitre suivant ➡](02-utilisateurs-et-groupes.md)

Ce chapitre regroupe les réflexes de base que j'utilise dans quasiment toutes les sessions sur un serveur.

## Réflexes en vrac

| Besoin | Commande ou astuce |
|---|---|
| Retrouver une commande déjà tapée | `history`, puis `!123` pour rejouer la ligne n° 123 |
| Revenir au dossier précédent | `cd -` |
| Ouvrir un shell root | `sudo -i` (plus propre que `sudo su`) |
| Voir qui est connecté et la charge | `w` ou `uptime` |
| Révéler les caractères invisibles (tabulations, fins de ligne Windows…) | `cat -A fichier` |
| Traiter un nom de fichier qui ressemble à une option | `rm -- -z` : le `--` signale la fin des options |
| Empêcher le shell d'interpréter un caractère spécial | le préfixer d'un `\` |
| Trouver les dossiers les plus lourds | `du -h --max-depth=1 /chemin \| sort -hr` |
| Chercher des lignes contenant **plusieurs** mots, dans n'importe quel ordre | `grep -P '^(?=.*motA)(?=.*motB)' fichier` |

Deux repères sur l'arborescence :

- Les binaires destinés à tous les utilisateurs sont dans `/usr/bin`, ceux réservés à l'administration dans `/usr/sbin`.
- `/proc` et `/sys` ne sont pas de vrais fichiers sur disque : ce sont des fenêtres ouvertes par le noyau. `/proc` expose l'état des processus et du système, `/sys` décrit les périphériques et les sous-systèmes du noyau.

## Trouver de l'aide avec `man`

Avant de chercher sur Internet, le manuel est souvent la réponse la plus rapide et la plus fiable pour la version installée.

| Touche | Action |
|---|---|
| `Espace` / `PageDown` | page suivante |
| `PageUp` | page précédente |
| `↑` / `↓` | ligne par ligne |
| `d` / `u` | descendre / remonter d'une demi-page |
| `/mot` | rechercher `mot` |
| `n` / `N` | occurrence suivante / précédente |
| `g` / `G` | début / fin de la page |
| `q` | quitter |

Quand on ne connaît pas le nom exact de la commande, on cherche par mot-clé dans les descriptions :

```bash
man -k passwd        # toutes les pages qui parlent de "passwd"
```

Une même page peut exister dans plusieurs sections du manuel. Par exemple `passwd` est à la fois une commande (section 1) et un format de fichier (section 5) :

```bash
man 5 passwd         # décrit le fichier /etc/passwd, pas la commande
```

## Motifs et expansions du shell

Avant d'exécuter une commande, Bash remplace certains motifs par la liste de fichiers ou de mots correspondants. Bien maîtriser ces motifs évite beaucoup de boucles inutiles.

### Les jokers (*globbing*)

| Motif | Ce qu'il représente |
|---|---|
| `*` | n'importe quelle suite de caractères, y compris vide |
| `?` | exactement un caractère |
| `[abc]` | un caractère parmi ceux listés |
| `[!abc]` ou `[^abc]` | un caractère **absent** de la liste |
| `[[:alpha:]]`, `[[:digit:]]`, `[[:alnum:]]` | une lettre, un chiffre, une lettre ou un chiffre |
| `[[:lower:]]`, `[[:upper:]]` | une minuscule, une majuscule |
| `[[:punct:]]` | un signe de ponctuation |
| `[[:space:]]` | un « blanc » : espace, tabulation, saut de ligne… |

```bash
$ ls
backup.sh  build.log  config.yml  deploy.sh  notes.txt  run.log
$ ls *.log
build.log  run.log
$ ls [bd]*
backup.sh  build.log  deploy.sh
$ ls ?????.log
build.log
```

### Les accolades

Les accolades génèrent des listes de mots, même si les fichiers n'existent pas encore. Très pratique pour créer une arborescence d'un coup.

```bash
$ echo log-{lun,mar,mer}.txt
log-lun.txt log-mar.txt log-mer.txt
$ echo srv{1..3}
srv1 srv2 srv3
$ echo {a,b}{1,2}
a1 a2 b1 b2
$ mkdir -p projet/{src,docs,tests}
```

### Le tilde

`~` désigne le dossier personnel de l'utilisateur courant, `~nom` celui d'un autre compte. Si le compte n'existe pas, le shell laisse le texte tel quel.

```bash
$ echo ~ ~root ~compte_inexistant
/home/alice /root ~compte_inexistant
```

## Date et heure

`timedatectl` donne une vue complète : heure locale, UTC, fuseau horaire et état de la synchronisation NTP. C'est la première chose que je vérifie quand des horodatages de logs paraissent incohérents.

```bash
$ timedatectl
               Local time: ven. 2024-04-19 10:15:00 CEST
           Universal time: ven. 2024-04-19 08:15:00 UTC
                Time zone: Europe/Paris (CEST, +0200)
System clock synchronized: yes
              NTP service: active
```

`date` accepte un format de sortie, utile dans les scripts (noms de fichiers de sauvegarde par exemple) :

```bash
date +%F            # 2024-04-19
date +%A            # vendredi
date -d "+90 days" +%F   # date dans 90 jours
```

## Inspecter un fichier

| Je veux… | Commande |
|---|---|
| connaître sa nature (texte, binaire, dossier…) | `file /etc/passwd` |
| l'afficher en entier | `cat fichier` |
| voir le début ou la fin | `head fichier`, `tail -n 3 fichier` |
| suivre un fichier qui grossit (log) | `tail -f fichier` |
| compter lignes, mots et octets | `wc fichier` |
| tout savoir : taille, inode, droits, propriétaire, dates, contexte SELinux | `stat fichier` |

## Chercher dans du texte avec `grep`

| Option | Effet |
|---|---|
| `-i` | ignore la casse |
| `-v` | inverse : affiche les lignes qui **ne** correspondent **pas** |
| `-r` | parcourt un dossier récursivement |
| `-A n` / `-B n` | affiche aussi `n` lignes après / avant chaque résultat |
| `-e motif` | permet de combiner plusieurs motifs (« OU ») |
| `-E` | active les expressions régulières étendues (`+`, `?`, `\|`, `()`) |

Les ancres que j'utilise le plus : `^` (début de ligne) et `$` (fin de ligne). Par exemple, pour lire un fichier de configuration sans ses commentaires ni ses lignes vides :

```bash
grep -Ev '^(#|$)' /etc/ssh/sshd_config
```

## Variables et alias

```bash
env                          # variables d'environnement (transmises aux programmes lancés)
set | less                   # toutes les variables du shell, y compris les fonctions
export EDITOR=vim            # créer et exporter une variable en une ligne
unset EDITOR                 # la supprimer
```

Un alias raccourcit une commande longue. Pour qu'il survive à la fermeture du terminal, on l'ajoute dans `~/.bashrc`.

```bash
alias ll='ls -lh --color=auto'
unalias ll
```

---

[⬅ Sommaire](../README.md) · [Chapitre suivant ➡](02-utilisateurs-et-groupes.md)
