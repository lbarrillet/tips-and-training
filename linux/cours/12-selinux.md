# 12. SELinux

[⬅ Chapitre précédent](11-processus-et-performances.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](13-demarrage-et-depannage.md)

## L'idée en une phrase

Les permissions classiques répondent à « **qui** a le droit ? ». SELinux ajoute une seconde barrière qui répond à « **ce programme** a-t-il le droit de faire **ça** sur **cette ressource** ? ». Même si un serveur web compromis tourne en root, SELinux l'empêche de lire `/etc/shadow` ou d'ouvrir un port inhabituel.

```mermaid
flowchart LR
    A["Processus<br/>httpd_t"] -->|veut lire| B["Fichier"]
    B --> C{"Permissions<br/>classiques OK ?"}
    C -->|Non| X["Refusé"]
    C -->|Oui| D{"Une règle SELinux autorise<br/>httpd_t → type du fichier ?"}
    D -->|Non| Y["Refusé et journalisé<br/>(message AVC)"]
    D -->|Oui| OK["Autorisé"]
```

Les deux contrôles s'additionnent : SELinux ne contourne jamais les permissions classiques, il ne fait que restreindre davantage.

## Les trois modes

| Mode | Comportement | Usage |
|---|---|---|
| **Enforcing** | applique les règles et bloque | mode normal, par défaut sur RHEL |
| **Permissive** | n'applique rien, mais journalise ce qui *aurait* été bloqué | diagnostic : si le problème disparaît en Permissive, c'est bien SELinux |
| **Disabled** | complètement désactivé | à proscrire |

```bash
getenforce                   # mode actuel
setenforce 0                 # passer en Permissive jusqu'au prochain redémarrage
setenforce 1                 # repasser en Enforcing
```

Le mode permanent se règle dans `/etc/selinux/config` (`SELINUX=enforcing`).

## Comment fonctionne la politique

- Chaque processus, fichier et port porte une **étiquette** (un *contexte*), par exemple `system_u:object_r:httpd_sys_content_t:s0`. La partie qui compte au quotidien est le **type**, ici `httpd_sys_content_t`.
- La politique *targeted* de RHEL est une **liste blanche** : une interaction n'est permise que si une règle l'autorise explicitement entre le type du processus et le type de la ressource.
- Tout refus est consigné avec son contexte, ce qui permet de le diagnostiquer.
- Les services fournis par la distribution sont livrés avec une politique fonctionnelle. Quand un refus survient, c'est presque toujours parce qu'un fichier est au mauvais endroit, a été déplacé, ou qu'un service est configuré de façon inhabituelle (port ou dossier non standard).
- Certains comportements optionnels s'activent avec des **booléens** (`getsebool -a`, `setsebool -P`). Ils sont documentés dans les pages `man` dont le nom finit par `_selinux` (par ex. `man httpd_selinux`).

## Les étiquettes de fichiers

Un nouveau fichier reçoit :

- l'étiquette prévue par la politique pour cet emplacement, s'il en existe une ;
- sinon, celle de son dossier parent.

Le piège vient de la **copie et du déplacement** :

| Opération | Étiquette obtenue |
|---|---|
| `cp` | celle de la destination (le fichier est recréé) |
| `mv` | **conserve** celle d'origine, souvent inadaptée au nouvel emplacement |
| `cp -p` ou `cp --preserve=context` | conserve celle d'origine |

> Le scénario classique : je prépare une page dans mon dossier personnel, je la `mv` dans `/var/www/html`, et le serveur web renvoie une erreur 403. Le fichier a gardé le type `user_home_t`, que `httpd` n'a pas le droit de lire. Un `restorecon` règle le problème.

### Commandes clés

```bash
ls -Z fichier                # voir l'étiquette d'un fichier
ps -eZ | grep httpd          # voir l'étiquette d'un processus
restorecon -Rv /var/www      # réappliquer les étiquettes prévues par la politique
chcon -t httpd_sys_content_t /chemin   # changer une étiquette à la main : TEMPORAIRE, écrasé au prochain restorecon
```

`semanage` et `restorecon` sont fournis par les paquets `policycoreutils` et `policycoreutils-python-utils`.

### Exemple complet : servir un site depuis un dossier non standard

```bash
mkdir -p /srv/site
echo "Bonjour" > /srv/site/index.html
ls -Zd /srv/site
#   unconfined_u:object_r:var_t:s0 /srv/site          → httpd ne pourra pas le lire

# 1. Déclarer la règle de façon permanente dans la politique
semanage fcontext -a -t httpd_sys_content_t '/srv/site(/.*)?'

# 2. Appliquer la règle aux fichiers existants
restorecon -Rv /srv/site
#   Relabeled /srv/site from ...:var_t:s0 to ...:httpd_sys_content_t:s0
#   Relabeled /srv/site/index.html from ...:var_t:s0 to ...:httpd_sys_content_t:s0

# 3. Vérifier les règles personnalisées
semanage fcontext -l -C
```

Pourquoi `semanage` + `restorecon` et pas `chcon` ? Parce que la règle est enregistrée dans la politique : elle survivra à un réétiquetage complet du système.

### Ports

Le même principe s'applique aux ports. Pour faire écouter un serveur web sur le port 8090 :

```bash
semanage port -l | grep http_port_t          # ports autorisés pour le web
semanage port -a -t http_port_t -p tcp 8090  # autoriser le port 8090
```

## Diagnostiquer un refus

```bash
ausearch -m AVC -ts recent           # derniers refus SELinux
grep sealert /var/log/messages       # résumé lisible, avec la commande à lancer pour le détail
sealert -l <identifiant>             # explication et solution proposée
```

Ma démarche : lire le refus, identifier le type du processus et celui de la ressource, puis corriger l'**étiquette** ou activer le **booléen** adapté. Désactiver SELinux n'est jamais la solution.

---

[⬅ Chapitre précédent](11-processus-et-performances.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](13-demarrage-et-depannage.md)
