# 2. Comptes utilisateurs, groupes et mots de passe

[⬅ Chapitre précédent](01-shell-et-fichiers.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](03-sudo-et-permissions.md)

Sur Linux, tout ce qui touche aux droits repose sur des **numéros** (UID pour un utilisateur, GID pour un groupe), pas sur des noms. Comprendre ça explique la plupart des surprises en administration des comptes.

## Les trois fichiers à connaître

```mermaid
flowchart LR
    P["/etc/passwd<br/>qui existe ?"] --- S["/etc/shadow<br/>mot de passe et expiration"]
    P --- G["/etc/group<br/>qui appartient à quoi ?"]
```

Tous ont le même principe : une ligne par entrée, des champs séparés par `:`.

### `/etc/passwd` : l'identité du compte

```
alice:x:1001:1001:Alice Martin:/home/alice:/bin/bash
```

| Champ | Exemple | Signification |
|---|---|---|
| 1 | `alice` | nom de connexion |
| 2 | `x` | ancien emplacement du mot de passe, aujourd'hui simple marqueur (le vrai est dans `/etc/shadow`) |
| 3 | `1001` | UID |
| 4 | `1001` | GID du **groupe principal** |
| 5 | `Alice Martin` | commentaire libre, souvent le nom complet |
| 6 | `/home/alice` | dossier personnel |
| 7 | `/bin/bash` | shell lancé à la connexion (`/sbin/nologin` pour interdire toute session interactive) |

### `/etc/shadow` : le secret et sa durée de vie

Lisible uniquement par root. Il contient l'empreinte (*hash*) du mot de passe et toute la politique d'expiration.

```
alice:$6$<empreinte>:19800:0:90:7:3:20100:
```

| Champ | Exemple | Signification |
|---|---|---|
| 1 | `alice` | nom du compte |
| 2 | `$6$…` | empreinte du mot de passe (`$6$` = SHA-512) |
| 3 | `19800` | date du dernier changement, en jours depuis le 1er janvier 1970 |
| 4 | `0` | délai minimal avant de pouvoir le changer à nouveau |
| 5 | `90` | durée de validité maximale (vide = n'expire jamais) |
| 6 | `7` | nombre de jours de préavis avant expiration |
| 7 | `3` | jours de grâce après expiration avant verrouillage du compte |
| 8 | `20100` | date d'expiration du **compte** lui-même (vide = jamais) |
| 9 | | réservé |

### `/etc/group` : les appartenances

```
devops:x:3000:alice,bob
```

Nom du groupe, marqueur de mot de passe obsolète, GID, puis la liste des membres **secondaires**.

> **À retenir :** chaque utilisateur a exactement **un** groupe principal (celui de `/etc/passwd`, utilisé par défaut pour les fichiers qu'il crée) et autant de groupes secondaires que nécessaire.

## Plages d'UID

| Plage | Usage |
|---|---|
| `0` | root |
| `1` à `200` | comptes système fixes, réservés à la distribution |
| `201` à `999` | comptes système attribués dynamiquement aux services qui n'ont pas besoin de posséder de fichiers |
| `1000` et plus | utilisateurs « humains » |

Ces bornes se règlent dans `/etc/login.defs`.

## Gérer les comptes

```bash
whoami                       # qui suis-je ?
id alice                     # UID, GID et tous les groupes d'un compte

useradd alice                # créer
useradd -G devops bob        # créer en ajoutant un groupe secondaire
usermod -aG devops alice     # ajouter un groupe secondaire à un compte existant (-a est crucial)
usermod -s /sbin/nologin svc_app   # compte de service sans connexion interactive
passwd alice                 # définir ou changer le mot de passe
userdel alice                # supprimer le compte, garder son dossier
userdel -r alice             # supprimer le compte ET son dossier personnel
```

> **Piège classique :** `userdel` sans `-r` laisse des fichiers qui appartiennent toujours à l'ancien UID. Si un nouveau compte reçoit plus tard ce même UID, il devient propriétaire de ces fichiers « orphelins ». Je pense donc à faire le ménage : `find / -nouser` liste les fichiers sans propriétaire connu.

Un compte en `/sbin/nologin` refuse simplement la session :

```bash
$ su - svc_app
This account is currently not available.
```

## Gérer les groupes

```bash
groupadd devops              # groupe classique
groupadd -r svc_group        # groupe système (GID dans la plage système)
groupmod -n ops devops       # renommer
groupdel ops                 # supprimer
getent group ops             # afficher un groupe (fonctionne aussi avec un annuaire LDAP)
```

## Politique de mots de passe

Les valeurs par défaut pour les **nouveaux** comptes (durée de validité, préavis…) sont dans `/etc/login.defs`. Pour un compte existant, on utilise `chage` :

```bash
chage -l alice                       # voir la politique appliquée
chage -d 0 alice                     # forcer le changement à la prochaine connexion
chage -M 90 -W 7 alice               # validité 90 jours, préavis 7 jours
chage -E $(date -d "+90 days" +%F) prestataire1   # compte temporaire qui expire dans 90 jours
```

Cas concret : pour des comptes de prestataires externes, je combine un mot de passe à changer dès la première connexion (`-d 0`) et une date d'expiration du compte (`-E`), pour qu'aucun accès ne survive à la fin de la mission.

---

[⬅ Chapitre précédent](01-shell-et-fichiers.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](03-sudo-et-permissions.md)
