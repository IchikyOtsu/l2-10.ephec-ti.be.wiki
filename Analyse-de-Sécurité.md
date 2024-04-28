# Schéma réseau - Analyse de sécurité
## Légende :
### Mail : 
25 : SMTP,
143 : IMAP4,
465 : ESMTP,
587 : ESMTP,
993 : IMAP

### DNS : 
53 : TCP, UDP

### WEB : 
80 : HTTP,
443 : HTTPS



## Schéma : 
![admin2](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/147084320/e19da3e7-87a5-4a4a-9a0f-8151f1e8e021)
## Explication
Lorsque quelqu'un veut se connecter au VPS, il doit le faire via SSH (un moyen d'envoyer des commandes à distance). Pour cela, il a besoin de l'adresse IP du VPS ainsi que de son numéro de port. Une fois dans le VPS, il passe par un pare-feu (sécurité) avant d'arriver dans la zone de Docker Engine. Pour trouver le serveur mail ou web, il adresse une requête au DNS qui va lui donner le chemin. Le lien entre le serveur mail et la base de données est le PHP et agit comme un pont entre les deux. C'est pour cela que celui-ci possède deux adresses IP, une venant du réseau web et l'autre du réseau de la base de données.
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

### Serveur DNS

| Menace | Description | Vulnérabilités |
|--------|-------------|----------------|
| ID spoofing | Falsification des réponses DNS pour rediriger le trafic | Prévisibilité des IDs, absence de vérification d'authenticité, manque de sécurité réseau |
| Cache poisoning | Corruption des données dans le cache DNS pour rediriger le trafic | Absence de validation des réponses, mauvaise gestion des autorisations |
| Déni de service | Indisponibilité du service DNS suite à une surcharge de requêtes | Faiblesse dans le traitement des requêtes, vulnérabilités d'amplification |

### Serveur Web

| Menace | Description | Vulnérabilités |
|--------|-------------|----------------|
| Déni de service | Indisponibilité du site web suite à une surcharge de requêtes | Vulnérabilités dans le traitement des requêtes HTTP, attaques de type Slowloris ou Slow POST |
| Accès non autorisé | Accès illégitimes au serveur ou aux données | Mauvaise configuration des autorisations, absence d'authentification forte |
| Failles cryptographiques | Compromission de la confidentialité et de l'intégrité des données | Utilisation de protocoles obsolètes, faiblesse de chiffrement, absence de chiffrement |
| Injection SQL | Exécution de requêtes SQL malveillantes via les entrées utilisateur | Permissions excessives en BDD, manque de validation des entrées, requêtes non paramétrées |
| Cross-Site Scripting (XSS) | Injection et exécution de code JavaScript malveillant dans le navigateur | Manque de validation des entrées, absence de politique de sécurité navigateur |
| Exécution de code arbitraire | Upload et exécution de code malveillant sur le serveur | Upload de fichier non restreint, vulnérabilités d'inclusion, utilisation de fonctions dangereuses |

### Serveur Mail

| Menace | Description | Vulnérabilités |
|--------|-------------|----------------|
| Déni de service | Indisponibilité du service mail suite à une surcharge de requêtes | Vulnérabilités dans le traitement des requêtes SMTP, attaques par backscatter |
| Accès non autorisé | Accès illégitimes aux boîtes mail ou au serveur | Gestion trop permissive des autorisations, absence de chiffrement des connexions |
| Failles cryptographiques | Compromission de la confidentialité et de l'intégrité des emails | Utilisation de protocoles obsolètes, faiblesse de chiffrement, absence de chiffrement |
| Fuite de données | Compromission de la confidentialité des communications | Manque de chiffrement, mauvaise configuration, vulnérabilités logicielles |
| Perte d'intégrité des données | Altération des emails stockés ou échangés | Mauvaise configuration, absence de chiffrement et de signature |
| Compromission du serveur | Prise de contrôle du serveur de mail | Vulnérabilités logicielles, accès non autorisés, mauvaise configuration |
| Spam | Utilisation abusive du serveur pour l'envoi massif de spam | Mauvaise configuration anti-spam, absence de surveillance |

## 4. Analyse des risques

Sur la base des vulnérabilités et menaces identifiées, nous avons évalué les risques en termes de probabilité et d'impact.

Échelle utilisée :
- Probabilité : Faible, Moyenne, Élevée
- Impact : Faible, Moyen, Élevé 
- Niveau de risque : Faible, Moyen, Élevé 

