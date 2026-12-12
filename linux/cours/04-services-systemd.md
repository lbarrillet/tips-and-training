# 4. Piloter les services avec systemd

[⬅ Chapitre précédent](03-sudo-et-permissions.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](05-reseau-dns-ssh.md)

systemd est le premier processus lancé par le noyau (PID 1). Il démarre tout le reste, surveille les services et les relance si besoin. Il manipule des **unités** : des services (`.service`), des sockets (`.socket`), des points de montage (`.mount`), des minuteries (`.timer`), des cibles (`.target`)…

## Les commandes indispensables

| Commande | À quoi elle sert |
|---|---|
| `systemctl status UNITÉ` | état détaillé + dernières lignes de log : **la première commande à lancer** quand un service ne répond pas |
| `systemctl start` / `stop` | démarrer / arrêter maintenant |
| `systemctl restart` | arrêter puis redémarrer |
| `systemctl reload` | relire la configuration sans couper le service (quand il le permet) |
| `systemctl enable` / `disable` | lancer / ne plus lancer au démarrage. Avec `--now`, l'effet est aussi immédiat |
| `systemctl mask` / `unmask` | interdire totalement le lancement, même manuel ou par dépendance / lever cette interdiction |

> **`enable` ≠ `start`.** `enable` agit sur le *prochain* démarrage, `start` sur *maintenant*. D'où l'intérêt de `systemctl enable --now` qui fait les deux.

## Explorer

```bash
systemctl list-units --type=service          # services chargés
systemctl list-units --type=socket           # sockets
systemctl list-unit-files --type=service     # tous les services installés et leur état au démarrage
systemctl list-dependencies sshd.service     # de quoi dépend un service
systemctl --failed                           # ce qui est en échec
```

## Lire l'état d'un service

| Mot-clé | Signification |
|---|---|
| `loaded` | systemd a bien lu le fichier de l'unité |
| `active (running)` | le service tourne en continu |
| `active (exited)` | le service a fait une action ponctuelle et s'est terminé normalement |
| `active (waiting)` | le service tourne mais attend un événement |
| `inactive` | arrêté |
| `enabled` / `disabled` | lancé / non lancé au démarrage |
| `static` | ne peut pas être activé seul, mais peut être lancé par une autre unité qui en dépend |
| `masked` | bloqué volontairement |

```mermaid
stateDiagram-v2
    direction LR
    inactive --> active : start
    active --> inactive : stop
    active --> active : restart / reload
    inactive --> masked : mask
    masked --> inactive : unmask
```

---

[⬅ Chapitre précédent](03-sudo-et-permissions.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](05-reseau-dns-ssh.md)
