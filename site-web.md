# Pour notre site web:
Nous avons utiliser un raspberry pie 4 sur lequelle les dossier et serveur web etait installer. pour nous connecter au serveur 3 ligne de commande devait etre rentre dans la console:
-sudo chown go:go /var/lib/docker
-sudo chown go:go /var/lib/docker/volumes
-sudo chown go:go /var/lib/docker/volumes/web

Une fois connecter nous pouvons commencer a utiliser le serveur pour acceder au different code le python avec la commande docker exec -it web_python_1 /bin/bash, de meme pour acceder au appache docker exec -it web_apache_1 /bin/bash ou le sql avec docker exec -it web_mysql_1 /bin/bash.
La commande docker exec -it web_mysql_1 bash permet d'entre dans le sql afin d'interagir avec lui, rentre ensuite mysql -u root -p puis le mots de passe vivelego pour acceder au sql. maintenant vous ete dans le sql et pouver interagir USE govision affiche la database du sql.
le serveur est compose de 3 index.html qui represente les different onglet de notre site, un onglet de connection et un de creation de compte. chacun est associer a sont java et css repectife. un code python relie les onglet creation et connection au slq qui stocke les identifier cree et permet d'y acceder.

## Nous avons également un docker compose:
Version Docker Compose :
La version utilisée est 3.8. Cette version indique la version de la spécification Docker Compose utilisée dans ce fichier. Les fonctionnalités et la syntaxe spécifiques à cette version peuvent différer des versions antérieures ou ultérieures.

Services :
Sous la clé services, vous spécifiez les différents conteneurs qui composent votre application. Dans cet exemple, il y a trois services définis : python, mysql, et apache.

Python : Un service basé sur l'image python:3.12. Il monte le répertoire local ./python_app dans le conteneur à /app, définit le répertoire de travail à /app, installe les dépendances spécifiées dans requirements.txt et exécute ensuite app.py. Il expose le port 5000.

MySQL : Un service basé sur l'image mysql:latest. Il configure les variables d'environnement pour définir le mot de passe root et le nom de la base de données. Il monte le répertoire local ./mysql_data dans le conteneur à /var/lib/mysql.

Apache : Un service basé sur l'image httpd:latest. Il expose les ports 80 et 443 pour HTTP et HTTPS. Il monte un fichier de configuration mysite.conf et un répertoire de contenu de site dans le conteneur.

Volumes :
Les volumes permettent de partager des données entre le système hôte et les conteneurs. Dans cet exemple, des volumes sont utilisés pour persister les données de MySQL et pour fournir la configuration d'Apache.

Réseaux :
La section networks définit les réseaux Docker utilisés par les conteneurs. Dans cet exemple, un réseau nommé web est créé et tous les services sont connectés à ce réseau.

Dépendances :
La directive depends_on spécifie les dépendances entre les services. Dans cet exemple, le service apache dépend des services python et mysql, ce qui signifie que Docker Compose démarrera d'abord les services dont il dépend avant de démarrer apache.

Commandes :
Les commandes command spécifient les commandes à exécuter lorsque le conteneur démarre. Par exemple, dans le service apache, une commande est utilisée pour ajouter une directive Include dans le fichier de configuration d'Apache avant de démarrer le serveur HTTP.