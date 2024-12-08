1) Identification du problème:

Je commence en premier par un ping vers www.google.com, qui échoue. 

![image](https://github.com/user-attachments/assets/52fb7edf-c498-488e-bc33-e82b534379ea)

L'erreur renvoyée nous indique un problème de résolution DNS, notre système ne parvient pas à traduire le nom de domaine www.google.com en adresse ip.

On peut cepandant voirr que la connectivité à internet fonctionne puisque ping 8.8.8.8 ne renvoie pas d'erreur.

![image](https://github.com/user-attachments/assets/b5149ca6-b9e2-4bd8-8ddb-f0ef7eafc272)

Le dig ne génère pas d'erreur, indiquant que l'erreur ne provient pas du SOA.

![image](https://github.com/user-attachments/assets/a5f8232c-bfd1-49fc-9a5b-67bad47fa799)

Le dig en inverse ne génère pas d'erreur non plus, soutenant cette hypothèse.

![image](https://github.com/user-attachments/assets/bb8a22b6-6a82-4a5e-9ad1-45e599b29e71)



Le problème ne se situe donc pas dans le SOA.

2) Collecte des symptômes:

On peut effectuer une capture wireshark qui nous informe que la requête DNS pour www.google.com a été refusée.

![image](https://github.com/user-attachments/assets/52fb7edf-c498-488e-bc33-e82b534379ea)

![image](https://github.com/user-attachments/assets/6792b2d7-ad6f-4533-b126-88ec26fca55b)

J'effectue un named -g sur le résolveur suivi d'un ping sur le client.
Les logs du Resolver m'indiquent que celui-ci refuse les requêtes, probablement à cause d'une mauvaise configuration du "allow-recursion".

![image](https://github.com/user-attachments/assets/e79986f7-9db0-46e9-9b5d-f9eba941d90b)


3) Description du problème:

Il y a une erreur dans le paramètre 'allow-recursion' qui empèche le serveur DNS d'accepter les requêtes du client car celui ci ne se trouve pas dans la plage 192.168.1.0 (l'adresse du client est 192.168.0.0).

4) Proposition de solution:

Pour solutionner cela, il faut modifier le paramètre 'allow-recursion' du fichier /etc/bind/named.conf et remplacer l'adresse 192.168.1.0 par 192.168.0.0. Il faut ensuite redémarrer le processus named.

![image](https://github.com/user-attachments/assets/376669fc-69cf-424b-b697-49845b5f972c)

![image](https://github.com/user-attachments/assets/dcb0c773-7f87-42b4-b950-61a0482c1baa)


Le problème est résolu puisque ping www.google.com fonctionne.


