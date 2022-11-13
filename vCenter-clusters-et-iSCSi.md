## Désactivation du HA et du DRS
Pour une question de performances, on commence par désactiver les 2 fonctionnalités.

## Création des LUN iSCSI  
* Avant toute chose, il faut se connecter sur l'interface web du TrueNAS
``` 
https://truenas.ephec-ti.labo
```
[photo]  

* Ensuite, il s'agit de créer son propre volume de 250GB.  
Pour ce faire, dans l'onglet 'Storage' et ensuite 'Pool', on choisit le pool 'SAN Students' et on y ajoute un Zvolume de 250GB que l'on nomme dataStore-L2.2! (Cela revient à dire que l'on réserve un espace de stockage). Les autres paramètres sont laissés par défaut.     
![image](https://user-images.githubusercontent.com/74317937/201524045-81ba1e36-6dea-44c8-91ba-259b42ec61df.png)  

* Configuration des paramètres d'authentification CHAP
   - Cliquez sur Sharing->Block Shares (iSCSI) 
![image](https://user-images.githubusercontent.com/74317937/201524363-d2c39b38-5371-4b71-a1e0-0d192968382d.png)  
   - ->Authorized Access et complétez les différents champs comme indiqué sauf pour les champs Peer User
![image](https://user-images.githubusercontent.com/74317937/201524412-846606da-8782-4870-bfcd-1759e90ce8d8.png)
* Liez les paramètres d'authentification avec les objets communs aux autres groupes
   - Cliquez sur Sharing->Block Shares (iSCSI)->Targets et ADD  
      - Complétez le nom de la target 
      - Utilisez le Portal Group ID 1 
      - Utilisez l'Initiator Group ID 1
      - Utilisez CHAP comme méthode d'authentification  
![image](https://user-images.githubusercontent.com/74317937/201524871-114b6bc2-963e-460a-9675-319996eb74dc.png)
* Ajouter le volume à partager
  - Cliquez sur Sharing->Block Shares (iSCSI)->Extents et ADD
      - Complétez le nom de l'extent et Device comme Extent Type
      - Sélectionnez SAN Students/datastore-L2.2, précédemment créé et précisez 10000 sous LUN RPM
![image](https://user-images.githubusercontent.com/74317937/201525918-34e65ce6-e802-4c2d-897a-d7587267da4f.png)  
MANQUE PHOTO!!!

* Liez le volume au point d'entrée et aux paramètres d'authentification
   - Choisissez le target et le LUN ID (selon la convention précédemment utilisée, ici : 22)
   - Choisissez l'extend créé précédemment
![image](https://user-images.githubusercontent.com/74317937/201526978-bdf07506-51c0-4d8b-84e5-523db3f9abf5.png)

## Configuration des hôtes
Cette fois, il faut se connecter sur 
``` 
https://vcenter.ephec-ti.lab
```

## Validation






## Concepts iSCSI  
Le protocole iSCSI (Internet Small Computer System Interface) 