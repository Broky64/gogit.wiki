# détection du plateau
La fonction détection scanner est une fonction qui permet de recadrer l'image pour n'avoir que le goban à étudier.

![image](https://github.com/Broky64/gogit/assets/152379213/ff6cc8ca-6e4e-4361-97f1-1e12dd1b4c3f)
![image](https://github.com/Broky64/gogit/assets/152379213/424d5ebd-d0c1-46c1-a6c1-eb8717bd2641)

La première chose à faire est de redimensionner l'image d'origine, pour d'une part bien avoir le goban dans l'image, d'autre part diminué le temps de calcul.
![image](https://github.com/Broky64/gogit/assets/152379213/59751f28-1d2a-40e4-a2c7-f49683bbeb81)
![image](https://github.com/Broky64/gogit/assets/152379213/c1a6d08d-3b7b-4c1b-80c2-b0fe3fc74f57)

Pour faire on passe notre image en niveau de gris afin de d'étudier l'intensité lumineuse de chaque pixels.
On utilise la fonction Open CV "cv2.cvtColor(img1, cv.COLOR_BGR2GRAY)"
![image](https://github.com/Broky64/gogit/assets/152379213/a1830e5a-d8cc-4f13-b073-c2c8a460cd03)

On applique à l'image un effet de flou cela permet de mieux distinguer caractéristiques qui nous intéresse des autres et élimine le bruit de l'image.
On utilise la fonction Open CV "cv.GaussianBlur(gray,(9,9),0)", le flou gaussien permet d'accorder plus d'importance au pixels juste à coté que ceux éloignées du pixel étudier.
![image](https://github.com/Broky64/gogit/assets/152379213/24926d75-19b1-4897-a3ef-6fda1a001afb)

On detecte les lignes avec un filtre de canny "cv.Canny(blur,75,200, apertureSize=3)"
![image](https://github.com/Broky64/gogit/assets/152379213/ae98fcc8-cd42-417e-95bc-fe6a0a2c60f9)

on trouve est on dessine les contours à partir de l'image precédente
![image](https://github.com/Broky64/gogit/assets/152379213/7a067149-d504-4276-9784-7a7bc4f18011)

on identifie le contour le plus grand avec 4 coins
en dessinant des cercles dans au coordonnées des coins on obtient:
![image](https://github.com/Broky64/gogit/assets/152379213/f53fb4b0-ba52-460d-b0c9-ebbfcb1d21fc)


en ordonnant les points et avec la fonction"" on obtient
![image](https://github.com/Broky64/gogit/assets/152379213/424d5ebd-d0c1-46c1-a6c1-eb8717bd2641)


 