
# TroubleShooting WoodyToys.lab 

* Auteur : Gaspard Munguia Coca 
* Date : 23 nov 2025
* Usage des IAGs : Gemini AI & chat GPT (pour la correction d'orthographe)(voir footer)

## 1. Bug Report
Après avoir démarré le dépannage (ou "troubleshooting"), je remarque que les systèmes se lancent correctement. Le PC d'atelier met un peu de temps à se lancer, mais rien de grave. Alors, le problème décrit par l'entreprise est un problème de connexion Internet, ou plutôt de consultation d'Internet.
* Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

  * Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
  * Démarrer les deux post client, ainsi que tout les serveurs et le routeur bien évidement.
  * Sur le serveur DHCP : lancer la commande `dhcpd -d` dans le répertoire `/etc/dhcp/` .
  * Sur le Résolveur DNS : lancer la commande `named -g` dans le répertoire `/etc/bind/` .
  * Sur le Serveur SOA : lancer la commaned `named -g` dans le répertoire `/etc/bind/` .

<img width="1000" height="400" alt="Capture d&#39;écran 2025-11-23 184757" src="https://github.com/user-attachments/assets/5770d60a-8b8e-4686-828d-9c605f6e4ff4" />

> Voilà à quoi devrait ressembler le schéma.

## 2. Collecte des symptômes

Pour les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

### Couche réseau

Pour vérifié la connectivité internet, on effectue un ping vers un hôte distant. 

=> Résultat attendu : Réception de messages ICMP Echo Reply.

=> Résultat Obtenu : La machine distante (IP 8.8.8.8) a bien répondu aux sondes Ping, cfr ci-dessous.
```ING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=17.6 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=9.40 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=13.7 ms
^C
--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 9.397/13.561/17.591/3.346 ms
```
Conclusion : les postes client disposent bien d'une connectivité IP

### couche transport

Alors, après avoir lancé le serveur DHCP et exécuté la commande `dhcpd -d` dans le répertoire `/etc/dhcp/`, le service DHCP se lance.

* on vérifie sur le serveur si le logiciel dhcpd est bien à l'écoute sur le port UDP 67, pour ça j'utilise `ss -nltpu` 
```
/ # ss -nltpu
Netid  State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port Process  
udp    UNCONN  0       0              0.0.0.0:67          0.0.0.0:*     users:(("dhcpd",pid=800,fd=8))
```
> Après Obsérvation je remarque bien que le logiciel dhcpd est bien à l'écoute sur le port 67 et que tout fonctionne comme il faut.

* Côté client, les clients ont bien reçu une adresse IP et il y a bien eu un échange DORA complet `(Discovery, Offer, Request et ACK)` : 
<img width="990" height="161" alt="Capture d&#39;écran 2025-11-24 103957" src="https://github.com/user-attachments/assets/c485b189-9cac-4978-ad7c-f92273955ff9" />

```
root@direction:/# ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.0.10  netmask 255.255.255.0  broadcast 0.0.0.0
        ether 02:42:0c:2b:2a:00  txqueuelen 1000  (Ethernet)
        RX packets 128  bytes 11104 (11.1 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 64  bytes 5576 (5.5 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
> Voilà ce que me renvoient les postes de travail. Le fait de pouvoir `ping 8.8.8.8` vient également confirmer l’attribution d’une adresse IP valide par poste.

conclusion : la couche Transport semble fonctionner comme prévu.
 
### couche applicative
> Selon mes observations, le problème semble venir de la couche applicative. Voyons si cela se confirme avec la batterie de tests que je vais effectuer.

* Dans un premier temps je vais aller vérifier si Le client est capable de ping `www.google.com` pour voir si j'ai accès a google depuis un post Client.

=> résultat attendu : Réception de messages ICMP Echo Reply.

=> résultat obtenu : un message d'erreur, donc le ping ne passe pas. 

```
root@direction:/# ping www.google.com
ping: www.google.com: Temporary failure in name resolution
```

### Vérification du fonctionnement du résolveur DNS

Le message d’erreur indique une panne dans la résolution de noms. Nous pouvons soupçonner un problème au niveau du DNS. Dans ce cas de figure, le DNS est assuré par le résolveur. Pour s’assurer qu’il fonctionne, nous pouvons le tester en envoyant une requête via `dig` directement depuis le client :

```
root@direction:/# dig @192.168.0.2 www.google.com

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 www.google.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 30342
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 03697e9d05e58b6f0100000069235c4a38e6032e0cfaf165 (good)
; EDE: 18 (Prohibited)
;; QUESTION SECTION:
;www.google.com.			IN	A

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Sun Nov 23 19:11:06 UTC 2025
;; MSG SIZE  rcvd: 77
```
* Après avoir reçu le résultat, je peux clairement affirmer qu’il y a un problème au niveau du résolveur. 
  * La ligne suivante me dit que la requête a été refusée : `;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 30342`
  * Et la ligne suivante : `;; WARNING: recursion requested but not available`, qui signifie que mon serveur n’est pas configuré pour la récursion.

> Afin de confirmer mes doutes, je décide d’observer la trace `Wireshark` lors du `ping de www.google.com` :
<img width="1604" height="252" alt="Capture d&#39;écran 2025-11-23 202101" src="https://github.com/user-attachments/assets/e7dbf854-3996-4bf4-a120-fc247b56472c" />

* J’effectue un dernier test afin de vérifier que le résolveur et le SOA sont bien tous deux à l’écoute du port 53. J’utilise donc `ss -nltpu` ou `ss -nltpu | grep :53` et je constate ceci pour le résolveur :
 
```
/ # ss -nulp | grep :53
UNCONN    0         0              192.168.0.2:53               0.0.0.0:*        users:(("named",pid=833,fd=31))
UNCONN    0         0              192.168.0.2:53               0.0.0.0:*        users:(("named",pid=833,fd=30))
UNCONN    0         0                127.0.0.1:53               0.0.0.0:*        users:(("named",pid=833,fd=24))
UNCONN    0         0                127.0.0.1:53               0.0.0.0:*        users:(("named",pid=833,fd=25))
```
> Celui-ci est bien à l’écoute du port 53, donc il fonctionne “correctement”. 

* Et voici le réponse du serveur SOA : 

```
/ # ss -nltpu | grep :53
udp     UNCONN   0        0            192.168.0.3:53            0.0.0.0:*       users:(("named",pid=844,fd=30))
udp     UNCONN   0        0            192.168.0.3:53            0.0.0.0:*       users:(("named",pid=844,fd=31))
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=844,fd=24))
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=844,fd=25))
udp     UNCONN   0        0            192.168.0.3:53            0.0.0.0:*       users:(("named",pid=835,fd=30))
udp     UNCONN   0        0            192.168.0.3:53            0.0.0.0:*       users:(("named",pid=835,fd=31))
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=835,fd=25))
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=835,fd=24))
tcp     LISTEN   0        10             127.0.0.1:53            0.0.0.0:*       users:(("named",pid=844,fd=26))
tcp     LISTEN   0        10             127.0.0.1:53            0.0.0.0:*       users:(("named",pid=844,fd=27))
tcp     LISTEN   0        10             127.0.0.1:53            0.0.0.0:*       users:(("named",pid=835,fd=28))
tcp     LISTEN   0        10             127.0.0.1:53            0.0.0.0:*       users:(("named",pid=835,fd=26))
tcp     LISTEN   0        10           192.168.0.3:53            0.0.0.0:*       users:(("named",pid=844,fd=32))
tcp     LISTEN   0        10           192.168.0.3:53            0.0.0.0:*       users:(("named",pid=844,fd=33))
tcp     LISTEN   0        10           192.168.0.3:53            0.0.0.0:*       users:(("named",pid=835,fd=32))               
tcp     LISTEN   0        10           192.168.0.3:53            0.0.0.0:*       users:(("named",pid=835,fd=33))
``` 
> Celui-ci écoute bel et bien sur le port 53. Maintenant, j’ai une manipulation supplémentaire à effectuer.

* Afin de m’assurer que mon serveur SOA répond pour sa zone, je vais effectuer un `dig` : `dig @192.168.0.3 SOA Woodytoys.lab`

```
 # dig @192.168.0.3 SOA woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 SOA woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 18355
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 69c09cdbb0b0f4c0010000006923649ab3c88261aaf385c4 (good)
;; QUESTION SECTION:
;woodytoys.lab.			IN	SOA

