1) créer un fichier html `nano index.html` et y mettre une ligne en html `<p>salut beau gosse</p>`  
2) créer le Dockerfile (Dockerfile avec une majuscule attention) `nano Dockerfile`  
3) dans ce Dockerfile ajouter ces lignes: 
`from nginx 
add index.html /user/share/nginx/html`
4)nano docker-compose.yml avec dedans:

```
services:
  <name>:
    image: <image-name>
    ports:
      - "<externe>:<interne>"
```

exemple:
```
services:
  web:
    image: eval
    ports:
      - "8080:80"
```