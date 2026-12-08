
_**Username : eleve**_ 
**Password: elevehtw**
# docker start/stop

	`cd labo` 

démarrer les conteneurs

	`sudo docker compose up -d `

vérifier que les conteneurs tournent + ID et nom
	
	`sudo docker ps -a`

entrer dans le conteneur
	
	`sudo docker exec -it ID_ou_nom bash`

arrêter et supprimer les conteneurs
	
	`sudo docker compose down`

éteindre la VM
	
	`sudo poweroff`
___
# SSH

infos réseau interface ens33, terminale VM

	`ip a show ens33`  

ouvre une connexion vers ma machine (protocole SSH) terminale local

	`ssh nom_utilisateur@ip` 
___
# protocole à suivre par Claude IA

(**à l'intérieur d'un conteneur docker**)

**la consigne te dit où regarder en premier, pas quand t'arrêter**

## 1 vérification des services 

	`ps aux | grep nginx
	`ps aux | grep apache2
	`ps aux | grep ssh

	`grep nginx` = service arrêté 

si service arrêté, relancer manuellement :

	`nginx`

	`nginx -g "daemon off;"`
	
	(message d'erreur s'affiche)
___

## 2 lire logs

	`cat /var/log/nginx/error.log | tail -30
	`cat /var/log/nginx/access.log | tail -30

si vides ou absents :
	
	`nginx -t` = teste la config et affiche l'erreur directement

regarder :

	lignes marquées [error] ou [emerg]
	premier message d'erreur chronologiquement
	nom de fichier et numéro de ligne si erreur de config

erreurs fréquentes :

syntaxe cassée dans le fichier config

	unexpected end of file, expecting ";" or "}"

port 80 déjà utilisé par un autre process

	bind() to 0.0.0.0:80 failed

mauvais droits sur un fichier ou dossier

	Permission denied

un fichier référencé n'existe pas

	No such file or directory

le service n'écoute pas sur ce port

	connection refused
___
## 3 tester la config

teste la syntaxe de nginx.conf et apache :
	
	nginx -t

	apache2ctl configtest 

regarder :

	`syntax is ok` = config valide

	`test failed` = erreur de syntaxe, le message dit exactement où

## 4 état du réseau

ports ouverts et quel process les écoute

	ss -tulnp

si ss n'est pas disponible

	netstat -tulnp

solution de secours

	cat /proc/net/tcp

connexions actives sur un port :

	ss -tn | grep :80

/

	ss -tn | grep :80 | wc -l

(combien de connexions)

regarder :

	Port 80 absent = le service n'écoute pas = config ou service arrêté

	Port 80 présent, mauvais process = un autre service écoute à la place

	`wc -l` > 500 = flood possible, ddos
___
## 5 ressources système

CPU et RAM en temps réel + nom des process

	top -c

charge système si top absent

	cat /proc/loadavg

regarder :

CPU > 80% en continu = surcharge, possible attaque ou boucle infinie

process inconnu qui consomme tout = suspect ??

RAM proche de 100% = service va crasher
___
## 6 process / IP suspects

process = programme en cours d'exécution

Arbre des processus

	ps auxf

IPs avec le plus de connexions

	ss -tn | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -rn | head

regarder :

IP qui revient des dizaines de fois = source d'un flood

process avec un nom bizarre = suspect ??

process dont le parent est inattendu = très suspect ??????
___
# conclusion temporaire pour diriger les recherches

	observation : ce que j'ai vu concrètement
	hypothèse 1 : cause possible
	hypothèse 2 : autre cause possible
	test suivant : commande qui va éliminer une hypothèse

___
### Étape 1 — Service tourne ?
commande :
résultat :

### Étape 2 — Logs
commande :
erreur lue :

### Étape 3 — Config
commande :
résultat :

### Étape 4 — Réseau
commande :
résultat :

### Étape 5 — Ressources
commande :
résultat :

### Étape 6 — Process / IP suspects
commande :
résultat :

---

## Conclusion temporaire
Observation :
Hypothèse 1 :
Hypothèse 2 :
Test suivant :
___
Triage → Hypothèse → Test → Fix → Vérification → Capitalisation

---

## Notes associées

| Étape | Note |
|---|---|
| 1 — Services | [[commandes-services]] |
| 2 — Logs | [[commandes-logs]] |
| 3 — Config | [[commandes-config]] |
| 4 — Réseau | [[commandes-reseau]] |
| 5 — Système | [[commandes-systeme]] |
| 6 — Process | [[commandes-process]] |
| 6 — IP | [[commandes-ip]] |
