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

- Connectez vous  
![image](https://user-images.githubusercontent.com/71312500/194525676-ca4738f1-69ae-4bc4-b88b-e18874906d0f.png)

- Aller dans l'onglet "Machines virtuelles" et sélectionner "Créer/Enregistrer une machine virtuelle" 
- Ajoutez lui un nom ,un OS et un disque de stockage
![image](https://user-images.githubusercontent.com/74317937/194635824-5b952a76-348a-4f77-88d3-5dcf9a12092a.png)

![image](https://user-images.githubusercontent.com/74317937/194636282-c9fbb840-d1a0-4df1-97f9-51d3fae2087c.png) 
- Si ce problème-là apparaît, il faut éteindre l'hyperviseur. Quand on le rallume, il faut accéder aux boot options en pressant shift+o dans les 5 secondes. 
![image](https://user-images.githubusercontent.com/74317937/194709122-ab70efb7-5ec2-4794-a196-2d7ac1fdb8a7.png)
![image](https://user-images.githubusercontent.com/74317937/194709212-6998035e-c983-4e5c-8e38-35ef89301348.png)
![image](https://user-images.githubusercontent.com/74317937/194709505-42c9757c-71b7-49ac-bafa-291588e04286.png)
![image](https://user-images.githubusercontent.com/74317937/194711119-9671b613-bb33-4806-9aea-fc82d3db9e5f.png)



- Il faut alors éditer la ligne de commande :  
```
>systemMediaSize=min
```
En effet, ESXi alloue par défaut 119.9GB à une partition nommée VMFSL, la commande ci-dessus forcera la taille au min=32GB.

---------
 
- Faites de même pour la seconde machine virtuelle 
![image](https://user-images.githubusercontent.com/71312500/194527908-a140b6c4-7b43-4116-be7a-3759c5e763e9.png)

### Configuration du vswitch 

### Création d'une troisième VM 

### Testing 

## Ressources  
- fichier ISO d’installation de vmware ESXi 
- fichier ISO d’installation de centos 7

## Sources
- https://en.wikipedia.org/wiki/VMware_ESXi
- https://www.ionos.fr/digitalguide/serveur/know-how/esxi/
- https://williamlam.com/2020/05/changing-the-default-size-of-the-esx-osdata-volume-in-esxi-7-0.html
- https://kb.vmware.com/s/article/81166#:~:text=The%20systemMediaSize%20boot%20option%20accepts,space%2C%20for%20multi%2Dterabyte%20servers
- https://www.linuxtricks.fr/news/11-le-sac-de-chips/481-vmware-esxi-forcer-la-creation-d-une-partition-vmfs-l-plus-petite/
- https://www.youtube.com/watch?v=qUgOwMheJcE