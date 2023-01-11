# SNMP
SNMP, pour Simple Network Management Protocol, est un protocole qui permet le monitoring et la supervision d'éléments système et réseau.  

## Installation de SNMP
- Dans la console de la machine Linux, tapez la commande suivante :   
`sudo apt update`
- Tapez ensuite :   
`sudo apt-get install snmpd -y`  

À l'aide des commandes **snmpget** et **snmpwalk**, on peut consulter les informations relatives à un OID.  
La différence entre ces commandes vient du fait que snmpget ne récupère que la valeur d'un OID précis et donc une seule valeur tandis que snmpwalk récupère toutes les valeurs d'un OID noeud, càd les valeurs du sous-arbre, celles disponibles en-dessous du noeud.  
Pour récupérer les informations sur l'hôte 10.0.0.201, tapez :  
`snmpwalk -v 2c -c public 10.0.0.201`  

L'inconvénient c'est que nous allons récupérer toutes les valeurs des OID de cette adresse IP qui est un noeud.   
Nous voulons récupérer les informations du système qui a un OID précis, celui de sysDescr, mais qui se perd dans le résultat de la commande ci-dessus et nous ne pouvons pas scroller dans l'invite de commande de la VM.  
Nous avons 2 solutions : 
- Suivre index par index le chemin dans la hiérarchie SNMP jusque sysDescr : 
<details>
<summary>Screenshot</summary> 
 
