
```nginx
# Bloc de configuration global
events {}

http {
    # Configuration des logs
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status "$request" $body_bytes_sent';
    access_log /dev/stdout log_per_virtualhost;

    # Configuration du premier serveur virtuel (www.l2-10.ephec-ti.be)
    server {
        listen 80;
        listen [::]:80;
        server_name www.l2-10.ephec-ti.be;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        listen [::]:443 ssl;
        server_name www.l2-10.ephec-ti.be;
        ssl_certificate /etc/letsencrypt/live/www.l2-10.ephec-ti.be/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/www.l2-10.ephec-ti.be/privkey.pem;

        index index.html;
        root /var/www/html/www/;

        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }

    # Configuration du deuxième serveur virtuel (blog.l2-10.ephec-ti.be)
    server {
        listen 80;
        listen [::]:80;
        server_name blog.l2-10.ephec-ti.be;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        listen [::]:443 ssl;
        server_name blog.l2-10.ephec-ti.be;
        ssl_certificate /etc/letsencrypt/live/blog.l2-10.ephec-ti.be/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/blog.l2-10.ephec-ti.be/privkey.pem;

        index index.html;
        root /var/www/html/blog/;
    }
}
```
1. **Bloc de configuration global** :
   - `events {}`: Ce bloc est utilisé pour définir des options spécifiques aux événements du serveur Nginx.

2. **Configuration des logs** :
   - `log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status "$request" $body_bytes_sent';`: Cette ligne définit un format de journalisation personnalisé nommé `log_per_virtualhost`. Il enregistre des informations telles que l'hôte, l'adresse IP du client, le temps local, le statut de la requête, la requête elle-même et la taille de la réponse.
   - `access_log /dev/stdout log_per_virtualhost;`: Cette directive configure l'enregistrement des journaux d'accès. Les journaux sont envoyés vers la sortie standard (`/dev/stdout`) en utilisant le format `log_per_virtualhost` défini précédemment.

3. **Configuration des serveurs virtuels** :
   - Chaque bloc `server {}` contient la configuration spécifique de chaque serveur virtuel.
   - Les lignes `listen` spécifient les ports sur lesquels chaque serveur virtuel écoute les requêtes HTTP et HTTPS.
   - `server_name` spécifie le nom du serveur pour lequel cette configuration s'applique.
   - `return 301 https://$host$request_uri;` redirige toutes les requêtes HTTP vers HTTPS.
   - Les directives `ssl_certificate` et `ssl_certificate_key` spécifient les chemins vers les certificats SSL et les clés privées SSL pour chaque serveur virtuel HTTPS.
   - La directive `root` spécifie le répertoire racine où se trouvent les fichiers du site web pour chaque serveur virtuel.
   - Le serveur virtuel hébergeant `www.l2-10.ephec-ti.be` prend également en charge les scripts PHP grâce à la directive `location` qui traite les fichiers PHP à l'aide de FastCGI.
