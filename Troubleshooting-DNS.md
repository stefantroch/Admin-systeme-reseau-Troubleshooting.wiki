



# < Troubleshooting n°2 - DNS- Situation n°3 >
* Auteur(s) : Stéfan Troch
* Date : 22/11/2025
## 1. Bug Report


Le directeur se plaint de problèmes de connexion internet ou d'accès aux services de l'entreprise.
Problématique assez vaste, nous allons procéder a une collecte de symptôme assez vaste.
Description des différents systèmes:
 ### Le système est composé de : 
* 2 machines utilisateur : 
    * direction ` ip : dynamique (DHCP)`
    * atelier ` ip : dynamique (DHCP)`
* Un routeur ` ip : 192.168.0.254`
* Un switch 
* Un serveur DHCP ` ip : 192.168.0.1`
* Un Resolveur DNS ` ip : 192.168.0.2`
* Un serveur SOA ` ip : 192.168.0.3`
* un serveur web ` ip : 192.168.0.4`
* Un serveur mail ` ip : 192.168.0.5`

 * Toutes les machines sont sous Ubuntu Debian version 20.04.


## 2. Collecte des symptômes

Ces tests ont étés réalisés après avoir démarré les machines et lancé les différents services (DHCP, résolveur DNS & SOA)
La collecte de symptômes reprend les différentes commandes afin d'identifier l'origine du problème décrit par le directeur de l'entreprise.

1.**Machine Direction** 💻 
* obtention de l'adresse ip
    * Resultat obtenu : `192.168.0.12/24`
    * Résultat ok 👍 Obtention de l'adresse ip
* Ping `1.1.1.1`
    * Résulat obtenu : `4 bytes from 1.1.1.1: icmp_seq=1 ttl=127 time=21.6 ms`
    * Résultat ok 👍 Connection internet ok.
* Ping `www.google.com` & `www.ephec.be`
    * Résulat obtenu : `64 bytes from 172.217.23.196: icmp_seq=1 ttl=127 time=18.9 ms` & `64 bytes from linweb167.webhosting.be (185.162.31.218): icmp_seq=1 ttl=127 time=12.6 ms
`
    * Résultat ok 👍 Résolution de nom vers internet ok.


* Ping `www.woodytoys.lab`
    * Problème de résolution locale de nom. (Lors de ces différents tests, j'analyse les logs des machines DNS. (le résolveur DNS affiche des logs, le SOA non).
<img width="536" height="47" alt="image" src="https://github.com/user-attachments/assets/f6e00fd7-0ba9-4445-b8c1-c1cb17862b37" /> 
<img width="954" height="260" alt="image" src="https://github.com/user-attachments/assets/57eab998-cfb9-49a8-8479-047a4925c25b" />

* Utilisation de dig `dig wwww.woodytoys.lab`
    * Résolution étrange, pas d'adresse IP locale & status NXDOMAIN & Wireshark 🦈  nous montre que le résolveur interroge un serveur Racine.
<img width="811" height="289" alt="image" src="https://github.com/user-attachments/assets/822c726b-6f41-4638-9166-29768e96af69" />
<img width="561" height="198" alt="image" src="https://github.com/user-attachments/assets/87b577c5-71aa-4af6-9a84-c44b2c55a4c6" />

* Utilisation de dig `dig @192.168.0.3 www.woodytoys.lab`
    * Résolution correcte de ce dig 👍 

<img width="616" height="66" alt="image" src="https://github.com/user-attachments/assets/bdbe7974-cb5c-4f38-9a70-c5627205e8b3" />
<img width="613" height="197" alt="image" src="https://github.com/user-attachments/assets/4751d1e8-8d6c-4015-97d1-7657799509eb" />



## 3. Identification et description du problème

 1.**Hypothèse du problème rencontré** 
Sur base des différents tests réalisés sur la machine direction j'ai pu constater que : 
* La connexion internet fonctionne correctement
* Interroger le résolveur DNS pour une requête externe fonctionne correctement
* Interroger le résolveur DNS pour une requête interne nous renvoie vers un serveur racine
* interroger directement le serveur SOA fonctionne correctement

2. **Suspicion claire du problème rencontré**

Apres cette analyse je peux donc suspecter une erreur dans le fichier **named **du résolveur. En effet lorsque nous tentons une résolution de nom de domaine interne en passant par le résolveur, nous constations dans les logs & Wireshark que le résolveur n'interroge jamais le serveur SOA du domaine **woodytoys.lab **

## 4. Proposition de solution
1. modifier le fichier config named du résolveur (le corriger)
<img width="382" height="175" alt="image" src="https://github.com/user-attachments/assets/821ca41a-9a23-42df-8f9b-53a59bfabda8" />

voici le résultat de wireshark apres la correction du fichier : 
<img width="1129" height="402" alt="image" src="https://github.com/user-attachments/assets/9d073ed4-d24f-490d-9060-bcf6e42c30db" />
<img width="820" height="575" alt="image" src="https://github.com/user-attachments/assets/9fb63a5d-40c2-47b0-b187-e6fd6d15be46" />


## 5. Et si on allait un peu plus loin ?
Lors de mes tests je me suis rendu compte que me couplage du DHCP et du SOA n'est pas actif. Il est donc difficile lors des tests d'avoir des réponses claires lors que l'on essaie de `dig` les 2 machines utilisateurs l'une vers l'autre.
Nous obtenons la réponse suivante :

<img width="806" height="385" alt="image" src="https://github.com/user-attachments/assets/1d48dfdd-a8c6-44df-89cd-2e70c59eed31" />

 Le serveur nous renvoie donc un réponse où il explique le domaine sur lequel il a autorité et la machine n'est pas présente dans son domaine.

Apres l'ajout de la **clé rndc ** et la modification des fichiers de configurations **"named"** du SOA et du fichier **"dhcp"** du DHCP voici le résultat qu'on obtient : 
<img width="780" height="365" alt="image" src="https://github.com/user-attachments/assets/9abc7a1f-6ac2-45de-8800-fcb1e19eba5c" />






