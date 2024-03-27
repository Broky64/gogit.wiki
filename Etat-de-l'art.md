# Notre état de l'art du projet
Afin de pouvoir être dans les meilleures condition a la réussite de notre projet un état de l'art se révéla être une nécessiter. En effet il permet de détailler les différentes fonctionnalité, les solution envisageable et les outils qui nous seront nécessaire a la réussite de notre projet. 
## Le sujet:
Avant tous début de projet une compréhension approfondie du sujet que nous allons traiter est obligatoire. Notre but réaliser un système permettant la capture de partie de jeu de go en temps réelle et de générer le fichier sgf de la partie en question. 
## Le SADT:
Avant tous début de projet nous réalisons un sadt complet de notre projet. se sadt représente notre vision globale du projet que nous voulons réaliser au début. au furet et a mesure de l'avancement du projet nous avons complète ou modifier le sadt pour l'adapter suivant la direction que prenez notre projet. Cela nous a permit de découper les différente section a réaliser:
* la partie serveur 
* la partie analyse d'image
* la partie mécanique (bras et bouton)

C'est dans cette partie que nous avons décider que le plus simple pour capturer la partie de jeu de go un bras articuler avec un téléphone poser dessue serai la méthode la plus simple et efficace a réaliser. Ainsi nous avion nos grande partie du projet et pouvions commencer les recherches spécifiques a chaque partie.
([SADT.pptx](https://github.com/Broky64/gogit/files/14745649/SADT.pptx))

## Le FAST: 
Une fois notre SADT terminer ou bien avancer nous avons commencer la recherche de solution permettant de répondre a nos différente problématique et aux fonction que doit réaliser notre système. 
Nous avons pour cela sépare les diffèrent section de notre système et notamment la partie mécanique.
Tous d'abord la partie concernant le support de téléphone, la partie mécanique de notre projet, que nous avons séparer en 3 section:
* fixer la base
* bloquer le téléphone
* régler la hauteur
* régler les angles
### Fixer la base:
Pour pouvoir fixer la base de notre bras articuler nous avons affecter nombre de recherche sur les diffèrent méthode et produit déjà existant sur le marcher. En comparant les avantage et les inconvénient de chaque solution (poids, taille, solidité, maniabilité) nous somme partie sur un système de pince que nous jugions le plus efficace.
![image](https://github.com/Broky64/gogit/assets/152379003/a70096a2-988e-4baf-8520-c8fc1abcd587)

### Régler la hauteur:
De même que pour la partie sur la base nous avons effectuer nos recherche en se basant sur nos idée et sur ce que nous trouvions comme produit déjà réaliser et existant sur le marcher. Ainsi celons nos préférence personnelle et notre interprétation par rapport au différente solution que nous avion trouver nous avons décider de partir sur un système similaire au bras pliable.

![image](https://github.com/Broky64/gogit/assets/152379003/fbb1f15d-0a24-4e65-b5b0-0a4e3ec9528d)

### Bloquer le téléphone:
Pour cette section nous étions, même avant nos recherche de solution plutôt sur de la manière dons nous allions opérer. En effet un système de visse et de crémaillère venant serer le téléphone été pour nous une évidence tend par la faciliter de réalisation que par sont ergonomie et sa maniabilité. Cependant afin d'assurer la fiabilité de cette solution nous avons quand même réaliser une analyse des solution existante que nous avons comparer. Cette analyse nous a conforter dans l'idée que notre solution été la plus adapter vis a vis de notre projet.
![image](https://github.com/Broky64/gogit/assets/152379003/f681f50a-3352-45e1-8ad3-17d212687643)

### Régler les angles:
Pour cette partie nous étions quelque peut perdu sur la meilleure façons de pouvoir fixe et règle la position du téléphone poser sur le bras. Différente méthode nous vin et nous étudions les diffèrent façon existante sur le marcher. Apres réflexion sur nos option par rapport au moyen a notre disposition, nous somme venus a la conclusion que un pivot simple fixer avec une vise été le plus adapter. Car en effet notre téléphone na pas besoin de pouvoir être déplacer, une fois le bras installer le téléphone doit juste être a l'horizontale, il na pas de position différente a avoir.
![image](https://github.com/Broky64/gogit/assets/152379003/f4c80134-b1f8-4486-90de-fe54c354e59b)

### La prise de photo et l'analyse d'image:
Au départ du projet cette partie été la plus incertaine, nous manquions de recule et d'information sur le sujet pour réaliser une recherche approfondie. Cependant nous avions quand même réaliser des recherche de solution sur la façon dont nous pouvions réaliser nos différente fonction. Apres réflexion approfondis avec nos tuteure le site web permettant de prendre directement les photos nous satisfaisant comme la solution la plus pratique et adapter. A partir de la méthode d'analyse d'image, après les recherche, la plus simple fut le python. En effet il permettre une plus grand maniabilité et efficacité que les autre type de langage de programmation
![image](https://github.com/Broky64/gogit/assets/152379003/e715aab6-62fe-4860-8579-d481d6e3c56f)

## Use case:
Pour nous permettre d'approfondir la connaissance de notre sujet et des fonctionnalité que nous souhaitions lui donner. nous avons réaliser un use case qui reprend les diffèrent personne impliquer dans le projet et qui utiliseront notre méthodes afin de ne pas perdre de vus notre objectif. Cela regroupe les acteur du projet et les fonctions qui les lier entre eux et qu'il doive pouvoir accomplir a l'aide de notre projet. 
[Use case site web.pptx](https://github.com/Broky64/gogit/files/14745123/Use.case.site.web.pptx)

## Diagramme séquence:
Pour faire suite au use case nous avons réaliser un diagramme séquences afin d'avoir un aperçue d'une utilisation possible de notre system. Cela nous permet de détailler un cas d'utilisation et les diffèrent message entre les fonction ainsi que les succession d'action a réaliser pour obtenir notre résultat. Nous l'avons réaliser de la manière la plus complète et détailler possible. une fois compléter nous avion notre idée fixe et définitive de se a quoi notre programme aller ressembler et les différente fonction et interaction a réaliser pendant sont exécution. 
![image](https://github.com/Broky64/gogit/assets/152379003/cbb18b89-f6ae-460a-a079-debe10f924ab)