### Serveur DNS

| Menace  | Probabilité | Impact | Niveau de risque | Contre-mesures |
|---------|------------|--------|------------------|----------------|
| ID spoofing | Faible | Élevé | Moyen | DNSSEC, restriction des transferts de zone |
| Cache poisoning | Faible | Élevé | Moyen | DNSSEC, validation stricte des enregistrements |
| Déni de service | Moyenne | Élevé | Élevé | Limitation du débit, filtrage des requêtes, répartition de charge |

### Serveur Web

| Menace  | Probabilité | Impact | Niveau de risque | Contre-mesures |
|---------|------------|--------|------------------|----------------|
| Déni de service | Moyenne | Moyen | Moyen | Limitation du débit, WAF, répartition de charge |
| Accès non autorisé | Moyenne | Élevé | Élevé | Durcissement de configuration, filtrage IP, authentification forte |
| Failles cryptographiques | Faible | Moyen | Faible | Utilisation de TLS 1.2+, chiffrement fort, mises à jour régulières |
| Injection SQL | Élevée | Élevé | Élevé | Validation des entrées, requêtes paramétrées, principe de moindre privilège |
| Cross-Site Scripting | Moyenne | Moyen | Moyen | Validation des entrées, headers de sécurité, Content-Security-Policy |
| Exécution de code arbitraire | Moyenne | Élevé | Élevé | Validation des entrées, restriction d'upload, isolation d'exécution |

### Serveur Mail

| Menace  | Probabilité | Impact | Niveau de risque | Contre-mesures |
|---------|------------|--------|------------------|----------------|
| Déni de service | Moyenne | Élevé | Élevé | Limitation du débit, greylisting, répartition de charge |
| Accès non autorisé | Faible | Élevé | Moyen | Durcissement de configuration, authentification forte, chiffrement |
| Failles cryptographiques | Faible | Élevé | Moyen | Utilisation de TLS 1.2+, chiffrement fort, mises à jour régulières |
| Fuite de données | Moyenne | Élevé | Élevé | Chiffrement des communications et des données, contrôle d'accès strict |
| Perte d'intégrité des données | Faible | Élevé | Moyen | Chiffrement, signatures, sauvegardes régulières |
| Compromission du serveur | Moyenne | Élevé | Élevé | Durcissement, mises à jour, surveillance d'intégrité |
| Spam | Moyenne | Moyen | Moyen | Configuration anti-spam, authentification forte, surveillance |

### Global

| Menace  | Probabilité | Impact | Niveau de risque | Contre-mesures |
|---------|------------|--------|------------------|----------------|
| Vol ou destruction de données | Moyenne | Élevé | Élevé | Chiffrement, sauvegardes régulières, contrôle d'accès strict |
| Violation de confidentialité des données utilisateurs | Moyenne | Élevé | Élevé | Chiffrement, minimisation des données, contrôles d'accès, conformité RGPD |



