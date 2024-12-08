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

J'effectue une capture wireShark sur le lien du résolveur tout en pingant vers www.woodytoys.lab depuis le client.


![image](https://github.com/user-attachments/assets/0518c44b-24e3-4ea2-aa54-cbacb07a4e27)

Cela nous indique que le resolveur demande la résolution du nom de domaine au root serveur au lieu de demander au SOA, ce qui signifie que le resolveur ne forward pas les requêtes vers le SOA.
Cela pourrait indiquer une absence des définitions des zones woodytoys vers le SOA.


3) Description du problème : 

Le problème se situe dans le fichier de configuration du résolveur(named.conf).Il manque les zones internes directe et inverse dans la configuration.

options {
    directory "/var/cache/bind";
    allow-recursion {
            192.168.0.0/24;
            127.0.0.1/32;
    };
    // Configure the IPs to listen on here.
    listen-on { any; };
    listen-on-v6 { none; };
    pid-file "/var/run/named/named.pid";
    allow-transfer { none; };
    dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};


4) Proposition de solution : 

![image](https://github.com/user-attachments/assets/03f79b7b-fc89-4b89-91e3-89308a30203b)

il faut ensuite redémarrer le processus.

On peut voir que les différents ping fonctionnent.

root@direction:/# ping mail.woodytoys.lab
PING mail.woodytoys.lab (192.168.0.5) 56(84) bytes of data.
64 bytes from mail.woodytoys.lab (192.168.0.5): icmp_seq=1 ttl=64 time=0.906 ms
^C
--- mail.woodytoys.lab ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.906/0.906/0.906/0.000 ms