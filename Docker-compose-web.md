```yaml
services:
  web:
    build: .
    image: image-web
    container_name: web
    hostname: web
    depends_on:
      - php
    ports:
      - 80:80
      - 443:443
    volumes:
      - ./pages:/var/www/html
      - ../../etc/letsencrypt:/etc/letsencrypt/
    networks:
      - api
  php:
    build: ./php
    image: php
    container_name: php
    hostname: php
    depends_on:
      - db
    environment:
      MYSQL_DATABASE: ${DATABASE}
      MYSQL_USER: ${PHP_USER}
      MYSQL_PASSWORD: ${PHP_PASS}
      MYSQL_HOST: ${PHP_HOST}
    volumes:
      - ./pages:/var/www/html
    networks:
      - api
      - db
  db:
    image: mariadb
    container_name: db
    hostname: db
    environment:
      MYSQL_ROOT_PASSWORD: ${ROOT_PASS}
      MYSQL_DATABASE: ${DATABASE}
      MYSQL_USER: ${USER_DB}
      MYSQL_PASSWORD: ${USER_PASS}
    volumes:
      - ./db/sql:/docker-entrypoint-initdb.d
      - ./db/conf/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
    networks:
      - db

networks:
  api:
  db:
```

1. **Services** :
   - Le bloc `services` définit les différents services (ou conteneurs) à exécuter dans notre environnement Docker.

2. **Service "web"** :
   - Le service `web` est configuré pour construire une image Docker à partir du Dockerfile présent dans le répertoire actuel (`build: .`).
   - L'image résultante est nommée `image-web`.
   - Le conteneur sera nommé `web` et aura le nom d'hôte `web`.
   - Ce service dépend du service `php`.
   - Il expose les ports 80 (HTTP) et 443 (HTTPS) de l'hôte sur les mêmes ports dans le conteneur.
   - Les volumes sont montés pour partager les fichiers du répertoire `./pages` sur l'hôte avec le répertoire `/var/www/html` dans le conteneur, ainsi que le répertoire des certificats Let's Encrypt.
   - Ce service est connecté au réseau `api`.

3. **Service "php"** :
   - Le service `php` est configuré pour construire une image Docker à partir du Dockerfile situé dans le répertoire `./php`.
   - L'image résultante est nommée `php`.
   - Le conteneur sera nommé `php` et aura le nom d'hôte `php`.
   - Ce service dépend du service `db`.
   - Les variables d'environnement sont configurées pour définir les informations de connexion à la base de données MySQL.
   - Le même volume est monté pour partager les fichiers du répertoire `./pages` sur l'hôte avec le répertoire `/var/www/html` dans le conteneur.
   - Ce service est connecté aux réseaux `api` et `db`.

4. **Service "db"** :
   - Le service `db` utilise directement l'image Docker officielle de MariaDB.
   - Le conteneur sera nommé `db` et aura le nom d'hôte `db`.
   - Les variables d'environnement sont configurées pour définir le mot de passe du super utilisateur (`MYSQL_ROOT_PASSWORD`), le nom de la base de données, l'utilisateur de la base de données et son mot de passe.
   - Des volumes sont montés pour exécuter des scripts SQL d'initialisation (`/docker-entrypoint-initdb.d`) et pour ajouter un fichier de configuration personnalisé (`my-resolve.cnf`).
   - Ce service est connecté uniquement au réseau `db`.

5. **Réseaux** :
   - Deux réseaux sont définis : `api` et `db`. Ces réseaux sont utilisés pour connecter les conteneurs selon leurs besoins en communication. Le service `web` est connecté au réseau `api`, tandis que les services `php` et `db` sont connectés aux deux réseaux, `api` et `db`.

Cette configuration met en place une architecture Docker composée de trois services : un serveur web (`web`), un serveur PHP (`php`) et une base de données MariaDB (`db`), avec des interconnexions et des partages de ressources entre les services nécessaires pour le bon fonctionnement de l'application.