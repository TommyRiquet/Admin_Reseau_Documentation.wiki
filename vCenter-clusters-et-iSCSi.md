## Désactivation du HA et du DRS
Pour une question de performances, on commence par désactiver les 2 fonctionnalités.

## Création des LUN iSCSI  
* Avant toute chose, il faut se connecter sur l'interface web du TrueNAS à l'aide du User et mot de passe communiqués en classe
``` 
https://truenas.ephec-ti.labo
```
![image](https://user-images.githubusercontent.com/74317937/201527548-86898cec-1496-4e9d-aebf-c3f7b7e131f5.png)  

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
![image](https://user-images.githubusercontent.com/74317937/201527386-977bc3f9-be60-4707-ab5b-076ad7ec67f5.png)

* Liez le volume au point d'entrée et aux paramètres d'authentification
   - Cliquez sur Sharing->Block Shares (iSCSI)->Associated Targets
      - Choisissez le target et le LUN ID (selon la convention précédemment utilisée, ici : 22)
      - Choisissez l'extend créé précédemment
![image](https://user-images.githubusercontent.com/74317937/201526978-bdf07506-51c0-4d8b-84e5-523db3f9abf5.png)

## Configuration des hôtes
Cette fois, il faut se connecter sur l'interface web du vcenter avec le login/motdepasse du VPN
``` 
https://vcenter.ephec-ti.lab
```
![image](https://user-images.githubusercontent.com/74317937/201527588-0d16a57d-ca70-4607-ab2b-58a841d80c08.png)  
- Pour chacun des hôtes, il faut monter le LUN créé à l'étape précédente
   - Cliquez sur Configure->Storage->Storage Adapter et 'Add Software Adapter' pour ajouter un nouvel adaptateur iSCSI
![image](https://user-images.githubusercontent.com/74317937/201528268-d6e6f206-082f-4480-ad9a-94a896391b4e.png)
![image](https://user-images.githubusercontent.com/74317937/201528309-3004dd3f-7da6-4db9-a582-0d8d3845d685.png)

   - Configuration du nouvel adaptateur : 
      - Dans l'onglet **Properties**, on édite l'authentification. Cela nous permet de configurer le user/pwd créé avec Unidirectional CHAP
![image](https://user-images.githubusercontent.com/74317937/201528325-f7ecb0d6-1958-4e3c-8be9-756b302eb545.png)

      - Dans l'onglet **Dynamic Discovery**, on clique sur Add Send Target Server pour ajouter le serveur TrueNAS avec son FQDN 'truenas.san.ephec-ti.labo. Le port est le 3260.
![image](https://user-images.githubusercontent.com/74317937/201528795-0873b1ae-530f-4e5b-983b-2b4c7b2e4498.png)
⚠️ **REMARQUE** : Les disques n'ont pas été repris dans l'onglet **Device** après la procédure **Dynamic Dicovery**. Nous sommes donc passé par la méthode **Static Discovery**
![image](https://user-images.githubusercontent.com/74317937/201534445-fb70f77a-4bb0-4a80-85e3-ad4d1932943f.png)
![image](https://user-images.githubusercontent.com/74317937/201534453-5d0c864f-5919-46c6-a776-c1194ec1e155.png)
On remarque que maintenant, le disque est repris dans l'onglet **Device**
![image](https://user-images.githubusercontent.com/74317937/201534771-315cebed-01b9-400e-8e49-6ebb59e90650.png)

- Pour le premier hôte, on crée un nouveau datastore (la configuration iSCSI du 2ème hôte l'ajoutera automatiquement par détection de l'association LUN/Datastore)
   - On sélectionne Actions->Storage->New Datastore
![image](https://user-images.githubusercontent.com/74317937/201533721-b93013d2-e005-45f1-a8c7-3f2c528079cd.png)

      - Sélectionnez le Type VMFS
![image](https://user-images.githubusercontent.com/74317937/201533769-6c9dbc61-76e6-4eff-8db7-98a679f6b931.png)

      - Sélectionnez le disque, attention au LUN ID
![image](https://user-images.githubusercontent.com/74317937/201533844-9188410f-26de-43d4-a807-554bc0b82ea2.png)

- Pour chaque hôte, on configure le vMotion
   - Menu : Configure->Networking VMkernel adapters et ajoutez la fonction vMotion pour le bon adaptateur
![image](https://user-images.githubusercontent.com/74317937/201534000-7ac1079c-5ec6-498f-a550-a137be0e5765.png)
![image](https://user-images.githubusercontent.com/74317937/201534005-1fe2aff2-02b2-4f1c-8981-68f08952a857.png)

## Validation

Pour valider l'infrastructure : 
- Création d'une VM sur un des hôtes, voir premier labo
![image](https://user-images.githubusercontent.com/74317937/201535008-53ed7a38-e13d-4806-aa81-dfdd47f993df.png)
![image](https://user-images.githubusercontent.com/74317937/201535021-6b7165e3-9860-439f-91e2-6c1edb1b25ae.png)
![image](https://user-images.githubusercontent.com/74317937/201535273-a1f1ac9f-be44-4317-af63-fd6c8c2da454.png)
![image](https://user-images.githubusercontent.com/74317937/201535288-236ce826-6d6b-49c8-927e-e5e851528ab8.png)
![image](https://user-images.githubusercontent.com/74317937/201535371-b71d3356-7aca-48c5-9193-b8ac3b9ba754.png)
![image](https://user-images.githubusercontent.com/74317937/201535405-16136086-a6a6-4c14-ad3d-8fdf864737a0.png)
![image](https://user-images.githubusercontent.com/74317937/201535438-08eadc45-7fa7-4cd2-9086-6b7090a58502.png)
![image](https://user-images.githubusercontent.com/74317937/201535592-cfbfec98-5b76-4e94-a9e2-7a67b0144d9e.png)
![image](https://user-images.githubusercontent.com/74317937/201535618-8284ab5d-40a2-4b7a-be01-6e05e4ee4f2b.png)
- Installation d'un Centos8








## Concepts iSCSI  
Le protocole iSCSI (Internet Small Computer System Interface) 