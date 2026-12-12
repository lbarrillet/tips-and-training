# 3. Déléguer avec sudo et maîtriser les permissions

[⬅ Chapitre précédent](02-utilisateurs-et-groupes.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](04-services-systemd.md)

## sudo : donner des droits sans donner le mot de passe root

`sudo` permet à un utilisateur d'exécuter une commande avec l'identité d'un autre (le plus souvent root). Avantages par rapport au partage du mot de passe root : chacun s'authentifie avec son propre mot de passe, les droits peuvent être limités à certaines commandes et chaque action est tracée dans les journaux.

### Où se configure-t-il ?

- `/etc/sudoers` : le fichier principal. **On ne l'édite qu'avec `visudo`**, qui verrouille le fichier et vérifie la syntaxe avant d'enregistrer. Une faute de frappe dans ce fichier peut sinon priver tout le monde de `sudo`.
- `/etc/sudoers.d/` : un fichier par règle ou par équipe. C'est ce que je privilégie : plus lisible, facile à déployer avec Ansible, et pas écrasé par une mise à jour (`visudo -f /etc/sudoers.d/fichier` pour l'éditer en toute sécurité).

### Lire une règle

```
%wheel    ALL=(ALL:ALL)    ALL
```

```mermaid
flowchart LR
    A["%wheel<br/><i>qui ?</i><br/>% = un groupe"] --> B["ALL<br/><i>sur quelle machine ?</i>"]
    B --> C["(ALL:ALL)<br/><i>en tant que quel<br/>utilisateur : groupe ?</i>"]
    C --> D["ALL<br/><i>quelles commandes ?</i>"]
```

En clair : les membres du groupe `wheel` peuvent, sur n'importe quel hôte, lancer n'importe quelle commande sous n'importe quelle identité.

### Exemples de règles

| Fichier | Contenu | Effet |
|---|---|---|
| `/etc/sudoers.d/alice` | `alice ALL=(ALL) ALL` | Alice a tous les droits |
| `/etc/sudoers.d/admins` | `%admins ALL=(ALL) ALL` | tous les membres du groupe `admins` ont tous les droits |
| `/etc/sudoers.d/support` | `%support ALL=(root) /usr/bin/systemctl restart httpd` | l'équipe support peut **uniquement** redémarrer le serveur web |

Le dernier exemple illustre le **principe du moindre privilège** : on donne exactement ce qui est nécessaire, rien de plus.

## Permissions classiques : un rappel rapide

Chaque fichier a trois niveaux (propriétaire `u`, groupe `g`, autres `o`) et trois droits (`r` lecture, `w` écriture, `x` exécution, ou traversée pour un dossier).

```bash
chmod 750 script.sh          # rwx pour le propriétaire, r-x pour le groupe, rien pour les autres
chmod g+w partage/           # ajouter l'écriture au groupe
chown alice:devops fichier   # changer propriétaire et groupe
```

## Les permissions spéciales

| Bit | Sur un fichier exécutable | Sur un dossier | Exemple typique |
|---|---|---|---|
| **SUID** (`u+s`, 4xxx) | le programme tourne avec l'identité de **son propriétaire** | aucun effet | `/usr/bin/passwd`, qui doit écrire dans `/etc/shadow` |
| **SGID** (`g+s`, 2xxx) | le programme tourne avec le **groupe** du fichier | les fichiers créés dedans **héritent du groupe du dossier** | dossier partagé d'équipe |
| **Sticky bit** (`o+t`, 1xxx) | aucun effet | chacun ne peut supprimer **que ses propres fichiers**, même avec le droit d'écriture | `/tmp` |

Exemple de dossier partagé propre pour une équipe :

```bash
mkdir /srv/partage
chown root:devops /srv/partage
chmod 3770 /srv/partage      # SGID (2) + sticky (1) + rwx pour propriétaire et groupe
```

Résultat : tout ce qui est créé dedans appartient au groupe `devops`, et personne ne peut effacer le travail d'un collègue.

> **Sécurité :** les binaires SUID root sont une cible privilégiée en cas d'intrusion. `find / -perm -4000 -type f 2>/dev/null` permet d'en faire l'inventaire.

## umask : les droits par défaut

Le `umask` retire des droits à ceux qu'aurait un nouveau fichier (666) ou dossier (777). Avec un umask de `022`, un fichier est créé en `644` et un dossier en `755`.

```bash
umask          # afficher la valeur courante
umask 027      # plus restrictif : rien pour "les autres"
```

La valeur par défaut vient de `/etc/login.defs`, et peut être surchargée par `/etc/profile`, `/etc/bashrc`, `/etc/profile.d/*` ou le `~/.bashrc` de l'utilisateur.

---

[⬅ Chapitre précédent](02-utilisateurs-et-groupes.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](04-services-systemd.md)
