# Commandes — Réseau

> Vérifier ce qui écoute, ce qui se connecte, et depuis où.

---

## Ports ouverts et services qui écoutent

```bash
ss -tulnp
# si ss absent :
netstat -tulnp
cat /proc/net/tcp        # solution de secours, toujours dispo
```

### Lire la sortie de ss -tulnp

```
Netid  State   Local Address:Port   Process
tcp    LISTEN  0.0.0.0:80          nginx
tcp    LISTEN  0.0.0.0:22          sshd
```

| Colonne | Sens |
|---|---|
| `LISTEN` | le service attend des connexions |
| `Local Address:Port` | sur quel port il écoute |
| `Process` | quel programme écoute |

---

## Connexions actives

```bash
ss -tn                             # toutes les connexions TCP actives
ss -tn | grep :80                  # connexions sur le port 80
ss -tn | grep :80 | wc -l          # combien de connexions sur le port 80
ss -tn state established           # connexions établies uniquement
```

## IPs avec le plus de connexions

```bash
ss -tn | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -rn | head
```

→ Si une IP revient des dizaines de fois c'est suspect (flood, DDoS).

## Tester la connectivité

```bash
curl -I http://localhost            # tester le serveur web en local
curl -v http://localhost:80         # mode verbose, voir les headers
ping 8.8.8.8                        # tester la connexion réseau
```

## Interfaces réseau

```bash
ip a                               # toutes les interfaces et leurs IPs
ip r                               # table de routage
```

---

## Liens
- [[commandes-process]]
- [[commandes-ip]]
- [[triage-lab-conteneur]]
- [[basics_forma_htw_debug_labs]]
