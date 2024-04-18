# Schéma réseau - Analyse de sécurité
## Légende :
...
## Schéma :
...
# Identification des biens à sécuriser
### Hôte Docker (VPS)
- Adresse IP : 54.37.15.108
- Nom du VPS : ...
- Pourquoi le protéger : ...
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
...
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