# Documentation des procédures réseau

## Vérification de l'accès au site web
### Commande :
`curl -I https://www.l2-10.ephec-ti.be`

### Résultat attendu :
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/a68e3a5f-9d77-45ee-80a4-776dd871fc8a)

### Explication :
- Vérifie l'accès au site web en envoyant une requête HTTP au serveur.
- Le code de réponse HTTP doit être "200 OK".
- L'image affiche un exemple de résultat attendu montrant le code de réponse HTTP, le serveur utilisé, la date, etc.


### Commande :
`ping 54.37.15.108`

### Résultat attendu :
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/77ffdba7-ac37-410d-81c6-ad22770fcda7)

### Explication :
- Cette commande envoie des paquets ICMP à l'adresse IP spécifiée pour vérifier la connectivité réseau.
- Un résultat attendu montre les détails de la réponse de l'hôte distant, y compris le temps de réponse, la taille des paquets, etc.

### Commande :
`traceroute 54.37.15.108`

### Résultat attendu :
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/f369678b-7a98-409c-a22d-96f9723ed2b3)

### Explication :
- Cette commande trace le chemin suivi par les paquets de données vers l'adresse IP spécifiée.
- Le résultat attendu montre une liste des nœuds traversés par les paquets, permettant de diagnostiquer les éventuels problèmes de routage.

### Commande :
`dig NS l2-10.ephec-ti.be`

### Résultat attendu :
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/c04ab33b-57fb-421b-9f2d-dc6bfac7f80c)

### Explication :
- Cette commande interroge le serveur DNS pour obtenir les enregistrements de type NS (Name Server) pour le domaine spécifié.
- Le résultat attendu montre les enregistrements de serveurs de noms associés au domaine, permettant de vérifier la configuration DNS.