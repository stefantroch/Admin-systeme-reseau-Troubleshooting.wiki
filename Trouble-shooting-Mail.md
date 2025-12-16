



# < Troubleshooting n°2 - Mail- Situation n°1 >
* Auteur(s) : Stéfan Troch
* Date : 16/12/2025
* Utilisation de l'IA: Non. Les slides du cours ainsi que la doc Postfix m'a permis de résoudre ce troubleshooting.
## 1. Bug Report
Symptôme : Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.
Les employés sont sur les machines Direction (toto) & Atelier (tutu).  
Description des différents systèmes:
 ### Le système est composé de : 
* 2 machines utilisateur : 
    * direction(toto) ` ip : dynamique (DHCP)`
    * atelier(tutu) ` ip : dynamique (DHCP)`
* Un routeur ` ip : 192.168.0.254`
* Un switch 
* Un serveur DHCP ` ip : 192.168.0.1`
* Un Resolveur DNS ` ip : 192.168.0.2`
* Un serveur SOA ` ip : 192.168.0.3`
* un serveur web ` ip : 192.168.0.4`
* Un serveur mail ` ip : 192.168.0.5`

 * Toutes les machines sont sous Ubuntu Debian version 20.04.
Voici un schéma du système:

<img width="775" height="636" alt="image" src="https://github.com/user-attachments/assets/5f65ca50-526f-4e25-a212-e6b81ce4cdb1" />



## 2. Collecte des symptômes

Ces tests ont étés réalisés après avoir démarré les machines et lancé les différents services (DHCP, résolveur DNS & SOA ainsi que les services mail, Dovecot & Postfix)
La collecte de symptômes reprend les différentes commandes afin d'identifier l'origine du problème décrit par le directeur de l'entreprise.


1.**Serveur Mail** 🗄️
* commande `netstat`
    * Résultat obtenu : 
```python
root@mail:/# netstat -nltp
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 0.0.0.0:110             0.0.0.0:*               LISTEN      867/dovecot         
tcp        0      0 0.0.0.0:25              0.0.0.0:*               LISTEN      862/master          
tcp        0      0 0.0.0.0:143             0.0.0.0:*               LISTEN      867/dovecot         
tcp6       0      0 :::110                  :::*                    LISTEN      867/dovecot         
tcp6       0      0 :::25                   :::*                    LISTEN      862/master          
tcp6       0      0 :::143                  :::*                    LISTEN      867/dovecot   
```
Le serveur mail écoute bien sur les ports 25, 110 & 143.

2.**Machine Direction** 💻 
* obtention de l'adresse ip
    * Resultat obtenu : `192.168.0.11/24`
    * Résultat ok 👍 Obtention de l'adresse ip
* Ping `1.1.1.1` &  `192.168.0.5`
    * Résulat obtenu : 
```python
      root@directeur:/# ping 1.1.1.1
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=127 time=13.3 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=127 time=11.8 ms
^C
--- 1.1.1.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 11.776/12.542/13.309/0.766 ms
root@directeur:/# ping 192.168.0.5
PING 192.168.0.5 (192.168.0.5) 56(84) bytes of data.
64 bytes from 192.168.0.5: icmp_seq=1 ttl=64 time=1.43 ms
64 bytes from 192.168.0.5: icmp_seq=2 ttl=64 time=0.586 ms
^C
--- 192.168.0.5 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.586/1.007/1.429/0.421 ms
```

    * Résultat ok 👍 Connection internet ok.

* dig ´mail.woodytoys.lab´
    * Résulat obtenu : 
```python
root@directeur:/# dig mail.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> mail.woodytoys.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41567
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: b5dd43c6c666e90b01000000693fe8e4808cf66d8c863d0b (good)
;; QUESTION SECTION:
;mail.woodytoys.lab.		IN	A

;; ANSWER SECTION:
mail.woodytoys.lab.	86279	IN	A	192.168.0.5

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Mon Dec 15 10:54:28 UTC 2025
;; MSG SIZE  rcvd: 91

```

    * Résultat ok 👍 

Maintenant que nous avons lancé le serveur mail (Dovecot & Postfix)  & que nous avons jusqu'à présent pas rencontrés de problèmes, nous allons tester de répondre à un mail sur la machine Direction via l'user toto

* Lancement de l'application mutt

<img width="1669" height="372" alt="image" src="https://github.com/user-attachments/assets/a84046e6-7183-4961-9de1-273f0b26feb5" />

Sur ce screenshot reprenant l'échange TCP capturé sur le serveur mail, on constate bien le 3way handshake ainsi que l'authentification.
En regardant plus en détail on voit que le protole IMAP permet d'afficher un mail contenu dans la boite mail sur le serveur.

* Test d'une réponse au mail
lors de ce test nous obtenons cette erreur la sur mutt :

`SMTP session failed: 554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected:`

sur wireshark dans le détail de l'échange nous observons ceci : 

<img width="768" height="198" alt="image" src="https://github.com/user-attachments/assets/d352e26b-f8cd-407c-affc-a6022f8c73ef" />


