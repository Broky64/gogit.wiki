# détection du plateau
## prétraitement de l'image:
La fonction détection scanner est une fonction qui permet de recadrer l'image pour n'avoir que le goban à étudier.

![image](https://github.com/Broky64/gogit/assets/152379213/ff6cc8ca-6e4e-4361-97f1-1e12dd1b4c3f)
![image](https://github.com/Broky64/gogit/assets/152379213/424d5ebd-d0c1-46c1-a6c1-eb8717bd2641)

La première chose à faire est de redimensionner l'image d'origine, pour d'une part bien avoir le goban dans l'image, d'autre part diminué le temps de calcul.
![image](https://github.com/Broky64/gogit/assets/152379213/59751f28-1d2a-40e4-a2c7-f49683bbeb81)
![image](https://github.com/Broky64/gogit/assets/152379213/82563a01-17ca-4ffb-918f-125b67fe3976)

Pour faire on passe notre image en niveau de gris afin de d'étudier l'intensité lumineuse de chaque pixels.
On utilise la fonction Open CV "cv2.cvtColor(img1, cv.COLOR_BGR2GRAY)"
![image](https://github.com/Broky64/gogit/assets/152379213/a1830e5a-d8cc-4f13-b073-c2c8a460cd03)

On applique à l'image un effet de flou cela permet de mieux distinguer caractéristiques qui nous intéresse des autres et élimine le bruit de l'image.
On utilise la fonction Open CV "cv.GaussianBlur(gray,(9,9),0)", le flou gaussien permet d'accorder plus d'importance au pixels juste à coté que ceux éloignées du pixel étudier.
![image](https://github.com/Broky64/gogit/assets/152379213/24926d75-19b1-4897-a3ef-6fda1a001afb)

## traitement des informations
On détecte les lignes avec un filtre de canny "cv.Canny(blur,75,200, apertureSize=3)". Les valeurs 75 et 200 permettent de jauger si une ligne détectée sera considéré comme une vrai ligne ou non (en dessous de 75 on considère que ce n'est pas une ligne, au dessus de 200 on considère que si, et entre les deux il faut qu'une partie de la ligne soit au dessus de 200), les valeurs associé à chaque pixel vient d'un calcule du gradient par rapport à l'intensité lumineuse.
![image](https://github.com/Broky64/gogit/assets/152379213/ae98fcc8-cd42-417e-95bc-fe6a0a2c60f9)

on trouve et on dessine les contours à partir de l'image précédente en éliminant tout contours intérieur d'un plus grand contours et en sélectionnant les points intéressants du contour avec "cv.findContours(edge, cv.RETR_EXTERNAL, cv.CHAIN_APPROX_SIMPLE)"
![image](https://github.com/Broky64/gogit/assets/152379213/7a067149-d504-4276-9784-7a7bc4f18011)

on identifie le plus grand contour fermé, après approximation de sa forme on vérifie s'il a bien 4 coins
si oui on dessine des cercles autour de la position des coins:
![image](https://github.com/Broky64/gogit/assets/152379213/f53fb4b0-ba52-460d-b0c9-ebbfcb1d21fc)

## transformation de l'image
Pour finir, on transforme l'image avec "cv.warpPerspective(image, matrix, (width, height),flags=cv.INTER_LINEAR)" qui modifie la perspective de l'image selon une matrice qui calcule comment modifié l'image pour que les coordonnées des coins du goban correspondent au coins de l'image. Il faut préalablement réorganisées l'ordre des coins du goban pour que la transformation de l'image puisse se faire
![image](https://github.com/Broky64/gogit/assets/152379213/424d5ebd-d0c1-46c1-a6c1-eb8717bd2641)


 