;; ANSWER SECTION:
woodytoys.lab.		86400	IN	SOA	soa.woodytoys.lab. hostmaster.woodytoys.lab. 2024111501 21600 3600 604800 86400

;; Query time: 0 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Sun Nov 23 19:46:34 UTC 2025
;; MSG SIZE  rcvd: 121
```
> La réponse est totalement normale et je reçois même une confirmation que mon SOA est bien le serveur autoritaire de `woodytoys.lab`. MAIS elle indique que la récursion n’est pas possible. Cela peut être dû soit au fait que l’adresse de mon serveur se trouve en dehors de ma plage d’adresses, soit à ce que la récursion n’est pas disponible ou pas activée.

### Conclusion : `www.google.com` n’est pour l’instant pas pingable à cause d’un problème avec le résolveur. 
 
## 3. Identification et description du problème

Afin de mieux m’y retrouver, je vais faire une synthèse des étapes analysées durant le troubleshooting :  

* La connectivité réseau et le fonctionnement au niveau de la couche Transport sont corrects : le problème se situe au niveau de la couche applicative.
* L’output du `ping www.google.com` nous indique un problème de résolution de noms. En effet, le résolveur ne sait pas effectuer de récursion (celle-ci ne semble pas active ou ne semble pas gérer les adresses des postes de travail).
* Le serveur SOA fonctionne correctement et est le serveur autoritaire de `woodytoys.lab`.

en consultant le fichier de configuration `/etc/bind/named.conf`, on trouve ceci : 
```
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };
	pid-file "/var/run/named/named.pid";
	allow-transfer { none; };
	dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

