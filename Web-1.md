1) Identification du problème : 


Je tente en premier d'acceder au site www.woodytoys.lab via un links et cela fonctionne.

ma commande: 

![image](https://github.com/user-attachments/assets/115dd2c5-8363-48cd-a02b-e506ec9f0639)


le retour:

![image](https://github.com/user-attachments/assets/6ac6544e-1d1a-4d6f-9339-3080226a4ef5)


J'essaie maintenant d'accéder au site blog.woodytoys.lab

![image](https://github.com/user-attachments/assets/1badbb37-0031-4542-93b8-5d6f5fd77e6d)

Ca ne fonctionne pas puisque ca nous renvoie le site www.woodytoys.lab

![image](https://github.com/user-attachments/assets/c41feae1-c78b-48e6-8a08-0ccd0d2d2b19)
---

2) Collecte de symptômes : 

J'effectue pour commencer une capture wireshark sur le direction.

![image](https://github.com/user-attachments/assets/5928fca9-98d2-4b43-8ff0-b003f0a85e85)

Il n'y a rien d'anormal dans cette trace, nous avons bien une query et une réponse de blog.woodytoys.lab, l'erreur ne proviens donc pas du DNS et proviens donc de la configuration du serveur web en lui-même.

Nous pouvons faire un netstat -nltpu sur le serveur www afin de déterminer sur quels ports il est à l'écoute.

![image](https://github.com/user-attachments/assets/002c3817-783a-4dfb-8b4e-1735753239b5)

On peut voir qu'il est à l'écoute sur le port 80 mais aussi 8000.

Je vais donc vérifier la configuration du serveur à l'aide de la commande apache2ctl -S, qui me donnera plus d'informations.

![image](https://github.com/user-attachments/assets/ce5e600a-8ad7-4fe8-8b9a-a505e72a67a4)

on peut voir que www.woodytoys.lab écoute bien sur le port 80 mais que ce n'est pas le cas de blog.woodytoys.lab, qui lui, écoute sur le port 8000. Ce n'est pas normal!

Il faut donc vérifier si le site blog est configuré sur le port 8000.  

Cela nous apportera 2 informations si ce test réussi :

-cela nous confirmera qu'il existe un virtualHost pour le site blog
-cela nous confirmera qu'il est simplement configuré sur le mauvais port (8000 à la place du port 80)

Je teste donc la connectionsur le port 8000:

![image](https://github.com/user-attachments/assets/2792d932-2b00-4fe8-9ee9-974202e15e0f)

cela fonctionne, confirmant donc les deux hypothèses énoncées ci-dessus.

![image](https://github.com/user-attachments/assets/1ee2b6ae-fbd4-4e4f-ba63-a3bf4094cad0)
---

3) Description du problème :

Il nous faut aller voir dans la configuration du virtualHost du serveur blog et vérifier que le port introduit est bien 8000 comme indiqué par le netstat -nltpu et le apache2ctl -S.

![image](https://github.com/user-attachments/assets/a0df7823-8dfc-49c8-bc60-e01fe8afab2a)

On ne s'était donc pas trompé, la configuration du virtualHost du serveur blog est bien mauvaise. Le port configuré est le 8000 alors qu'il devrait être le 80.

![image](https://github.com/user-attachments/assets/1f96d5bc-f35d-42d5-a346-758285328f26)

---
 
4)Proposition de solution :

Il suffit de changer le numéro de port 8000 par 80 dans le virtualHost du serveur blog.

![image](https://github.com/user-attachments/assets/6c8f8992-7f64-4aa9-99c8-3c0e8bd7c35b)

Apres redémarrage d'apache, cela fonctionne comme prévu.

![image](https://github.com/user-attachments/assets/d58ce0e7-22ca-4790-b8dd-e6f2bc1e736f)

![image](https://github.com/user-attachments/assets/0959f759-f1bf-44e8-86b8-0ed838d6d2e3)

