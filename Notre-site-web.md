# Pour notre site web:
Nous avons utiliser un Raspberry pie 4 sur laquelle les dossier et serveur web était installer. pour nous connecter au serveur 3 ligne de commande devait etre rentre dans la console:

-sudo chown go:go /var/lib/docker

-sudo chown go:go /var/lib/docker/volumes

-sudo chown go:go /var/lib/docker/volumes/web

Une fois connecter nous pouvons commencer a utiliser le serveur pour accéder au diffèrent code le python avec la commande:
docker exec -it web_python_1 /bin/bash, de meme pour accéder au apache docker exec -it web_apache_1 /bin/bash ou le sql avec docker exec -it web_mysql_1 /bin/bash.
La commande docker exec -it web_mysql_1 bash permet d'entre dans le sql afin d'interagir avec lui, rentre ensuite mysql -u root -p puis le mots de passe vivelego pour accéder au sql. maintenant vous ete dans le sql et pouvez interagir USE govision affiche la database du sql.
Le serveur est compose de 3 index.html qui représente les diffèrent onglet de notre site, un onglet de connexion et un de création de compte. chacun est associer a sont java et css respectif. un code python relie les onglet création et connexion au slq qui stocke les identifier crée et permet d'y accéder.

## Maquette du site:
Afin d'avoir une idée du site que nous souhaitions concevoir et ainsi pouvoir organiser nos idées nous avion réaliser une maquette simple. cette maquette nous servez de base, de model de référence dans le début du codage du site.
![MicrosoftTeams-image (15)](https://github.com/Broky64/gogit/assets/152379003/4065812e-6db3-4bbb-a692-0940c6eba601)

## Le serveur:
Pour que notre site soit utilisable nous avons utiliser un serveur apache. Ce serveur permettait l'acces au site a partir d'une adresse http://192.168.1.11/index.html. Nous avons sécuriser le site pour qu'il puisse permettre l'accès a la camera (http a https) impossible autrement. Le serveur tourner sur un Raspberry auxquelles on avait connecter un wifi permettant d'y accéder.

## Nos codes:
### les index html et css:
Nous avons 3 codes index.html qui représente les 3 pages respectif de notre site. La page d'accueille avec qui permet l'aces a la camera afin de commencer une nouvelle partie ainsi qu'une barre d'ajoute des sgf d'autre site. Ensuite nous avons la page librairie dans laquelle les différents fichier sgf générer devront être stocker, nous voulions qu'il soit classer du plus ancien au plus récent a partir de leur date de réalisation. enfin la dernière page représente la page de stockage des différente photo prise lors de la dernière partie réaliser. Ces trois codes index été associer au même code css pour uniformiser le style des trois pages. 

![image](https://github.com/Broky64/gogit/assets/152379003/e6337ece-aafb-4c29-8990-1c3bba7545d5)

### Les page de création et connexion:
Pare la suite nous avons réaliser de autre page html une page registrer et une log in. La page registrer permettez la création d'un compte permettant d'accéder, après s'être loger, a la page d'accueille de notre site. 
![image](https://github.com/Broky64/gogit/assets/152379003/89ec33c8-e3e5-40c7-8d2a-ae01377fcdbf)
En saisissant un mot de passe et une adresse mail vous créiez un compte. ces identifiant été alors inscrit dans la base de donner sql que nous avons conçu. l'écriture des identifiant dans cette base de donnes est réaliser par un code en python qui va les écrire dedans. Ce même code permet une fois un compte créé de pouvoir a partir de la page de log in d'accéder a la page d'accueille.
![image](https://github.com/Broky64/gogit/assets/152379003/f966941f-3952-4459-9abc-80d66de638e0)
Il va vérifier si dans la table du sql se trouve les identifiant et mot de passe rentre, si oui on peut accéder a la page sinon on est rediriger vers la page de création de compte. Les deux pages log in est register sont accompagner de leur css respectif qui mette en forme les pages.


### Les codes java:
Pour chacun de nos codes nous avons réaliser des codes java  pour réaliser les différente action que nous voulions réaliser. Tout d'abord nous avons deux java pour la page d'accueille, deux car nous voulions séparer les codes pour avoir une meilleur visibilité par la suite il seront additionner pour ne former qu'un seule code. Le premier permet l'accès a la camera et la prise de photo et leurre stockage, le second s'occupe de l'ajoute des fichier sgf étranger (autre que ceux réaliser sur le site). Nous avons ensuite un fichier java qui permet la récupération des photo et leur affichage dans la page last game (index3). Ces ici que les photos doivent apparaitre et être stocker. Nous avons également un java pour la création de compte afin de pouvoir conserver les identifiants crée. Enfin un code java permet la vérification des identifiants pour permettre la connexion dans la page log in.


## Le docker compose:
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
***

