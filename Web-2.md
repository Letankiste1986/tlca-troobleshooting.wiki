###**1)Identification du problème :**

Le premier problème survient lorsque je fais la commande links http://www.woodytoys.lab

![image](https://github.com/user-attachments/assets/de5aaea9-5ef8-4fb6-b3f5-1cfff9da07c6)


Par contre tout fonctionne quand je fais un links vers http://blog.woodytoys.lab

![image](https://github.com/user-attachments/assets/eefc86fc-9a3c-400e-8b8e-a1fd24a27e66)

La page d'index de www.woodytoys.lab ne fonctionne pas. Est ce parce qu'elle n'existe pas ou bien parce qu'elle est mal configurée?


###**2)Collecte de symptômes :**

J'effectue cette commande qui va me permettre de vérifier si index.html existe pour www.woodytoys.lab.

![image](https://github.com/user-attachments/assets/2da0a01d-9414-4033-9629-fb34ddfa30f3)

La page existe, il s'agit donc surement d'une erreur dans la configuration du fichier index.html de www.woodytoys.lab.

![image](https://github.com/user-attachments/assets/fad025f1-d212-46da-8643-cc917daacae1)

###**3)Description du problème :**

Il nous faut donc aller vérifier dans la configuration du virtualHost blog.woodytoys.lab.

![image](https://github.com/user-attachments/assets/691f0775-8a21-4cb4-bd15-62b581bbeb41)

on trouve facilement l'origine de l'erreur,DirectoryIndex pointe vers home.html au lieu de poiter vers index.html.

###**4)Proposition de solution :**

Il suffit simplement de modifier une ligne dans la configuration: il faut changer le DirectoryIndex home.html par DirectoryIndex index.html.

![image](https://github.com/user-attachments/assets/f6445a69-5719-456a-9be5-f82270b43eed)

Cela résout le problème, links http://www.woodytoys.lab fonctionne de nouveau!


![image](https://github.com/user-attachments/assets/bffc1ef3-c3f9-43b9-95f8-d1855fcea0a5)
