## Désactivation du HA et du DRS
Pour une question de performances, on commence par désactiver les 2 fonctionnalités.
   <details>
   <summary>Screenshot</summary>

   ![image](https://user-images.githubusercontent.com/74317937/201784409-e82cab9c-6373-486f-87ed-06fff08b3536.png)

   </details>


## Création des LUN iSCSI  
1. Avant toute chose, il faut se connecter sur l'interface web du TrueNAS à l'aide du User et mot de passe communiqués en classe
``` 
https://truenas.ephec-ti.labo
```
![image](https://user-images.githubusercontent.com/74317937/201527548-86898cec-1496-4e9d-aebf-c3f7b7e131f5.png)  

2. Ensuite, il s'agit de créer son propre volume de 250GB.  
Pour ce faire, dans l'onglet 'Storage' et ensuite 'Pool', on choisit le pool 'SAN Students' et on y ajoute un Zvolume de 250GB que l'on nomme dataStore-L2.2! (Cela revient à dire que l'on réserve un espace de stockage). Les autres paramètres sont laissés par défaut.
   <details>
   <summary>Screenshot</summary> 
    
   ![image](https://user-images.githubusercontent.com/74317937/201524045-81ba1e36-6dea-44c8-91ba-259b42ec61df.png) 
 
   </details>

1. Configuration des paramètres d'authentification CHAP
   - Cliquez sur Sharing->Block Shares (iSCSI) 
      <details>

      <summary>Screenshot</summary>

      ![image](https://user-images.githubusercontent.com/74317937/201524363-d2c39b38-5371-4b71-a1e0-0d192968382d.png)
  
      </details>

   - ->Authorized Access et complétez les différents champs comme indiqué sauf pour les champs Peer User
      <details>
      <summary>Screenshot</summary>

      ![image](https://user-images.githubusercontent.com/74317937/201524412-846606da-8782-4870-bfcd-1759e90ce8d8.png)

      </details>

1. Liez les paramètres d'authentification avec les objets communs aux autres groupes
   - Cliquez sur Sharing->Block Shares (iSCSI)->Targets et ADD  
      - Complétez le nom de la target 
      - Utilisez le Portal Group ID 1 
      - Utilisez l'Initiator Group ID 1
      - Utilisez CHAP comme méthode d'authentification 
      <details>
      <summary>Screenshot</summary> 

      ![image](https://user-images.githubusercontent.com/74317937/201524871-114b6bc2-963e-460a-9675-319996eb74dc.png)

      </details>

1. Ajouter le volume à partager
     - Cliquez sur Sharing->Block Shares (iSCSI)->Extents et ADD
         - Complétez le nom de l'extent et Device comme Extent Type
         - Sélectionnez SAN Students/datastore-L2.2, précédemment créé et précisez 10000 sous LUN RPM 
         <details>
         <summary>Screenshot</summary>

         ![image](https://user-images.githubusercontent.com/74317937/201527386-977bc3f9-be60-4707-ab5b-076ad7ec67f5.png)

         </details>

1. Liez le volume au point d'entrée et aux paramètres d'authentification
   - Cliquez sur Sharing->Block Shares (iSCSI)->Associated Targets
      - Choisissez le target et le LUN ID (selon la convention précédemment utilisée, ici : 22)
      - Choisissez l'extend créé précédemment
      <details>
      <summary>Screenshot</summary>

      ![image](https://user-images.githubusercontent.com/74317937/201526978-bdf07506-51c0-4d8b-84e5-523db3f9abf5.png)

      </details>

## Configuration des hôtes
Cette fois, il faut se connecter sur l'interface web du vcenter avec le login/motdepasse du VPN
``` 
https://vcenter.ephec-ti.lab
```
![image](https://user-images.githubusercontent.com/74317937/201527588-0d16a57d-ca70-4607-ab2b-58a841d80c08.png) 
 
1. Pour chacun des hôtes, il faut monter le LUN créé à l'étape précédente
   - Cliquez sur Configure->Storage->Storage Adapter et 'Add Software Adapter' pour ajouter un nouvel adaptateur iSCSI
   <details>
   <summary>Screenshots</summary>

   ![image](https://user-images.githubusercontent.com/74317937/201528268-d6e6f206-082f-4480-ad9a-94a896391b4e.png)
   ![image](https://user-images.githubusercontent.com/74317937/201528309-3004dd3f-7da6-4db9-a582-0d8d3845d685.png)

   </details>

   - Configuration du nouvel adaptateur : 
      - Dans l'onglet **Properties**, on édite l'authentification. Cela nous permet de configurer le user/pwd créé avec Unidirectional CHAP
      <details>
      <summary>Screenshot</summary>

      ![image](https://user-images.githubusercontent.com/74317937/201528325-f7ecb0d6-1958-4e3c-8be9-756b302eb545.png)

      </details>

      - Dans l'onglet **Dynamic Discovery**, on clique sur Add Send Target Server pour ajouter le serveur TrueNAS avec son FQDN **truenas.san.ephec-ti.labo**, son port est le 3260.
      <details>
      <summary>Screenshot</summary>

      ![image](https://user-images.githubusercontent.com/74317937/201528795-0873b1ae-530f-4e5b-983b-2b4c7b2e4498.png)

      </details>

   ⚠️ **REMARQUE** ⚠️  Les disques n'ont pas été repris dans l'onglet **Device** après la procédure **Dynamic Dicovery**. Nous sommes donc passés par 
   la méthode **Static Discovery**
      <details>
      <summary>Screenshots</summary>

      ![image](https://user-images.githubusercontent.com/74317937/201534445-fb70f77a-4bb0-4a80-85e3-ad4d1932943f.png)
      ![image](https://user-images.githubusercontent.com/74317937/201534453-5d0c864f-5919-46c6-a776-c1194ec1e155.png)

      </details>

      On remarque que maintenant, le disque est repris dans l'onglet **Device**
      <details>
      <summary>Screenshot</summary>

      ![image](https://user-images.githubusercontent.com/74317937/201534771-315cebed-01b9-400e-8e49-6ebb59e90650.png)

      </details>

1. Pour le premier hôte, on crée un nouveau datastore (la configuration iSCSI du 2ème hôte l'ajoutera automatiquement par détection de l'association LUN/Datastore)
   - On sélectionne Actions->Storage->New Datastore
   <details>
   <summary>Screenshot</summary>

   ![image](https://user-images.githubusercontent.com/74317937/201533721-b93013d2-e005-45f1-a8c7-3f2c528079cd.png)

   </details>

      - Sélectionnez le Type VMFS
      <details>
      <summary>Screenshot</summary>

      ![image](https://user-images.githubusercontent.com/74317937/201533769-6c9dbc61-76e6-4eff-8db7-98a679f6b931.png)

      </details>

      - Sélectionnez le disque, attention au LUN ID
      <details>
      <summary>Screenshot</summary>

      ![image](https://user-images.githubusercontent.com/74317937/201533844-9188410f-26de-43d4-a807-554bc0b82ea2.png)

      </details>

1. Pour chaque hôte, on configure le vMotion
   - Allez dans Menu : Configure->Networking VMkernel adapters et ajoutez la fonction vMotion pour le bon adaptateur
   <details>
   <summary>Screenshots</summary>

   ![image](https://user-images.githubusercontent.com/74317937/201534000-7ac1079c-5ec6-498f-a550-a137be0e5765.png)
   ![image](https://user-images.githubusercontent.com/74317937/201534005-1fe2aff2-02b2-4f1c-8981-68f08952a857.png)

   </details>

## Validation

Pour valider l'infrastructure : 
- Création d'une VM sur un des hôtes et Installation de Centos8, voir le premier [labo](https://github.com/TommyRiquet/Admin_Reseau_Documentation/wiki/D%C3%A9couverte-ESXi)

Quand la machine est installée, on peut alors la migrer vers le deuxième hôte. 
- Pour ce faire, il suffit de faire clic droit->Migrate
   <details>
   <summary>Screenshot</summary>

   ![image](https://user-images.githubusercontent.com/74317937/201541312-2e6d89c0-8998-44b5-925c-fa63be8b3952.png)

   </details>

- Choisissez **Modifier uniquement la ressource de calcul**
   <details>
   <summary>Screenshot</summary>

   ![image](https://user-images.githubusercontent.com/74317937/201541403-4d3eb782-504f-4745-8c7a-6a7a17c2d261.png)

   </details>

- Choisissez l'hôte vers lequel on veut migrer
   <details>
   <summary>Screenshot</summary>

   ![image](https://user-images.githubusercontent.com/74317937/201541465-817f6d57-8f74-4796-9c55-1c83ef2cd68a.png)

   </details>

- On laisse les autres options par défaut
   <details>
   <summary>Screenshots</summary>

   ![image](https://user-images.githubusercontent.com/74317937/201541490-713c2287-0b93-40c5-92be-ce0af57ce94c.png)
   ![image](https://user-images.githubusercontent.com/74317937/201541503-f0d0de5a-c312-4b3e-9715-1c4e9aac134e.png)
   ![image](https://user-images.githubusercontent.com/74317937/201541517-ab31d458-e913-4947-8287-c3c7df0ca7fa.png)

   </details>

### **Avant la migration**
La VM est sur l'hôte avec l'adresse 10.128.2.130
<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/201541689-81249da7-4e8b-4c11-abb6-a3f755e552fe.png)

</details>

### **Après la migration**
La VM s'est bien déplacée sur l'autre hôte avec l'adresse 10.128.2.131
<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/74317937/201541591-808ec312-e85c-488c-b054-96a0b2c87a50.png)

</details>


## Synthèse des concepts iSCSI
**iSCSI** (pour Internet Small Computer System Interface) est un protocole qui fonctionne au niveau de la couche de transport. 
Cette technologie SAN (Storage Area Network) permet de faire la liaison entre plusieurs serveurs qui utilisent les mêmes ressources de stockage. Le stockage est alors dit partagé entre les différents clients et serveurs distants tout en donnant l'illusion d'être stocké localement.   
**iSCSI** fonctionne au-dessus de TCP et décrit comment doivent être transportés les paquets SCSI. Les commandes SCSI sont encapsulées et envoyées par paquets sur le réseau. De l'autre côté, iSCSI sépare les paquets et récupère les commandes SCSI qui sont vues par le système d'exploitation comme provenant d'un périphérique local.  
Le client, appelé l'**initiator** est responsable de l'initialisation et de la réception des commandes. Les périphériques de stockage de l'autre côté de la connexion sont appelés les **targets**. Pour accéder aux targets, l'hôte utilise les **initiators** qui vont transporter les requêtes et les réponses SCSI entre l'hôte et le target.  
L'**initiator** et le **target** représentent des noeuds iSCSI qui possèdent un ou plusieurs ports. Ces ports sont les endpoints d'une session iSCSI. On peut les identifier par : 
* une adresse IP 
* un nom unique international iSCSI (format IQN)
* ou un alias

Au niveau sécurité, on peut utiliser des ACL pour limiter l'accès aux ressources de stockage. Le protocole **CHAP** (Challenge Handshake Authentication Protocol) participe aussi à la sécurité des interfaces iSCSI et au chiffrement des données échangées.    
On utilise le stockage **iSCSI** pour ses performances et son coût moindre. Il simplifie également le stockage en réseau. En effet, il suffit de connaître le protocole TCP/IP pour l'installation et la gestion. De plus, TCP/IP étant une technologie non propriétaire et largement utilisée, les périphériques de marques différentes peuvent facilement fonctionner ensemble.


## Bibliographie : 
"_ISCSI_", wikipedia.org, https://fr.wikipedia.org/wiki/ISCSI#:~:text=iSCSI%20est%20une%20abr%C3%A9viation%20de,installations%20de%20stockage%20de%20donn%C3%A9es (consulté le 12/11/2022)  
** Résumé: Page Wikipédia décrivant ISCSI  
** Avis sur la ressource : Net et concis

"_iSCSI (Internet Small Computer System Interface)_", techtarget.com, https://www.techtarget.com/searchstorage/definition/iSCSI (consulté le 12/11/2022)  
** Résumé : Résumé des concepts iSCSI  
** Avis sur la ressource : Bien résumé, peut-être un peu trop

"_Optimisez le trafic d'interface SCSI d'Internet
(iSCSI) sur un commutateur_", cisco.com, https://www.cisco.com/c/fr_ca/support/docs/smb/switches/cisco-350-series-managed-switches/smb5353-optimize-internet-small-computer-system-interface-iscsi-traf.pdf (consulté le 14/11/2022)  
** Résumé : Configuration sur un commutateur  
** Avis sur la ressource : Aspect pratique d'une configuration iSCSI

"_Qu'est-ce que l'iSCSI et comment mettre en place un SAN iSCSI ?_", community.fs.com, https://community.fs.com/fr/blog/iscsi-storage-basics-plan-iscsi-san.html (consulté le 13/11/2022)  
** Résumé : Explication du concept et de la mise en place    
** Avis sur la ressource : Clair mais très résumé

"_Réseau de stockage SAN_", wikipédia.org, https://fr.wikipedia.org/wiki/R%C3%A9seau_de_stockage_SAN (consulté le 13/11/2022)  
** Résumé : Page Wikipédia sur le réseau de stockage    
** Avis sur la ressource : bon rappel sur SAN

"_Guide de configuration iSCSI SAN_", vmware.com, https://www.vmware.com/files/fr/pdf/support/VMware-iSCSI-SAN-Configuration-Guide-PG-FR.pdf (consulté le 14/11/2022)  
** Résumé : Guide configuration iSCSI  
** Avis sur la ressource : Guide très complet mais un peu trop pour ce qui est demandé
