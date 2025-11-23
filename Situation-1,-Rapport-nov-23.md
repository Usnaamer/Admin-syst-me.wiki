
# TroubleShooting WoodyToys.lab 

* Auteur : Gaspard Munguia Coca 
* Date : 23 nov 2025
* Usage des IAGs : Gemini AI & chat GPT

## 1. Bug Report
Après avoir démarrer le trouble shooting je remarque que les systèmes ce lance correctement, le pc atelier met un peu de temps a ce lancer, mais rien de grave, alors le problème décrit par l'entreprise est un problème de "connexion" internet ou plutôt de "consultation d'internet". 

* Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

  * Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
  * Démarrer les deux post client, ainsi que tout les serveurs et le routeur bien évidement.
  * Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/ .
  * Sur le Résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/ .
  * Sur le Serveur SOA : lancer la commaned "bamed -g" dans le répertoire /etc/bind/ .

<img width="1000" height="400" alt="Capture d&#39;écran 2025-11-23 184757" src="https://github.com/user-attachments/assets/5770d60a-8b8e-4686-828d-9c605f6e4ff4" />

> Voilà a quoi devrait ressembler le schéma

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

Alors après avoir lancer le serveur DHCP et exécuter la commande "dhcpd -d" dans la répertoire /etc/dhcp/ le service DHCP ce lance. 

* on vérifie sur le serveur si le logiciel dhcpd est bien à l'écoute sur le port UDP 67, pour ça j'utilise ss -nltpu 
```
/ # ss -nltpu
Netid  State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port Process  
udp    UNCONN  0       0              0.0.0.0:67          0.0.0.0:*     users:(("dhcpd",pid=800,fd=8))
```
> Après Obsérvation je remarque bien que le logiciel dhcpd est bien à l'écoute sur le port 67 et que tout fonctionne comme il faut.

Côté client, les client ont bien reçu une adresse IP et il y a bien un 2 fois 1 dora (Discovery, offer, request et ack)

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
> Voilà ce que me renvoie les post de travails, le faite de pouvoir ping 8.8.8.8 vient aussi confirmer l'attribution d'une addresse IP valide par post

Conclusion: la couche transport semble fonctionner comme attendu.
 
### couche applicative
> selon mes observations le problème semble venir de la couche applicative, voyons voir si cela ce confirme par la batterie de test que je vais effectuer.

* Dans un premier temps je vais lancer le résolveur et le SOA, et je veux vérifier si les deux services se lance bien après l'exécution des commandes "named -g" dans le répertoire "/etc/bind/" : ss -nltpu

Résultat attendu pour le résolveur : celui-ci devrait être a l'écoute sur le port 53 

 

### **Liste des outils :**

## 3. Identification et description du problème

## 4. Proposition de solution
