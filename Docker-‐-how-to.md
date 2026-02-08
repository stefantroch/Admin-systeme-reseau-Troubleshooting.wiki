vite fait quelques commandes



utiles

apt search <nom>

apt show <nom_du_packet>

apt update
apt install apt-file
apt-file update
apt install net-tools
apt install iproute2
apt install iputils-ping

Publication de port
docker run -p80:80 --name mon-serveur-web nginx


## Crreer une image.
faire un dossier composé d'un fichier Dockerfile & un fichier HTML
**faire un fichier Dockerfile**
```
# partir de l'image officielle ngninx
FROM nginx:latest
#Mettre  à jour les paquets et installer nano et net-tools
RUN apt update
RUN apt install -y net-tools  nano

#copier la page d'accueil personnalisée
COPY index.html /usr/share/nginx/html
```

**fichier HTML**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Titre</title>
</head>
<body>
    <h1>h1</h1>
</body>
</html>
```
entrez la commande suivante dans terminal IDE

``` docker build -t <nom_image> .  ```

le point correspond au dossier actuel et cette commande sert a compiler le dossier et en créer une image docker.


Ensuite il faut lancer un container sur base ce cette image:

```
docker run -d -p 80:80 --name <nom_service>  <nom_imge>
```
le nom service (et du container plutot est libre. 
le <nom_image> doit correspondre au nom de l'image existante.


Tout cela doit etre lancé depuis le dossier ou le tout a été **crayé**

gestion images

docker images

docker image ls

wsl netstat : pour windows