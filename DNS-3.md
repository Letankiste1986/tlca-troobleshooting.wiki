1) Identification du problème : 

Je commence par effectuer un ping vers www.google.com, qui fonction indiquant ainsi que le résolveur DNS ainsi que la communication avec google fonctionnent.

![image](https://github.com/user-attachments/assets/d5c7c201-697c-440b-9bb8-406719919921)


Par contre le ping vers www.woodytoys.lab ne fonctionne pas, indiquant que le système n'a pas pu traduire le nom de domaine www.woodytoys.lab en adresse IP.

![image](https://github.com/user-attachments/assets/4686dfd7-aac6-4ca0-81e4-e81393c6e755)

Je tente un dig qui fonctionne correctement.

![image](https://github.com/user-attachments/assets/fb083749-eb81-4852-b262-aa2b89fca432)


De même qu'un dig inverse qui fonctionne correctement.

![image](https://github.com/user-attachments/assets/aeeaf1df-0152-4c17-83bb-f4fee70de441)


On peut voir que le SOA fonctionne correctement mais que la zone woodytoys.lab n'est pas atteignable

2) Collecte de symptômes : 

J'effectue une capture wire shark sur le lien du résolveur tout en pingant vers www.woodytoys.lab depuis le client.


![image](https://github.com/user-attachments/assets/0518c44b-24e3-4ea2-aa54-cbacb07a4e27)


3) Description du problème : 

Le problème se situe dans le fichier de configuration du résolveur(named.conf).Il manque les zones internes directe et inverse dans la configuration.

![image](https://github.com/user-attachments/assets/6600410f-c1fb-432d-ae75-b6edd743e0e6)


4) Proposition de solution : 

![image](https://github.com/user-attachments/assets/03f79b7b-fc89-4b89-91e3-89308a30203b)

il faut ensuite redémarrer le processus.


on peut ensuite essayer d'effectuer les dig en direct et en inverse.

en direct : 

![image](https://github.com/user-attachments/assets/1885748d-b6d6-4342-9995-c01b65be0ece)


en inverse : 

![image](https://github.com/user-attachments/assets/1da9d332-bcc6-4d67-9e6a-c28f700f2701)

On peut voir que les différents ping fonctionnent.
