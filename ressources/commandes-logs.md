# Commandes — Logs

> Lire les logs est toujours la deuxième étape du triage.

---

## Logs nginx

```bash
cat /var/log/nginx/error.log | tail -30
cat /var/log/nginx/access.log | tail -30
tail -f /var/log/nginx/error.log        # en temps réel
```

## Logs Apache

```bash
cat /var/log/apache2/error.log | tail -30
cat /var/log/apache2/access.log | tail -30
tail -f /var/log/apache2/error.log
```

## Logs SSH

```bash
cat /var/log/auth.log | tail -30
grep "Failed password" /var/log/auth.log   # tentatives de connexion échouées
grep "Accepted" /var/log/auth.log          # connexions réussies
```

## Logs système

```bash
cat /var/log/syslog | tail -50
dmesg | tail -30                           # messages du noyau
```

## Chercher une erreur dans un log

```bash
grep "error" /var/log/nginx/error.log
grep "error\|failed\|crit" /var/log/nginx/error.log    # plusieurs mots clés
```

---

## Ce que tu cherches dans un log

| Mot clé | Niveau de gravité |
|---|---|
| `[notice]` / `[info]` | normal |
| `[warn]` | à surveiller |
| `[error]` | problème |
| `[crit]` / `[emerg]` | critique, service probablement arrêté |

---

## Liens
- [[commandes-services]]
- [[commandes-config]]
- [[triage-lab-conteneur]]
- [[basics_forma_htw_debug_labs]]
