# Training: Warchall - The Beginning :
## Level 0:
-Pour cette level ,on doit tout simplement entrer dans le dossier /home/level/00_welcome, puis regarder le contenu du fichier README.md par la commande 'cat' pour trouver la solution.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/a5c86858-c0f3-45c0-922d-66fb162471ef)

## Level 1: 
-Pour trouver la solution pour cette level,on entre dans le dossier /home/level/01_choice_tree/blue/hats/grey/solution/patience , et dans ce dernier dossier on voit un fichier appeler SOLUTION.txt dans lequel ce trouve notre solution.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/7b02287a-4b85-4d81-b920-147d44f29be6)

## Level 2:
-Pour trouver la solution de cette level , d'abord on entre dans le dossier /home/level/02 ,puis regarder le contenu.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/4214f446-b200-4b62-b934-b98e9320005c)

-Ensuite ,on remarque que il n'y a que deux dossier et dans ses deux dossier ,on ne trouve pas notre solution . Du coup , on tape la commande 'ls -al' et on voit un dossier cacher appeler '.porb'.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/7618ad6d-67ee-44dd-ba25-094c04420a44)

-Pour enfin trouver notre solution , il faut entrer dans ce dossier cacher(.porb).Mais dans ce dossier il n'y a rien ,donc on va encore tapez la commande 'ls -al' et on trouve un fichier cacher appeler '.solution' dans lequel se trouve notre solution.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/e1aa12e7-854f-40e2-b0f8-e327843fb2b6)

## Level 3:
-Pour la solution de notre level 3, il faut d'abord entrer dans le dossier /home/level/03 .Dans ce dossier si on tape la commande 'ls' ,il n'y a rien qui apparait . Mais si on tape 'ls -al' ,on voit un fichier et un dossier cacher.
Notre solution se trouve dans le fichier cacher '.bash_history'.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/ff20c3f7-7c78-4369-b3d8-3d708e885f73)

## Level 4:
-Pour cette level , on va d'abord aller dans le dossier /04_Kwisatz , puis voir le contenu . Dans le contenu on a un fichier README.nfo et dans ce fichier il y a un message qui nous dit d'aller voir dans ~ .

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/a7cd503d-e5d1-40c5-afc6-a5d23bdcf7af)

-On va donc vers '~', on entre dans le dossier /level/04_Kwisatz et pour finir lire le contenu du fichier README2.md pour trouver notre solution.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/5dd470cb-a232-434b-af42-e7691bfc3f0f)

## Level 5:
-Pour le level 5 , on entre dans le dossier /home/level/05_privacy et lire le contenu de l'unique fichier dans ce dossier.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/6ad739bd-c669-4972-abed-a83c2e857a97)
 
# Warchall: Live LFI / Live RFI :
## Level 14 et 15:
-Dans cette challenge , j'ai trouver la solution des deux par une méthode.

-Ici je travaille sur la Live RFI mais la méthode est la même pour la live LFI

-D'abord ,lorsque l'on clique sur l'onglet « EN », la variable EN se déplace dans l'URL avec le paramètre de lang.La même chose se produit également avec DE.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/49b9fb0a-9934-4f62-b97b-8274d5534c18)

-Après avoir vérifié la fonctionnalité de base de l’application, j'ai essaye de la contourner avec la technique LFI de base. J'ai donc remplacé le paramètre  par la notation « ../ » et l'application a envoyer un erreur.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/c3a1e053-f8a0-43b4-8d4c-1440b7cbb05c)

-Cela indique clairement que le serveur détecte la notation ../ et détruit nos requêtes. Par conséquent, nous devons essayer les wrappers. Commençons par « PHP wrapper » pour contourner la fonctionnalité LFI(fonctionne aussi sur notre challenge Live RFI):
 
         _php://filter/convert.base64-encode/resource=index_

 Cette charge utile force PHP à encoder le fichier en base64 avant qu'il ne soit utilisé ou rendu dans la réponse. Nous remplaçons maintenant la valeur 
 du paramètre de page par la charge utile mentionnée ci-dessus et vérifions la sortie.

-L'URL complète de l'application devient donc :

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/79215134-ec28-47e6-9971-a7e744d3f4ad)

 Sur l'image ci-dessus , j'ai mis solution.php a la fin parce que le nom de notre fichier pour la solution de nos challenge sont toujours 'solution'.

-Apres avoir saisi notre nouveau URL ci-dessus , on constate des lettres coder en base64 sur une partie de notre site.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/ccab4016-04ce-49a5-a546-b03cf7c5e7b9)

-Donc pour ce faire , je l'ai décoder par une site en ligne pour trouver la solution.

![image](https://github.com/TojoNandrianina/WeChall/assets/152984558/61487e60-fcc3-4c74-aa33-b2735342c1d5)


**>>>>Pour la Live LFI , on reformule juste l'URL comme celui que j'ai mentionner ci-dessus. Puis décoder le lettre qui apparait sur le site.<<<<**

 

