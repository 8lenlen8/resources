# Commandes — IP et blocage

> Identifier les IPs suspectes et les bloquer.

---

## Identifier les IPs avec trop de connexions

```bash
ss -tn | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -rn | head
```

→ La première colonne = nombre de connexions, la deuxième = l'IP.
→ Une IP avec 100+ connexions simultanées est suspecte.

## Voir toutes les connexions vers un port

```bash
ss -tn | grep :80
ss -tn | grep :22
```

---

## Bloquer une IP avec iptables

```bash
# Bloquer tout le trafic entrant depuis une IP
iptables -A INPUT -s 192.168.1.99 -j DROP

# Vérifier que la règle est bien en place
iptables -L INPUT -n -v

# Bloquer une IP sur un port spécifique
iptables -A INPUT -s 192.168.1.99 -p tcp --dport 80 -j DROP
```

## Supprimer une règle iptables

```bash
# Supprimer la règle de blocage
iptables -D INPUT -s 192.168.1.99 -j DROP

# Tout remettre à zéro (attention : supprime toutes les règles)
iptables -F
```

## Lister toutes les règles actives

```bash
iptables -L -n -v
iptables -L INPUT -n -v --line-numbers    # avec numéros de ligne
```

---

## Bloquer une IP avec hosts.deny (SSH)

```bash
echo "sshd: 192.168.1.99" >> /etc/hosts.deny
cat /etc/hosts.deny                        # vérifier
```

---

## Ce qui doit t'alerter

| Signe | Action |
|---|---|
| Une IP avec 200+ connexions | bloquer avec iptables |
| Mêmes requêtes répétées en boucle dans access.log | noter l'IP, bloquer |
| IP inconnue dans auth.log avec "Failed password" | tentative de bruteforce SSH |

---

## Liens
- [[commandes-reseau]]
- [[commandes-logs]]
- [[triage-lab-conteneur]]
- [[basics_forma_htw_debug_labs]]
