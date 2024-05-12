## Introduction
Vous trouverez ci-dessous les observations sous forme de checklist concernant les besoins de l'application WoodyToys. Nos analyses ainsi que nos conclusions pour les TPs 8 à 10 faciliteront la compréhension de nos réalisations lors de la séance de démonstration.

## Woodytoys sur Swarm

Après avoir initialisé notre docker swarm et joint les autres nœuds au swarm.
![Capture d'écran 2024-05-12 205525](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/241caae3-1327-48b0-8928-7dfa1ddacee6)

Nous avons déployé l'application WoodyToys sous forme d'un stack réunissant plusieurs services.

Pour déployer l'application, nous avons utilisé la commande `docker stack deploy -c docker-compose.yml woodytoys` en spécifiant le fichier `docker-compose.yml` contenant la configuration de tous les services.

Nous avons déployé Woodytoys en même temps que le stack de notre projet en modifiant quelques ports pour qu'ils soient tous deux compatibles. Nous avons attribué un DNS à Woodytoys pour pouvoir y accéder rapidement via [ce lien](https://dev.l2-10.ephec-ti.be) en HTTPS.

![Capture d'écran 2024-05-12 210806](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/07fff81b-0e3a-4b6d-8e63-60ba3763de40)

Docker Swarm nous permet, via un point d'entrée, d'accéder à nos services même s'ils ne tournent pas sur notre VPS. Pour régler un éventuel problème de surcharge à ce point d'entrée et donc son indisponibilité, nous avons mis en place un DNS round-robin.

![Capture d'écran 2024-05-12 212019](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/883b8179-19eb-4864-8d7c-60f7ef55d797)

En cas de défaillance d'un des nœuds, le DNS round-robin continuera à diriger les requêtes vers les autres nœuds disponibles, garantissant ainsi la continuité du service.

## Scaler les éléments de la docker stack WoodyToys
Nous avons ensuite "scaler" certains éléments de la docker stack WoodyToys. Pour se faire, nous avons déployé l'application sur plusieurs VPS avec Docker Swarm. Ce qui nous a permis de répartir la charge sur plusieurs réplicas et d'améliorer la disponibilité de l'application.
Nous avons pu gérer une plus grande quantité de trafic et de données à l'aide de la Scalabilité horizontale en ajoutant des nœuds esclaves supplémentaires.

## Répartition de la charge sur plusieurs replicas
Grâce à Docker Swarm, nous avons pu répartir la charge de l'application sur plusieurs réplicas, ce qui a amélioré la disponibilité et la tolérance aux pannes de l'application.

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/7dbaa2a9-416b-41c7-8b74-53b09db35216)


## Mise en place d'une cache Redis en mode "cache aside" dans l'application
Cette étape nous a permis d'évaluer et d'expliquer le gain potentiel de performances en montrant une réduction significative du temps de réponse après avoir introduit la cache Redis.

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/f7a53412-6e30-4ee5-a608-221f6f9dbd9c)

Le principe d'ajouter une cache nous permet d'augmenter la rapidité des réponses. Redis garde en mémoire la dernière demande pendant une durée limité, facilitant ainsi le renvoie de l'information au cas où nous la redemandions.

## Mise en place du CDN
Pour améliorer la diffusion du contenu de l'application WoodyToys, la mise en place d'un CDN était nécessaire. Cela nous a permis d'observer la livraison plus rapide de contenu sur Internet en utilisant des serveurs répartis géographiquement.

Pour le CDN, nous avons utilisé GCORE, qui nous a notamment permis d'obtenir un CNAME, Resource Recorde que nous ajoutons directement dans le fichier de zone DNS afin que chaque requête pour notre domaine cdn soit rediriger par GCORE vers le serveur le plus approprié :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/90665eff-34fe-455f-9093-cd560fea9e2e)

GCORE nous permet également de gérer l'image de fond grâce au CDN :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/3efc54c9-e140-4193-ad09-c028939af709)

## Découpe de l'application en microservices.
Nous avons commencé le TP 10 par la découpe de l'application en microservices afin de créer une architecture modulaire et évolutive. Cela nous a permis de mieux gérer la complexité de l'application et d'améliorer sa résilience aux pannes.

## Mise en place d'un message broker.
Pour faciliter la communication entre les différents composants de l'application, l'étape suivante était la mise en place d'un message broker, en l'occurrence RabbitMQ. Cela nous a permis de créer une architecture plus déconnectée et modulaire, favorisant ainsi l'évolutivité et la résilience de l'application.

## Limitation du nombre de requêtes pour l'API gateway
En instaurant un système de "rate limiting" au niveau de la passerelle API, nous avons maintenant la capacité de réguler le flux des requêtes entrantes vers les services backend. Cela garantit une répartition équilibrée des ressources et renforce la protection contre d'éventuels abus.
