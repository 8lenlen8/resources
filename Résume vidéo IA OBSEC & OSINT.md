# Sources
[Vidéo OBSEC][https://youtu.be/_urayCret0U?si=sxQapmZcmXry8qaC](https://youtu.be/_urayCret0U?si=sxQapmZcmXry8qaC)
[Vidéo OSINT][https://youtu.be/YKrXCmPp56k?si=Y7dA9gCPHCNWBWG9](https://youtu.be/YKrXCmPp56k?si=Y7dA9gCPHCNWBWG9)

# PARTIE 1

## Tableau récapitulatif des outils

## Outils OSINT

|                  |                 |                                                           |
| ---------------- | --------------- | --------------------------------------------------------- |
| **Outil**        | **Catégorie**   | **Usage**                                                 |
| Sherlock         | Username        | Recherche d'un pseudo sur 400+ plateformes                |
| ExifTool         | Métadonnées     | Lecture et écriture exhaustive de métadonnées de fichiers |
| MAT2             | Métadonnées     | Nettoyage automatique de métadonnées multi-formats        |
| Wayback Machine  | Archivage       | Snapshots historiques de pages web                        |
| archive.today    | Archivage       | Snapshots à la demande, conservation pérenne              |
| Osintgram        | Réseaux sociaux | Extraction massive Instagram                              |
| CrossLinked      | Réseaux sociaux | Scraping LinkedIn par organisation                        |
| QGIS             | Géospatial      | SIG open source pour analyse géographique                 |
| Google Earth Pro | Géospatial      | Imagerie satellite, historique, mesures                   |
| Maltego          | Cartographie    | Représentation visuelle de liens entre entités            |
| SpiderFoot       | Automation      | Plateforme d'OSINT automatisée multi-modules              |
| Shodan           | Infrastructure  | Moteur de recherche pour appareils connectés              |

## Outils OPSEC

|                       |               |                                                      |
| --------------------- | ------------- | ---------------------------------------------------- |
| **Outil**             | **Catégorie** | **Usage**                                            |
| Qubes OS              | OS            | Compartimentation par VM (référence)                 |
| Tails                 | OS            | OS amnésique sur clé USB pour opérations ponctuelles |
| GrapheneOS            | Mobile        | Android durci sans Google                            |
| Tor Browser           | Navigation    | Anonymisation réseau via protocole Onion             |
| Firefox + arkenfox    | Navigation    | Configuration durcie de Firefox                      |
| uBlock Origin         | Navigation    | Blocage publicités et trackers                       |
| uMatrix               | Navigation    | Contrôle granulaire des requêtes par site            |
| Macchanger            | Réseau        | Randomisation d'adresse MAC                          |
| ProtonMail / Tutanota | Email         | Email chiffré end-to-end                             |
| Signal                | Messagerie    | Messagerie chiffrée référence                        |
| KeePassXC             | Mots de passe | Gestionnaire local, sans cloud                       |
| VeraCrypt             | Chiffrement   | Conteneurs chiffrés et volumes cachés                |
| SearXNG               | Recherche     | Métamoteur auto-hébergeable, sans logs               |

## Checklist OPSEC quotidienne

## Niveau 1 — Hygiène de base (tout utilisateur)

•       Mot de passe unique par compte, généré aléatoirement, stocké dans KeePassXC

•       2FA activé partout où c'est possible (TOTP > SMS)

•       Chiffrement intégral du disque sur tous les appareils

•       uBlock Origin installé sur tous les navigateurs

•       Sauvegardes chiffrées (3-2-1 : 3 copies, 2 supports, 1 hors site)

## Niveau 2 — Vie privée renforcée

•       Email principal sur ProtonMail / Tutanota / auto-hébergé

•       Aliases email par service (SimpleLogin, AnonAddy)

•       Recherches via SearXNG ou Startpage

•       Téléphone sous GrapheneOS ou équivalent

•       DNS chiffré (DoH, DoT) — ex : NextDNS

•       Stripping systématique des EXIF avant tout partage de fichier

## Niveau 3 — Opérations sensibles

•       Qubes OS sur la machine de travail sensible

•       Compartimentation totale : aucune réutilisation d'identité, d'email, de numéro

•       Tor systématique pour les opérations à risque

•       MAC spoofing automatique à chaque connexion

•       Aucun parler de ses activités à l'oral ou hors canaux chiffrés

•       Aliases brûlés après chaque opération

## Niveau 4 — Paranoïa avancée

•       Tails sur clé USB pour les opérations critiques

•       Hardware dédié et physiquement séparé (laptop air-gappé pour signature de transactions)

•       Cage de Faraday pour les téléphones lors d'opérations

•       Génération de bruit comportemental actif

•       Connexion via Wi-Fi publics non récurrents

## Conclusion

L'OSINT et l'OPSEC sont les deux faces d'une même pièce. Comprendre comment les informations s'agrègent et se déanonymisent (OSINT) est le préalable à savoir comment s'en défendre (OPSEC). L'inverse est aussi vrai : un défenseur ignorant des techniques d'attaque construit des protections inadaptées.

**Trois principes à retenir :**

**1. La sécurité est asymétrique.** L'attaquant n'a besoin de réussir qu'une fois ; le défenseur doit réussir à chaque instant. Une seule erreur d'OPSEC suffit (voir Sabu, Eldo Kim). La discipline systématique vaut mieux que la sophistication ponctuelle.

**2. L'humain est toujours le maillon faible.** Aucune technologie ne compense une fuite verbale, une réutilisation d'alias, un selfie publié par négligence. L'OPSEC est avant tout un état d'esprit, pas un ensemble d'outils.

**3. La permanence d'internet est totale.** Toute donnée publiée a une probabilité non nulle d'être conservée indéfiniment. Partez de cette hypothèse pour chaque interaction numérique. La meilleure défense reste la donnée jamais générée.

Ces disciplines ne sont jamais terminées : elles évoluent au rythme des outils, des plateformes, des usages, et désormais de l'IA. La veille permanente fait partie intégrante de la pratique. Et au-delà de toute considération technique, l'éthique reste le filtre indispensable : ces compétences peuvent protéger comme nuire, et la responsabilité de l'opérateur est toujours engagée.

## PARTIE 2

## OSINT
qgis = vgtx geoint

nettoyage =  ExifTool / MAT2 / FFmpeg / ImageMagick

archives = archive.org / archive.today /  Google Cache / Common Crawl

HUMINT = Renseignement humain

hash SHA-256 = Get-FileHash fichier.pdf -Algorithm SHA256

## Google Dorking
Trouver une donnée exposée est légal ; l'exploiter ne l'est pas
(article 323-1 du Code pénal)

|               |                                                                                               |
| ------------- | --------------------------------------------------------------------------------------------- |
| **Opérateur** | **Effet**                                                                                     |
| site:         | Restreint la recherche à un domaine. Ex : site:exemple.com filetype:pdf                       |
| filetype:     | Cible un format de fichier (pdf, xlsx, sql, env, log, conf...)                                |
| intitle:      | Cherche dans les titres de page (utile pour les listings de répertoires : intitle:"index of") |
| inurl:        | Cherche dans les URL. Ex : inurl:admin inurl:login                                            |
| intext:       | Cherche dans le corps de la page.                                                             |
| "..."         | Recherche exacte d'une expression.                                                            |
| -mot          | Exclut un terme.                                                                              |
| OR / AND      | Logique booléenne.                                                                            |
exemples = 

•       intitle:"index of" "parent directory" — listings de répertoires ouverts

•       filetype:env "DB_PASSWORD" — fichiers .env exposés contenant des mots de passe

•       filetype:log inurl:"/var/log" — fichiers de logs exposés

•       site:pastebin.com "api_key" — clés d'API leakées sur Pastebin

## Défense

•       Génération massive de faux contenus pour noyer le signal réel

•       Création d'identités synthétiques crédibles

•       Faux historiques de réseaux sociaux pour brouiller la stylométrie

## OBSEC

•       Réduire le volume de données générées

•       Compartimenter pour limiter le rayon d'explosion d'une fuite

•       Rendre la corrélation entre identités plus coûteuse pour l'attaquant que le bénéfice attendu

•       Empêcher que des données triviales s'agrègent en un profil exploitable

## MAC spoofing

- macchanger empêchant le tracking matériel au sein d'un réseau local

- rfkill pour couper le Wi-Fi pendant les opérations sensibles

- Téléphone burner

- Laptop dédié

-  croiser les comptes

- Ne jamais lier oralement ou par écrit son identité réelle à un pseudo en ligne

Nettoyage des métadonnées = Scripter le stripping en amont
exemple = exiftool -all= -overwrite_original photo.jpg

Intégrer le nettoyage dans un dossier-watcher

Vérifier après stripping avec exiftool -a -G1 -s fichier.jpg

Ne JAMAIS faire confiance au stripping automatique des plateformes

 Dégooglisation =

Demander une archive complète de ses données Google via Google Takeout
