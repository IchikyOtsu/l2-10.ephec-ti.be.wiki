# Schéma réseau - Analyse de sécurité
## Légende :
Notre infrastructure est hébergée sur un VPS chez OVH avec l'IP publique 54.37.15.108.

Le VPS exécute Ubuntu 20.04 LTS et héberge plusieurs conteneurs Docker :

    web : Serveur Nginx, ports 80 et 443 exposés
    php : Application PHP, réseau interne avec web
    db : Base de données MariaDB, réseau interne avec php
    dns : Serveur Bind9, port 53 UDP/TCP exposé
    mailserver : Serveur mail, ports SMTP (25, 465, 587) et IMAP (143, 993) exposés

Les données persistentes sont stockées dans des volumes Docker dédiés.
...
## Schéma :
...
# Identification des biens à sécuriser
### Le serveur VPS

Le serveur VPS dispose de l'adresse IP publique 54.37.15.108. Ce serveur héberge l'ensemble des services nécessaires au bon fonctionnement de notre plateforme, sous forme de conteneurs Docker. Toute compromission de ce serveur aurait des conséquences dramatiques sur l'ensemble du système. Il est donc crucial de sécuriser cet élément central, en contrôlant strictement les accès, en maintenant le système à jour, et en surveillant son activité.

### Les conteneurs Docker et leurs services
Notre architecture repose sur plusieurs conteneurs Docker, chacun exécutant un service spécifique. Bien que ces conteneurs soient isolés les uns des autres, une vulnérabilité dans l'un d'eux pourrait être exploitée pour prendre le contrôle du conteneur, voler des données, ou perturber le service. Il est donc important de durcir la configuration de chaque conteneur, de limiter leurs privilèges et leurs interactions.  
Voici le détail des différents conteneurs et des enjeux de sécurité associés :
  
- Le conteneur `web` exécute un serveur Nginx qui héberge le site vitrine de notre projet. Il est exposé sur les ports standards HTTP (80) et HTTPS (443). Un attaquant qui prendrait le contrôle de ce conteneur pourrait défigurer notre site, voler des données de session, ou tenter d'attaquer les visiteurs via des scripts malveillants. La confidentialité et l'intégrité des pages servies doivent donc être assurées.

- Le conteneur `php`, bien que non directement exposé sur Internet, ce conteneur interagit avec le serveur Web et la base de données pour générer les pages dynamiques. Toute vulnérabilité dans le code de l'application (injection SQL, upload arbitraire, XSS...) pourrait permettre à un attaquant de prendre le contrôle de l'application, et potentiellement d'accéder à la base de données ou au système de fichiers. Il est donc essentiel de développer du code sécurisé, de valider toutes les entrées utilisateur, et de tester régulièrement l'application.

- Le conteneur `db` héberge notre base de données MariaDB. Il s'agit d'un bien critique puisqu'il contient toutes les données de l'application : informations utilisateurs, contenus, configuration... Un accès non autorisé à cette base pourrait entraîner un vol de données massif. Une corruption de la base rendrait l'application inutilisable. Il est donc crucial de durcir la configuration de MariaDB, de chiffrer les données sensibles, de maintenir les sauvegardes à jour, et de contrôler précisément les accès à la base.

- Le conteneur `dns` exécute le serveur de noms Bind9 qui fait autorité sur notre domaine `l2-10.ephec-ti.be`. Ce service est exposé sur le port 53 en UDP et TCP pour répondre aux requêtes DNS publiques. Un attaquant qui prendrait le contrôle de ce conteneur pourrait modifier nos enregistrements DNS pour rediriger notre trafic, voler des données d'authentification, ou réaliser des attaques par hameçonnage. La disponibilité et l'intégrité des données de ce serveur doivent donc être garanties.  

