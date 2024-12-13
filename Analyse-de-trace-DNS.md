**1) Description et fonctionnement du DNS**

Le DNS (domain name system) est un protocole qui permet de changer le nom des sites internet en adresse ip et inversément.
Cela nous permet de retenir des noms (comme www.google.com) au lieu de devoir retenir leur adresse ip.


Comment cela fonctionne-t-il?

Imaginons que quelqu'un tente d'accéder a www.google.com. L'ordinateur ne connait pas le nom de domaine donc le serveur DNS envoie une requête DNS vers le résolveur. C'est le résolveur qui va lancer une série de requêtes pour transformer le nom de domaine en adresse ip compréhensible par l'ordinateur. La requête va atteindre le serveur racine (RootServer) qui ne connait pas www.google.com mais qui va rediriger la requête vers les TLD, les domaines de premier niveau. Ceux-ci savent ou se trouve les infos sur .com .
Le serveur TLD connait l'adresse du serveur autoritaire de google.com qui connait son adresse ip et qui la renvoie au résolveur.


---


**ANALYSE DE TRACE DNS**

Déroulement de l'échange : 

1) ping vers www.google.com depuis le client.

2) le résolveur recoit la requête et commence ses recherches:
              -elle est d'abord envoyée au serverRoot, qui renvoie vers les TLD .com
              -les serveurs TLD renvoient vers les serveurs autoritaires de google
              -ceux-ci connaissent l'ip de www.google.com et la renvoie au résolveur






Machines intervenant dans l'échange:

-Le client DNS (adresse ip: 192.168.0.11): il génère les requêtes pour traduire le nom de domaine en ip. Il ne communique qu'avec le résolveur.

-Le résolveur (adresse ip: 192.168.0.2): il effectue les requêtes pour traduire le nom de domaine en ip et renvoie les réponses au client. Il communique avec divers intervenants:
  * le serverRoot
  * le TLD
  * les serveurs autoritaires


Analyse de la trace à proprement parler:

![image](https://github.com/user-attachments/assets/b54512b3-3acc-4c2d-9ce8-dc358eb4ad18)


Structure d'un champ d'entête DNS:

Il est composé de plusieurs éléments. 
Tout d'abord de la **transaction id**, qui a pour but d'identifier de manière unique une requête DNS. Le client génère un identifiant, qui est utilisé dans la réponse par le serveur pour correspondre à la requête initiale.   

Il y a ensuite les **flags** qui nous indiquent via 'Query/Reponse' si il s'agit d'une requête (client -> resolveur) ou d'une réponse (résolveur -> client).
Ils indiquent aussi si la récursion est demandée ou disponible (recursion desired/available). 
 
Il y a aussi 'Questions/Answers' qui contient les noms de domaines interrogés ainsi que leur réponse

---

Requête DNS : Ligne 1

Source : 192.168.0.11(client) 
Destination : 192.168.0.2(résolveur)
Type de requête : A www.google.com (explications plus loin sur les différents types de requêtes)
Objectif : Obtenir l'adresse IPv4 associée à www.google.com. Pour cela, le client 192.168.0.11 initie une résolution de nom pour accéder au domaine.

Réponse DNS pour A : Ligne 3

Source : 192.168.0.2 
Destination : 192.168.0.11
Réponse de type A : www.google.com résolu en 142.250.179.68. L'adresse IPv4 obtenue correspond à l'une des IP publiques utilisées par Google(service à grande échelle donc réparti sur plusieurs serveurs).


Requête DNS : Ligne 2

Source : 192.168.0.11 
Destination : 192.168.0.2
Type de requête : AAAA www.google.com
Objectif : Obtenir l'adresse IPv6 associée à www.google.com.


Réponse DNS pour AAAA : Ligne 4

Source : 192.168.0.2 
Destination : 192.168.0.11
Réponse de type AAAA : www.google.com résolu en 2a00:1450:4007:813::2004. Cette adresse correspond également à un serveur google accessible via IPv6.


Requête DNS inversée (PTR) : Ligne 5

Source : 192.168.0.11 
Destination : 192.168.0.2
Type de requête : PTR pour 68.179.250.142.in-addr.arpa
Objectif : Trouver le nom de domaine associé à l'adresse IPv4 142.250.179.68. Cette résolution inversée utilisée pour obtenir des infos sur l'identité du serveur associé.

Réponse DNS inversée : Ligne 6

Source : 192.168.0.2 
Destination : 192.168.0.11
Réponse de type PTR : 68.179.250.142 résolu en par21s19-in-f4.1e100.net. Le domaine 1e100.net est utilisé par Google pour ses serveurs internes. Cela nous confirme que l'adresse IPv4 appartient à l'infrastructure de Google.



**Les différents types de Resource Records**

source : https://learn.microsoft.com/fr-fr/windows-server/networking/dns/resource-record-types

Nous avons pu le voir dans l'analyse ci-dessus que les réponses et types de requètes n'étaient pas toutes de memes type.

Le premier enregistrement DNS est le type A (address record)

![image](https://github.com/user-attachments/assets/e3e040ec-65e0-4366-a514-238da1d87f96)

Il s'agit d'un enregistrement DNS qui associe un nom de domaine en adresse **IPv4**, permettant aux clients de résoudre un nom de domaine en adresse ip(au format IPv4).

Ensuite, on peut observer un enregistrement DNS de type AAAA. 

![image](https://github.com/user-attachments/assets/27bd91bc-490c-455d-bb00-5ebda182fed4)

Il s'agit d'une enregistrement DNS qui associe un nom de domaine en adresse **IPv6**, permettant aux clients de résoudre un nom de domaine en adresse ip(au format IPv6).

Enfin, on observe un enregistrement DNS de type PTR (Pointer Record).

![image](https://github.com/user-attachments/assets/c5a5353d-2c55-4087-98ae-17a3032d6033)

Il s'agit d'un type d'enregistrement DNS qui est utilisé pour la résolution inverse, permettant de convertir une adresse IP en nom de domaine.

Pour finir, il apparait aussi le type d'enregistrement DNS NS(Name Server). J'ai du faire une autre requête pour avoir les 4 resources record nécessaires pour valider la compétence, étant donné que ma première trace wireshark ne m'en donnait que 3.

![image](https://github.com/user-attachments/assets/70c7f988-7f40-48b1-a976-83a94f851135)

Ce type d'enregistrement DNS spécifie les serveurs de noms faisant autorité pour un domaine.

