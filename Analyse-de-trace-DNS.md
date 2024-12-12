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