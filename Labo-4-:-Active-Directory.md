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
#### Création d'une machine virtuelle, comme vu [ici](https://github.com/TommyRiquet/Admin_Reseau_Documentation/wiki/D%C3%A9couverte-ESXi#mise-en-place-des-vms) précédemment et qui aura le rôle du serveur Windows.  
- On lui attribue 2 coeurs, 2GO de RAM, 60GO de disque et on choisit l'ISO Windows disponible dans le datastore.  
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
Ouvrez la fenêtre **"Active Directory Users and Computers"**  

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/206032546-72fa6be3-c7f1-461a-ae97-779f2f27b363.png)
![image](https://user-images.githubusercontent.com/74317937/206035435-90a860cb-222c-451d-a0dc-18175f58c009.png)

</details>

- Création des **OU**  
La structure des OU est à gauche (S) et leur contenu à droite (C).    
Les OU Users, Computers et Groups dans la structure à gauche sont créés par défaut. Recréez une OU à l'intérieur de chacune de ces OU.   
Pour créer une OU, sélectionnez l'OU par défaut et cliquez droit dans le contenu à droite  

<details>
<summary>Screenshot</summary>

![InkedOU](https://user-images.githubusercontent.com/74317937/206035951-14dc37af-c801-401d-83b8-6e0ef5e39299.jpg)

- Création d'une nouvelle OU **Utilisateurs**  

![image](https://user-images.githubusercontent.com/74317937/206038768-a091a521-e6a3-4060-ba45-722c04b7255e.png)

- Création d'une nouvelle OU **Groupes** et une nouvelle OU **Ordinateurs**  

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

- Double-cliquez sur **"étudiants"** et choisissez l'onglet **"membres"** dans les onglets  

![image](https://user-images.githubusercontent.com/74317937/206926187-bbe436a7-a438-4145-9b45-bb8593c76d3c.png)

- Cliquez sur **ajouter** pour ajouter un objet dans le groupe "étudiants"  

![image](https://user-images.githubusercontent.com/74317937/206926210-f808bd73-fee9-4a6e-8985-f4deac5d96a5.png)

- Ajoutez l'objet Utilisateur "Kevin" et **appliquez**  

![image](https://user-images.githubusercontent.com/74317937/206926299-cf3c8fd9-8cf1-4afc-8739-a8d054eb0e26.png)
![image](https://user-images.githubusercontent.com/74317937/206926302-023a415d-f423-4343-b3f2-eb13068518cd.png)

</details>

## Ajout d'un objet ordinateur dans l'Active Directory  
Pour ce faire, on ne passe pas par l'ADUC comme fait précédemment pour l'objet groupe "étudiant" ou l'objet utilisateur "Kevin"
- Création d'une VM comme vu précédemment [ici](https://github.com/TommyRiquet/Admin_Reseau_Documentation/wiki/D%C3%A9couverte-ESXi#mise-en-place-des-vms) qui sera notre poste client (VM Windows)
- Pour joindre un ordinateur à un domaine, on retourne dans l'applet du server manager, là où l'on peut changer le nom de l'ordinateur.  
 
<details>
<summary>Screenshot</summary>

- On en profite pour configurer l'adressage du poste client dans le même subnet que l'AD et lui configurer le serveur AD comme serveur DNS en cliquant sur l'adresse de l'ethernet0  
- Cliquer sur **Local Server**  

![image](https://user-images.githubusercontent.com/74317937/207437561-cf75f6c7-46a4-457a-83cd-5f620261495a.png)

- Cliquez droit sur **ethernet0** et choisissez **Properties**  

![image](https://user-images.githubusercontent.com/74317937/207437993-09893c7f-8eb5-4172-8627-d0171f320dfd.png)

- Choisissez **Internet Protocol Version 4 (TCP/ipv4)**, cliquez sur **Properties** et complétez les champs comme indiqué  

![image](https://user-images.githubusercontent.com/74317937/207446176-d3bcf0fc-51d3-4479-ac3d-d108f03a1ae2.png)
![image](https://user-images.githubusercontent.com/74317937/207438781-50b45f3b-d201-45fd-ac29-f14706ade6aa.png)

- Revenez à la première fenêtre et cliquez sur **Computer Name**  

![image](https://user-images.githubusercontent.com/74317937/207443374-820c5f78-861b-4a3b-95c5-a4f2cf0f9008.png)

- Cliquez sur **Change...**  

![image](https://user-images.githubusercontent.com/74317937/207444561-67469a0d-5aa6-48e0-9a45-c4df374293ed.png)

- Et compléter le **Domain** avec le FQDN du domaine  

![image](https://user-images.githubusercontent.com/74317937/207444508-1ab93f3a-e692-49c3-844a-b253dc34405c.png)

- Complétez le nom et le mot de passe d'un utilisateur créé dans l'OU **utilisateurs** et considéré comme l'administrateur. Ce dernier est administrateur sur toutes les machines ajoutées au domaine  

![image](https://user-images.githubusercontent.com/74317937/207333731-0e0c014c-1550-415e-8835-700923486639.png)

- Cliquez **OK** sur le petit message de bienvenue  

![image](https://user-images.githubusercontent.com/74317937/207340567-88a68bc2-f44c-40df-bbd1-95cf00ca6438.png)

- Acceptez de redémarrer pour appliquer les changements et cliquez sur **Restart now**  

![image](https://user-images.githubusercontent.com/74317937/207340839-471714e9-ff8a-4c94-a42e-441e4e0e8df6.png)
![image](https://user-images.githubusercontent.com/74317937/207341132-68c359ab-ae7e-4a08-8f7d-5661f3b1d14a.png)

- Retournez dans la console ADUC de l'AD. L'objet ordinateur a été créé par défaut dans le conteneur **Computers** de l'AD, on va le déplacer dans l'OU **ordinateurs** créé plus tôt.  

![image](https://user-images.githubusercontent.com/74317937/207448315-70945b70-edff-4c3e-964d-b928d27fb8b5.png)

- Dans **Computers**, cliquer droit sur l'**ordinateur**  

![image](https://user-images.githubusercontent.com/74317937/207451413-b34df4de-382f-4169-b348-8de6435ab292.png)
![image](https://user-images.githubusercontent.com/74317937/207451524-9b9a41d2-0477-435a-b83c-bb6e6e130127.png)

- l'ordinateur a bien été déplacé dans l'OU **ordinateurs**

![image](https://user-images.githubusercontent.com/74317937/207451755-4fb88f16-1555-4ed8-b534-739207657cf7.png)

- ⚠️ le glisser-déposer dans l'OU n'est pas conseillé

![image](https://user-images.githubusercontent.com/74317937/207451320-f59abbca-c5bb-4ee8-b7b2-0733eaa24a99.png)

</details>

- On peut se connecter sur ce poste client avec l'administrateur renseigné plus haut

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/207460891-a853f6a8-6e80-40fa-b417-e472b2b30722.png)
![image](https://user-images.githubusercontent.com/74317937/207460838-67c49891-5c0f-4a7a-8609-635ffe3ddd88.png)

</details>

## Présentation de NTP
NTP pour Network Time Protocol, est un protocol qui permet de synchroniser l'horloge d'un ordinateur avec celle d'un serveur de référence en utilisant le Coordinated Universal Time fourni par des horloges de haute précision.  
Ce protocole est basé sur UDP et utilise le port 123, il améliore la coordination et l'efficacité des réseaux.  

Les GPO ou Group Policy Objects, permettent de gérer les stratégies de groupe ou GP, Group Policy, qui permettent, elles, la gestion des ordinateurs et des utilisateurs dans un Active Directory.  
Chaque GP possède un identifiant unique, le GUID (Globally Unique IDentifier) et contrôle certaines actions comme la désactivation de certains exécutables ou l'accès à certains dossiers ou encore restreindre certains risques potentiels.

### Création d'une GPO pour l'activation des paramètres NTP
La GPMC (Group Policy Management Console) donne la possibilité de gérer de manière centralisée et collective les objets en créant et éditant les GP

<details>
<summary>Screenshot</summary>

1. Dans le champ de recherche, tapez **gpmc.msc**

![image](https://user-images.githubusercontent.com/74317937/209480103-6e36d7a2-691c-4473-b6b6-d6acfcbfc285.png)  
2. Dans l'onglet **Gestion de stratégie de groupe, cliquez sur : **Forêt** => **Domaines** => le nom du domaine, ici **L2-2.lab**  
3. Cliquez droit sur **Default Domain Policy** et choisissez **Modifier**  

![image](https://user-images.githubusercontent.com/74317937/209480673-045dfdaa-05a2-41c7-9629-d7fcf1670c4a.png)  
4. Dans la **Configuration ordinateur**, cliquez sur **Stratégies** => **Modèles d'administration** => **Système**  

![image](https://user-images.githubusercontent.com/74317937/209480812-4ab2642c-6cb4-456a-a0c5-fa73422edf81.png)  
5. Tout en bas, cliquez sur **Services de temps Windows** et **Fournisseur de temps**

![image](https://user-images.githubusercontent.com/74317937/209480985-04e319db-942b-4556-a3df-6e4e888cfe99.png)  
6. Cliquer droit sur le paramètre à modifier

![image](https://user-images.githubusercontent.com/74317937/209481163-b660e7cf-8850-49c6-a08a-aaba00c4c050.png)  
7. Activez-le 

![image](https://user-images.githubusercontent.com/74317937/209481149-b8168a96-b529-46b5-a9e7-233b321f185b.png)  
Cliquez sur **Appliquer** et ensuite **OK**

![image](https://user-images.githubusercontent.com/74317937/209481207-cb378a86-75b9-40a5-8953-a6bb96de9dbd.png)  
8. Faites de même avec les 2 autres paramètres    
9. Les 3 paramètres NTP sont ainsi activés

![image](https://user-images.githubusercontent.com/74317937/209481250-861adf39-e8f0-474d-a224-fe9b494e527b.png)

</details>

### Création d'une GPO pour une politique de complexité des mots de passe

<details>
<summary>Screenshot</summary>

1. Reprenez les étapes 1 à 3 du point précédent  

2. Dans la configuration de l'ordinateur, cliquez sur **Stratégies** => **Paramètres Windows** => **Paramètres de sécurité**

![image](https://user-images.githubusercontent.com/74317937/209483538-e2890034-6a0a-42ad-9d4f-8cd26b43f212.png)

3. Cliquez sur **Stratégie des comptes* et **Stratégie des mots de passe**

![image](https://user-images.githubusercontent.com/74317937/209483554-14451916-1bed-4940-a239-120594f17c64.png)

4. Cliquez droit sur les stratégies à éditer pour définir d'autres paramètres dans les **Propriétés**

![image](https://user-images.githubusercontent.com/74317937/209483568-649a41a0-27d4-4f9b-a5e8-94c45eba99e6.png)

</details>


## RDP
Remote Desktop Protocol est un protocole déployé par Microsoft qui permet d'utiliser un ordinateur à distance. Par défaut, le serveur écoute sur le port TCP 3389.  
Cela se fait en 2 étapes : 
- Il faut configurer l'ordinateur que l'on souhaite connecter pour qu'il accepte les connexions à distance
- Il faut ensuite utiliser la fonction **Utiliser le bureau à distance** pour se connecter à l'ordinateur que l'on vient de configurer

<details>
<summary>Screenshot</summary>

1. Dans le gestionnaire de serveur, la fonction **Bureau à distance** est désactivée    
- CLiquez sur **désactivé** pour ouvrir la fenêtre   
 
![image](https://user-images.githubusercontent.com/74317937/209483817-f0c64b73-5e6d-4cb9-9852-a44a8e667653.png)
  
- Cliquez sur **Autorisez les connexions à distance à cet ordinateur**  

![image](https://user-images.githubusercontent.com/74317937/209483835-e68630d7-4f16-4a28-a21b-1eac37ba1e5f.png)
  
- Pour autoriser d'autres utilisateurs que l'admin à se connecter à distance, cliquez sur **Sélectionner d'autres utilisateurs**  

![image](https://user-images.githubusercontent.com/74317937/209484069-2cefc14f-4f13-4892-bc96-a6f5e360731f.png)
- Cliquez sur ajouter  

![image](https://user-images.githubusercontent.com/74317937/209484092-dd0b03f1-ae5e-4ddd-baea-b6808367161d.png)
- Entrez le nom de l'utilisateur que vous autorisez et cliquez sur **OK**  

![image](https://user-images.githubusercontent.com/74317937/209484129-38beb7b8-c8cc-43e8-9edf-699bcae1d005.png)
- L'utilisateur a été ajouté, cliquez sur **OK** 

![image](https://user-images.githubusercontent.com/74317937/209484337-7f64722d-ef96-4311-9da2-86e02c3758b4.png)
- La propriété **Bureau à distance** a bien été activée  

![image](https://user-images.githubusercontent.com/74317937/209484420-7a275c47-7a6b-4779-a7c1-65a4e71446e9.png)

2. Sur votre ordinateur, après avoir activé le vpn, tapez RDP dans la fenêtre de recherche en bas à gauche  

![image](https://user-images.githubusercontent.com/74317937/209485242-5dabc391-e3a3-4c50-8c64-0dafdf1cc7bf.png)
- Dans la fenêtre, indiquez le nom ou l'adresse IP de l'ordinateur que vous voulez joindre à distance et cliquez sur connexion  

![image](https://user-images.githubusercontent.com/74317937/209484491-6505b027-7898-4762-bacd-f3b652524f6c.png)
- Cliquez sur **Autres choix**  

![image](https://user-images.githubusercontent.com/74317937/209484526-ffc9eef2-509d-4fc8-b4fe-ff05b0fe666b.png)
- Choisissez **Utiliser un autre compte**  

![image](https://user-images.githubusercontent.com/74317937/209484535-03c17c7c-a94f-45fe-abd5-597a8117ca10.png)
- - Indiquez le nom d'un autre utilisateur spécifié avant et le mot de passe, cliquez sur **OK**  

![image](https://user-images.githubusercontent.com/74317937/209484858-6b5c7432-25d9-4b2e-8fa2-21bb3867d344.png)
- Acceptez le certificat  

![image](https://user-images.githubusercontent.com/74317937/209484863-90dfcdec-a13e-498a-bf73-ad067bf93892.png)
- Vous pouvez à présent vous connecter à distance

</details>



### Sources : 
- Wikipédia. (n.d.). *Network Time Protocol*. Consulté le 13-12-2022, de https://fr.wikipedia.org/wiki/Network_Time_Protocol
- Wikipedia. (n.d.). *Stratégie de groupe*. Consulté le 25-12-2022, de https://fr.wikipedia.org/wiki/Strat%C3%A9gie_de_groupe
- IT-connect. (25-12-2022). *Comment créer sa première GPO?** https://www.it-connect.fr/chapitres/comment-creer-sa-premiere-gpo/
- Wikipédia. (n.d.). *Remote Desktop Protocol*. Consulté le 25-12-2022, de https://fr.wikipedia.org/wiki/Remote_Desktop_Protocol
 

 