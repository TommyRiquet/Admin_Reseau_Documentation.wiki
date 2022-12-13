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
- Afin de bénéficier d'une interface graphique, on choisit la version standard avec l'option "Desktop Experience".
#### Quand le système est installé : 
- Installation des VMWare Tools

<details>
<summary>Screenshot</summary>

- Cliquez sur installation de VMWareTools
![image](https://user-images.githubusercontent.com/74317937/207304380-c1f05d69-754a-4ce0-841a-72ff3b213474.png)
- Allez dans le gestionnaire de fichier et cliquez
![image](https://user-images.githubusercontent.com/74317937/207304071-9ded471a-e111-4d01-bd0f-30964150a31d.png)
![image](https://user-images.githubusercontent.com/74317937/207304140-90cbf7f2-1a8f-4ac0-a9ee-b885d8989659.png)
- CLiquez sur suivant, suivant, installez
![image](https://user-images.githubusercontent.com/74317937/207304151-bae5715b-7d8f-4465-af5c-c1cc1753fea4.png)
- Cliquez sur terminer
![image](https://user-images.githubusercontent.com/74317937/207304667-d1af34db-c63d-4b16-a456-680a4a259381.png)
- Redémarrez
![image](https://user-images.githubusercontent.com/74317937/207304739-858a72d0-a89f-4281-95fe-906b5f9bbeea.png)


 

</details>

- Changer le nom du serveur -> DC-2.2

 <details>
<summary>Screenshot</summary>

![Capture d’écran_(1)](https://user-images.githubusercontent.com/74317937/205993677-a4453148-803c-4d89-afce-d90b4a480294.png)
![Capture d’écran_(2)](https://user-images.githubusercontent.com/74317937/205994447-f8806806-6e12-4167-ab65-6522299f7d64.png)

</details>

- Configuration du fuseau horaire

 <details>
<summary>Screenshot</summary>

![Capture d’écran_fuseau](https://user-images.githubusercontent.com/74317937/205996360-e673fb35-5204-478b-b150-bf401dba6f62.png)

</details>

- Configuration d'une adresse ip fixe. En effet, il est indispensable de donner une adresse statique au serveur avant de le convertir en contrôleur de domaine  

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/205996994-9cf1cac8-2abc-4a04-b66b-d068e394555f.png)
![Capture d’écran_ipv4](https://user-images.githubusercontent.com/74317937/205997876-9493b6b2-6f74-4f69-ac8f-30465e325112.png)

</details>

- Configuration des rôles et des features.  

<details>
<summary>Screenshot</summary>

![Capture d’écran_(3)](https://user-images.githubusercontent.com/74317937/206001952-7cfd7f1c-36d3-4d2a-a836-9c40f8d5e87f.png)
![Capture d’écran_(4)](https://user-images.githubusercontent.com/74317937/206011199-ebcd0006-439e-42b4-b288-966c274f6d80.png)
![Capture d’écran_5](https://user-images.githubusercontent.com/74317937/206007024-39d1e926-4543-4eb4-97f5-2bdc233dc40c.png)
- Le gestionnaire de serveurs permet de gérer plusieurs serveurs, il faut sélectionner le bon (ici, il ne devrait y en avoir qu'un)  

![Capture d’écran_6](https://user-images.githubusercontent.com/74317937/206011760-3ddebdfd-113c-44a8-a6af-e4d39dfb3aa6.png)
- Sélection des rôles DHCP, DNS, DFS Namespace et DFS Replication  

![Capture d’écran_7](https://user-images.githubusercontent.com/74317937/206013078-310e36c2-1c40-4bd5-9d9c-d497d0339db9.png)
![Capture d’écran_8](https://user-images.githubusercontent.com/74317937/206013217-839e2614-be01-4e6c-abec-f9623547e165.png)
![Capture d’écran_roles](https://user-images.githubusercontent.com/74317937/206013677-9b25d576-573a-476c-8c4a-a03429b91fdc.png)
![Capture d’écran 2022-11-29 140650](https://user-images.githubusercontent.com/74317937/206014095-401de144-bbd7-464f-abd1-571bbe47c738.png)
- Pour les fonctionnalités, on prend celles sélectionnées par défaut

![Capture d’écran 2022-11-29 140848](https://user-images.githubusercontent.com/74317937/206014702-b68b2c52-78db-4117-a501-76811f59e245.png)
- En ce qui concerne les onglets suivants, serveur DHCP, serveur DNS et AD DS, on clique sur suivant  

![Capture d’écran 2022-11-29 141021](https://user-images.githubusercontent.com/74317937/206016173-a9cc39c4-f22e-4368-b2b4-9ae184a9d7e4.png)
![Capture d’écran 2022-11-29 141059](https://user-images.githubusercontent.com/74317937/206016239-0e1a258f-9526-4e9c-8859-90f021eee032.png)
![Capture d’écran 2022-11-29 141128](https://user-images.githubusercontent.com/74317937/206016301-93f4172d-bdc1-43f6-b2b8-38dcf38404d4.png)
- Cliquez sur "Installer" dans l'onglet "Confirmation"  

![Capture d’écran 2022-11-29 141205](https://user-images.githubusercontent.com/74317937/206016666-d374a000-101f-45b1-a5f6-88a9f7006206.png)
- Fermez l'assistant

![Capture d’écran 2022-11-29 141726](https://user-images.githubusercontent.com/74317937/206017178-fade6d30-be36-4c32-8e08-a37a0432c963.png)

</details>

- Activation du rôle de contrôleur de Domaine

<details>
<summary>Screenshot</summary>

![Capture d’écran 2022-11-29 142817](https://user-images.githubusercontent.com/74317937/206018006-d353d7b8-c34c-4731-b7d9-82707e00cd50.png)
- Création d'un nouveau domaine dans une nouvelle forêt (Aucune forêt n'existe à ce stade).  
On précise le FQDN du nouveau domaine c'est-à-dire son nom DNS

![Capture d’écran 2022-11-29 143140](https://user-images.githubusercontent.com/74317937/206019329-69db472b-e43d-4de4-816e-10c0605eb394.png)

- Choix du niveau fonctionnel du serveur (question de compatibilité), spécification des fonctionnalités du contrôleur de domaine (en cas d'une nouvelle forêt, activation obligatoire du serveur DNS et du Catalogue Global CG) et choix d'un mot de passe pour l'Active Directory Restore Mode (restauration en cas de problème)

![Capture d’écran 2022-11-29 143310](https://user-images.githubusercontent.com/74317937/206023032-c13896bf-6b6b-4643-a28e-076a171173d2.png)

- Vérification de la configuration DNS. Un avertissement apparaît, c'est normal, cliquez sur suivant

![Capture d’écran 2022-11-29 143421](https://user-images.githubusercontent.com/74317937/206024165-0a362cbe-9125-44ae-afb2-fca6ec056436.png)

- Spécification du nom NetBIOS pour des raisons de compatibilité, il n'y a pas de raison de le changer

![Capture d’écran 2022-11-29 143503](https://user-images.githubusercontent.com/74317937/206024761-aca4a326-e0a1-407e-a87f-866cdf2559f4.png)
- Choix de l'emplacement des dossiers système utilisés par l'Active Directory, on laisse par défaut

![Capture d’écran 2022-11-29 143639](https://user-images.githubusercontent.com/74317937/206025539-c669fe4f-0f54-420a-9eb8-d6f9d1b8a123.png)
- Vérification des options et de la configuration, cliquez sur installer

![Capture d’écran 2022-11-29 143715](https://user-images.githubusercontent.com/74317937/206026576-c440a0c4-d46a-43ab-b30e-c587c0e639f4.png)
![Capture d’écran 2022-11-29 143802](https://user-images.githubusercontent.com/74317937/206026608-8fff500f-9bda-4e76-9baa-485d827ad048.png)
- Redémarrage du serveur

![Capture d’écran 2022-11-29 143950](https://user-images.githubusercontent.com/74317937/206026857-9f75dbbe-2b68-4aa7-802a-1f2954e2a8b8.png)

</details>

- Vérification de l'installation avec les commandes "dcdiag" et "dcdiag/test:DNS" dans l'invit de commandes

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/206028495-db971793-db90-49bb-bb0b-4159cf7af792.png)
![image](https://user-images.githubusercontent.com/74317937/206028557-13e102c6-1b89-41d3-a08b-174841c18719.png)

</details>


## 3. Gestion de l'AD avec la console ADUC
La console ADUC (Active Directory Users and Computers) permet la gestion des objets utilisateurs et ordinateurs, des groupes d'utilisateurs et ordinateurs et l'organisation en OU (Organizational Unit) des objets.  

- Gestion des objets de l'Active Directory depuis le menu Tools dans le Server Manager. 
Ouvrez la fenêtre "Active Directory Users and Computers"

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/206032546-72fa6be3-c7f1-461a-ae97-779f2f27b363.png)
![image](https://user-images.githubusercontent.com/74317937/206035435-90a860cb-222c-451d-a0dc-18175f58c009.png)

</details>

- Création des OU  
La structure des OU est à gauche (S) et leur contenu à droite (C).    
Les OU Users, Computers et Groups dans la structure à gauche sont créés par défaut. Recréez une OU à l'intérieur de chacune de ces OU.   
Pour créer une OU, sélectionnez l'OU par défaut et cliquez droit dans le contenu à droite 

<details>
<summary>Screenshot</summary>

![InkedOU](https://user-images.githubusercontent.com/74317937/206035951-14dc37af-c801-401d-83b8-6e0ef5e39299.jpg)
- Création d'une nouvelles OU Utilisateur  

![image](https://user-images.githubusercontent.com/74317937/206038768-a091a521-e6a3-4060-ba45-722c04b7255e.png)
- Création d'une nouvelle OU Groupes et une nouvelle OU Ordinateurs

![image](https://user-images.githubusercontent.com/74317937/206038343-2f41ede3-da78-408b-9fc4-32e7694f48a2.png)

</details>

- Création d'un nouvel utilisateur (appelons-le Kevin) dans l'OU Utilisateurs fraîchement créée

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/206925364-42f7ead9-230a-4106-88ea-37865ee49ba1.png)
![image](https://user-images.githubusercontent.com/74317937/206925590-7ee5c020-18db-4050-8d64-d144a0b463b2.png)

</details>

- Création d'un groupe "étudiants" dans l'OU Groupes 

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/206925620-faa96026-6dfd-4e3c-89ec-8b7a791f06f0.png)
![image](https://user-images.githubusercontent.com/74317937/206925656-087c9a5f-66e0-4e0c-a400-2254587de7b4.png)

</details>

- Ajout de l'utilisateur "Kevin" dans le groupe "étudiants"

<details>
<summary>Screenshot</summary>

- Double-cliquez sur "étudiants" et choisissez l'onglet "membres" dans les onglets 

![image](https://user-images.githubusercontent.com/74317937/206926187-bbe436a7-a438-4145-9b45-bb8593c76d3c.png)
- Cliquez sur ajouter pour ajouter un objet dans le groupe "étudiants"

![image](https://user-images.githubusercontent.com/74317937/206926210-f808bd73-fee9-4a6e-8985-f4deac5d96a5.png)
- Ajoutez l'objet Utilisateur "Kevin" et appliquez

![image](https://user-images.githubusercontent.com/74317937/206926299-cf3c8fd9-8cf1-4afc-8739-a8d054eb0e26.png)
![image](https://user-images.githubusercontent.com/74317937/206926302-023a415d-f423-4343-b3f2-eb13068518cd.png)

</details>

- Ajout d'un objet ordinateur dans l'Active Directory  
Pour ce faire, on ne passe pas par l'ADUC comme on a fait précédemment pour l'objet groupe "étudiant" ou l'objet utilisateur "Kevin"
- Création d'une VM comme vu précédemment [ici](https://github.com/TommyRiquet/Admin_Reseau_Documentation/wiki/D%C3%A9couverte-ESXi#mise-en-place-des-vms) qui sera notre poste client (VM Windows)
- 
<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/207135080-af9d9994-39fd-43a9-8f15-6c80ea2a8976.png)
![image](https://user-images.githubusercontent.com/74317937/207135322-59831a52-685c-4006-aeed-ab8d4b3b88f0.png)
![image](https://user-images.githubusercontent.com/74317937/207136296-7b73e1b5-d302-4ec0-a90b-ad11c9c3df6e.png)
![image](https://user-images.githubusercontent.com/74317937/207136390-18f4d834-0aeb-4259-bcd7-327f02c80913.png)
![image](https://user-images.githubusercontent.com/74317937/207139995-1b041b1f-6663-4faa-8a0f-f98e6826e898.png)

</details>


<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/207333557-14f7a555-b27d-4bd3-899b-58f695f7c342.png)
![image](https://user-images.githubusercontent.com/74317937/207333693-9b8e44c0-e9a1-44e6-a483-e11e4b1960bd.png)
![image](https://user-images.githubusercontent.com/74317937/207333731-0e0c014c-1550-415e-8835-700923486639.png)
![image](https://user-images.githubusercontent.com/74317937/207340567-88a68bc2-f44c-40df-bbd1-95cf00ca6438.png)
![image](https://user-images.githubusercontent.com/74317937/207340839-471714e9-ff8a-4c94-a42e-441e4e0e8df6.png)
![image](https://user-images.githubusercontent.com/74317937/207341132-68c359ab-ae7e-4a08-8f7d-5661f3b1d14a.png)



</details>






 