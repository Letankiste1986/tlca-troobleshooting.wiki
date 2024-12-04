1) Identification du problème : 

Je commence par effectuer un ping vers www.google.com, qui fonction indiquant ainsi que le résolveur DNS ainsi que la communication avec google fonctionnent.

![image](https://github.com/user-attachments/assets/d5c7c201-697c-440b-9bb8-406719919921)


Par contre le ping vers www.woodytoys.lab ne fonctionne pas, indiquant que le système n'a pas pu traduire le nom de domaine www.woodytoys.lab en adresse IP.

![image](https://github.com/user-attachments/assets/4686dfd7-aac6-4ca0-81e4-e81393c6e755)

2) Collecte de symptômes : 

Lorsque l'on effectue un dig en direct, celui-ci ne fonctionne pas.

![image](https://github.com/user-attachments/assets/386198ef-3e84-49f5-860f-77da3506eae0)


De même avec le dig en inverse.

![image](https://github.com/user-attachments/assets/50edb4ac-f2a3-4d23-9cf6-d97c9a7289f9)

Lorsque l'on utilise le netstat -nltpu on ne vois rien de particulier.

sur le résolveur :

![image](https://github.com/user-attachments/assets/d2daa3e5-b987-4e07-a7f9-c31e40060ecb)


sur le SOA : 

![image](https://github.com/user-attachments/assets/c51d92ac-dfcc-4d82-a939-32524be21d78)


J'effectue également un named-checkzone sur le SOA et le résolveur.

Tout est bien configuré sur le SOA:

![image](https://github.com/user-attachments/assets/244f543e-19e6-4e7b-8d3a-0027736a9979)


Même chose pour le résolveur :

![image](https://github.com/user-attachments/assets/32daaa89-2e14-4b83-8c25-6040a3327c22)


On peut voir que le fichier de configuration du résolveur est incomplet puisqu'il manque les zones internes(directe/inverse) dans sa configuration.
 
![image](https://github.com/user-attachments/assets/b9995d64-cdff-413a-9532-c182bea659dd)


3) Description du problème : 

Le problème se situe dans le fichier de configuration du résolveur(named.conf).Il manque les zones internes directe et inverse dans la configuration.

4) Proposition de solution : 

![image](https://github.com/user-attachments/assets/03f79b7b-fc89-4b89-91e3-89308a30203b)

il faut ensuite redémarrer le processus.


on peut ensuite essayer d'effectuer les dig en direct et en inverse.

en direct : 

![image](https://github.com/user-attachments/assets/1885748d-b6d6-4342-9995-c01b65be0ece)


en inverse : 

![image](https://github.com/user-attachments/assets/1da9d332-bcc6-4d67-9e6a-c28f700f2701)

On peut voir que les différents ping fonctionnent.