- Le conteneur `mailserver` héberge notre serveur de messagerie électronique. Il gère l'envoi et la réception des emails pour notre domaine, en exposant les ports SMTP (25, 465, 587) et IMAP (143, 993). Ce service traite à la fois des données très sensibles (contenu des emails, pièces jointes potentiellement confidentielles) mais présente aussi un risque pour notre réputation si un attaquant l'utilisait pour envoyer du spam. Il est donc vital de sécuriser ce conteneur, en mettant en place du chiffrement, de l'authentification forte, et un système anti-spam efficace.  

### Les données
Au-delà de l'infrastructure technique, les données que nous traitons constituent des biens de grande valeur qu'il faut absolument protéger. Cela inclut :

- Les données stockées dans la base MariaDB : informations personnelles des utilisateurs, contenus publiés, historiques, configuration...
- Les fichiers de configuration des différents services : fichiers de zone DNS, configuration SSL, paramètres applicatifs...
- Les emails échangés et stockés sur le serveur de messagerie 
- Les logs système et applicatifs, précieux pour détecter et analyser les incidents

Ces données peuvent être ciblées par des attaquants cherchant à les voler, les modifier, ou les détruire. Leur perte ou leur corruption pourrait avoir un impact majeur sur notre activité. Il est donc essentiel de garantir leur confidentialité (chiffrement, contrôle d'accès...), leur intégrité (sommes de contrôle, sauvegardes...) et leur disponibilité (résilience, plan de reprise d'activité...).

### Le nom de domaine

Notre nom de domaine `l2-10.ephec-ti.be` constitue notre identité sur Internet. Au-delà de l'aspect technique (résolution DNS), ce nom véhicule notre réputation en ligne. Si un attaquant réussissait à prendre le contrôle de notre domaine, il pourrait rediriger nos utilisateurs vers un site malveillant, intercepter nos emails, ou envoyer des messages frauduleux en notre nom. Cela nuirait gravement à notre image et à la confiance que nous accordent nos utilisateurs.  
Pour protéger ce bien, il est important de sécuriser notre serveur DNS (DNSSEC, restriction des transferts de zone...), mais aussi de protéger notre compte chez le registrar (authentification forte, surveillance des modifications...).

# Vulnérabilités et menaces

- Probabilité : Faible (1), Moyenne (2), Élevée (3)
- Impact : Limité (1), Significatif (2), Critique (3)
- Criticité = Probabilité x Impact


| ID | Composant | Menace | Vulnérabilité | Probabilité | Impact | Criticité |
|----|-----------|--------|---------------|-------------|--------|-----------|
| 01 | VPS  | Accès non autorisé | Mots de passe faibles, SSH ouvert | 2 | 3 | 6 |
| 02 | Conteneurs | Élévation de privilèges | Mauvaise configuration des droits | 1 | 3 | 3 | 
| 03 | `web` | Déni de service HTTP | Pas de limitation du nombre de requêtes | 2 | 2 | 4 |  
| 04 | `php` | Injection SQL | Entrées utilisateur non filtrées | 3 | 3 | 9 |
| 05 | `php` | Exécution de code arbitraire | Upload de fichier non restreint | 2 | 3 | 6 |
| 06 | `db` | Accès non autorisé | Mots de passe faibles, connexions non chiffrées | 2 | 3 | 6 |
| 07 | `dns` | Cache poisoning | Pas de validation des enregistrements | 1 | 2 | 2 |
| 08 | `dns` | Usurpation de nom de domaine | Pas de DNSSEC  | 2 | 3 | 6 |
| 09 | `mailserver` | Envoi de spam | Serveur en open relay | 2 | 2 | 4 | 
| 10 | `mailserver` | Accès aux emails | Pas de chiffrement TLS des connexions | 1 | 3 | 3 |
| 11 | Toutes les données | Vol ou destruction | Accès non autorisé, ransomware | 2 | 3 | 6 |
| 12 | Données utilisateurs | Violation de confidentialité | Fuite de données, accès non autorisé | 2 | 3 | 6 |





# Analyse des risques
Serveur DNS
-----------

