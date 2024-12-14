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

-Le client DNS (adresse ip: 192.168.0.10): il génère les requêtes pour traduire le nom de domaine en ip. Il ne communique qu'avec le résolveur.

-Le résolveur (adresse ip: 192.168.0.2): il effectue les requêtes pour traduire le nom de domaine en ip et renvoie les réponses au client. Il communique avec divers intervenants:
  * le serverRoot
  * le TLD
  * les serveurs autoritaires


Analyse de la trace à proprement parler:


Structure d'un champ d'entête DNS:

Il est composé de plusieurs éléments. 
Tout d'abord de la **transaction id**, qui a pour but d'identifier de manière unique une requête DNS. Le client génère un identifiant, qui est utilisé dans la réponse par le serveur pour correspondre à la requête initiale.   

Il y a ensuite les **flags** qui nous indiquent via 'Query/Reponse' si il s'agit d'une requête (client -> resolveur) ou d'une réponse (résolveur -> client).
Ils indiquent aussi si la récursion est demandée ou disponible (recursion desired/available). 
 
Il y a aussi 'Questions/Answers' qui contient les noms de domaines interrogés ainsi que leur réponse

---

![image](https://github.com/user-attachments/assets/64b187fe-3d2b-4bec-a050-6a95edff1408)


Exemple avec cette trace obtenue suite à un ping vers www.google.com .


Trame 4:

![image](https://github.com/user-attachments/assets/a4337966-7751-4e0d-9f79-b7c68e3c7e20)

1) le **transaction id** est 0x6582

2) **question :** www.google.com, de type A


Trame 17:

![image](https://github.com/user-attachments/assets/dd5891eb-bf84-4feb-9c3b-4b3140189e24)

Réponse à la trame 4 contenant l'enregistrement de type A avec l'adresse IP 216.58.213.68.

**Les différents types de Resource Records**
---
source : https://learn.microsoft.com/fr-fr/windows-server/networking/dns/resource-record-types
J'ai utilisé ce site internet pour m'aider à mieux comprendre les différents types de resources record.
---

Nous avons pu le voir dans l'analyse ci-dessus que les réponses et types de requètes n'étaient pas toutes de memes type.

Le premier enregistrement DNS est le type A (address record)

![image](https://github.com/user-attachments/assets/b6b16ab0-702f-452a-a175-ee83b978b919)

Il s'agit d'un enregistrement DNS qui associe un nom de domaine en adresse **IPv4**, permettant aux clients de résoudre un nom de domaine en adresse ip(au format IPv4).

Ensuite, on peut observer un enregistrement DNS de type AAAA. 

![image](https://github.com/user-attachments/assets/a3bb0858-3071-486c-adc6-2113a543bbf1)

Il s'agit d'une enregistrement DNS qui associe un nom de domaine en adresse **IPv6**, permettant aux clients de résoudre un nom de domaine en adresse ip(au format IPv6).

Enfin, on observe un enregistrement DNS de type PTR (Pointer Record).

![image](https://github.com/user-attachments/assets/11df856f-8f68-4d78-bd24-ad70561ad764)

Il s'agit d'un type d'enregistrement DNS qui est utilisé pour la résolution inverse, permettant de convertir une adresse IP en nom de domaine.

Pour finir, il apparait aussi le type d'enregistrement DNS NS(Name Server). 

![image](https://github.com/user-attachments/assets/70c7f988-7f40-48b1-a976-83a94f851135)

Ce type d'enregistrement DNS spécifie les serveurs de noms faisant autorité pour un domaine.

---

**Protocoles de transport utilisés dans le cadre d'une requête DNS:**

![image](https://github.com/user-attachments/assets/f3371656-cb95-4a88-8bf5-37a04195a90f)

Comme on peut le voir sur ce screenshot, le protocole utilisé est UDP sur le port 53. Lors de l'analyse de ma trace, j'ai remarqué que seul le protocole UDP avait été utilisé. Cela s'explique par le fait que le protocole TCP est utilisé pour les requêtes dont la taille dépasse 512 bits puisque dans le cadre du transport de messages légers(moins de 512 bits) UDP est plus rapide.


---

**Hiérarchie et rôles DNS:**

1)Root Server: serveurs de premier niveau, ils vont rediriger les requêtes vers les serveurs TLD. Il s'agit donc du point inital pour une requête.

2)Serveurs TLD (domaines de premier niveau ou Top-Level domain): ils sont composés de suffixes tels que .com, .be,... et ils connaissent l'adresse des serveurs autoritaires.

3)Serveurs autoritaire: ces serveurs détiennent les enregistrements finaux pour un domaine spécifique(AAAA, PTR, ...). Ils renvoient les réponses aux requêtes DNS.


---


**Différence entre zone et domaine:**

![image](https://github.com/user-attachments/assets/b6414a31-aecc-4fa7-bc9f-fb6b02cc4663)


-Domaine: espace hiérarchique dans un système DNS, contenant tous les sous-domaines (ici, www.ephec.be, lln.ephec.be, wlw.ephec.be)

-Zone: partie du domaine qui est gérée par un ou plusieurs serveur DNS.(ici, www.ephec.be, mail.ephec.be)

www.lln.ephec.be et www.wlw.ephec.be ne sont pas des zones puisqu'elles font parties de différents sous-domaines d'ephec.be.


**Pourquoi cette distinction?**

Cette distinction entre zone et domaine est importante car elle permet de répartir la gestion DNS entre différentes zones pour une meilleure organisation, tout en déléguant la responsabilité de certaines parties du domaine à des serveurs DNS spécifiques. Le name server joue un rôle clé en gérant les enregistrements DNS de sa zone et, en cas de délégation, en utilisant des enregistrements NS pour rediriger les requêtes vers les serveurs responsables des zones déléguées.

Dans le cas de mon schéma, on peut l'expliquer comme ceci:



