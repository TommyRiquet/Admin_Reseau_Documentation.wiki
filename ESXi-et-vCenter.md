### Hiérarchie
### Datastore
### Consignes
Connectez-vous sur OpenVPN.  
Rendez-vous sur HTTPS://vcenter.ephec-ti.lab et connectez-vous-y.  
![image](https://user-images.githubusercontent.com/71312500/195136556-040665e1-3e32-4fa7-be8e-8054835ae7be.png)  
Création d'une nouvelle machine virtuelle et nommez-la.  
![image](https://user-images.githubusercontent.com/71312500/195136617-ad216dee-3d6e-4502-9e07-a2061ba198b9.png)
  
Sélectionnez la ressource unique
Sélectionnez un stockage  
![image](https://user-images.githubusercontent.com/71312500/195136665-7298dca7-f494-4dd1-ad71-8582e7f1dde4.png)
  
Sélectionnez un système d'exploitation, dans notre cas, VMware ESXi 7.0.  
![image](https://user-images.githubusercontent.com/71312500/195136722-b336d054-d803-46e2-a7c1-0eb600c76e00.png)
 
Sélectionnez ensuite le matériel à utiliser pour la machine virtuelle ainsi que l'image ISO correspondante, disponible dans le datastore vsanDatastore.  

Via la console de vcenter, modifiez les paramètres du système (IP, mask, dns, hostname).  
![image](https://user-images.githubusercontent.com/71312500/195136829-a4160936-c21c-41af-b462-d97c7000418e.png)

Créez un nouveau cluster dans le datacenter en ajoutant les fonctionnalités DRS et HA
![image](https://user-images.githubusercontent.com/71312500/195137090-16a33d62-a347-4688-9e27-e478a2eeae33.png)

Ajoutez-y les 2 ESX. 
![image](https://user-images.githubusercontent.com/71312500/195137023-fb1f71d7-c739-4411-ba1f-bcfcaa61b698.png)

Questions
1. Quelle est la différence entre le clone des machines et les templates dans vcenter?
Pourquoi les templates n'ont pas été utilisés dans ce cas?
2. Qu'est-ce que les fontionnalités DRS et HA que vous avez activé. Ces deux fonctions dépendent de vMotion, de quoi s'agit-il? 


