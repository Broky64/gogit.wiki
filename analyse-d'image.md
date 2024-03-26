# Détection de cercle :

La fonction detect_circle du fichier detection_cercle.py prend l'image avec seulement le plateau qui est isolé du reste de l'image. Tout d'abord des filtres sont appliqués sur l'image, elle est convertie en niveau de gris, un flou médian est ensuite appliqué sur l'image puis elle est convertie en binaire c'est à dire noir ou blanc). Tout ceci permet de rendre l'image plus "propre" pour la détection de cercle. la fonction de opencv cv2.HoughCircles est utilisé pour détecter les cercles à partir de l'image une fois que tous les filtres sont appliqués. Les entrées de cette fonction sont : 
-l'image avec les filtres appliqués
-cv2.HOUGH_GRADIENT qui est une méthode de détection de contours pour calculer le gradient de l'image et qui est ensuite utiliser pour détecter les cercles.
-le rapport inverse de la résolution de l'accumulateur à la résolution de l'image. Par exemple, si dp=1 , l'accumulateur a la même résolution que l'image d'entrée. Si dp=2 , l'accumulateur a une largeur et une hauteur deux fois moins grandes. L'accumulateur est une structure de données utilisée pour accumuler les votes pour les paramètres des cercles. Plus précisément, dans le cas de la détection de cercles avec la transformée de Hough, l'accumulateur est un tableau bidimensionnel où chaque cellule représente un cercle possible dans l'image.
-La distance minimale entre les centres des cercles détectés
-le détecteur de contours de Canny pour trouver les contours dans l'image. Le paramètre param1 est le seuil fixé pour déterminer quels contours sont suffisamment forts pour être considérés comme des bords.
-le param2, il s'agit du seuil de l'accumulateur pour les centres de cercles lors de l'étape de détection. Plus ce seuil est petit, plus il y a de risques de détecter de faux cercles. Les cercles correspondant à des valeurs d'accumulateur plus élevées seront renvoyés en premier.
-le rayon minimal des cercles qui doivent être détecté. (à modifier en fonction du format de l'image d'entrée)
-Le rayon maximal des cercles qui doivent être détecté. (à modifier en fonction du format de l'image d'entrée)

Tout ceci nous a permis de détecté des cercles dans l'image. Maintenant il faut déterminer la couleur des cercles pour savoir si ce sont des pierres blanches ou noirs sur le goban.