| Menace                        | Probabilité | Impact | Estimation du risque | Contre-mesure                        |
|-------------------------------|-------------|--------|-----------------------|--------------------------------------|
| ID spoofing                   | Faible      | Fort   | Moyen                 | DNSSEC, restriction des transferts de zone |
| Cache poisoning               | Faible      | Fort   | Moyen                 | DNSSEC, validation stricte des enregistrements |
| DOS (Denial Of Service)       | Moyenne     | Fort   | Élevé                 | Limitation du débit, filtrage des requêtes, répartition de charge |

Serveur web
-----------

| Menace                        | Probabilité | Impact | Estimation du risque | Contre-mesure                        |
|-------------------------------|-------------|--------|-----------------------|--------------------------------------|
| DOS (Denial Of Service)       | Moyenne     | Fort   | Élevé                 | Limitation du débit, WAF, répartition de charge |
| Mauvais contrôle d'accès      | Faible      | Fort   | Moyen                 | Durcissement de la configuration Nginx, filtrage IP |
| Faille cryptographique        | Faible      | Moyen  | Faible                | Utilisation de TLS 1.2+, chiffrement fort, mises à jour régulières |
| Attaque par injection SQL     | Moyenne     | Fort   | Élevé                 | Validation des entrées, requêtes paramétrées, limites de privilèges |
| Scripting inter site (XSS)    | Moyenne     | Moyen  | Moyen                 | Validation des entrées, entêtes de sécurité, Content Security Policy |
| Exécution de code arbitraire  | Moyenne     | Fort   | Élevé                 | Validation des entrées, limites d'upload, jail d'exécution |

Serveur mail
------------

| Menace                        | Probabilité | Impact | Estimation du risque | Contre-mesure                        |
|-------------------------------|-------------|--------|-----------------------|--------------------------------------|
| DOS (Denial Of Service)       | Moyenne     | Fort   | Élevé                 | Limitation du débit, greylisting, répartition de charge |
| Mauvais contrôle d'accès      | Faible      | Fort   | Moyen                 | Durcissement de la configuration, authentification forte |
| Faille cryptographique        | Faible      | Fort   | Moyen                 | Utilisation de TLS 1.2+, chiffrement fort, mises à jour régulières |
| Faille de confidentialité     | Moyenne     | Fort   | Élevé                 | Chiffrement des données, contrôle d'accès strict |
| Altération d'intégrité des données | Faible | Fort   | Moyen                 | Chiffrement, sommes de contrôle, sauvegardes régulières |
| Compromission d'intégrité du serveur | Moyenne | Fort | Élevé              | Durcissement, mises à jour, contrôle d'intégrité |
| Spam                          | Moyenne     | Moyen  | Moyen                 | Filtrage anti-spam, DKIM/SPF/DMARC, listes noires  |

Données et utilisateurs
-----------------------

| Menace                        | Probabilité | Impact | Estimation du risque | Contre-mesure                        |
|-------------------------------|-------------|--------|-----------------------|--------------------------------------|
| Vol ou destruction de données | Moyenne     | Fort   | Élevé                 | Chiffrement, sauvegardes, contrôle d'accès strict |
| Violation de confidentialité des données utilisateurs | Moyenne | Fort | Élevé       | Chiffrement, anonymisation, minimisation des données, conformité RGPD |


# Contre-mesures
- ID spoofing : _Utilisation de DNSSEC_
- Cache Poisoning : _Implémentation de DNSSEC_  
- DDOS : _Mise en place d'un serveur de backup_      
- Attaques brute force SSH : _Utilisation de mots de passe forts et de Fail2Ban_
- Injections SQL : _Utilisation de pare-feu applicatif et requêtes paramétrées_   
- Cross-Site Scripting : _Validation des données avant affichage_
- Spam : _Activation de SpamAssassin et configuration de DMARC_                 
- Phishing : _Activation de SpamAssassin et configuration de DMARC_             
- Menace physique du serveur : ...
# Gestion des risques résiduels et procédures de détection/réaction/récupération
...
# Amélioration continue
...