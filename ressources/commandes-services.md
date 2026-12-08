# Commandes — Services

> Depuis l'intérieur d'un conteneur Docker. `systemctl` n'est pas disponible.

---

## Vérifier si un service tourne

```bash
ps aux | grep nginx
ps aux | grep apache2
ps aux | grep ssh
```

## Lancer un service manuellement

```bash
nginx
apache2ctl start
service ssh start
```

## Arrêter un service

```bash
nginx -s stop
apache2ctl stop
kill $(cat /var/run/nginx.pid)
```

## Recharger la config sans redémarrer

```bash
nginx -s reload
apache2ctl graceful
```

## Tester la config avant de relancer

```bash
nginx -t
apache2ctl configtest
```

---

## Liens
- [[commandes-logs]]
- [[commandes-config]]
- [[triage-lab-conteneur]]
- [[basics_forma_htw_debug_labs]]
