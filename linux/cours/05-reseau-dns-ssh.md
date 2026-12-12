# 5. Réseau : interfaces, résolution de noms, ports et SSH

[⬅ Chapitre précédent](04-services-systemd.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](06-paquets.md)

> Toutes les adresses de ce chapitre utilisent la plage `192.0.2.0/24`, réservée à la documentation.

## Observer les interfaces avec `ip`

`ip` remplace l'ancien `ifconfig`, qui n'est plus installé par défaut sur les distributions récentes.

```bash
ip link show                 # interfaces et leur état (UP / DOWN)
ip -br addr show             # vue compacte : une interface par ligne avec ses IP
ip -s link show eth0         # compteurs : paquets reçus (RX), émis (TX), erreurs, pertes
ip route                     # table de routage, dont la passerelle par défaut
ip link set eth0 up          # activer une interface (non persistant)
```

## Configurer durablement avec NetworkManager (`nmcli`)

Sur RHEL et ses dérivés, la configuration réseau persistante passe par NetworkManager. On distingue :

- le **périphérique** (*device*) : la carte réseau physique ou virtuelle, par ex. `eth0` ;
- la **connexion** : un profil de configuration (IP, passerelle, DNS) appliqué à un périphérique. Un même périphérique peut avoir plusieurs profils, un seul actif à la fois.

Exemple : créer un profil en adressage statique.

| Paramètre | Valeur |
|---|---|
| Nom du profil | `prod` |
| Interface | `eth0` |
| Adresse IP | `192.0.2.20/24` |
| Passerelle | `192.0.2.1` |
| DNS | `192.0.2.1` |

```bash
nmcli con add con-name prod ifname eth0 type ethernet \
  ipv4.method manual \
  ipv4.addresses 192.0.2.20/24 \
  ipv4.gateway 192.0.2.1 \
  ipv4.dns 192.0.2.1

nmcli con up prod            # activer le profil
nmcli con show               # lister les profils
nmcli dev status             # état des périphériques
nmcli con mod prod +ipv4.addresses 192.0.2.21/24   # ajouter une seconde IP
```

Les profils sont enregistrés dans `/etc/NetworkManager/system-connections/<nom>.nmconnection`. On peut les éditer à la main (puis `nmcli con reload`), mais passer par `nmcli` évite les erreurs de syntaxe. Un profil ressemble à ceci :

```ini
[connection]
id=prod
type=ethernet
interface-name=eth0

[ipv4]
method=manual
address1=192.0.2.20/24,192.0.2.1
address2=192.0.2.21/24
dns=192.0.2.1;
```

## Résolution de noms

Quand un programme doit transformer un nom en adresse IP, le système suit l'ordre défini dans `/etc/nsswitch.conf` (ligne `hosts:`). Par défaut :

```mermaid
flowchart LR
    A["Nom à résoudre"] --> B{"Présent dans<br/>/etc/hosts ?"}
    B -->|Oui| C["Adresse trouvée"]
    B -->|Non| D["Requête au serveur DNS<br/>défini dans /etc/resolv.conf"]
    D --> C
```

Dans `/etc/resolv.conf` :

- `nameserver` : adresse d'un serveur DNS (trois au maximum, interrogés dans l'ordre en cas de panne) ;
- `search` : domaines ajoutés automatiquement aux noms courts (`srv01` devient `srv01.lab.local`).

Sur un système géré par NetworkManager, ce fichier est généré à partir du profil de connexion : on modifie donc `ipv4.dns` plutôt que le fichier lui-même.

Pour tester :

```bash
getent hosts srv01           # suit exactement le même chemin que les applications (hosts puis DNS)
dig srv01.lab.local          # interroge directement le DNS, sans passer par /etc/hosts
```

> **Astuce de dépannage :** si `getent` répond mais pas `dig`, l'entrée vient de `/etc/hosts`. L'inverse indique souvent une entrée erronée dans `/etc/hosts` qui masque le DNS.

## Ports et sockets

`/etc/services` associe les numéros de port à leur nom usuel (22 = ssh, 443 = https…).

`ss` est l'outil moderne, `netstat` son ancêtre. Les options sont quasiment les mêmes :

| Option | Effet |
|---|---|
| `-t` / `-u` | sockets TCP / UDP |
| `-l` | uniquement les ports en écoute |
| `-a` | tout : en écoute et connexions établies |
| `-n` | numéros bruts au lieu des noms (plus rapide, plus lisible) |
| `-p` | processus propriétaire du socket |

La combinaison que je tape le plus :

```bash
ss -tulnp       # quels services écoutent, sur quels ports, et quel processus les porte ?
```

## SSH

### Qui est connecté ?

```bash
w -f         # affiche aussi l'adresse d'origine de chaque session
```

### Authentification par clé

```bash
ssh-keygen -t ed25519                    # générer une paire de clés
ssh-copy-id admin@srv01                  # copier la clé publique sur le serveur
ssh admin@srv01                          # se connecter, sans mot de passe désormais
```

`ssh-copy-id` ajoute la clé publique dans `~/.ssh/authorized_keys` du compte distant. Il demande le mot de passe une seule et dernière fois.

### Vérification de l'identité du serveur

À la première connexion, le client mémorise l'empreinte du serveur dans `~/.ssh/known_hosts`. Si elle change ensuite, c'est soit une réinstallation, soit une tentative d'interception. Le comportement est réglé par `StrictHostKeyChecking` (dans `~/.ssh/config`, `/etc/ssh/ssh_config` ou avec `-o`) :

| Valeur | Comportement |
|---|---|
| `yes` | refuse toute clé inconnue ou différente |
| `accept-new` | accepte une nouvelle clé, refuse une clé **modifiée** (bon compromis pour l'automatisation) |
| `no` | accepte tout : à éviter hors environnement de test |

---

[⬅ Chapitre précédent](04-services-systemd.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](06-paquets.md)
