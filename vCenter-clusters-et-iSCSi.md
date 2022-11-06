## Désactivation du HA et du DRS
Pour une question de performances, on commence par désactiver les 2 fonctionnalités.

## Création des LUN iSCSI  
Avant toute chose, il faut se connecter sur l'interface web du TrueNAS
``` 
https://truenas.ephec-ti.labo
```
[photo]  

Ensuite, il s'agit de créer son propre volume de 250GB.  
Pour ce faire, dans l'onglet 'Storage' et ensuite 'Pool', on choisit le pool 'SAN Students' et on y ajoute un Zvolume de 250GB que l'on nomme ...! (Cela revient à dire que l'on réserve un espace de stockage)   
[photo] 
 


## Configuration des hôtes

## Validation






## Concepts iSCSI  
Le protocole iSCSI (Internet Small Computer System Interface) 