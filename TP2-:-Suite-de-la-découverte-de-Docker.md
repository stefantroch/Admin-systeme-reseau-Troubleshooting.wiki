# TP2 : Suite de la découverte de Docker

Noms des auteurs :  Troch Stéfan
Date de réalisation : 05-03-2026

## 1. Les volumes Docker

Documentez les commandes importantes de cette section. 

Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre? 
> D'une part Bind-mount
> D'autre part Volume Docker

> Bind-mount est lié directement au VPS, le volume docker directement a un container. Bind Mount permet la modification en direct sur l'hote. Il lie les ressources de l'hote et du docker. Le container peut casser si le fichier disparait ou quoi. Le docker volume est indépendant de l'hote. C'est le mieux.

> volume docker : DB, production ou partage entre containers.
> bind mount : dev, tests 
## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 
### 2.1. Réseau par défaut

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```. 
2. Les containers peuvent-ils se joindre via ```ping``` ? 
3. Les containers ont-ils accès à Internet ? 
4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?  

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?
2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots. 
<img width="1232" height="1302" alt="image" src="https://github.com/user-attachments/assets/56599862-f707-4b35-99f6-a8263dfdb428" />


2. Documentez les commandes importantes. 

> docker compose up : creer ce que contient le yaml

>dcoker compose down : stop

> Banger : docker compose up -d 

<img width="1252" height="131" alt="image" src="https://github.com/user-attachments/assets/d84a06e8-b0c6-42ad-a0e2-93b4efc78048" />


Exemple fichier yaml

```
version: "3"
name: tp2
services:
  web1:
    image: custom-nginx  
    ports:
      - 80:80    
    networks:
      - my-net  
    volumes: 
      - web-volume:/usr/share/nginx/html/
  web2: 
    image: custom-nginx
    ports:
      - 81:80
    volumes:
      - web-volume:/usr/share/nginx/html/
    networks:
      - my-net
volumes:
  web-volume:

networks:
  my-net: 
    driver: bridge 
    ipam: 
      config: 
        - subnet: 10.0.1.0/24


```

<img width="751" height="182" alt="image" src="https://github.com/user-attachments/assets/c90951f8-8779-4d2c-83b7-34d2d7d31874" />


## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

<img width="1260" height="873" alt="image" src="https://github.com/user-attachments/assets/51a24ffa-7061-4eb6-9ba9-82de286be93e" />

> BO communique avec tout le monde. 

### 4.2. Exemple du cours théorique


<img width="1260" height="694" alt="image" src="https://github.com/user-attachments/assets/21acc6f1-bcf5-45e7-b24e-79e0181223bc" />



1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 

Les deux, bind pour la db, volume pour le reste. Bind permet de partager via l'hote la db entre le site et le container de la db
2. Quels sont les spécificités de chaque container? 

3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 


> J'ai tenté un ping ca ne marche pas parcontre un inspect permet de voir qu'ils sont tous les deux dans le meme network

<img width="1115" height="100" alt="image" src="https://github.com/user-attachments/assets/c1dd4afb-00a3-4b90-a899-0adbb8acf854" />
<img width="1000" height="335" alt="image" src="https://github.com/user-attachments/assets/43a96cc2-43db-4cd0-8547-54281bd514a3" />



### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ? 

