1) Identification du problème : 

Tout d'abord j'effectue un ping vers www.google.com, qui fonctionne correctement, indiquant que la résolution DNS et la communication avec google fonctionnent.

![image](https://github.com/user-attachments/assets/bb55a0b9-8308-4d52-9e09-dcb7b0e147ea)

Cepandant, le ping vers www.woodytoys.lab retourne une erreur:

![image](https://github.com/user-attachments/assets/aad419ee-e48d-4075-9bb6-4b4d4388e706)

Cela indique que e nom www.woodytoys.lab n'a pas pu être converti en nom de domaine.

2) Collecte de symptômes :

J'ai donc essayé la commande dig en direct ainsi qu'en inverse et elles ont toutes deux échouées.

dig en direct:


![image](https://github.com/user-attachments/assets/d65019b4-5019-48ee-a59e-e64b44e7da75)


dig en inverse : 

![image](https://github.com/user-attachments/assets/0588c22d-070d-4a92-ab7a-4c0aec0d0a92)


J'effectue ensuite une capture wireshark entre le switch et le SOA tout en faisant un ping sur le résolveur vers le SOA.


![image](https://github.com/user-attachments/assets/53705ff2-b33f-4b6f-befc-f95ce2cf200a)

Celui-ci fonctionne, j'essaie donc un dig @192.168.0.3 www.woodytoys.lab.

![image](https://github.com/user-attachments/assets/9f6f0a3b-d2c0-4bd3-8c23-adbadfd3f409)


Celui-ci échoue.
On peut voir via la capture wireshark que le port 53 est inateignable.

![image](https://github.com/user-attachments/assets/cc396021-fc76-4694-a95d-c12b8d6c4ac1)

On peut également utiliser la commande netstat -nltpu qui nous montre que le résolveur est bien à l'écoute sur des ports TCP et UDP.

![image](https://github.com/user-attachments/assets/bb5b5686-b32a-4f94-8ce6-b5f5fffc730d)


Sur le SOA par contre on peut voir qu'il n'écoute pas sur les ports 53 de son interface 192.168.0.3
De plus il n'écoute que sur son adresse de loopback ce qui peut signifier une mauvaise configuration du paramètre 'listen-on'

![image](https://github.com/user-attachments/assets/fc22921a-9efb-48ba-aa90-e26cddee543c)


On peut également voir grace à la commande named-checkzone que certaines zones sont mal configurées:

![image](https://github.com/user-attachments/assets/558c08e4-f006-4c50-b854-712f1ba3543e)

Il manque l'option 'forward-only' pour les zones interne et externe.

![image](https://github.com/user-attachments/assets/48a9b7ce-020c-4402-9403-2a2670819b25)


Au niveau du SOA, on peut voir que le paramètre 'Listen-on' est mal configuré puisqu'il écoute seulement sur son adresse de loopback.


![image](https://github.com/user-attachments/assets/85efa2fe-8eaa-4157-b692-5693965032c5)


3) Description du problème : 

Le problème est du au fait que le SOA n'écoute que sur son adresse de loopback au lieu d'écouter sur l'adresse 192.168.0.3

De plus il manque le paramètre 'forward only' dans le fichier de configuration du résolveur pour les zones interne et externe.

4) Proposition de solution : 

Afin de régler ces problèmes, il suffit d'aller modifier le paramètre 'listen-on' dans le fichier named.conf du SOA en lui donnant la valeur '{any;};'.

![image](https://github.com/user-attachments/assets/e299f2e4-3776-4a12-93af-f2457399307b)

Ne pas oublier de redémarrer le processus après.

Ensuite il faut rajouter le paramètre 'forward only;' aux deux zones du fichier named.conf du résolveur et redémarrer le processus.

![image](https://github.com/user-attachments/assets/abdd786e-f1c7-4c0f-b0cf-a25be5ecf3b0)


Une fois ces modifications effectuées, on peut ré-effectuer nos tests: 

dig en direct :

![image](https://github.com/user-attachments/assets/414a341c-843e-40f2-ad76-cbec26c27702)


dig en inverse : 

![image](https://github.com/user-attachments/assets/b5c48c61-f984-4816-967a-0d7a0dfead37)
