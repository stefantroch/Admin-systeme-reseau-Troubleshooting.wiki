Noms des auteurs :  >Troch Stéfan
Date de réalisation : 08-02-2026


## 1. Premier container

### 1.1. Hello World 
Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

Comme montré ci-dessous, docker cherche l'image localement. Il ne la trouve pas donc il va la télécharger
Il nous montre que son pull est complet de quelle librairie il le télécharge (dans un hub docker); il affiche ensuite l'image dans le shell.


```PS
C:\WINDOWS\system32> docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
17eec7bbc9d7: Pull complete
ea52d2000f90: Download complete
Digest: sha256:05813aedc15fb7b4d732e1be879d3252c1c9c25d885824f6295cab4538cb85cd
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/  
```

il propose meme de tenter quelque chose de plus ambitieux... 



### 1.2.  Observer un container

<img width="913" height="52" alt="image" src="https://github.com/user-attachments/assets/142f0d82-1cec-4b58-ad33-dc9f37e848f3" />

Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? ```8de50f08c72e```
2. Quel est son nom ? ```magical_borg```
3. Quel est son état ? ```Exited (je le fais en plusieurs jours)```
4. Quel est le nom de son image?  
Avez-vous vu au point 1.1. d''où cette image provenait?  ```hello-world``` ```Docker hub```
5. Quelle commande le container a-t-il exécuté? ```/hello```
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 
```non```
### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? ```nom image (si elle est a jour, :latest); disk usage; content size et si elle est en utlisation```
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! ```PS docker container image rm <nom_container>```

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? ``` i = interactive t = tty terminal ca permet de lancer un terminal et de savoir le manipuler (entrer des commandes)```
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? ```"bash"```
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? ```root@e2ba5c4eb3cf:/# ps
  PID TTY          TIME CMD
    1 pts/0    00:00:00 bash
   10 pts/0    00:00:00 ps ```

4. Avec quel utilisateur êtes-vous loggé? ```root```
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? ``` oui 
root@e2ba5c4eb3cf:/# ip route
default via 172.17.0.1 dev eth0
172.17.0.0/16 dev eth0 proto kernel scope link src 172.17.0.2```

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

```
 eth0@if9 : **172.17.0.2/16 brd 172.17.255.255**
```

2.  Votre container a-t'il des **ports** ouverts?  
```root@e2ba5c4eb3cf:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
```

### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 
```Lorsqu'on défini les ports via la dernière commande, on lie le serveur au localhost de la machine hôte (80:80)```

## 3. Construire des images
```fait```
### 3.1. Figer un container 
```fait```

### 3.2. Créer une image sur base d'un Dockerfile
```fait```
## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python