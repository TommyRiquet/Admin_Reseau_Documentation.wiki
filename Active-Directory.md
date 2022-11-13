# Active Directory
## Introduction
Active Directory est une implémentation de services d'annuaire LDAP pour les systèmes d'exploitation Windows.

Active Directory a pour principal objectif d'offrir des services centralisés d'identification et d'authentification à un réseau d'ordinateurs. Il permet également l'assignation et l'application des stratégies et l'installation des mises à jour critiques par les administrateurs. 

Dans ce Labo, nous allons installer Windows Server pour ensuite y installer Active Directory.

## Préparation 
### Contexte
Veuillez à bien lire les Labos précédents pour bien comprendre le contexte de celui-ci : 
|#|Nom du Labo|Lien|
|---|---|---|
|1|Découverte ESXI|[Lien](https://github.com/TommyRiquet/Admin_Reseau_Documentation/wiki/D%C3%A9couverte-ESXi)|
|2|ESXI et vCenter|[Lien](https://github.com/TommyRiquet/Admin_Reseau_Documentation/wiki/ESXi-et-vCenter)|
|3|vCenter clusters et iSCSi|[Lien](https://github.com/TommyRiquet/Admin_Reseau_Documentation/wiki/vCenter-clusters-et-iSCSi)|

### Pré-requis
Tout d'abords, nous devons apporter quelques modifications à notre infrastructure avant de commencer ce labo.
- Modifier la machine virtuelle de notre ESX pour la connecter sur le port group nommé 'EsxStudents'
<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/71312500/201525894-e973b33a-d30d-4112-bbcd-8e9164a15623.png)

</details>

- Modifier le VLAN de notre ESX dans le 101
<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/71312500/201526002-8dab68fc-5dd1-4754-88b8-fa53d2fe86e9.png)

</details>


- 