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


















## Approfondissement
### OID et MIB

l'OID pour **sysDescr** est .1.3.6.1.2.1.1.1
![image](https://user-images.githubusercontent.com/74317937/209993068-815f6cd5-b6fd-4014-bd26-f4ae1ddd54de.png)

**The “SNMP community string” is like a user ID or password that allows access to a [router's](https://www.paessler.com/router_monitoring) or other device's statistics.

SNMP community strings are used only by devices which support the SNMPv1 and SNMPv2c protocol. SNMPv3 uses username/password authentication, along with an encryption key.

By convention, most SNMPv1-v2c equipment ships from the factory with a read-only community string set to “public”. It is standard practice for network managers to change all the community strings to customized values in the device setup.**

## Sources : 
- Wipipedia. (n.d.). *Simple Network Management Protocole*. Consulté le 29-12-2022, de https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol
- Dorigny M. (19-05-2015).**Installation de SNMP sous Linux**. It-Connect.fr. Consulté le 29-12-2022, de https://www.it-connect.fr/installation-de-snmp-sous-linux/#:~:text=SNMP%20est%20un%20protocole%20r%C3%A9seau,%2C%20CPU%2C%20Disque%2C%20etc.
- RDR-IT. (n.d.). *Ubuntu : installer et configurer  le service SNMP*. Consulté le 29-12-2022, de https://rdr-it.com/ubuntu-installer-configurer-service-snmp/#:~:text=Configuration%20du%20service%20SNMP%20sur,deux%20%C3%A9l%C3%A9ments%20dans%20la%20configuration.&text=Ajouter%20une%20communaut%C3%A9.
- Manageengine. (n.d.). *Principes de base du protocole SNMP*. Consulté le 29-12-2022, de https://www.manageengine.com/fr/network-monitoring/what-is-snmp.html
- Sidheeq S. (n.d.). *Gets Labs Done*. Consulté le 29-12-2022, de https://getlabsdone.com/how-to-install-and-configure-snmp-on-ubuntu/
- die.net. (n.d.) *snmpwalk - Linux man page*. linux.die.net. Consulté le 29-12-2022, de https://linux.die.net/man/1/snmpwalk
- Temple C. (01-04-2013). *Faire des requêtes SNMP en ligne de commande sous Linux*. blog.cedrictemple.net. Consulté le 29-12-2022, de https://blog.cedrictemple.net/239-faire-des-requetes-snmp-en-ligne-de-commande-sous-linux/
- Consulté le 01-01-2022, de https://fr.linux-console.net/?p=333#gsc.tab=0