![image](https://user-images.githubusercontent.com/74317937/210011728-9aa6dbc8-0877-4a6a-a86c-923cb430b783.png)

</details>

- Cibler l'OID recherché grâce à la commande **snmptranslate** :  

`snmptranslate -On SNMPv2-MIB::sysDescr`  

<details>
<summary>Screenshot</summary>

>![image](https://user-images.githubusercontent.com/74317937/210011129-7732089d-199c-4114-83c4-f9fe8cd4d84b.png) 

</details> 

Nous obtenons l'OID voulu qu'on utilise avec la commande **snmpwalk** :  
  
`snmpwalk -v 2c -c public 10.0.0.201 .1.3.6.1.2.1.1.1` 

<details>
<summary>Screenshot</summary> 
 
>![image](https://user-images.githubusercontent.com/74317937/210010773-33b51187-8869-400f-8f4e-780612d00ef6.png)
>![image](https://user-images.githubusercontent.com/74317937/210012489-bdb92e1d-e5b8-4343-b9b5-e5d553a2d2e7.png)

</details>

## LibreNMS
LibreNMS est une solution open source de supervision d'infrastructure réseau basée sur PHP et qui utilise différents protocoles tels que SNMP, OSPF, ARP, LLDP...     
Le logiciel permet, entre autres : 
- la découverte automatique d'un réseau
- d'avoir un système d'alerte
- d'avoir une interface pour gérer les données
- de monitorer les périphériques
- de lancer des mises à jour
- ...  

L'installation se fera à l'aide de Docker et de Docker Compose.  

### Docker
Docker est un outil qui permet de fournir une application dans un conteneur léger, portable et exécutable sur n'importe quel environnement.  

#### Installation
- Mettez à jour les packages avec la commande suivante : `sudo apt update`  
- Installez les packages prérequis : `sudo apt install apt-transport-https ca-certificates curl software-properties-common`  
- Ajoutez la clé GPG de Docker : `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`  
(GPG est un système de clés publique/privée pour le cryptage et la signature des données)
- Ajoutez le dépôt Docker : `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`     
- Installez Docker via la commande : `sudo apt install docker-ce` 
- Pour vérifier qu'il est en cours d'exécution, tapez : `sudo systemctl status docker`  

### Docker Compose
Docker Compose est un outil qui permet de gérer des applications multi-containers sur base d'un fichier YAML regroupant les différentes définitions nécessaires à l'élaboration des environnements.  
 
#### Installation
- Téléchargez la version 1.26.0 (le fichier exécutable sera enregistré dans /usr/local/bin/docker-compose) :  
`sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`  
- Autorisez docker-compose avec la commande suivante : `sudo chmod +x /usr/local/bin/docker-compose`  
- Vérifiez l'installation en tapant : `docker-compose --version`  
>![image](https://user-images.githubusercontent.com/74317937/210272670-ea283165-fbd8-4033-9c1b-49ca868f6d52.png)  
 
### Installation de LibreNMS
- Créez un dossier librenms : `mkdir librenms`  
- Changez de répertoire de travail : `cd librenms`  
- Récupérer le docker librenms qui se trouve dans un fichier .zip : `sudo cdwget https://github.com/librenms/docker/archive/refs/heads/master.zip`  
- Dézippez-le à l'aide des 2 commandes suivantes :  
`sudo apt install unzip`  
`sudo unzip master.zip`  
- Changez à nouveau de répertoire de travail, là où se trouve docker-compose : `cd docker-master/examples/compose`
   - ⚠️ Pour une raison qui nous est inconnue (...3 jours 😒...), le fichier peut-être différent de celui attendu ⚠️ 
  
      <details>
      <summary>Screenshot</summary> 

      - Vérifiez le fichier docker-compose.yml avec la commande : `cat docker-compose.yml`   

      La première ligne devrait ressembler à ça : 
 
      >![image](https://user-images.githubusercontent.com/74317937/211158062-d84a0334-4d25-44d4-89ca-5c6ba35c0c0a.png)

      - Si ce n'est pas le cas, modifiez le fichier à l'aide de la commande `sudo nano docker-compose.yml`

   </details> 

- Définissez un nouveau mot de passe MySql dans .env : `sudo nano .env` 
 
<details>
<summary>Screenshot</summary> 

![image](https://user-images.githubusercontent.com/74317937/210274911-a7fad597-9eca-415a-a52e-fba4b7a37f23.png)

</details>

- Lancez docker-compose : `docker-compose up -d`  
 
### On peut désormais accéder à l'application

- Tapez l'adresse de votre machine Linux dans le navigateur avec le port 8000
 
<details>
<summary>Screenshot</summary> 

![image](https://user-images.githubusercontent.com/74317937/211158722-66fd51a8-288e-47c5-8a95-bed79920d413.png)

</details> 

- Créez-vous un compte

<details>
<summary>Screenshot</summary> 

![image](https://user-images.githubusercontent.com/74317937/211158589-c10dfa0a-06ad-4b0b-b823-5fd93a183953.png)
![image](https://user-images.githubusercontent.com/74317937/211158931-24d40f17-42c6-494b-9445-5fd9136a04e1.png)

 
</details>

### Pour ajouter un périphérique à gérer  

<details>
<summary>Screenshot</summary> 

- Cliquez sur l'onglet **Devices** et choisissez **Add Device**

![image](https://user-images.githubusercontent.com/74317937/211158947-3df99d0f-2897-47e7-9ff4-bf123906f467.png)

- Renseignez le nom ou l'adresse IP du device et cliquez sur **Add Device**

![image](https://user-images.githubusercontent.com/74317937/211159057-1d3fa893-6fe1-4d92-9a0f-90f1addc05ae.png)
![image](https://user-images.githubusercontent.com/74317937/211159070-39462802-54c5-4472-bc61-8beedf80456f.png)

- Cliquez sur l'onglet **Devices**->**All Devices**->**Network** pour vérifier que le périphérique a bien été ajouté  

![image](https://user-images.githubusercontent.com/74317937/211159433-ba968d8c-5c9d-4394-a06e-e134c18123cf.png)
![image](https://user-images.githubusercontent.com/74317937/211159567-e81f5bfc-bae3-4629-8a2e-9b2c1fc878c4.png)

- Cliquez sur **View Device** dans les actions à droite pour obtenir une vue d'ensemble du périphérique

![image](https://user-images.githubusercontent.com/74317937/211162109-87ae10a4-08e0-4299-a7f5-982acdd37eb6.png)

![image](https://user-images.githubusercontent.com/74317937/211161907-50f70ab0-d22c-423b-a9ca-900e3d12f0f9.png)

</details>





### Pour créer une alerte sur un périphérique géré  

<details>
<summary>Screenshot</summary> 

- Cliquez sur le dernier onglet **Alerts** et choisissez **Alert Rules**

![image](https://user-images.githubusercontent.com/74317937/211159913-3119b9f3-2b90-489f-a119-daec950d8991.png)

- Cliquez sur le gros bouton vert  

![image](https://user-images.githubusercontent.com/74317937/211159939-866553e1-1f5d-47f0-97e0-c71658a53a9e.png)

- Donnez un nom à votre alerte  

![image](https://user-images.githubusercontent.com/74317937/211160588-f94dc254-fd4f-4025-b128-97bd947cd017.png)

- Définissez sur quoi elle porte à l'aide de la liste déroulante. Ici, l'alerte doit se déclencher quand la mémoire vive->   

![image](https://user-images.githubusercontent.com/74317937/211160646-0f226021-490b-4718-a410-bd8acca9810a.png)

- dépasse 60%->   

![image](https://user-images.githubusercontent.com/74317937/211160799-7a2bb33d-74c0-4d7d-acca-7c761eb04eea.png)

- pendant au moins une minute->  

![image](https://user-images.githubusercontent.com/74317937/211160851-40f6b693-6d68-4bab-82eb-db7574bc3e3b.png)

- Cliquez sur **Save Rule**

![image](https://user-images.githubusercontent.com/74317937/211160971-fcfac9ce-cf7f-4016-8f74-9b5ca7d7a5a7.png)

- Dans **Alert Rules**; on peut retrouver la liste de toutes les alertes avec la possibilité de les éditer  

![image](https://user-images.githubusercontent.com/74317937/211161064-5391bfc9-c6fb-4b26-9481-8ec4650643a6.png)

![image](https://user-images.githubusercontent.com/74317937/211161082-271ba65b-2b59-4cbc-8454-8dc86923449c.png)

</details>

## Approfondissement
### OID et MIB
L'OID ou Object IDentifier est le numéro qui va permettre d'identifier l'objet géré. Cet identifiant unique qui reprend les caractéristiques spécifiques de l'objet est composé du MIB, de l'objet en question et de l'instance.  
On retrouve 2 types d'OID : 
- Scalaire : l'objet définit une seule instance. Ex: le nom du fournisseur
- Tabulaire : l'objet définit plusieurs instances liées et regroupées au sein du MIB.   
  
Une MIB ou Management Information Base est une base de données rattachée à chaque agent SNMP et qui reprend les paramètres de chaque objet sous sa supervision. Cette base de données représente l'ensemble des questions que le NMS (Network Management System) peut demander à l'agent. Ce sont des valeurs standards de statistiques et contrôle mais SNMP peut les compléter avec des valeurs spécifiques (MIB privées).
<details>
<summary>Screenshot</summary> 

![image](https://user-images.githubusercontent.com/74317937/210280584-ea51fa11-a655-41b0-9da6-a0d63e55b8df.png)  
source : https://www.pcwdld.com/what-is-snmp-and-tutorial#wbounce-modal

</details>

### Authentification et community
Une community est un nom contenu dans la requête SNMP qui peut être considéré comme mot de passe et qui assure la sécurité sous SNMPv1 et v2. Elle garantit ainsi l'accès aux données d'une interface gérée.
On distingue 3 types de community : 
- Read-only -> accès aux données read-only
- Read-write -> accès et modifications aux données 
- SNMP trap -> utilisé en cas de messages SNMP Traps  

L'authentification sous SNMP v1 et V2 se fait sur seule base de la community ce qui pose problème au niveau sécurité. Aucun chiffrement des données n'est mis en place et l'authentification équivaut à un simple mot de passe transmis en clair. De plus, la plupart des périphériques utilisent le community non sécurisé **public** par facilité.
Pour pallier ces lacunes, la version 3 a été développée.  


### Les apports de SNMPv3
L'atout de SNMPv3 par rapport aux précédentes versions réside dans l'aspect sécurité et la configuration à distance. La sécurité est désormais axée sur l'utilisateur et non plus sur la community. Elle comprend l'identification des parties et la confidentialité de l'échange.   
Elle se développe sur 2 concepts : 
- USM (User-based Security Model)
- VACM (View-based Access Control Model)

L'**USM** est en charge : 
- de l'authentification (au niveau de l'utilisateur) 
- du chiffrement (garantie de la confidentialité des paquets SNMP) 
- du timeStamp (garantie anti-rejeu)

Le VACM est en charge du contrôle d'accès à la MIB. Les droits d'accès en lecture et/ou en écriture peuvent être définis spécifiquement par groupe ou par utilisateur.  

Concrètement, il existent 3 niveaux d'authentification basés sur l'authentification de l'utilisateur et le cryptage des messages : 
- NoAuthNoPriv -> pas d'authentification ni de confidentialité
- AuthNoPriv -> authentification exigée mais aucun cryptage
- AuthPriv -> authentification exigée et cryptage  

La version 3 est la moins implémentée des 3 versions car la configuration et l'installation sont complexifiées par les exigences de ces 2 fonctionnalités supplémentaires. 
  
### SNMP Traps
Les traps SNMP sont les alertes qui nécessitent d'être reportées au NMS sans attendre une interrogation de celui-ci.  
Il y a 2 méthodes d'envoi des traps SNMP : 
1. Les traps SNMP ont un OID unique, ce qui permet au NMS de les distinguer et les agents stockent leur signification dans des traps MIBs prévues à cet effet.
2. Les données d'alerte sont déjà dans les traps SNMP qui ont alors le même OID et le NMS doit traiter les informations contenues à l'intérieur.  
Les traps SNMP sont essentiels pour surveiller le réseau et émettre des alertes en fonction d'évènements prédéfinis tels que la perte de paquets excessives, une latence exagérée, une panne, une PBR (Policy-Based Routing) déficiente ...  

Contrairement aux requêtes SNMP qui elles sont envoyées sur le port 161, les traps SNMP sont envoyés sur le port 162.

## Sources : 
- Wipipedia. (n.d.). *Simple Network Management Protocole*. Consulté le 29-12-2022, de https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol
- Dorigny M. (19-05-2015).**Installation de SNMP sous Linux**. It-Connect.fr. Consulté le 29-12-2022, de https://www.it-connect.fr/installation-de-snmp-sous-linux/#:~:text=SNMP%20est%20un%20protocole%20r%C3%A9seau,%2C%20CPU%2C%20Disque%2C%20etc.
- RDR-IT. (n.d.). *Ubuntu : installer et configurer  le service SNMP*. Consulté le 29-12-2022, de https://rdr-it.com/ubuntu-installer-configurer-service-snmp/#:~:text=Configuration%20du%20service%20SNMP%20sur,deux%20%C3%A9l%C3%A9ments%20dans%20la%20configuration.&text=Ajouter%20une%20communaut%C3%A9.
- Manageengine. (n.d.). *Principes de base du protocole SNMP*. Consulté le 29-12-2022, de https://www.manageengine.com/fr/network-monitoring/what-is-snmp.html
- Sidheeq S. (n.d.). *Gets Labs Done*. Consulté le 29-12-2022, de https://getlabsdone.com/how-to-install-and-configure-snmp-on-ubuntu/
- Die.net. (n.d.) *snmpwalk - Linux man page*. linux.die.net. Consulté le 29-12-2022, de https://linux.die.net/man/1/snmpwalk
- Temple C. (01-04-2013). *Faire des requêtes SNMP en ligne de commande sous Linux*. blog.cedrictemple.net. Consulté le 29-12-2022, de https://blog.cedrictemple.net/239-faire-des-requetes-snmp-en-ligne-de-commande-sous-linux/
- Linux-console.net. (n.d.). *LibreNMS - Un outil de surveillance du réseau complet pour Linux*. fr.linux-console.net. Consulté le 01-01-2023, de https://fr.linux-console.net/?p=333#gsc.tab=0
- Parker J. (19-07-2021). *What is SNMP? Basic Tutorial on NMS, MIBs, OIDs, Traps & Agents*. pcwdld.com. Consulté le 02-01-2023, de https://www.pcwdld.com/what-is-snmp-and-tutorial#wbounce-modal
- Hogan B. (29-09-2021). *How to install and use Docker on Ubuntu 20.04*. digitalocean.com. Consulté le 02-01-2023, de https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04
- Fagnere J. (1-12-2020). NbsSystem. (*Création de sa clé GPG et utilisation avec passwordstore/enigmail/gpg-agent*. nbs-system.com. Consulté le 02-01-2022, de https://www.nbs-system.com/publications/expertise/creation-de-sa-cle-gpg-et-utilisation-avec-passwordstore-enigmail-gpg-agent/#:~:text=La%20cl%C3%A9%20GPG%20est%20une,souvent%20leur%20propre%20keyring%20GPG.
- Tran T. and Heidi E. (16-07-2020). *Comment installer et utiliser Docker Compose sur Ubuntu 20.04*. digitalocean.com. Consulté le 02-01-2022, de https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04-fr
- Noction. (29-11-2021). *Les Traps SNMP expliqués: messages SNMP et paramètres des traps*. Consulté le 02-01-2023, de https://www.noction.com/blog/snmp-traps-expliques
- DNSstuff. (14-05-2020). *SNMP Community Strings Tutorial and Monitoring Tool*. Consulté le 02-01-2023, de https://www.dnsstuff.com/snmp-community-string#:~:text=Started%20SNMP%20Monitoring-,What%20Is%20an%20SNMP%20Community%20String%3F,delivered%20alongside%20a%20GET%20request.