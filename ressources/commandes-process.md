# Commandes — Processus

> Voir ce qui tourne, qui l'a lancé, et combien de ressources ça consomme.

---

## Lister les processus

```bash
ps aux                    # tous les processus
ps auxf                   # avec arborescence parent → enfant
ps aux | grep nginx       # filtrer par nom
```

### Lire la sortie de ps aux

```
USER   PID  %CPU  %MEM  COMMAND
root   871   0.0   0.1  nginx: master process
www-data 872  0.0  0.1  nginx: worker process
```

| Colonne | Sens |
|---|---|
| `USER` | qui a lancé le processus |
| `PID` | identifiant unique du processus |
| `%CPU` | consommation CPU |
| `%MEM` | consommation RAM |
| `COMMAND` | commande exacte |

---

## Ressources en temps réel

```bash
top -c                    # vue temps réel avec commande complète
# Dans top : appuie sur q pour quitter, k pour killer un process
```

## Informations sur un processus précis

```bash
ls -la /proc/871/exe      # quel binaire tourne derrière ce PID
cat /proc/871/cmdline     # ligne de commande complète
ls /proc/871/fd           # fichiers ouverts par ce processus
```

## Arrêter un processus

```bash
kill 871                  # arrêt propre
kill -9 871               # arrêt forcé (si kill ne suffit pas)
killall nginx             # arrêter tous les processus nginx
```

---

## Ce qui doit t'alerter

| Signe | Problème possible |
|---|---|
| Process inconnu sous `www-data` ou `root` | intrusion, malware |
| `sh` ou `bash` lancé par `nginx` ou `apache` | RCE (exécution de code à distance) |
| CPU à 99% sur un process inconnu | cryptomineur |
| Process avec nom bizarre (`kdevtmpfsi`, `kinsing`) | malware connu |

---

## Liens
- [[commandes-reseau]]
- [[commandes-systeme]]
- [[triage-lab-conteneur]]
- [[basics_forma_htw_debug_labs]]
