



# < Troubleshooting n°2 - DNS- Situation n°3 >
* Auteur(s) : Stéfan Troch
* Date : 22/11/2025
## 1. Bug Report


Le directeur se plaint de problèmes de connexion internet ou d'accès aux services de l'entreprise.
Problématique assez vaste, nous allons procéder a une collecte de symptôme assez vaste.
Description des différents systèmes:
 * Le système est composé de 
    ** 2 machines utilisateur ( direction & atelier)
    ** Un routeur 
    ** Un switch
    ** Un serveur DHCP
    ** Un Resolveur DNS
    ** Un serveur SOA
    ** un serveur web
    ** Un serveur mail

 * Toutes les machines sont sous Ubuntu Debian version 20.04.
 * 


## 2. Collecte des symptômes
_Ces tests ont étés réalisés après avoir démarré les machines et lancé le serveur DHCP & le serveur DNS_

1.**Machine Direction** 💻 
* ifconfig



    * Resultat 


* PING 1.1.1.1






   

2.**Machine DHCP** 💻 
* Wireshark 🦈 



    * Capture 


3.**Machine resolver** 💻 
* ifconfig


    * adre






## 3. Identification et description du problème

 1.**Hypothèse du problème rencontré** 

* Sur base de mon analyse au point 2 j'ai pu constater que le serveur DHCP fonctionnait correctement.
* commande ifconfig
  * Mon poste direction reçoit bien une adresse ip 👍 
* J'ai pu PING 1.1.1.1 
  * Le réseau est donc bien connecté a internet (gateway ok) 👍 
* PING www.google.com
  * Temporary failure in name resolution 👎 
    * Premier message d'erreur
* Capture Wireshark
  * Me permet de voir que l'adresse IP renseignée dans l option **domain-server-name** est erronée (192.168.0.1 et non 192.168.0.2)
2. **Suspicion claire du problème rencontré**
Apres cette analyse je peux donc suspecter une erreur dans le fichier config 💯 

## 4. Proposition de solution
1. modifier le fichier config DHCP (le corriger)
<img width="599" height="217" alt="image" src="https://github.com/user-attachments/assets/c0284bbc-63a6-4bee-bd6f-5761b605fdaa" />


    * modifier le fichier (commande nano /etc/dhcp/dhcpd.conf)
    * identifier l'id du processus dhcpd
    * kill le processus dhcpd (via son id)
    * relancer le serveur dhcpd (commande dhcpd)

2. Release les adresses IP des machines (et ainsi récupérer la bonne adresse IP du serveur DNS)
* Machine Direction 💻 
<img width="697" height="417" alt="image" src="https://github.com/user-attachments/assets/1a53a60b-84a4-499e-b720-1dfea492b71d" />

* Machine Atelier 💻 
<img width="779" height="461" alt="image" src="https://github.com/user-attachments/assets/5914db28-3720-4aa1-aab7-ac0b2035e9e8" />


    * release l'adresse IP
    * demander une nouvelle adresse IP au serveur DHCP
    * PING www.google.com pour la machine Direction
    * PING www.ephec.be  pour la machine Atelier

PS : lors du test de résolution sur la machine Direction, je n'avais pas relancé le serveur DNS. (c'est pourquoi on a une erreur lors du premier test de PING)
