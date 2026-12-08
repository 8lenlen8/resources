# Commandes — Configuration

> Quand un service ne démarre pas, la config est souvent en cause.

---

## Trouver le fichier de config

```bash
nginx -t                              # affiche le chemin de nginx.conf
apache2ctl -V | grep SERVER_CONFIG    # chemin de apache2.conf
find / -name "nginx.conf" 2>/dev/null
find / -name "sshd_config" 2>/dev/null
```

## Lire la config

```bash
cat /etc/nginx/nginx.conf
cat /etc/apache2/apache2.conf
cat /etc/ssh/sshd_config
```

## Éditer la config

```bash
nano /etc/nginx/nginx.conf
nano /etc/apache2/sites-enabled/000-default.conf
nano /etc/ssh/sshd_config
```

## Tester la config

```bash
nginx -t                    # OK ou erreur avec numéro de ligne
apache2ctl configtest
```

## Erreurs de syntaxe fréquentes

| Erreur | Cause |
|---|---|
| `unexpected end of file, expecting ";" or "}"` | accolade `}` ou `;` manquant |
| `unknown directive` | faute de frappe dans un mot clé |
| `No such file or directory` | fichier include qui n'existe pas |
| `invalid parameter` | valeur incorrecte dans un paramètre |

## Vérifier les droits sur un fichier

```bash
ls -la /etc/nginx/nginx.conf
ls -la /var/www/html/
```

---

## Liens
- [[commandes-services]]
- [[commandes-logs]]
- [[triage-lab-conteneur]]
- [[basics_forma_htw_debug_labs]]
