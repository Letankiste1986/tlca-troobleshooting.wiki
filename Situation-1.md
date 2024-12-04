1) Identification du problème:

Je commence en premier par un ping vers www.google.com, qui échoue. 

![image](https://github.com/user-attachments/assets/52fb7edf-c498-488e-bc33-e82b534379ea)

L'erreur renvoyée nous indique un problème de résolution DNS, notre système ne parvient pas à traduire le nom de domaine www.google.com en adresse ip.

On peut cepandant voirr que la connectivité à internet fonctionne puisque ping 8.8.8.8 ne renvoie pas d'erreur.

![image](https://github.com/user-attachments/assets/c54e15e2-5de0-4d4e-9544-5d953f132660)

Le problème se situe donc au niveau de la résolution DNS.

2) Collecte des symptômes:

On peut effectuer une capture wireshark qui nous informe que la requête DNS pour www.google.com a été refusée.

![image](https://github.com/user-attachments/assets/b5149ca6-b9e2-4bd8-8ddb-f0ef7eafc272)

De plus, on peut voir dans la configuration du fichier named.conf sur le resolveur que le client n'est pas autorisé à utiliser la récursion puisque son adresse ip n'est pas dans la plage 192.168.1.0, ce qui l'empèche de résoudre les noms de domaines.

![image](https://github.com/user-attachments/assets/e9d882f5-4d26-4640-96aa-9a9af906c3aa)

3) Description du problème:

Il y a une erreur dans le paramètre 'allow-recursion' qui empèche le serveur DNS d'accepter les requêtes du client car celui ci ne se trouve pas dans la plage 192.168.1.0 (l'adresse du client est 192.168.0.0).

4) Proposition de solution:

Pour solutionner cela, il faut modifier le paramètre 'allow-recursion' du fichier /etc/bind/named.conf et remplacer l'adresse 192.168.1.0 par 192.168.0.0. Il faut ensuite redémarrer le processus named.

![image](https://github.com/user-attachments/assets/376669fc-69cf-424b-b697-49845b5f972c)

![image](https://github.com/user-attachments/assets/dcb0c773-7f87-42b4-b950-61a0482c1baa)


Le problème est résolu puisque ping www.google.com fonctionne.


