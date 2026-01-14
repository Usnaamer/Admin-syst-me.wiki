
# TroubleShooting WoodyToys.lab 

* Auteur : Gaspard Munguia Coca 
* Date : 23 nov 2025
* Usage des IAGs : Gemini AI & chat GPT (pour la correction d'orthographe)(voir footer)

## 1. Bug Report
Alors j'intervient dans l'entreprise de WoodyToys.lab por un trouble shooting WEB, le problème décrit par l'entreprise est le suivant: L'entreprise Woodytoys me contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire. Le serveur gère deux sites: le site ```www.woodytoys.lab``` et le site ```blog.woodytoys.lab```. Actuellement, l'adresse ```blog.woodytoys.lab``` **affiche le site web principal** au lieu du blog lui-même! Avant de commencer je vais décrire mon environnement de travail : 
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

  > Démarer les Deux serveurs Mail est facultatif et non pertinent pour débugger le réseau  
  * Sur le serveur Mail : lancer la commande `postfix start` dans le répertoire `/etc/postfix`.
  * Sur le serveur Mail : lancer la commande `dovecot` dans le répertoire `/etc/dovecot`. 

<img width="617" height="482" alt="image" src="https://github.com/user-attachments/assets/607a24da-a47e-40d4-9d26-6e62d05679e6" />

> Voilà a quoi devrait ressembler mon réseau WoodyToys.lab 

## 2. Collecte des symptômes

Pour les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

### Couche réseau




### couche transport


 
### couche applicative

 
## 3. Identification et description du problème


## 4. Proposition de solution

