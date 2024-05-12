# Introduction
Ce rapport présente les démarches entreprises lors des TP 8 à 10, qui avaient pour objectif de déployer l'application Woodytoys sur une infrastructure Docker Swarm et d'optimiser ses performances. Nous détaillerons les observations effectuées, les problèmes rencontrés et les solutions mises en place. Ces informations vous permettront de mieux appréhender le travail réalisé et les résultats obtenus lors de la séance de démonstration.

# Lien utile : 
-  [Repo Woodytoys](https://github.com/IchikyOtsu/woodytoys)
# Woodytoys sur Swarm

Après avoir initialisé notre docker swarm et joint les autres nœuds au swarm, nous avons déployé l'application WoodyToys sous forme d'un stack réunissant plusieurs services.

![Capture d'écran 2024-05-12 205525](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/241caae3-1327-48b0-8928-7dfa1ddacee6)

Pour déployer l'application, nous avons utilisé la commande `docker stack deploy -c docker-compose.yml woodytoys` en spécifiant le fichier `docker-compose.yml` contenant la configuration de tous les services.

Nous avons déployé Woodytoys en même temps que le stack de notre projet en modifiant quelques ports pour qu'ils soient tous deux compatibles. Nous avons attribué un DNS à Woodytoys pour pouvoir y accéder rapidement via [ce lien](https://dev.l2-10.ephec-ti.be) en HTTPS.

![Capture d'écran 2024-05-12 210806](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/07fff81b-0e3a-4b6d-8e63-60ba3763de40)

## Publication des ports

Lors de la définition du service Nginx dans notre fichier `docker-compose.yml`, nous avons spécifié le mappage de port suivant :

```yaml
reverse:
  image: ichiky/woody_rp:latest
  ports:
    - "5173:5173"
  # ...
```

Ce mappage de port `"5173:5173"` soulève une question importante : sur quels VPS du cluster ce port est-il publié ? Est-il publié sur tous les VPS du cluster ou uniquement sur les VPS qui exécutent le service Nginx ?

Par défaut, Docker Swarm publie le port sur tous les nœuds du cluster, même si le service n'est pas en cours d'exécution sur certains nœuds. Cela signifie que si nous accédons à n'importe quel nœud du cluster sur le port 5173, nous serons redirigés vers l'un des réplicas du service Nginx, quel que soit le nœud sur lequel il s'exécute réellement.

Bien que cette approche offre une certaine flexibilité et facilité d'accès, elle peut également entraîner une utilisation inefficace des ressources et une exposition inutile des ports sur des nœuds qui n'exécutent pas le service concerné.

Une approche alternative consiste à utiliser le mode "host" pour la publication des ports, ce qui limite la publication du port uniquement aux nœuds sur lesquels le service est en cours d'exécution. Cependant, cela peut rendre l'équilibrage de charge et la haute disponibilité plus complexes.

Dans notre cas, nous avons choisi de conserver la publication des ports sur tous les nœuds du cluster pour des raisons de simplicité et de facilité d'accès.

## Répartition de charge avec DNS round-robin

Docker Swarm nous permet, via un point d'entrée, d'accéder à nos services même s'ils ne tournent pas sur notre VPS. Pour régler un éventuel problème de surcharge à ce point d'entrée et donc son indisponibilité, nous avons mis en place un DNS round-robin.

![Capture d'écran 2024-05-12 212019](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/883b8179-19eb-4864-8d7c-60f7ef55d797)

En cas de défaillance d'un des nœuds, le DNS round-robin continuera à diriger les requêtes vers les autres nœuds disponibles, garantissant ainsi la continuité du service.

## Gestion des services avec Docker Swarm

Docker Swarm offre une multitude d'options pour gérer et manipuler les services déployés. Nous avons exploré quelques-unes de ces fonctionnalités pour mieux comprendre le comportement de notre application Woodytoys dans un environnement Swarm.

#### Scalabilité des services

Docker Swarm permet de facilement mettre à l'échelle les services en ajustant le nombre de réplicas. Nous avons utilisé la commande `docker service scale` pour modifier le nombre de réplicas d'un service spécifique :

```bash
docker service scale woodytoys_api=3
```

Cette commande met à l'échelle le service `woodytoys_api` en le répliquant sur 3 instances. Docker Swarm se charge automatiquement de distribuer les réplicas sur les différents nœuds du cluster.

### Mise à jour des services

Nous avons également expérimenté la mise à jour des services en utilisant la commande `docker service update`. Par exemple, pour mettre à jour l'image d'un service :

```bash
docker service update --image ichiky/woody_api:latest woodytoys_api
```

Cette commande met à jour le service `woodytoys_api` en utilisant la dernière version de l'image `ichiky/woody_api`. Docker Swarm gère automatiquement le déploiement de la nouvelle version du service tout en assurant une interruption minimale.


# Utilisation de la stratégie "Cache-Aside" dans Woodytoys

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/f7a53412-6e30-4ee5-a608-221f6f9dbd9c)

Dans notre application Woodytoys, nous avons implémenté la stratégie de cache "Cache-Aside" pour améliorer les performances et réduire la charge sur la base de données. La stratégie "Cache-Aside" consiste à utiliser un cache en plus de la base de données pour stocker les données fréquemment accédées.

## Exemple : Récupération du dernier produit

Dans le fichier `main.py`, nous avons un exemple concret de l'utilisation de la stratégie "Cache-Aside" pour la récupération du dernier produit. Voici le code pertinent :

```python
@app.route('/api/products/last', methods=['GET'])
def get_last_product():
    # Essayer de récupérer les données depuis le cache
    cached_data = redis_client.get('last_product_cache')
    if cached_data:
        return cached_data

    # Si pas en cache, récupérer depuis la DB
    last_product = woody.get_last_product() # note: it's a very slow db query

    # Mettre en cache les données pour 60 secondes
    redis_client.setex('last_product_cache', 60, json.dumps(f'db: {datetime.now()} - {last_product}'))

    return f'db: {datetime.now()} - {last_product}'
```

Dans cet exemple, lorsqu'une requête est effectuée pour obtenir le dernier produit, nous suivons les étapes suivantes :

1. Nous essayons d'abord de récupérer les données depuis le cache Redis en utilisant la clé `'last_product_cache'`. Si les données sont présentes dans le cache, nous les retournons directement sans interroger la base de données.

2. Si les données ne sont pas présentes dans le cache (cache miss), nous effectuons une requête à la base de données pour récupérer le dernier produit en appelant la fonction `woody.get_last_product()`. Cette requête est considérée comme lente.

3. Après avoir récupéré le dernier produit depuis la base de données, nous le stockons dans le cache Redis avec une expiration de 60 secondes en utilisant la méthode `setex()`. Cela permet de mettre en cache les données pour les requêtes ultérieures.

4. Enfin, nous retournons le dernier produit récupéré.

## Avantages de la stratégie "Cache-Aside"

L'utilisation de la stratégie "Cache-Aside" présente plusieurs avantages :

1. **Réduction de la charge sur la base de données** : En mettant en cache les données fréquemment accédées, nous réduisons le nombre de requêtes directes à la base de données, ce qui allège la charge sur celle-ci.

2. **Amélioration des temps de réponse** : Lorsque les données sont présentes dans le cache, nous pouvons les récupérer rapidement sans avoir à interroger la base de données, ce qui améliore considérablement les temps de réponse de l'application.

3. **Évolutivité et performance** : En répartissant la charge entre le cache et la base de données, nous pouvons gérer un plus grand nombre de requêtes simultanées et améliorer les performances globales de l'application.

## Gestion du cache

Il est important de noter que la gestion du cache nécessite une attention particulière. Dans notre exemple, nous avons défini une expiration de 60 secondes pour les données en cache. Cela signifie que les données seront rafraîchies depuis la base de données après ce délai.

Il est essentiel de choisir une durée d'expiration appropriée en fonction de la fréquence de mise à jour des données et des besoins de l'application. Une durée trop courte entraînera des accès fréquents à la base de données, tandis qu'une durée trop longue risque de servir des données obsolètes.

# Utilisation d'un CDN (Content Delivery Network)

Pour améliorer les performances de notre application Woodytoys, nous avons implémenté un CDN. L'objectif principal d'un CDN est de distribuer efficacement les ressources statiques, telles que les images, les fichiers CSS et JavaScript, à partir de serveurs proches des utilisateurs. Cela permet de réduire la latence et d'accélérer le chargement des pages.

Nous avons utilisé GCore comme fournisseur de CDN. GCore offre un réseau mondial de serveurs de cache qui peuvent délivrer nos ressources statiques de manière rapide et fiable.

## Configuration du CDN

Pour intégrer GCore à notre application Woodytoys, nous avons suivi les étapes de configuration suivantes :

1. Nous avons créé un compte sur la plateforme GCore et configuré un nouveau projet.

2. Dans le fichier de zone de notre domaine, nous avons ajouté un enregistrement CNAME pour rediriger les requêtes vers le domaine du CDN fourni par GCore :
   ```
	cdn.dev CNAME cl-gl20a138e0.gcdn.co.
   ```

3. Nous avons modifié le code HTML de notre application pour utiliser les URL du CDN lors du chargement des ressources statiques. Par exemple :
   ```html
   <img style="position: absolute ; top:0 ; left: 0; z-index: -100;" src="http://cdn.dev.l2-10.ephec-ti.be/5mo.jpg" alt="image"/>
   ```

## Résultats et impact sur les performances

L'utilisation du CDN a eu un impact significatif sur les performances de notre application Woodytoys. Voici quelques observations :

1. Réduction du temps de chargement des pages :
   - Avant l'utilisation du CDN, le temps de chargement d'une page pouvait atteindre quelques secondes.
   - Après la mise en place du CDN, le temps de chargement a été réduit à moins d'une seconde.

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/5bfc32c9-c204-4195-aed6-4edba5fcf7c7)


2. Distribution efficace des ressources statiques :
   - Le CDN a permis de distribuer les ressources statiques, telles que les images, à partir de serveurs proches des utilisateurs.
   - Cela a réduit la latence et amélioré la vitesse de chargement des pages pour les utilisateurs situés dans différentes régions géographiques.

3. Réduction de la charge sur le serveur principal :
   - En déléguant la distribution des ressources statiques au CDN, nous avons réduit la charge sur notre serveur principal.
   - Cela a permis d'améliorer la scalabilité et la disponibilité de notre application.

# Réplication de base de données de type "read-write"

Pour gérer les limitations de performances introduites par la base de données dans notre application Woodytoys, nous avons mis en place une réplication de base de données de type "read-write".

## Principe

La réplication "read-write" consiste à avoir une base de données principale (master) qui gère les opérations d'écriture, et une ou plusieurs bases de données secondaires (slaves) qui répliquent les données du master et gèrent les opérations de lecture.

Dans notre cas, nous avons configuré une base de données master (`master_db`) pour les opérations d'écriture et une base de données slave (`slave_db`) pour les opérations de lecture.

## Mise en place

Voici comment nous avons intégré la réplication "read-write" dans notre application Woodytoys :

1. Configuration des bases de données master et slave dans le fichier `docker-compose.yml`.

2. Modification des fonctions de connexion à la base de données dans le fichier `woody.py` :
   - `write_connect()` pour établir une connexion à la base de données master.
   - `read_connect()` pour établir une connexion à la base de données slave.

3. Utilisation des fonctions de connexion appropriées dans les différentes fonctions de l'API :
   - `add_product()` et `save_order()` utilisent `write_connect()` pour les opérations d'écriture.
   - `get_last_product()` et `get_order()` utilisent `read_connect()` pour les opérations de lecture.

## Avantages

La réplication "read-write" offre plusieurs avantages :

1. Répartition de la charge : Les opérations de lecture sont gérées par le slave, ce qui permet de soulager le master et d'améliorer les performances globales.

2. Haute disponibilité : En cas de panne du master, le slave peut prendre le relais pour assurer la continuité du service.

3. Scalabilité : Il est possible d'ajouter plusieurs slaves pour gérer une charge de lecture plus importante.

## Exemple concret

Prenons l'exemple de la fonction `get_last_product()` dans le fichier `woody.py` :

```python
def get_last_product():
    mydb, mycursor = read_connect()
    mycursor.execute("LOCK TABLES product READ;")
    mycursor.execute("SELECT name, sleep(15) FROM product ORDER BY id DESC LIMIT 1;")
    last_product = mycursor.fetchone()
    mycursor.execute("select count(*) from product;")
    product_count = mycursor.fetchone()
    mycursor.execute("UNLOCK TABLES;")
    mycursor.close()
    mydb.close()
    if last_product is None or product_count is None:
        return "No product found"
    return f'{product_count[0]} products (last={last_product[0]})'
```

Cette fonction effectue une opération de lecture en utilisant la connexion à la base de données slave établie par `read_connect()`. Ainsi, la charge de lecture est répartie sur le slave, permettant de soulager le master et d'améliorer les performances.


# Découpage en microservices

Nous avons découpé notre application Woodytoys en plusieurs microservices afin d'améliorer sa maintenabilité, sa scalabilité et sa flexibilité. Chaque microservice est responsable d'une fonctionnalité spécifique et peut être développé, déployé et mis à l'échelle indépendamment.

Voici les microservices que nous avons créés :

1. Microservice `api` :
    - Responsabilités :
        - Gère les opérations liées aux produits (ajout, récupération du dernier produit).
        - Gère les opérations liées aux commandes (création, récupération du statut).
 
2. Microservice `api2` :
    - Responsabilités :
        - Gère les opérations spécifiques aux produits.

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/944e03e3-8fb3-41a9-a6ad-8137454ca56a)

En découpant notre application en microservices, nous avons obtenu les bénéfices suivants :

- **Développement indépendant** : Chaque microservice peut être développé par une équipe dédiée, ce qui permet une meilleure répartition des tâches et une spécialisation des compétences.
- D**éploiement flexible** : Les microservices peuvent être déployés indépendamment les uns des autres, ce qui facilite les mises à jour et les déploiements continus.
- **Scalabilité ciblée** : Chaque microservice peut être mis à l'échelle de manière indépendante en fonction de sa charge de travail, ce qui permet une utilisation plus efficace des ressources.
- **Résilience accrue** : En cas de panne d'un microservice, les autres microservices peuvent continuer à fonctionner de manière autonome, ce qui améliore la résilience globale de l'application.

# Utilisation d'un message broker (RabbitMQ)

Nous avons intégré RabbitMQ comme message broker dans notre application Woodytoys pour permettre une communication asynchrone entre nos microservices. RabbitMQ agit comme un intermédiaire qui permet aux microservices d'échanger des messages de manière découplée.

Voici comment nous avons utilisé RabbitMQ dans notre code :

1. Configuration de la connexion à RabbitMQ :
   - Dans le fichier `main.py`, nous avons configuré la connexion à RabbitMQ en utilisant la bibliothèque `pika` :
     ```python
     import pika

     rabbitmq_host = os.environ.get('RABBITMQ_HOST', 'rabbitmq')
     connection = pika.BlockingConnection(pika.ConnectionParameters(host=rabbitmq_host))
     channel = connection.channel()
     ```
   - Nous avons récupéré l'hôte RabbitMQ à partir de la variable d'environnement `RABBITMQ_HOST` (par défaut, `'rabbitmq'`).
   - Nous avons établi une connexion à RabbitMQ en utilisant `pika.BlockingConnection` et créé un canal (`channel`) pour interagir avec RabbitMQ.

2. Déclaration d'une file d'attente :
   - Avant de pouvoir envoyer ou recevoir des messages, nous devons déclarer une file d'attente dans RabbitMQ :
     ```python
     channel.queue_declare(queue='orders')
     ```
   - Nous avons déclaré une file d'attente nommée `'orders'` qui sera utilisée pour stocker les messages relatifs aux commandes.

3. Envoi d'un message à RabbitMQ :
   - Lorsqu'une nouvelle commande est créée, nous envoyons un message contenant les détails de la commande à RabbitMQ :
     ```python
     def process_order(order_id, order):
         status = woody.make_heavy_validation(order)
         woody.save_order(order_id, status, order)
         
         # Envoyer un message à RabbitMQ
         channel.basic_publish(exchange='', routing_key='orders', body=json.dumps({'order_id': order_id, 'status': status}))
     ```
   - Dans la fonction `process_order()`, après avoir validé et enregistré la commande, nous envoyons un message à RabbitMQ en utilisant `channel.basic_publish()`.
   - Le message est envoyé à la file d'attente `'orders'` (spécifiée par `routing_key`) sous forme de chaîne JSON contenant l'ID de la commande et son statut.

4. Consommation des messages par un autre microservice :
   - Un autre microservice (non implémenté dans cet exemple) peut consommer les messages de la file d'attente `'orders'` pour effectuer des actions supplémentaires sur les commandes.
   - Voici un exemple de code pour consommer les messages de la file d'attente :
     ```python
     def callback(ch, method, properties, body):
         order = json.loads(body)
         print(f"Processing order: {order['order_id']}")
         # Effectuer des actions supplémentaires sur la commande
         
     channel.basic_consume(queue='orders', on_message_callback=callback, auto_ack=True)
     print('Waiting for orders. To exit press CTRL+C')
     channel.start_consuming()
     ```
   - La fonction `callback()` est appelée à chaque fois qu'un message est reçu de la file d'attente `'orders'`.
   - Le message est décodé à partir de la chaîne JSON et peut être traité pour effectuer des actions supplémentaires sur la commande.

En utilisant RabbitMQ comme message broker, nous avons obtenu plusieurs avantages :

- Découplage des microservices : Les microservices peuvent communiquer de manière asynchrone sans dépendre directement les uns des autres. L'envoi d'un message à RabbitMQ permet à un microservice de déléguer une tâche à un autre microservice sans avoir à attendre une réponse immédiate.

- Scalabilité : Les microservices peuvent être mis à l'échelle indépendamment en fonction de la charge de travail. Plusieurs instances d'un microservice peuvent consommer les messages de la même file d'attente RabbitMQ pour répartir la charge de traitement.

- Résilience : En cas de panne d'un microservice consommateur, les messages restent dans la file d'attente RabbitMQ jusqu'à ce que le microservice soit à nouveau disponible pour les traiter. Cela évite la perte de messages et assure une reprise transparente du traitement.


# Utilisation d'une API gateway

Pour simplifier l'accès à nos microservices et gérer des aspects tels que l'authentification, la limitation de débit et le routage des requêtes, nous avons mis en place une API gateway à l'aide de Nginx.

Voici un extrait de la configuration Nginx qui illustre le rôle de l'API gateway :

```nginx
server {
    listen 5173;
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=60r/m;

    location ^~ /api/products/ {
        limit_req zone=api_limit burst=20 nodelay;
        proxy_pass http://api2:5000;
    }

    location /api {
        limit_req zone=api_limit burst=20 nodelay;
        proxy_pass http://api:5000;
    }

    location / {
        proxy_pass http://front:80;
        limit_rate 300k;
    }
}
```

Dans cette configuration, l'API gateway :
- Écoute sur le port 5173.
- Limite le débit des requêtes à 60 requêtes par minute par adresse IP.
- Route les requêtes commençant par `/api/products/` vers le microservice `api2`.
- Route les requêtes commençant par `/api` vers le microservice `api`.
- Route les autres requêtes vers le microservice `front`.
- Limite le débit de téléchargement pour les requêtes destinées au microservice `front` à 300 Ko/s.

L'API gateway offre plusieurs avantages :
- Point d'entrée unique : Les clients n'ont besoin de connaître que l'URL de l'API gateway, qui se charge de router les requêtes vers les microservices appropriés.
- Sécurité : L'API gateway peut gérer l'authentification, l'autorisation et la limitation de débit de manière centralisée.
- Simplicité : Les microservices peuvent évoluer indépendamment sans impacter les clients, car l'API gateway abstrait les détails internes de l'architecture.

