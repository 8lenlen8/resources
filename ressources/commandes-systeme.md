# Commandes — Système

> Comprendre l'environnement dans lequel tu travailles.

---

## Identité de la machine

```bash
hostname                  # nom du conteneur ou de la machine
cat /etc/os-release       # version exacte de la distrib
uname -a                  # noyau et architecture
```

## Qui est connecté

```bash
who                       # utilisateurs connectés en ce moment
id                        # ton identité actuelle (user, groupes)
whoami                    # juste ton nom d'utilisateur
```

## Depuis combien de temps la machine tourne

```bash
uptime
cat /proc/uptime
```

## Ressources disponibles

```bash
free -h                   # RAM disponible et utilisée
df -h                     # espace disque par partition
du -sh /var/log/*         # taille des dossiers de logs
```

## Variables d'environnement

```bash
env                       # toutes les variables d'environnement
echo $PATH                # chemin de recherche des binaires
```

## Fichiers récemment modifiés

```bash
find /etc -mtime -1 -type f          # modifiés dans les dernières 24h
find /var/www -mtime -1 -type f      # idem dans le dossier web
ls -lt /etc/nginx/                   # triés par date de modification
```

## Droits et permissions

```bash
ls -la /etc/nginx/nginx.conf         # voir les droits d'un fichier
stat /etc/nginx/nginx.conf           # infos complètes (droits, dates, taille)
```

---

## Liens
- [[commandes-process]]
- [[commandes-logs]]
- [[triage-lab-conteneur]]
- [[basics_forma_htw_debug_labs]]