Nous allons maintenant effectuer quelques test du coté du serveur:

Serveur Mail : 

* Vérification du contenu de `etc/passwd` : 
```
toto:x:1000:1000:,,,:/home/toto:/bin/bash
tutu:x:1001:1001:,,,:/home/tutu:/bin/bash
root@mail:/etc/postfix# 

```
     * Résultat Ok 👍  (Tutu & Toto existent sur le serveur mail)




* Test de `Telnet mail.woodytoys.lab 25`


<img width="834" height="332" alt="image" src="https://github.com/user-attachments/assets/22432744-91c7-4201-9036-3169157b8bb4" />

Nous pouvons déjà constater que le fichier resolv.conf n'est pas complet.
Néanmoins telnet fonctionne. 
Nous observons néanmoins une erreur 554 5.7.1. Ce qui signifie un problème permanent mais lequel?
Continuons l'enquête...

jetons un coup d'oeil dans les logs : 

`cat postfix.log`

```
Dec 15 14:08:26 mail postfix/smtpd[1008]: NOQUEUE: reject: RCPT from unknown[192.168.0.5]: 554 5.7.1 <tutu>: Recipient address rejected: Access denied; from=<toto> to=<tutu> proto=SMTP helo=<192.168.0.5>
```
nous voyons ici que le problème vient donc de la configuration de postfix.

Testons certains de ses paramètres via la commande `postconf`

<img width="704" height="157" alt="image" src="https://github.com/user-attachments/assets/cb2411e8-6ac0-4c8a-96bd-d262eb4743ea" />





## 3. Identification et description du problème

 1.**Hypothèse du problème rencontré** 

Sur base des différents tests réalisés sur la machine direction j'ai pu constater que : 
* La connexion internet fonctionne correctement
* le résolveur fonctionne correctement
* Le client arrive a joindremail.woodytoys.lab (`dig`)
* Connection sur mutt fonctionne correctement.

Sur base des différents tests réalisés sur le serveur mail j'ai pu constater que : 
* Le serveur écoute sur les bons ports (`nslookup`)
* le fichier resolv.conf n'est pas présent (lors des tests telnet mais c'est un autre souci).
* Une erreur 5XX s'affiche lors des tests Telnet, dans wireshark & dans les logs de postfix.

2. **Suspicion claire du problème rencontré**

Apres cette analyse je peux donc suspecter une erreur dans le fichier **main.cf** du serveur mail. 
En effet lors du dernier test nous avons pu observer via la commande `postconf mynetworks` que le réseau renseigné était celui ci :
```mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128 ```

## 4. Proposition de solution
1. modifier le fichier config **main.cf** du résolveur (le corriger)
<img width="810" height="505" alt="image" src="https://github.com/user-attachments/assets/9ca0072c-af7d-4720-9fbb-a6b62a733bda" />


voici le résultat de wireshark apres la correction du fichier : 

<img width="717" height="640" alt="image" src="https://github.com/user-attachments/assets/a569c36b-b0c6-4ced-adfc-84ccc53fb8e8" />
<img width="795" height="92" alt="image" src="https://github.com/user-attachments/assets/b2632624-f110-447a-9ebc-e45ec7741127" />


## 5. Et si on allait un peu plus loin?

Lors de mes tests, j'aime bien aussi vérfier ce qui existe dans la configuration et ce qu'il pourrait manquer.

J'ai pu constater que le couplage DHCP et SOA est actif (en cas de DHCP, le SOA se met dynamiquement à jour).

Par contre le serveur mail n'a pas de resolv.conf. Lors de mes tests Telnet, j'ai utilisé l'adresse IP de la machine et non son nom 

```
root@mail:/# telnet mail.woodytoys.lab 25
telnet: could not resolve mail.woodytoys.lab/25: Temporary failure in name resolution
```

Je trouvais ça interessant que le serveur mail puisse au moins avoir le nameserver renseigné dans son resolv.conf
<img width="838" height="160" alt="image" src="https://github.com/user-attachments/assets/80120f5d-4d35-47c2-a9b4-cb3c1e641c75" />
```
root@mail:/etc# telnet mail.woodytoys.lab 25
Trying 192.168.0.5...
Connected to mail.woodytoys.lab.
Escape character is '^]'.
220 mail.woodytoys.lab ESMTP Postfix
HELO mail.woodytoys.lab
250 mail.woodytoys.lab
MAIL FROM: toto
250 2.1.0 Ok
RCPT TO: tutu
250 2.1.5 Ok
DATA
354 End data with <CR><LF>.<CR><LF>
Hello Tutu, figures toi, je viens de resoudre le probleme de resolveur que rencontrait le serveur mail !
.
250 2.0.0 Ok: queued as 7C599CB3F2
QUIT
221 2.0.0 Bye
Connection closed by foreign host.
root@mail:/etc# 

```
<img width="850" height="308" alt="image" src="https://github.com/user-attachments/assets/cd6ff5a9-c5b6-44b4-86ff-7c1e0fd063b4" />



Ce qui clôture ce troubleshooting.

