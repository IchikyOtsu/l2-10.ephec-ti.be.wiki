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
### Serveur Hôte (VPS)
Le serveur VPS lui-même, qui héberge l'ensemble des services. Une compromission de ce serveur aurait un impact sur l'ensemble des autres serveurs. Son IP est 54.37.15.108. 
### Serveur DNS
- Sous-domaine DNS : l2-10.ephec-ti.be
- Ports ouverts : 53 TCP/UDP, 853 TCP
- Pourquoi le protéger : ...
### Serveur web
- Sites web hébergés : [www.l2-10.ephec-ti.be](https://www.l2-10.ephec-ti.be/), [blog.l2-10.ephec-ti.be](https://blog.l2-10.ephec-ti.be/)
- Ports ouverts : 80 (HTTP), 443 (HTTPS)
- Pourquoi le protéger : ...
### Serveur mail
- Nom du serveur : mail.l2-10.ephec-ti.be
- Ports ouverts : 25 (SMTP), 143 (IMAP4), 465 (ESMTP), 587 (ESMTP TLS), 993 (IMAP4 TLS)
- Pourquoi le protéger : ...
# Vulnérabilités et menaces
| ID | Composant | Menace | Vulnérabilité | Probabilité | Impact |
|----|-----------|--------|---------------|-------------|--------|
| 01 | VPS  | Accès non autorisé | Mots de passe faibles, SSH ouvert | Moyenne | Critique |
| 02 | Conteneurs | Élévation de privilèges | Mauvaise configuration des droits | Faible | Important |
| 03 | web | Déni de service HTTP | Pas de limitation du nombre de requêtes | Moyenne | Important |
| 04 | php | Injection SQL | Entrées utilisateur non filtrées | Élevée | Élevé |
| 05 | php | Exécution de code arbitraire | Upload de fichier non restreint | Moyenne | Critique |
| 06 | db | Accès non autorisé | Mots de passe par défaut, connexions non chiffrées | Faible | Critique |
| 07 | dns | Cache poisoning | Pas de validation des enregistrements | Faible | Important |
| 08 | dns | Usurpation de nom de domaine | Pas de DNSSEC  | Moyenne | Important |
| 09 | mailserver | Envoi de spam | Serveur en open relay | Moyenne | Important | 
| 10 | mailserver | Accès aux emails | Pas de chiffrement TLS des connexions | Faible | Critique |
# Analyse des risques
Le processus d'évaluation des risques consiste à évaluer la probabilité et l'impact de chaque menace identifiée, afin de déterminer quelles contre-mesures doivent être prioritaires. Cette évaluation est ensuite synthétisée dans un tableau classant les risques en fonction de leur niveau, permettant ainsi de cibler les actions à entreprendre en priorité.
| Menace                | Probabilité | Impact | Estimation du risque |
| --------------------- | ----------- | ------ | --------------------- |
| ID spoofing           | Faible      | Fort   | Moyen                 |
| Cache Poisoning       | Faible      | Fort   | Moyen                 |
| DDOS                   | Moyenne     | Fort   | Elevé                 |
| Attaques brute force SSH | Moyenne  | Fort   | Fort                  |
| Injections SQL        | Moyenne     | Faible | Moyen                 |
| Cross-Site Scripting  | Faible      | Moyen  | Moyen                 |
| Spam                  | Élevée      | Faible | Faible                |
| Phishing              | Élevée      | Moyen  | Faible                |
| Menace physique du serveur | Faible | Fort  | Moyen                |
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