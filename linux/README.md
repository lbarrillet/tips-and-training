# 🐧 Administration Linux (RHEL) : mes notes de référence

> **Type :** apprentissage, notes personnelles rédigées à partir de ma préparation aux formations Red Hat RH124 et RH134 (parcours RHCSA)
> **Environnement de travail :** machines virtuelles RHEL / AlmaLinux en laboratoire
> **Objectif :** maîtriser l'administration courante d'un serveur Linux d'entreprise, de la gestion des comptes au dépannage du démarrage

---

## En bref

Ces formations couvrent le socle de l'administration système Linux en environnement professionnel. Plutôt que de garder des notes de cours brutes, je les ai réécrites sous forme d'un aide-mémoire organisé par thème : pour chaque sujet, ce qu'il faut comprendre, les commandes que j'utilise réellement, et les pièges que j'ai rencontrés en TP.

Ce que je sais faire :

| Domaine | Compétences |
|---|---|
| **Shell** | Naviguer efficacement, utiliser les motifs et expansions de Bash, chercher dans des fichiers avec `grep` et les expressions régulières |
| **Comptes et accès** | Créer et gérer utilisateurs et groupes, appliquer une politique d'expiration des mots de passe, déléguer des droits précis avec `sudo` |
| **Permissions** | Utiliser les droits classiques, les bits spéciaux (SUID, SGID, sticky) et le `umask` pour sécuriser des dossiers partagés |
| **Services** | Démarrer, activer, masquer et diagnostiquer des services avec systemd |
| **Réseau** | Configurer des interfaces en statique avec NetworkManager, comprendre la résolution de noms, identifier les ports en écoute, sécuriser SSH par clés |
| **Logiciels** | Installer et inspecter des paquets RPM, déclarer des dépôts `dnf` |
| **Stockage** | Partitionner, formater, monter de façon persistante via `fstab`, ajouter du swap, gérer des volumes LVM extensibles à chaud |
| **Automatisation** | Planifier des tâches ponctuelles (`at`) et récurrentes (`cron`, `anacron`) |
| **Supervision** | Exploiter les journaux (`journalctl`, rsyslog), suivre les processus et la charge, appliquer un profil de performance `tuned` |
| **Sécurité** | Diagnostiquer et corriger des refus SELinux (contextes de fichiers, ports, booléens) sans désactiver la protection |
| **Dépannage** | Démarrer en mode secours ou urgence, réparer un `fstab` défectueux, réinitialiser un mot de passe root perdu |

---

## Comment j'aborde un problème sur un serveur

C'est la démarche que ces formations m'ont fait acquérir, et que j'applique désormais systématiquement.

```mermaid
flowchart LR
    A["Symptôme<br/>(service KO, accès refusé…)"] --> B["État du service<br/>systemctl status"]
    B --> C["Journaux<br/>journalctl -u / -p err"]
    C --> D{"Cause ?"}
    D -->|Droits| E["Permissions,<br/>sudo, SELinux"]
    D -->|Réseau| F["ip, ss, DNS,<br/>pare-feu"]
    D -->|Stockage| G["df, lsblk,<br/>fstab, LVM"]
    D -->|Ressources| H["top, uptime,<br/>processus"]
    E --> I["Corriger<br/>puis vérifier"]
    F --> I
    G --> I
    H --> I
```

---

## Sommaire

1. [Le shell au quotidien : aide, motifs, fichiers et variables](cours/01-shell-et-fichiers.md)
2. [Comptes utilisateurs, groupes et mots de passe](cours/02-utilisateurs-et-groupes.md)
3. [Déléguer avec sudo et maîtriser les permissions](cours/03-sudo-et-permissions.md)
4. [Piloter les services avec systemd](cours/04-services-systemd.md)
5. [Réseau : interfaces, résolution de noms, ports et SSH](cours/05-reseau-dns-ssh.md)
6. [Paquets RPM et dépôts](cours/06-paquets.md)
7. [Disques, partitions, systèmes de fichiers et swap](cours/07-disques-et-systemes-de-fichiers.md)
8. [LVM : un stockage souple](cours/08-lvm.md)
9. [Planifier des tâches : at, cron et anacron](cours/09-planification.md)
10. [Les journaux système](cours/10-journaux.md)
11. [Processus, tâches de fond et performances](cours/11-processus-et-performances.md)
12. [SELinux](cours/12-selinux.md)
13. [Démarrage, mot de passe root perdu et dépannage](cours/13-demarrage-et-depannage.md)

---

### Todo à approfondir

- Le pare-feu avec `firewalld`
- La gestion fine de la mémoire et du swap
- Un serveur de messagerie Postfix
- L'éditeur `vim` (parcours `vimtutor`)

---
