
# TroubleShooting WoodyToys.lab 

* Auteur : Gaspard Munguia Coca 
* Date : 14 jan 2026
* Usage des IAGs : Gemini AI & chat GPT (pour la correction d'orthographe)(voir footer)

## 1. Bug Report
Alors j'intervient dans l'entreprise de WoodyToys.lab pour un trouble shooting WEB, le problème décrit par l'entreprise est le suivant: L'entreprise Woodytoys me contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire. Le serveur gère deux sites: le site ```www.woodytoys.lab``` et le site ```blog.woodytoys.lab```. Actuellement, l'adresse ```blog.woodytoys.lab``` **affiche le site web principal** au lieu du blog lui-même! Avant de commencer je vais décrire mon environnement de travail : 
* VM Linux qui fait tourner WireShark et GNSS3
* Le réseau de l'entreprise qui est composé de : 
  * 2 Stations de travail, 5 serveurs, 1 switch, 1 routeur.


* Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

  * Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
  * Démarrer les deux post client, ainsi que tout les serveurs et le routeur bien évidement.
  * Sur le serveur DHCP : lancer la commande `dhcpd -d` dans le répertoire `/etc/dhcp/` .
  * Sur le Résolveur DNS : lancer la commande `named -g` dans le répertoire `/etc/bind/` .
  * Sur le Serveur SOA : lancer la commande `named -g` dans le répertoire `/etc/bind/` .
  * Sur le serveur Web : lancer la commande `apache2ctl start` dans le répertoire `/etc/apache2/`.
  * Sur le serveur Mail : lancer la commande `postfix start` dans le répertoire `/etc/postfix`.
  * Sur le serveur Mail : lancer la commande `dovecot` dans le répertoire `/etc/dovecot`. 
  > Démarer les Deux serveurs Mail est facultatif et non pertinent pour débugger le réseau  

<img width="617" height="482" alt="image" src="https://github.com/user-attachments/assets/607a24da-a47e-40d4-9d26-6e62d05679e6" />

> Voilà a quoi devrait ressembler mon réseau WoodyToys.lab 

## 2. Collecte des symptômes

Pour les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

### Couche réseau

Pour vérifié la connectivité internet, on effectue un ping vers un hôte distant.

=> Résultat attendu : Réception de messages `ICMP Echo Reply`.

=> Résultat Obtenu : La machine distante `(IP 8.8.8.8)` a bien répondu aux sondes Ping, cfr ci-dessous.
```
root@directeur:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=5.62 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=7.42 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=12.4 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=5.79 ms
^C
--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 5.623/7.807/12.393/2.738 ms
```
* Conclusion: les postes client disposent bien d'une connectivité IP

### couche transport

Dans le couche transport je vais vérifier l'intégrité de chaque service lancé. Le but ici est de testé : 
  * Le port sur lequel les services tourne
  * Le protocole que ces services utilisent


### DHCP 

On vérifie sur le serveur si le logiciel dhcpd est bien à l'écoute sur le port `UDP 67`, pour ça j'utilise `ss -nltpu`:

=> Résultat attendu que la connections au service DHCP soit bien ouvert sur le port `67` et en `UDP`

=> Résultat obtenu : Le service `DHCP` est bien sur le port `67` (cfr. ci-dessous)
```
/ # ss -nltpu
Netid   State    Recv-Q   Send-Q     Local Address:Port      Peer Address:Port  Process                                                                         
udp     UNCONN   0        0                0.0.0.0:67             0.0.0.0:*      users:(("dhcpd",pid=529,fd=8))                                                 
udp     UNCONN   0        0                0.0.0.0:38081          0.0.0.0:*      users:(("dhcpd",pid=529,fd=20))                                                
udp     UNCONN   0        0                   [::]:33654             [::]:*      users:(("dhcpd",pid=529,fd=21))
```

Pour aller plus loin dans mes test je peux juste aller voir l'échange DORA entre le serveur DHCP et les stations de travails : 

<img width="1880" height="139" alt="image" src="https://github.com/user-attachments/assets/4d032748-8049-40c6-963e-78dd6dc90adb" />

> L'échange Dora s'effectue bien et mes pc reçoivent bien Une `Adresse IP` 

* Conclusion : Mon serveur `DHCP` ne montre aucun comportement anormale et n'est pas la source du problème. 

### Résolveur  

Ici je vais regarder si le service Relié a mon résolveur fonctionne correctement sur le bon port donc le `port 53`, j'utilise a nouveau la commande `ss -nltpu`


=> Résultat attendu : Que le service soit bien sur le `port 53`  en utilisant le protocole `UDP` ou `TCP` : 

=> Résultat Obtenu : Le service tourne bien sur le `port 53` on utilisant les bons protocoles (cfr. ci-dessous) : 
```
ss -nltpu
Netid   State    Recv-Q   Send-Q     Local Address:Port     Peer Address:Port   Process                                                                         
udp     UNCONN   0        0            192.168.0.2:53            0.0.0.0:*       users:(("named",pid=568,fd=31))                                                
udp     UNCONN   0        0            192.168.0.2:53            0.0.0.0:*       users:(("named",pid=568,fd=30))                                                
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=568,fd=25))                                                
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=568,fd=24))                                                
tcp     LISTEN   0        5              127.0.0.1:953           0.0.0.0:*       users:(("named",pid=568,fd=34))                                                
tcp     LISTEN   0        5              127.0.0.1:953           0.0.0.0:*       users:(("named",pid=568,fd=23))                                                
tcp     LISTEN   0        10             127.0.0.1:53            0.0.0.0:*       users:(("named",pid=568,fd=26))                                                
tcp     LISTEN   0        10             127.0.0.1:53            0.0.0.0:*       users:(("named",pid=568,fd=27))                                                
tcp     LISTEN   0        10           192.168.0.2:53            0.0.0.0:*       users:(("named",pid=568,fd=33))                                                
tcp     LISTEN   0        10           192.168.0.2:53            0.0.0.0:*       users:(("named",pid=568,fd=32))                                                
tcp     LISTEN   0        5                  [::1]:953              [::]:*       users:(("named",pid=568,fd=35))                                                
tcp     LISTEN   0        5                  [::1]:953              [::]:*       users:(("named",pid=568,fd=36))
```

Pour pousser le test plus loin je vais effectuer un DIG afin de m'assurer que le Résolveur traduit bel et bien les adresses en utilisant `Dig`

=> Résultat attendu : Le `dig` fonctionne comme prévu et montre que l'adresse de google.com a bien été traduite. 

=> Résultat obtenu : Le `dig` fonctionne comme prévu et me traduit bien les adresses le résolveur fonctionne donc comme il est attendu de lui de fonctionner. (Cfr. ci-dessous)
```
; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 www.google.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 43582
;; flags: qr rd ra; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 9360e9073f1ca187010000006967583ac6f0c894be4d6ae5 (good)
;; QUESTION SECTION:
;www.google.com.			IN	A

;; ANSWER SECTION:
www.google.com.		300	IN	A	64.233.167.105
www.google.com.		300	IN	A	64.233.167.103
www.google.com.		300	IN	A	64.233.167.99
www.google.com.		300	IN	A	64.233.167.104
www.google.com.		300	IN	A	64.233.167.147
www.google.com.		300	IN	A	64.233.167.106

;; Query time: 8 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Wed Jan 14 08:47:54 UTC 2026
;; MSG SIZE  rcvd: 167
```

* Conclusion le Résolveur fonctionne comme il faut et traduit bien les adresses, le problème ne vient donc pas de lui

### DNS 

Alors si un `dig` vers une adresse externe fonctionne correctement et me renvoie aucune erreur c'est que le résolveur et le serveur DNS fonctionne sans problème, car l'un a besoin de l'autre pour CO exister; (alors je cherchais comment formuler cette phrase correctement et j'ai u du mal, chat GPT ma donc formuler cette phrase e façon plus clair au cas ou vous n'aviez pas compris ce que je voulais dire : 

> _Si le résolveur est capable de résoudre un nom externe comme google.com et que le ping vers cette IP fonctionne, cela indique que le serveur DNS interrogé fonctionne correctement et que la résolution de noms est opérationnelle._ - ChatGPT

alors ici je vais donc regarder si le service tourne avec les protocoles adéquat `(TCP/UDP)` et sur le `port 53` avec `ss -nltpu`

=> Résultat attendu : Le serveur DNS fonctionne bel et bien sur le `port 53` et utilise les protocoles `UDP` et `TCP`.
=> Résultat Obtenu : Le service DNS  fonctionne bel et bien sur le `port 53` et utilise les protocoles `UDP` et `TCP`. (cfr. ci-dessous)

```
Netid   State    Recv-Q   Send-Q     Local Address:Port     Peer Address:Port   Process                                                                         
udp     UNCONN   0        0            192.168.0.3:53            0.0.0.0:*       users:(("named",pid=579,fd=31))                                                
udp     UNCONN   0        0            192.168.0.3:53            0.0.0.0:*       users:(("named",pid=579,fd=30))                                                
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=579,fd=25))                                                
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=579,fd=24))                                                
tcp     LISTEN   0        5              127.0.0.1:953           0.0.0.0:*       users:(("named",pid=579,fd=34))                                                
tcp     LISTEN   0        5              127.0.0.1:953           0.0.0.0:*       users:(("named",pid=579,fd=23))                                                
tcp     LISTEN   0        10             127.0.0.1:53            0.0.0.0:*       users:(("named",pid=579,fd=26))                                                
tcp     LISTEN   0        10             127.0.0.1:53            0.0.0.0:*       users:(("named",pid=579,fd=27))                                                
tcp     LISTEN   0        10           192.168.0.3:53            0.0.0.0:*       users:(("named",pid=579,fd=33))                                                
tcp     LISTEN   0        10           192.168.0.3:53            0.0.0.0:*       users:(("named",pid=579,fd=32))                                                
tcp     LISTEN   0        5                  [::1]:953              [::]:*       users:(("named",pid=579,fd=36))                                                
tcp     LISTEN   0        5                  [::1]:953              [::]:*       users:(("named",pid=579,fd=35))
```

* Conclusion le serveur DNS fonctionne correctement et il n'y a pas d'erreur inattendu

### WEB 

Alor pour la couche web je vais porter mes test d'abord sur le fonctionnement du service WEB, ensuite j'exécuterai les test supplémentaire car même dans la description du problème je peux déduire que le problème vient du serveur web, car les utilisateur ont accès a des sites web et que le problème vient de blog.woodyToys.lab, par extension le serveur web fonctionne mais est mal configuré, reste a localiser la mauvaise configuration, si la mauvais configuration n'est pas localisé dans le serveur Web cela sera alors un problème DNS, un problème dans le fichier de zone. 

* je vais regarder si les services web fonctionne, sur le bon port `http --> 80` et `HTTPs --> 443` mais je vais pas regarder les en-têtes `http` car les utilisateurs ont accès au site en soit.

=> Résultat attendu: Le service fonctionne bien sur sur le port 443 pour le protocole https et sur le port `80` pour le protocole `http`

=> Résultat obtenu: Le service fonctionne bien sur le port `80` mais le port `443` n'est pas actif et est remplacé par `8000` ce qui n'est pas normal je penses donc juste que HTTPS n'est pas actif.
```
root@www:/etc/apache2# ss -tulnp 
Netid   State    Recv-Q   Send-Q     Local Address:Port     Peer Address:Port   Process                                                                         
tcp     LISTEN   0        511                    *:8000                *:*       users:(("apache2",pid=925,fd=6),("apache2",pid=924,fd=6),("apache2",pid=923,fd=6),("apache2",pid=922,fd=6),("apache2",pid=921,fd=6),("apache2",pid=920,fd=6))
tcp     LISTEN   0        511                    *:80                  *:*       users:(("apache2",pid=925,fd=4),("apache2",pid=924,fd=4),("apache2",pid=923,fd=4),("apache2",pid=922,fd=4),("apache2",pid=921,fd=4),("apache2",pid=920,fd=4))
```

* Le Service web fonctionne correctement mais doit être tester dans la couche applicative.  

 
### couche applicative

Pour la couche applicative je vais sans tarder faire un `dig` de woodyToys.blog pour voir déjà comment le résolveur traduit son adresse

=> Résultat attendu: Le site de `woodyToys` a ça propre adresse et ne renvoie pas d'erreur 

=> Résultat obtenu : Bingo, il semble que blog.woodyToys.lab n'ai pas ça propre adresse mais soit traîté de la même façon que `WoodyToys.lab`. (Cfr. ci-dessous)
```
root@directeur:/# dig @192.168.0.2 blog.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 blog.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 24431
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 394a766dcb18c08701000000696766fbb5503a5590856027 (good)
;; QUESTION SECTION:
;blog.woodytoys.lab.		IN	A

;; ANSWER SECTION:
blog.woodytoys.lab.	80429	IN	CNAME	www.woodytoys.lab. --> (ici ce n'est pas normal !)
www.woodytoys.lab.	80381	IN	A	192.168.0.4

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Wed Jan 14 09:50:51 UTC 2026
;; MSG SIZE  rcvd: 109
```

* Pas besoin de récolter plus de symptôme, je vois déjà ici un problème majeur, je pourrais `ping blog.WoodyToys.lab` le résultat du `ping` serait le même que si je `pingais www.WoodyToys.lab`
 
## 3. Identification et description du problème

Alors avant de identifier et décrire le problème, je vais faire un petit résumé des symptôme j'ai pu voir : 

* `ping www.woodyToys.lab` : renvoie là même chose que `ping blog.woodyToys.lab` ce qui n'est pas normal.
* `dig @192.168.0.2 blog.woodytoys.lab` : Nous montre que `blog.woodytoys.lab` est un alias de `www.woodyToys.lab` ce qui n'est pas normal.
* Tout les seervices fonctionnent correctement et le problème a l'aire d'être localisé sur `blog.woodyToys.lab`.

* Sur base de ces symptômes je peux affirmer avec certitude que le problème vient du CNAME qui redirige le blog vers le site principale dans la configuration des ZONES du serveur DNS. 

allons voir le fichier de configuration de Zone avec un `cat woodytoys.lab` dans `etc/bind` : 
```
$ORIGIN .
$TTL 86400	; 1 day
woodytoys.lab		IN SOA	soa.woodytoys.lab. admin.woodytoys.lab. (
				2001062506 ; serial
				21600      ; refresh (6 hours)
				3600       ; retry (1 hour)
				604800     ; expire (1 week)
				86400      ; minimum (1 day)
				)
			NS	soa.woodytoys.lab.
			MX	10 mail.woodytoys.lab.
$ORIGIN woodytoys.lab.
$TTL 3600	; 1 hour
atelier			A	192.168.0.15
			DHCID	( AAABUo4ExoFSL9f7cDEbveGVbI8zDuJmNr/k6yDb7sDi
				hJw= ) ; 0 1 32
$TTL 86400	; 1 day
dhcp			A	192.168.0.1
$TTL 3600	; 1 hour
directeur		A	192.168.0.12
			DHCID	( AAABGojB/SXESBEfjzjCf03nToyMpYtxMuEEwGlPKQgy
				Zhs= ) ; 0 1 32
$TTL 86400	; 1 day
mail			A	192.168.0.5
resolver		A	192.168.0.2
soa			A	192.168.0.3
www			A	192.168.0.4
blog			CNAME	www --> ceci n'est pas normal on devrai avoir " A 192.168.0.4"
```

* Conclusion le cname est bien le problème dans ma configuration. 

## 4. Proposition de solution

Alors comme solution sur le long terme, je propose d'aller dans le serveur DNS et de regarder les configuration de zone et de modifier la ligne qui concerne le blog  avec la commande `nano woodytoys.lab` dans le répertoire `etc/bind` voir ci-dessous la modif : 

```
blog			CNAME	www --> ceci n'est pas normal on devrai avoir " A 192.168.0.4"
```

```
blog			A	192.168.0.4
```

après cette modification j'effectue un dig et voici ce que j'obtient : 
```
root@directeur:/# dig @192.168.0.2 blog.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 blog.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 8917
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 91fc3e782eed67f9010000006967740a1c97647b8076c1e1 (good)
;; QUESTION SECTION:
;blog.woodytoys.lab.		IN	A

;; ANSWER SECTION:
blog.woodytoys.lab.	85837	IN	A	192.168.0.4 

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Wed Jan 14 10:46:34 UTC 2026
;; MSG SIZE  rcvd: 91
```
Dans la section "réponse" je vois bien que `blog.woodytoys.lab` ne pointe plus vers un CNAM (n'est plus un CNAME) de `www.woodytoys.lab`.

```
;; ANSWER SECTION:
blog.woodytoys.lab.	85837	IN	A	192.168.0.4 
```

* Conclusion: Le problème ce trouvait donc dans les configuration de zone du serveur DNS, celui-ci fonctionnait mais était mal configuré. 