zone "woodytoys.lab" IN {
	type forward;
	forwarders{192.168.0.3;};
};

zone "0.168.192.in-addr.arpa" IN {
        type forward;
        forwarders{192.168.0.3;};
};
```

* Je constate que le problème vient du fait que la récursion n’est pas activée par défaut. Cela signifie que, même si le fichier de configuration contient un paramètre `allow-recursion`, celui-ci n’active pas la récursion. Je constate aussi qu’avec la configuration actuelle, le serveur DNS est incapable de transférer les requêtes en dehors de son réseau local afin de contacter des serveurs autoritaires. Je remarque également que la plage d’adresses que le serveur DNS autorise pour la récursion ne correspond pas à celle de mon réseau ; par conséquent, la récursion n’est pas autorisée.


## 4. Proposition de solution

Je propose donc 3 solutions : 
1. Il faut activer la récursion : `recursion yes;`
2. Il faut modifier les plages d’adresses qui autorisent la récursion : `allow-recursion { 192.168.0.0/24; 127.0.0.1/32; };`
3. Il faut configurer le résolveur pour qu’il puisse rediriger les requêtes qu’il ne sait pas résoudre vers Internet (un résolveur en dehors de son réseau) : `forwarders { 8.8.8.8; 1.1.1.1; };`

```
root@direction:/# ping www.google.com
PING www.google.com (66.102.1.105) 56(84) bytes of data.
64 bytes from wb-in-f105.1e100.net (66.102.1.105): icmp_seq=1 ttl=127 time=19.4 ms
64 bytes from wb-in-f105.1e100.net (66.102.1.105): icmp_seq=2 ttl=127 time=15.6 ms
64 bytes from wb-in-f105.1e100.net (66.102.1.105): icmp_seq=3 ttl=127 time=12.5 ms
64 bytes from wb-in-f105.1e100.net (66.102.1.105): icmp_seq=4 ttl=127 time=20.3 ms
64 bytes from wb-in-f105.1e100.net (66.102.1.105): icmp_seq=5 ttl=127 time=11.5 ms
64 bytes from wb-in-f105.1e100.net (66.102.1.105): icmp_seq=6 ttl=127 time=15.4 ms
^C
--- www.google.com ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5007ms
rtt min/avg/max/mdev = 11.495/15.797/20.348/3.251 ms
```
> Comme on peut le constater ici, le ping fonctionne maintenant et mes postes de travail ont accès à Internet.