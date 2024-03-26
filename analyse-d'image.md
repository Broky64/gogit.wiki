# **Détection des pierres**
## **fonction detect_circles :**
### Détection de cercles :
La fonction detect_circles du fichier detection_cercle.py prend l'image avec seulement le plateau qui est isolé du reste de l'image. Tout d'abord des filtres sont appliqués sur l'image, elle est convertie en niveau de gris,
![image](https://github.com/Broky64/gogit/assets/152378744/fd79f6b3-bb82-4d24-862e-16ca99578ecb)
un flou médian est ensuite appliqué sur l'image 
![image](https://github.com/Broky64/gogit/assets/152378744/3a96bc6f-a380-4c81-82e4-e948cd024db8)
 puis elle est convertie en binaire (c'est à dire noir ou blanc).
![image](https://github.com/Broky64/gogit/assets/152378744/892011b1-7799-4342-a392-6aeda975f819)
Tout ceci permet de rendre l'image plus "propre" pour la détection de cercle. la fonction de opencv cv2.HoughCircles est utilisé pour détecter les cercles à partir de l'image une fois que tous les filtres sont appliqués. Les entrées de cette fonction sont : 
* l'image avec les filtres appliqués
* cv2.HOUGH_GRADIENT qui est une méthode de détection de contours pour calculer le gradient de l'image et qui est ensuite utiliser pour détecter les cercles.
* le rapport inverse de la résolution de l'accumulateur à la résolution de l'image. Par exemple, si dp=1 , l'accumulateur a la même résolution que l'image d'entrée. Si dp=2 , l'accumulateur a une largeur et une hauteur deux fois moins grandes. L'accumulateur est une structure de données utilisée pour accumuler les votes pour les paramètres des cercles. Plus précisément, dans le cas de la détection de cercles avec la transformée de Hough, l'accumulateur est un tableau bidimensionnel où chaque cellule représente un cercle possible dans l'image.
* La distance minimale entre les centres des cercles détectés
* le détecteur de contours de Canny pour trouver les contours dans l'image. Le paramètre param1 est le seuil fixé pour déterminer quels contours sont suffisamment forts pour être considérés comme des bords.
* le param2, il s'agit du seuil de l'accumulateur pour les centres de cercles lors de l'étape de détection. Plus ce seuil est petit, plus il y a de risques de détecter de faux cercles. Les cercles correspondant à des valeurs d'accumulateur plus élevées seront renvoyés en premier.
* le rayon minimal des cercles qui doivent être détecté. (à modifier en fonction du format de l'image d'entrée)
* Le rayon maximal des cercles qui doivent être détecté. (à modifier en fonction du format de l'image d'entrée). 

Tous les cercles trouvées ont donc les coordonnées de leur centre qui est stocké dans la liste circles.
### Détection des couleurs des cercles:
Maintenant il faut déterminer la couleur des cercles pour savoir si ce sont des pierres blanches ou noirs qui ont été détectés sur le goban. Pour ce faire si des cercles ont été détecté dans grâce à la fonction cv2.houghCircles.=, une boucle parcours la liste avec les coordonnées des centre des cercles, leur rayon est réduit de 10 pixels car les cercles ne sont pas toujours parfaitement centré et le goban peut être pris en compte pour l'analyse de couleur, ce qui n'est pas bon (la réduction du rayon peut être modifié selon le rayon minimal des cercles qui doit être trouvé. un calcul de la moyenne de couleur des pixels est ensuite effectué sur le cercle. Si la moyenne est considéré comme blanche alors le cercle est considéré comme blanc sinon il  est noir.
![image](https://github.com/Broky64/gogit/assets/152378744/5ce87c3d-dc97-4f51-9d1b-bbe724b917e2)

### Fusion des doubles cercles :
Certains cercles sont dédoublés malgré le paramètre de distance minimale entre les centres des cercles. Pour remédier à cela, une double boucle for permet de comparer la distance entre les cercles et si certains sont trop proches (ici 50 pixels mais modifiables selon les formats d'image) alors les deux cercles sont supprimés et un nouveau est créer avec son nouveau centre à mi-distance du centre des 2 anciens cercles.
## **Fonction goban :**
Cette fonction permet de diviser l'image en 19 lignes et 19 colonnes, car quand le plateau est isolé du reste de l'image il suffit simplement de diviser l'image en 19x19 ce qui nous donne les bonnes intersections au bon endroit, les intersections sont ensuite stockée dans la liste coordonnees_intersections.
![image](https://github.com/Broky64/gogit/assets/152378744/ce5084ce-ab36-4a80-8b98-7204310f74bc)
 Cette fonction utilise les différentes fonctions ci-dessous :
### Fonction sort_intersections :
Cette fonction trie la liste d'intersections de manière particulière en utilisant une clé de tri définie par une fonction lambda.
lambda x: (round(x[1]/14)*14, round(x[0])): Cette partie définit une fonction lambda qui prend un élément x (qui est supposé être une paire de coordonnées (x, y) d'une intersection) et retourne un tuple. Ce tuple contient deux éléments :

* Le premier élément du tuple est calculé en prenant la division de la deuxième coordonnée de l'intersection par 14, puis en arrondissant le résultat au nombre entier le plus proche, et en multipliant ensuite par 14. Cela arrondit la coordonnée y à un multiple de 14.
* Le deuxième élément du tuple est simplement la première coordonnée de l'intersection x. Cela signifie que les intersections seront d'abord triées selon leur coordonnée y arrondie à un multiple de 14, puis selon leur coordonnée x.

sorted(intersections, key=lambda x: (round(x[1]/14)*14, round(x[0]))): Cette partie utilise la fonction sorted pour trier la liste intersections en utilisant la clé de tri définie par la fonction lambda expliquée ci-dessus. Cela signifie que les intersections seront triées d'abord selon leur position verticale, en regroupant les coordonnées y en multiples de 14, puis selon leur position horizontale.

Cette méthode peut être simplifier dans le cas d'utilisation avec la fonction goban puisque toute les intersections sont allignés cependant, si une autre méthode de détection d'intersection est utilisé, cette méthode de tri est la plus fiable étant donné que l'image n'est pas toujours droite et que les y peuvent être décalés de quelques pixels.
### Fonction label_intersections :
cette fonction permet simplement d'associé à chaque intersections une lettre allant de 'aa' pour l'intersection en haut à gauche et 'ss' pour l'intersection en bas à droite.
Cette fonction servira ensuite à associé chaque pierre à la bonne intersection en suivant le format SGF (Smart game format) où les intersections sont recensées ce cette façon.
### Fonction find_nearest_intersection
Cette fonction prend en entré les centre des cercles détectés grâce à la fonction detect_circles et les intersections triés et étiquetées qui ont été étiquetées et triées grâce aux 2 fonctions précédentes. La fonction find_nearest_intersection détermine quelle intersection dans la liste intersections est la plus proche du centre du cercle. Pour ce faire, la fonction parcourt chaque intersection dans la liste et calcule la distance euclidienne entre le centre du cercle et chaque intersection à l'aide de la formule de distance entre deux points dans un plan euclidien. En sortie elle donne donc l'intersection la plus proche du cercle recherché.
