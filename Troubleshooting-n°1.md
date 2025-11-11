



# < Troubleshooting n°1 - DHCP - Exercice n°1 >
* Auteur(s) : Stéfan Troch
* Date : 09/11/2025
## 1. Bug Report
Les employés et la direction de WoodyToys se plaignent de ne plus pouvoir consulter Internet suite à l'intervention d'un consultant sur le serveur DHCP
Informations en ma possession :
* machines sous ubuntu Debian version 20.04.
* N’arrivent pas se connecter à internet suite à l'intervention d'un consultant sur le serveur DHCP

## 2. Collecte des symptômes
_Ces tests ont étés réalisés après avoir démarré les machines et lancé le serveur DHCP & le serveur DNS_

1.**Machine Direction** 💻 
* ifconfig (ip 192.168.0.12)
<img width="724" height="195" alt="image" src="https://github.com/user-attachments/assets/9b5ad581-2bda-489c-b8c7-a0bd9e982198" />


    * Resultat ok (on obtient bien un addresse ip du service DHCP) 👍 


* PING 1.1.1.1
<img width="572" height="148" alt="image" src="https://github.com/user-attachments/assets/07e76390-0587-49af-aec5-91645e151b4e" />


    * Resultat ok (Reply depuis le PING 1.1.1.1) 👍 


* PING www.google.com
<img width="610" height="43" alt="image" src="https://github.com/user-attachments/assets/c5b4ae45-c697-4f77-902a-965411d51c87" />


    * On devrait avoir un reply mais la on a un Temporary failure in name resolution. 👎 

2.**Machine DHCP** 💻 
* Wireshark 🦈 
<img width="602" height="519" alt="image" src="https://github.com/user-attachments/assets/0b2007b0-72ed-4d65-9fdc-0a4636e20c96" />


    * Capture du message OFFER du serveur DHCP vers le poste Direction(IP = 192.168.0.12) (on distingue déjà l'erreur sur option Domain name server)


3.**Machine resolver** 💻 
* ifconfig
<img width="741" height="64" alt="image" src="https://github.com/user-attachments/assets/1d63430a-053a-4bb3-8412-31541e7bdbc1" />


    * adresse IP du serveur DNS : 192.168.0.2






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
