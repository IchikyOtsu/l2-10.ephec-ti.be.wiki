## Configuration du Serveur DNS

### Fichier de Configuration `named.conf`

Le fichier `named.conf` est le fichier de configuration principal pour le serveur BIND DNS. Il définit les paramètres globaux et où trouver d'autres fichiers de configuration spécifiques.

- **Options clés**:
  - `directory "/etc/bind"`: Spécifie le répertoire où BIND stocke ses fichiers de configuration et de zone.
  - `version "not currently available"`: Masque la version du serveur BIND pour des raisons de sécurité, en évitant de divulguer des informations qui pourraient être utilisées dans des attaques ciblées.
  - `allow-query { any; }`: Permet à tout le monde de faire des requêtes DNS sur ce serveur.
  - `allow-query-cache { none; }`: Empêche la mise en cache des requêtes pour tous les utilisateurs, ce qui peut être une mesure de sécurité ou de performance selon l'environnement.
  - `recursion no`: Désactive la récursion DNS. Cela signifie que le serveur répondra uniquement aux requêtes pour les zones dont il est autoritaire et ne cherchera pas de réponses sur d'autres serveurs DNS pour le compte des clients.

### Zone `l2-10.ephec-ti.be.`

La section de zone définit une zone DNS pour laquelle ce serveur est autoritaire, spécifiant le fichier de zone contenant les enregistrements DNS.

- **Type master**: Indique que ce serveur est la source autoritaire pour les données de cette zone.
- **Fichier de zone**: Le chemin vers le fichier de données de zone (`/etc/bind/l2-10.ephec-ti.be.zone`) contient les enregistrements DNS spécifiques pour la zone `l2-10.ephec-ti.be.`.

### Enregistrements DNS dans le Fichier de Zone

Le fichier de zone contient des enregistrements DNS tels que SOA, NS, et A.

- **SOA (Start of Authority)**: Définit le serveur DNS primaire pour la zone et contient des informations cruciales comme le contact administratif et les intervalles de rafraîchissement.
- **NS (Name Server)**: Spécifie le serveur de noms autoritaire pour la zone.
- **A (Address Record)**: Associe des noms d'hôte à des adresses IPv4. Par exemple, `ns`, `www`, et `blog` sont tous associés à `54.37.15.108`.

## Vérification et Diagnostic

Pour vérifier et diagnostiquer la configuration DNS, vous pouvez utiliser les outils suivants:

### `named-checkconf`

On peut vérifier la syntaxe du fichier `named.conf` sans démarrer le serveur BIND. Cela peut aider à identifier les erreurs de configuration.

```bash
named-checkconf /etc/bind/named.conf
```

Si cette commande ne retourne rien, cela signifie qu'il n'y a pas d'erreurs de syntaxe.

### `named-checkzone`

Cet outil vérifie la syntaxe d'un fichier de zone DNS. Il est utile pour s'assurer que vos enregistrements DNS sont correctement formatés avant de charger la zone dans BIND.

```bash
named-checkzone l2-10.ephec-ti.be /etc/bind/l2-10.ephec-ti.be.zone
```

Cette commande vérifie le fichier de zone pour `l2-10.ephec-ti.be.` et rapporte les erreurs éventuelles.

### `dig`

`dig` est un outil de requête DNS utilisé pour interroger les serveurs DNS. Il est utile pour tester la résolution de noms et pour diagnostiquer les problèmes de configuration DNS.

Pour vérifier un enregistrement A pour `www.l2-10.ephec-ti.be` :

```bash
dig www.l2-10.ephec-ti.be A
```
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/66952647/2c9337ed-a02f-4094-82d6-b68fc9c04cf4)

Cette commande interroge le serveur DNS local pour l'enregistrement A de `www.l2-10.ephec-ti.be` et affiche la réponse.
