Welcome to the tlca-troobleshooting wiki!
SITUATION 1:
1)

identification du problème:

Le problème rencontré par le client dans la première situation est l’impossibilité de ping google
(ping www.google.com =>Temporary failure in name resolution)

2) collecte de symptômes:

-lors d'un ping www.google.com, il n'y avait aucun contact avec l'extérieur du réseau comme on pouvait le voir avec une capture wireshark.
-de plus lors d'un dig google.com,cela générait une erreur, la recursion étant indisponible 
(;; WARNING: recursion requested but not available).

3)description du problème:

l'erreur se trouvait dans le fichier /etc/bind/named.conf du resolveur ou une adresse ip était fausse. En effet, le réseau était identifié via l'ip 192.168.1.0 qui est fausse puisque l'adresse du réseau est 192.168.0.0.

4)proposition de solution:

régler ce problème nécéssite de modifier la première adresse de l'option allow-recursion dans le fichier /etc/bind/named.conf dans le resolveur.
il suffisait de changer l'ip 192.168.1.0 par 192.168.0.0. Ensuite, il faut sauvegarder le fichier (ctrl + o) et kill named.conf afin de le relancer juste apres(named) 



SITUATION 2:

1) identification du problème:

le ping client ne fonctionne pas (ping www.woodytoys.lab => Name or service not known).
le ping google quand a lui fonctionne parfaitement.

2) collecte de symptômes:

la commande dig renvoie constamment une erreur comme par exemple lorsque l'on tente un dig vers le resolver:
(root@direction:/# dig @192.168.0.3 192.168.0.2
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 192.168.0.2
; (1 server found)
;; global options: +cmd
;; no servers could be reached
)

de plus on peut détecter un problème en faisant la commande netstat -nltpu dans le soa, ce qui nous renvoie simplement l'adresse loopback.
Cela pourrait signifier que le résolver n'a été configuré que pour répondre surl'adresse de loopback au lieu d'écouter sur une autre interface qui serait accessible aux autres machines du réseau.
On peut également remarquer en effectuant une capture wireshark que le résolveur n'interagit pas avec le SOA.

3) description du problème:

On peut voir que named.conf sur le résolveur a été mal configuré.
En effet, il n'écoute que sur son addresse de loopback(127.0.0.1) au lieu d'écouter sur toutes les addresses (any)

4) Proposition de solution:

La solution serait simplement de changer le listen-on { 127.0.0.1; };  par  listen-on { any; }; dans le fichier named.conf du resolveur.
Grace a cela, ping(client) et dig(client) fonctionnent de nouveau parfaitement.

SITUATION 3:

1)Le ping vers google fonctionne normalement par contre le ping vers woodytoys.lab ne fonctionne pas : (ping www.woodytoys.lab =>Name or service not known)
 
2) Collecte de symptômes:

Les digs fonctionnent à part les digs en inverse qui renvoient des erreurs sauf sur le soa ou cela renvoie STATUS:NXDOMAIN.
Via une capture wireshark, on peut voir que le resolver ne trouve pas www.woodytoys.lab et n'interagit meme pas avec le SOA.

3) Description du problème:

On peut voir qu'il n'est nul part indiqué dans la configuration du resolver que la zone woodytoys.lab se situe le soa.


4) Solution proposée:

La solution est de rajouter la zone woodytoys.lab dans le fichier named.conf du resolver.

zone "woodytoys.lab" IN {
type forward;
forwarders { 192.168.0.3; };
forward only;
};
