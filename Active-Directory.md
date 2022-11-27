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

## 1. Pré-requis
Tout d'abord, nous devons apporter quelques modifications à notre infrastructure avant de commencer ce labo.
- Modifier la machine virtuelle de notre ESX pour la connecter sur le port group nommé 'EsxStudents'. Pour ce faire, allez dans la console de la VM via son interface dans vSphere
<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/204143205-84f0f7ad-c9cf-4d1c-926c-cb17c04c67cd.png)

</details>

- Modifier le VLAN de notre ESX en 101
<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/71312500/201526002-8dab68fc-5dd1-4754-88b8-fa53d2fe86e9.png)

</details>

- Ensuite, retournez sur la VM dans vCenter, cliquez sur Actions et modifiez les paramètres en déplaçant l'adaptateur réseau vers le port group EsxStudents (il se retrouve en mode trunk)

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/204143462-54902fdd-7a59-4122-9258-7f0b8f284403.png)
![image](https://user-images.githubusercontent.com/74317937/204143509-6084dc20-6d2b-4eaf-b8fb-10b1b8544541.png)

</details>

- Allez sur l'adresse IP de l'ESXi et dans "**mise en réseau**"

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/204148091-1f651ce9-3d99-4866-af20-7c8723bce536.png)

</details>

- Cliquer sur VM Network pour préciser le Vlan 103 et ensuite acceptez les 3 paramètres dans sécurité

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/204148451-2fa51ab1-b344-4671-956e-d225942de60e.png)

</details>

## 2. Installation d'un Domain Controller sur Windows Server
#### Création d'une machine virtuelle, commu vu [ici](https://github.com/TommyRiquet/Admin_Reseau_Documentation/wiki/D%C3%A9couverte-ESXi#mise-en-place-des-vms) précédemment et qui aura le rôle du serveur Windows. 
- On lui attribue 2 coeurs, 2GO de RAM, 60GO de disque et on choisit l'ISO disponible dans le datastore.
- Afin de bénéficier d'une interface graphique, on choisit la version standard avec l'option "Dekstop Experience".
#### Quand le système est installé : 
- Installation des VMWare Tools

<details>
<summary>Screenshot</summary>

image 

</details>

- Changer le nom du serveur -> DC-2.2

 <details>
<summary>Screenshot</summary>

image

</details>

- Configuration du fuseau horaire

 <details>
<summary>Screenshot</summary>

image

</details>

- Configuration d'une adresse statique selon le plan suivant : 

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/204148451-2fa51ab1-b344-4671-956e-d225942de60e.png)

</details>

- configuration des rôles et des features

 <details>
<summary>Screenshot</summary>

image

</details>










 