# 10. Les journaux système

[⬅ Chapitre précédent](09-planification.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](11-processus-et-performances.md)

## Deux systèmes qui cohabitent

```mermaid
flowchart LR
    S["Noyau, services,<br/>applications"] --> J["systemd-journald<br/>journal binaire, indexé"]
    J --> R["rsyslog<br/>fichiers texte"]
    J --> Q["journalctl<br/>requêtes filtrées"]
    R --> F["/var/log/messages<br/>/var/log/secure<br/>…"]
```

- **journald** collecte tout, dans un format binaire qu'on interroge avec `journalctl`.
- **rsyslog** reçoit une copie et l'écrit dans des fichiers texte classiques, triés par thème. Il sait aussi envoyer les logs vers un serveur central.

## Où chercher dans `/var/log` ?

| Fichier | Contenu |
|---|---|
| `/var/log/messages` | le fourre-tout : la majorité des messages système |
| `/var/log/secure` | authentifications, `sudo`, connexions SSH : **le premier fichier à lire en cas de soupçon d'intrusion** |
| `/var/log/maillog` | serveur de messagerie |
| `/var/log/cron` | exécution des tâches planifiées |
| `/var/log/boot.log` | messages affichés pendant le démarrage |

## Comment rsyslog trie : fonction et priorité

Chaque message porte deux étiquettes : sa **fonction** (*facility*, qui l'a émis) et sa **priorité** (sa gravité). Les règles de tri sont dans `/etc/rsyslog.conf` et `/etc/rsyslog.d/*.conf`.

**Fonctions principales**

| Fonction | Origine |
|---|---|
| `kern` | noyau |
| `user` | programmes utilisateur |
| `mail` | messagerie |
| `daemon` | services système |
| `auth`, `authpriv` | authentification et sécurité |
| `syslog` | rsyslog lui-même |
| `cron` | planificateur |
| `local0` à `local7` | libres, pour ses propres applications |

**Priorités, de la plus grave à la moins grave**

| N° | Priorité | Sens |
|---|---|---|
| 0 | `emerg` | le système est inutilisable |
| 1 | `alert` | intervention immédiate nécessaire |
| 2 | `crit` | situation critique |
| 3 | `err` | erreur |
| 4 | `warning` | avertissement |
| 5 | `notice` | événement normal mais notable |
| 6 | `info` | information |
| 7 | `debug` | détail de débogage |

Une règle comme `authpriv.*  /var/log/secure` signifie : tous les messages d'authentification, quelle que soit leur priorité, vont dans `/var/log/secure`.

## Interroger le journal avec `journalctl`

```bash
journalctl -p err                    # priorité err et plus grave
journalctl -u sshd.service           # un seul service
journalctl -f                        # suivre en direct (comme tail -f)
journalctl -b                        # depuis le dernier démarrage
journalctl -b -1 -p err              # erreurs du démarrage précédent (si journal persistant)
journalctl --since today
journalctl --since "2024-03-11 20:30" --until "2024-03-14 10:00"
journalctl _SYSTEMD_UNIT=sshd.service _PID=2110   # combiner plusieurs champs
```

## Conserver le journal après un redémarrage

Le comportement se règle avec le paramètre `Storage=` dans `/etc/systemd/journald.conf` :

| Valeur | Comportement |
|---|---|
| `persistent` | stockage sur disque dans `/var/log/journal` (créé si besoin) |
| `volatile` | stockage en mémoire dans `/run/log/journal` : tout est perdu au redémarrage |
| `auto` (défaut) | persistant si `/var/log/journal` existe, volatil sinon |
| `none` | aucun stockage local (les messages peuvent quand même être transmis à rsyslog) |

Mise en place :

```bash
mkdir -p /var/log/journal
# dans /etc/systemd/journald.conf : Storage=persistent
systemctl restart systemd-journald
```

> Un journal persistant est indispensable pour comprendre un plantage : sans lui, tout ce qui précède le redémarrage a disparu.

---

[⬅ Chapitre précédent](09-planification.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](11-processus-et-performances.md)
