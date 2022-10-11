# Documentation "Découverte ESXi"
### Qu'est-ce que ESXi?
ESXi est un hyperviseur de type 1 ou bare metal. Il est installé directement sur un serveur physique et travaille indépendamment du système d'exploitation. Un hyperviseur est une couche intermédiaire entre le hardware, couche physique, et une machine virtuelle. Le logiciel du superviseur gère à la fois les composants physiques et virtuels et permet à différentes machines de travailler sur le même système sans interférences entre elles.

## Infrastructure 

## Procédures

### Mise en place de ESXi
- Pour commencer, il faut se rendre sur le site web de VMWare pour télécharger l'[iso d'installation de VMware ESXi](https://customerconnect.vmware.com/en/evalcenter?p=free-esxi7):  
  
- Ensuite, lancer VMWare  
- Sélectionnez "Create a New Virtual Machine"  
- Sélectionnez l'image iso que vous venez de télécharger   
- Nommer votre machine virtuel   
- Choisissez une taille adéquate pour ESXi (recommandé 142GB)  
![image](https://user-images.githubusercontent.com/71312500/194524591-69dc8635-42d3-495e-b8f3-e8f41afb15cc.png)
- Cliquez sur "Finish"  
- La machine virtuel se lance et charge l'installateur de ESXi   
- Lorsque c'est terminé , ESXi va démarrer tous les services nécessaires à son exécution  
![image](https://user-images.githubusercontent.com/71312500/194524701-26129a57-639d-4615-92d6-94ac458eea5b.png)
- Il va vous demander de choisir un disque disponible pour l'installation et vous pouvez sélectionner le disque de 142GB que vous avez précédemment configurer  
![image](https://user-images.githubusercontent.com/71312500/194524722-c6c62ca9-5ce6-4564-8c1f-5e339d221c73.png)
- Vous pouvez alors sélectionner la disposition du clavier  
![image](https://user-images.githubusercontent.com/71312500/194524757-266b88f8-8b38-4c87-94a9-a15509be7139.png)
- Choisissez ensuite un mot de passe pour le root (! faire attention à la disposition clavier )  
![image](https://user-images.githubusercontent.com/71312500/194524792-24b47f29-76f1-4cfa-a71a-46a2aed01481.png)
- Confirmez l'installation   
![image](https://user-images.githubusercontent.com/71312500/194524827-123438b5-1154-468f-80b1-8f5fb158c5bf.png)  
![image](https://user-images.githubusercontent.com/71312500/194524857-ef311bba-1728-4dbf-9daa-3d81a9713d80.png)
- Redémarrez la VM  
- Lorsque celle-ci aura redémarré, cette page devrait s'afficher correctement. 
![image](https://user-images.githubusercontent.com/71312500/194524889-804bd7c6-231f-4688-84cd-e8e5732dbf0b.png)

### Mise en place des VMs

- Rendez-vous à l'adresse IP donnée par ESXi au point précédent  
![image](https://user-images.githubusercontent.com/71312500/194525304-419f47f2-1de1-41a4-af8e-c3882ec92056.png)

- Connectez-vous  
![image](https://user-images.githubusercontent.com/71312500/194525676-ca4738f1-69ae-4bc4-b88b-e18874906d0f.png)

- Aller dans l'onglet "Machines virtuelles" et sélectionner "Créer/Enregistrer une machine virtuelle" 
- Ajoutez lui un nom ,un OS et un disque de stockage
![image](https://user-images.githubusercontent.com/74317937/194635824-5b952a76-348a-4f77-88d3-5dcf9a12092a.png)

- Problème possible (et même plus que possible ❗ )
![image](https://user-images.githubusercontent.com/74317937/194636282-c9fbb840-d1a0-4df1-97f9-51d3fae2087c.png) 
- Si ce problème-là apparaît, il faut réinstaller l'hyperviseur.  
Au démarrage, il faut accéder aux boot options en pressant shift+o dans les 5 secondes. 

- Il faut alors éditer la ligne de commande :  
```
>runweasel cdromboot systemMediaSize=min
```
#### **Explication**
ESXi alloue par défaut 119.9GB à une partition nommée VMFSL, la commande ci-dessus forcera la taille au min=32GB.
* Sans systemMediaSize
![image](https://user-images.githubusercontent.com/74317937/194709212-6998035e-c983-4e5c-8e38-35ef89301348.png)
* Avec systemMediaSize 
![image](https://user-images.githubusercontent.com/74317937/194711119-9671b613-bb33-4806-9aea-fc82d3db9e5f.png)

Une fois le problème résolu, vous pouvez créer la seconde machine virtuelle 
![image](https://user-images.githubusercontent.com/74317937/194711900-7c1bfa7e-1c67-4561-95f9-58583931a9e4.png)

### Installation des VM

Lancez la machine choisie et procédez à l'installation de centos 7
N'oubliez pas d'établir la connexion dans la partie "réseau et nom d'hôte"
![image](https://user-images.githubusercontent.com/74317937/194844609-3ef3c9c6-8658-4676-8609-21ccb7f86567.png)

Une fois l'installation de centos effectuée, assurez-vous de bien indiquer un mot de passe pour l'administrateur ainsi que de créer un utilisateur 
![Capture d’écran 2022-10-10 123412](https://user-images.githubusercontent.com/71373028/194940021-c88ecbb5-6647-461a-b584-93b7f0e03da1.jpg)
![Capture d’écran 2022-10-10 123501](https://user-images.githubusercontent.com/71373028/194940101-d33e42fe-8709-4c52-b19f-5ae5356b6010.jpg)
![Capture d’écran 2022-10-10 123759](https://user-images.githubusercontent.com/71373028/194940114-cbcdf8b9-a467-452f-8f3e-c299ba1dbb86.jpg)

### Installation des packages appropriés
- Pour le client : 
  - Il faut installer un navigateur web pour tester la connection avec le serveur web =>
     `yum install lynx`
- Pour le serveur web : 
  - Il faut installer un serveur web pour heberger un site web => 
     `yum install httpd`  
  - Pour demarrer le service httpd => `systemctl start httpd`
 
 



### Adressage des adresses IP
Dans la console de chaque machine, tapez la commande `sudo nmtui`  
![image](https://user-images.githubusercontent.com/71312500/195029301-ff275e50-0d30-4e8d-935d-bf05b1594748.png)  

Selectionner <Modifier...>  
![image](https://user-images.githubusercontent.com/71312500/195029715-5de7e3a7-526b-4151-92a6-3ba4c5bad16a.png)

Modifier ensuite l'adresse ipv4 pour correspondre avec votre vlan  
![image](https://user-images.githubusercontent.com/71312500/195030258-cfb807d7-08eb-41de-8c41-7338ff71b00a.png)



### Configuration du Switch 
Rendez-vous dans l'onglet Mise en réseau des machines virtuelles et cliquez sur "Ajouter un groupe de ports"
![image](https://user-images.githubusercontent.com/74317937/194776288-0f857a84-4766-4a83-ae71-0f14eae6a44f.png)

Donnez-lui un nom et complétez son ID
![image](https://user-images.githubusercontent.com/74317937/194776273-71bab60e-aae7-4c42-b5b1-22c7c5dd038c.png)

Modifiez les paramètres des VM client et serveur web afin qu'elles soient dans leur groupes de ports respectifs
![image](https://user-images.githubusercontent.com/74317937/194776361-4facbc60-0853-4d76-a801-ff0adca25b90.png)
![image](https://user-images.githubusercontent.com/74317937/194776402-520ec4b4-5731-40f8-823d-eff0e148a245.png)

### Création d'une troisième VM et activation du routage
On procède comme pour les VM précédentes pour créer et installer la troisième VM qui fera office de routeur 
![image](https://user-images.githubusercontent.com/74317937/194926267-c13b9d8f-8665-4076-90c4-17351a5ebf26.png)
On ajoute deux adaptateurs réseau pour permettre au routeur de pouvoir communiquer entre les vlans
![image](https://user-images.githubusercontent.com/74317937/195035104-5f7c20cf-0e6e-4a23-b538-17c26a7d23d5.png)
![image](https://user-images.githubusercontent.com/74317937/195035273-a5be6161-f057-4a74-a08e-697630c9eac9.png)

Pour activer le routage IP sur centos 7, il faut : 
* Dans le fichier /etc/sysctl.conf, ajoutez la ligne ou modifiez-la si elle existe déjà `net.ipv4.ip_forward = 1`
* Lancez la commande `sysctl -p /etc/sysctl.conf`
* Redémarrez le service network `service network restart`


## Ressources  
- fichier ISO d’installation de vmware ESXi 
- fichier ISO d’installation de centos 7

## Bibliographie

"_VMWare ESXi_", wikipedia.org, https://en.wikipedia.org/wiki/VMware_ESXi   (consulté le 10/10/2022)  
       ** Résumé : Page Wikipedia décrivant ESXi  
       ** Avis sur la ressource : Très bonne source  

"_Ionos_", ionos.fr, https://www.ionos.fr/digitalguide/serveur/know-how/esxi/   (consulté le 10/10/2022)  
       ** Résumé : Page Web expliquant ce qu'est ESXi et comment il fonctionne  
       ** Avis sur la ressource : Très bien expliqué mais pas assez complet   

"_Changing the default size of the esc osdata volume_", williamlam.com, https://williamlam.com/2020/05/changing-the-default-size-of-the-esx-osdata-volume-in-esxi-7-0.html    (consulté le 10/10/2022)  
       ** Résumé : Page Web expliquant comment changer la taille par défaut de la partition de ESXi  
       ** Avis sur la ressource : Pas assez bien détaillé  

"_Boot option to configure the size of ESXi system partitions_", vmware.com, https://kb.vmware.com/s/article/81166#:~:text=The%20systemMediaSize%20boot%20option%20accepts,space%2C%20for%20multi%2Dterabyte%20servers   (consulté le 10/10/2022)  
       ** Résumé : Page Web expliquant comment changer la taille par défaut de la partition de ESXi    
       ** Avis sur la ressource : Bonne source en anglais  

"_Forcer la création d'une partition_", linuxtricks.fr, https://www.linuxtricks.fr/news/11-le-sac-de-chips/481-vmware-esxi-forcer-la-creation-d-une-partition-vmfs-l-plus-petite/   (consulté le 10/10/2022)  
       ** Résumé : Page Web expliquant comment forcer la création d'une partition vmfs plus petite   
       ** Avis sur la ressource : Source détaillé   

"_How to Install VMware ESXi with Smaller OS partition (VMFSL): systemMediaSize_", youtube.com, https://www.youtube.com/watch?v=qUgOwMheJcE    (consulté le 10/10/2022)  
       ** Résumé : Vidéo youtube expliquant la procédure d'installation de ESXi avec une plus petite partition     
       ** Avis sur la ressource : Assez bien expliqué et visuel car il montre toutes les étapes de la procédure  

