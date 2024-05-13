Voici une version mise en forme et enrichie de votre rapport de troubleshooting :

# Rapport de Troubleshooting

Voici le texte du premier problème avec la capture tcpdump présentée comme preuve de la résolution du problème :

## Premier Problème

### Identification des outils permettant la collecte des symptômes

- `docker service logs` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/33ca1a85-3fca-4aa9-8e3f-096c08a16582)

### Analyse des symptômes

- Impossible de rejoindre le swarm du VPS principal (54.37.15.108). Les logs indiquent un timeout.

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/147084320/1917be47-4bc7-45b5-98ef-674e8764bf1b)

### Identification et explication du problème

- Après avoir vérifié la configuration du swarm et la commande pour rejoindre le cluster, nous avons suspecté que le VPS principal bloquait l'accès aux deux autres VPS. Le problème était lié à une configuration incomplète du firewall sur le VPS principal.

### Correction du problème et validation de la solution

- Nous avons modifié le firewall du VPS principal pour autoriser l'accès et ouvert les ports nécessaires sur les deux autres VPS. Après ces modifications, nous avons pu rejoindre le swarm avec succès.

![commandes](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/147084320/ad933d1e-e389-45ab-96da-5115916cc9f0)

- Pour valider la résolution du problème, nous avons capturé le trafic réseau sur le port 2377 à l'aide de tcpdump :

```bash
sudo tcpdump -i eth0 -n -c 100 'port 2377'
```

Sortie après la résolution du problème :
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/8cf349aa-7b29-44cf-8bb7-f237c682af7d)

La capture tcpdump montre des échanges de paquets TCP réussis entre les nœuds du cluster Docker Swarm sur le port 2377, confirmant que la communication fonctionne correctement après la résolution du problème de configuration du firewall.

## Deuxième Problème

### Identification des outils permettant la collecte des symptômes
- `docker ps` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/cdc98c7d-a452-4f20-a27e-b87c5cb85d15)

- `docker service ls` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/b016c19a-dc77-4f1d-9e0c-05faf4f76645)

### Analyse des symptômes
- Les services ne se répartissent pas équitablement entre les VPS. La commande `docker ps` a révélé que les services étaient lancés exclusivement sur le VPS principal, à l'exception du service DNS.

### Identification et explication du problème
- Les chemins absolus des volumes n'étaient pas identiques sur tous les VPS, entraînant un manque de ressources pour le lancement correct des services. Le service DNS, ne nécessitant pas de volume, parvenait tout de même à se lancer.

### Correction du problème et validation de la solution
- Nous avons déplacé le dossier du projet au même emplacement sur tous les VPS. Après cette modification, les services se sont répartis équitablement entre les trois VPS.


Voici le troisième problème rédigé selon le même schéma, en abordant le démarrage trop rapide du reverse proxy par rapport aux services d'API :

## Troisième Problème

### Identification des outils permettant la collecte des symptômes
- `docker service logs reverse` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/bad1faa3-c072-4dc6-8ced-0263fba20343)


- `docker service ls` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/8ffc09fc-1a6c-4dcf-8858-fdcb276ae2e0)

### Analyse des symptômes
- Les logs du service reverse_proxy indiquent des erreurs de connexion refusée lors de la tentative de connexion aux services d'API en amont (api1 et api2). La commande `docker service ls` montre que les services d'API ne sont pas encore complètement démarrés (0/1 répliques).

### Identification et explication du problème
- Le service reverse_proxy démarre plus rapidement que les services d'API. Lors de son démarrage, le reverse proxy tente de se connecter aux services d'API, mais ces derniers ne sont pas encore prêts à recevoir des requêtes. Cela entraîne des erreurs de connexion refusée et le plantage du reverse proxy.

### Correction du problème et validation de la solution
- Ce problème se résout de lui-même une fois que les services d'API sont complètement démarrés. Docker Swarm gère automatiquement le redémarrage du service reverse proxy lorsque les dépendances (api1 et api2) sont prêtes.

Après quelques instants, on peut observer que tous les services sont correctement démarrés :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/c108b8c1-675f-478a-a11c-4fd49228d55a)

Le service reverse proxy est maintenant opérationnel et capable de rediriger les requêtes vers les services d'API.

Ce problème met en évidence un cas courant lors du démarrage de services interdépendants dans Docker Swarm. Bien que le problème se résolve de lui-même grâce à la gestion automatique des dépendances par Docker Swarm, il est important de surveiller les logs et l'état des services pour s'assurer que tout fonctionne correctement après le démarrage initial.