# Contre-mesures
- **ID spoofing** et **Cache Poisoning** : _Utilisation de DNSSEC_. Le DNSSEC (Domain Name System Security Extensions), consiste en des signatures cryptographiques ajoutées aux enregistrements DNS pour sécuriser les données transitant sur les réseaux IP. Son objectif est de garantir l'authenticité et l'intégrité des informations DNS.
- **DDoS** : _Mise en place de mesures complètes de protection et de mitigation._ Pour se prémunir contre les attaques DDoS, il est recommandé de mettre en place des solutions de protection et de mitigation telles que des pare-feux applicatifs web (WAF), des systèmes de détection et de blocage des attaques DDoS, et une architecture réseau résiliente. La souscription à un service anti-DDoS auprès d'un fournisseur spécialisé peut également apporter une protection robuste et évolutive. En cas d'attaque DDoS majeure, des procédures d'urgence et de basculement vers des ressources redondantes doivent être définies. Enfin, des tests réguliers des plans de continuité d'activité et des solutions de secours sont essentiels pour s'assurer de leur efficacité.
- **Attaques brute force SSH** : _Utilisation de mots de passe forts et de Fail2Ban_. Des mots de passe robustes et une gestion rigoureuse sont essentiels pour contrer les attaques par force brute. Fail2Ban, par exemple, surveille les tentatives de connexion infructueuses et bloque automatiquement les adresses IP suspectes, réduisant ainsi le risque d'attaques.
- **Injections SQL** : _Utilisation de pare-feu applicatif et requêtes paramétrées_. Les pare-feu applicatifs examinent le trafic HTTP/HTTPS au niveau de l'application pour détecter et bloquer les attaques web, tandis que l'utilisation de requêtes paramétrées garantit l'intégrité des requêtes SQL en empêchant toute manipulation ultérieure par des attaquants.
- **Cross-Site Scripting** : _Validation des données avant affichage_. Les filtrages rigoureux des contenus entrants sur un site web sont cruciaux pour prévenir les failles de sécurité, comme le cross-site scripting. L'usage d'une liste blanche, à l'instar de l'extension NoScript, peut grandement renforcer cette sécurité.
- **Spam** et **Phishing** : _Activation de SpamAssassin et configuration de DMARC_. SpamAssassin analyse les e-mails entrants en utilisant divers critères pour détecter et bloquer les messages non sollicités. Il vérifie également si les adresses du destinataire et du serveur d'envoi sont répertoriées dans des listes noires anti-spam et valide la conformité de l'e-mail avec les normes établies. De son côté, le DMARC (Domain-based Message Authentication, Reporting, and Conformance) est un protocole de sécurité des e-mails qui vérifie l'authenticité des expéditeurs en se basant sur les protocoles DNS, DKIM et SPF, et spécifie les actions à prendre en cas d'échec de la validation.
# Gestion des risques résiduels et procédures de détection/réaction/récupération

Malgré la mise en place des contre-mesures détaillées précédemment, il subsistera toujours un certain niveau de risque résiduel, soit par choix (risques acceptés car trop coûteux à traiter par rapport à leur impact potentiel), soit par méconnaissance (risques non identifiés, comme des vulnérabilités zero-day).

### Détection :
   
   *   Mise en place d'une solution de détection d'intrusion pour identifier les comportements suspects sur le réseau et les serveurs
       
   *   Monitoring continu des logs et corrélation des évènements de sécurité via une solution de SIEM
       
   *   Revue quotidienne des alertes de sécurité
       
   *   Tests de détection réguliers (campagnes de phishing contrôlé, scan de vulnérabilités...) pour vérifier l'efficacité des contrôles
       
### Réaction :
   
   *   Formalisation d'un processus de gestion des incidents, de la détection à la clôture, avec des rôles et responsabilités clairement définis
       
   *   Développement de réponse pour les principaux scénarios d'attaque
       
   *   Mise en place d'une communication de crise pour informer les parties prenantes en cas d'incident majeur
       
### Récupération :
   
   *   Définition d'un plan de continuité d'activité cybersécurité, avec identification des activités et données critiques
       
   *   Mise en place de sauvegardes régulières, avec une stratégie adaptée à chaque type de données (fréquence, rétention, externalisation...)
       
   *   Réplication synchrone des données critiques sur un site distant
       
   *   Tests de restauration réguliers des sauvegardes et des plans de continuité
       
   *   Définition du RTO et RPO pour chaque activité critique, et dimensionnement des solutions de backup en conséquence

# Maintien dans le temps
Nous continuerons évidemment de mettre à jour ce wiki afin de rendre l'analyse de sécurité la plus optimale possible pour chaque bien à sécuriser. Les recherches sur les différentes contre-mesures devront servir à continuer la protection dans le temps.


# Bibliographie
* A survey on security risk analysis methods: State of the art and research challenges (Amina Saadaoui, Nabil Ben Souayeh, Adel Bouhoula, 2020)
* Information security risk management: A systematic literature review (Mazlina Abdul Majid, Shuhaili Talib, 2018)
* Improving information security risk management (Samrat Chatterjee, Yuval Elovici, Michael Eling, 2020)
* A review of cyber security risk assessment methods for SCADA systems (Yulia Cherdantseva et al., 2016)

* Le blog de l'ANSSI : https://www.ssi.gouv.fr/actualite/category/blog/
* Le Portail de la sécurité informatique : https://www.securite-informatique.gouv.fr/
* Le blog du CERT Société Générale : https://cybersecu.org/
* Le blog Kaspersky sur la cybersécurité : https://www.kaspersky.fr/blog/category/cybersecurite-entreprise/
* Dark Reading, site d'actualité et d'analyse sur la cybersécurité : https://www.darkreading.com/