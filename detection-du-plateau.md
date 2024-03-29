# détection du plateau
## prétraitement de l'image:
La fonction détection scanner est une fonction qui permet de recadrer l'image pour n'avoir que le goban à étudier.

![image](https://github.com/Broky64/gogit/assets/152379213/ff6cc8ca-6e4e-4361-97f1-1e12dd1b4c3f)
![image](https://github.com/Broky64/gogit/assets/152379213/424d5ebd-d0c1-46c1-a6c1-eb8717bd2641)

La première chose à faire est de redimensionner l'image d'origine, pour d'une part bien avoir le goban dans l'image, d'autre part pour diminuer le temps de calcul.
![image](https://github.com/Broky64/gogit/assets/152379213/59751f28-1d2a-40e4-a2c7-f49683bbeb81)
![image](https://github.com/Broky64/gogit/assets/152379213/82563a01-17ca-4ffb-918f-125b67fe3976)

On passe notre image en niveau de gris ce qui permet d'avoir l'intensité lumineuse de chaque pixels plus simple. L'intensité lumineuse permet par la suite d'étudier plus facilement l'image
On utilise la fonction Open CV "cv2.cvtColor(img1, cv.COLOR_BGR2GRAY)"
![image](https://github.com/Broky64/gogit/assets/152379213/a1830e5a-d8cc-4f13-b073-c2c8a460cd03)

On applique à l'image un effet de flou, cela permet de mieux distinguer les caractéristiques principales de l'image des autres et élimine le bruit de l'image qui peut fossé le traitement.
On utilise la fonction Open CV "cv.GaussianBlur(gray,(9,9),0)", le flou gaussien permet d'accorder plus d'importance aux pixels juste à coté que ceux éloignées du pixel étudié.
![image](https://github.com/Broky64/gogit/assets/152379213/24926d75-19b1-4897-a3ef-6fda1a001afb)

## traitement des informations
On détecte les lignes avec un filtre de canny "cv.Canny(blur,75,200, apertureSize=3)". Les valeurs 75 et 200 permettent de jauger si une ligne détectée sera considérée comme une vrai ligne ou non (en dessous de 75 on considère que ce n'est pas une ligne, au dessus de 200 on considère que si, et entre les deux valeurs, il faut qu'une partie de la ligne soit au dessus de 200), les valeurs associé à chaque pixel vient d'un calcule du gradient par rapport à l'intensité lumineuse.
![image](https://github.com/Broky64/gogit/assets/152379213/ae98fcc8-cd42-417e-95bc-fe6a0a2c60f9)

On trouve les contours à partir de l'image précédente avec "cv.findContours(edge, cv.RETR_EXTERNAL, cv.CHAIN_APPROX_SIMPLE)"; "RETR_EXTERNAL" élimine les contours à intérieur d'un plus grand contours et "CHAIN_APPROX_SIMPLE" sélectionne les points intéressants du contour pour avoir une forme plus propre du contour.
![image](https://github.com/Broky64/gogit/assets/152379213/7a067149-d504-4276-9784-7a7bc4f18011)

On identifie le plus grand contour fermé avec "cv.arcLength(c,True)", après approximation de sa forme avec "cv.approxPolyDP(c,0.02*peri,True)", on vérifie s'il a bien 4 coins 
si oui on dessine des cercles autour de la position des coins:
![image](https://github.com/Broky64/gogit/assets/152379213/f53fb4b0-ba52-460d-b0c9-ebbfcb1d21fc)

## transformation de l'image
Pour finir, on transforme l'image avec "cv.warpPerspective(image, matrix, (width, height),flags=cv.INTER_LINEAR)" qui modifie la perspective de l'image après le calcul d'une matrice de passage vers une nouvelle image ayant les 4 coins qui correspondent à 4 coordonnées préalablement données.
![image](https://github.com/Broky64/gogit/assets/152379213/1c2b9c60-d61f-4511-9558-666f0dc8bae0)
src: https://thinkinfi.medium.com/

Il faut préalablement réorganisées l'ordre des coins du goban pour que la transformation de l'image puisse se faire.

![image](https://github.com/Broky64/gogit/assets/152379213/424d5ebd-d0c1-46c1-a6c1-eb8717bd2641)


### Problème à résoudre
- Il arrive parfois que sur certaines photos le recadrage se face par rapport au plateau entier plutôt que par rapport à la grille du goban. L'angle de la photo semble être en cause. Cependant, il n'y a pas de problème avec une photo prise avec un petit angle(30deg par rapport à la verticale);
- le recadrage créer des problèmes dans la suite du traitement. En effet la résolution de l'image baisse et les pierres sur le plateau deviennent moins distinguables;
- le redimensionnement avec la fonction "cv.resize()" déforme l'image. Pourtant le redimensionnement est fait proportionnellement à l'image d'origine. 
Avoir une image non déformée permettrais d'avoir des caractéristiques plus propres pour la suite du traitement.
 