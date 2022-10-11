### Hiérarchie
### Datastore
### Consignes
Connectez-vous sur OpenVPN.  
Rendez-vous sur HTTPS://vcenter.ephec-ti.lab et connectez-vous-y.  
#screenT
Création d'une nouvelle machine virtuelle et nommez-la.  
Sélectionnez la ressource unique
Sélectionnez un stockage  
#screenT
Sélectionnez un système d'exploitation, dans notre cas, VMware ESXi 7.0.  
#screenT
Sélectionnez ensuite le matériel à utiliser pour la machine virtuelle ainsi que l'image ISO correspondante, disponible dans le datastore vsanDatastore.  

Via la console de vcenter, modifiez les paramètres du système (IP, mask, dns, hostname).  
#screenT
Créez un nouveau cluster dans le datacenter en ajoutant les fonctionnalités DRS et HA, ajoutez-y les 2 ESX. 

Questions
1. Quelle est la différence entre le clone des machines et les templates dans vcenter?
Pourquoi les templates n'ont pas été utilisés dans ce cas?
2. Qu'est-ce que les fontionnalités DRS et HA que vous avez activé. Ces deux fonctions dépendent de vMotion, de quoi s'agit-il? 


