# TP3 : Sécurisation des VPS

Noms des auteurs :  Troch Stéfan
Date de réalisation : 28/02
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH


Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [X] Mettre à jour le système d'exploitation

> ```sudo apt update```  ```sudo apt upgrade```
- [X] Modifier le port d'écoute SSH par défaut. 

> Se rendre la : ```/etc/ssh/sshd_config``` 

> dans le fichier sshd_config modifier la ligne ```#port 22``` avec un autre port 

> vérification de la connection via le port ```ssh -p <port> <id>@<ip>```


- [X] Créer un utilisateur avec des droits restreints

> Création new user: ```sudo adduser <newUser>```

> Ajout de l'user a des groupes spécifiques ```sudo usermod -aG <newUser> docker/users```

- [X] Désactiver l'accès SSH de l'utilisateur ```root```

> `sudo nano /etc/ssh/sshd_config` j'ai donc changer le "#PermitRootLogin prohibit-password" en "PermitRootLogin no"


- [X] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)



> * allow 53/tcp
> * allow 53/udp
> * allow 'port ssh'

- [X] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

>Utilisation de fail2ban
regles   : 

```
[DEFAULT]

bantime = 10m
findtime = 10m
maxretry = 5
[sshd]

enabled = true
port = ******
filter = sshd
maxretry = 5
findtime = 5m
bantime = 5m
```


## 2. Mise en place de l'authentification SSH par clé

[X] Création de la clé SSH sur mon pc


```
PS C:\Users\stefa\.ssh> ssh-keygen -t ed25519 -a 100
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\stefa/.ssh/id_ed25519): vps_admin_2
Your identification has been saved in vps_admin_2
Your public key has been saved in vps_admin_2.pub
The key fingerprint is:
********
The key's randomart image is:
+--[ED25519 256]--+
|       .=+oo ++.+|
|    . . .+=.+..+.|
|o.o  +. .o =  +. |
|o+o=o. o  o  . E |
| .*+* . S.    .  |
| o +o= .         |
|    +...         |
|     oo          |
|    ..o.         |
+----[SHA256]-----+
PS C:\Users\stefa\.ssh>
```
Esnuite j'ai créé le fichier authorized_keys dans  `~/.ssh` de mon vps

j'ai créé un fichier config ou j'ai mis les renseignements nécéssaires (sur ma machine windows) pour chaque utulisateur (la meme clé)


Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 






Connection a mon vps

apt update
apt upgrade

changement de port d'écoute SSH

/etc/ssh/sshd_config => changement de port 1213

creation de l'utilisateur
new mdp
usermod -aG docker user


utilisation de nmap :

<img width="598" height="164" alt="image" src="https://github.com/user-attachments/assets/8d149f38-6666-457c-a9e1-632d1d80128b" />




