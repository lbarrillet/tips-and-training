# 7. Exposer ses services : le reverse-proxy Traefik

[⬅ Chapitre précédent](06-dockerfile.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](08-securite.md)

## Le problème

Avec la publication de ports, chaque service a besoin de **son propre port** sur l'hôte (8081, 8082, 8083...). Ce n'est ni pratique ni standard pour les utilisateurs, qui s'attendent à passer par les ports 80 / 443.

## Le principe du reverse-proxy

Un reverse-proxy est **le seul point d'entrée** : il écoute sur les ports 80 / 443 et, selon la requête reçue, la transmet au bon service.

```mermaid
flowchart LR
    U["Navigateur"] -->|"http://app1.exemple.test"| T
    U -->|"http://app2.exemple.test"| T
    U -->|"http://exemple.test/app3"| T
    subgraph HOST["Hôte Docker"]
        T["Traefik<br/>seul port publié : 80"]
        T -->|"règle Host(app1...)"| A1["Service app1"]
        T -->|"règle Host(app2...)"| A2["Service app2"]
        T -->|"règle PathPrefix(/app3)"| A3["Service app3"]
    end
```

Règles de routage possibles :

- **par nom de domaine (FQDN)** : `app1.exemple.test`. Nécessite que ce nom soit résolu, par un DNS ou le fichier `hosts` ;
- **par préfixe de chemin** : `exemple.test/app3` ;
- **par combinaison** des deux.

Solutions courantes : Traefik, Caddy, Nginx, HAProxy, Apache, Envoy. Dans Kubernetes, ce rôle est tenu par un *Ingress controller*.

## Pourquoi Traefik ?

Traefik est pensé pour les conteneurs : il **se reconfigure tout seul**. Il écoute les événements du démon Docker et lit les **labels** posés sur les conteneurs. Quand un service démarre ou s'arrête, la route est ajoutée ou retirée automatiquement, sans redémarrage.

```yaml
services:
  traefik:
    image: traefik:v3
    command:
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false   # n'expose que les services explicitement marqués
      - --entrypoints.web.address=:80
    ports:
      - "80:80"
    volumes:
      - /run/docker.sock:/var/run/docker.sock:ro     # pour détecter les conteneurs

  app1:
    image: traefik/whoami
    labels:
      - traefik.enable=true
      - traefik.http.routers.app1.rule=Host(`app1.exemple.test`)
      - traefik.http.routers.app1.entrypoints=web
```

Test sans DNS, en forçant l'en-tête `Host` :

```bash
curl -H "Host: app1.exemple.test" http://<ip-hote-docker>
```

> 🔒 Donner à Traefik l'accès à la socket Docker revient à lui donner un accès très privilégié. En production, on la monte en lecture seule, voire on passe par un proxy de socket qui filtre les appels autorisés.

👉 Mise en œuvre sur la stack LEMP : [`tp/lemp/`](../tp/lemp/)

---

[⬅ Chapitre précédent](06-dockerfile.md) · [Sommaire](../README.md) · [Chapitre suivant ➡](08-securite.md)
