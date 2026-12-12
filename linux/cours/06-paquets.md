# 6. Paquets RPM et dépôts

[⬅ Chapitre précédent](05-reseau-dns-ssh.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](07-disques-et-systemes-de-fichiers.md)

Sur RHEL et ses dérivés (AlmaLinux, Rocky Linux), les logiciels sont livrés en paquets `.rpm`. Deux niveaux d'outils :

- `rpm` agit sur **un fichier ou un paquet précis**, sans gérer les dépendances ;
- `dnf` (successeur de `yum`) **télécharge depuis des dépôts et résout les dépendances**. C'est l'outil du quotidien.

## Examiner un paquet avant de l'installer

```bash
rpm -qpi outil-1.0-1.noarch.rpm       # informations : version, éditeur, description
rpm -qpl outil-1.0-1.noarch.rpm       # liste des fichiers qu'il installerait
rpm -qp --scripts outil-1.0-1.noarch.rpm   # scripts exécutés à l'installation : à lire avant d'installer un paquet inconnu
rpm2cpio outil-1.0-1.noarch.rpm | cpio -tv  # lister le contenu brut sans rien installer
```

Et pour un paquet déjà installé :

```bash
rpm -qa | grep httpd         # est-il installé ?
rpm -qf /etc/ssh/sshd_config # quel paquet a fourni ce fichier ?
```

## Les commandes `dnf` essentielles

```bash
dnf search nginx             # chercher
dnf info nginx               # détails
dnf install nginx            # installer avec ses dépendances
dnf update                   # mettre à jour le système
dnf remove nginx             # désinstaller
dnf provides */semanage      # quel paquet fournit cette commande ?
dnf history                  # historique des opérations (et possibilité de les annuler)
dnf repolist                 # dépôts actifs
```

## Déclarer un dépôt

Un dépôt se décrit dans un fichier `.repo` placé dans `/etc/yum.repos.d/` :

```ini
[depot-interne]
name=Dépôt interne de l'entreprise
baseurl=http://depot.lab.local/rhel9/x86_64/
enabled=1
gpgcheck=1
gpgkey=http://depot.lab.local/RPM-GPG-KEY-interne
```

> `gpgcheck=1` vérifie la signature de chaque paquet. Le désactiver (`gpgcheck=0`) est toléré en laboratoire, mais en production c'est la garantie que les paquets n'ont pas été altérés.

---

[⬅ Chapitre précédent](05-reseau-dns-ssh.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](07-disques-et-systemes-de-fichiers.md)
