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

### Questions
**1. Quelle est la différence entre le clone des machines et les templates dans vcenter?
Pourquoi les templates n'ont pas été utilisés dans ce cas?** 
  
Un clone est une copie exacte qui va fonctionner indépendamment.  
Un template est une image d'une VM qui ne peut pas fonctionner indépendamment.
 
Les deux technologies sont assez similaires mais présentent des différences au niveau de la portée et de l'utilisation prévue.    
On va utiliser le clone pour différents types de tests, car elles n'influenceront pas la machine parente. Les templates, en leur attribuant les autorisations adéquates peuvent être déployées massivement en tant que nouvelles machines virtuelles utilisées dans les environnements de production. 
 
Nous n'avons pas utilisé des templates car nos VM doivent pouvoir fonctionner indépendamment de leur machine parente.

**2. Qu'est-ce que les fonctionnalités DRS et HA que vous avez activées. Ces deux fonctions dépendent de vMotion, de quoi s'agit-il?**  
 
vMotion permet de déplacer une VM en exécution sur une autre ressource au sein du même cluster.
  
On utilise vSphere HA avec DRS(Distributed Resource Scheduler) pour équilibrer la charge au niveau du cluster lors du basculement automatique d'une ou plusieurs VM. Sa priorité  est la disponibilité immédiate des VM quand celles-ci redémarrent après le basculement.  

### Sources
https://www.diskinternals.com/vmfs-recovery/vmware-template-vs-clone/
https://docs.vmware.com/en/VMware-vSphere/6.0/com.vmware.vsphere.hostclient.doc/GUID-F40130B0-0194-4A41-91FA-1A967721924B.html
https://docs.ovh.com/fr/private-cloud/vmware-vmotion-new/#:~:text=vMotion%20est%20une%20migration%20%C3%A0,au%20sein%20du%20m%C3%AAme%20Cluster.
https://docs.vmware.com/fr/VMware-vSphere/7.0/com.vmware.vsphere.avail.doc/GUID-1D8B1384-59A4-41E2-AF05-697FC06D9EF9.html#:~:text=L'utilisation%20de%20vSphere%20HA,virtuelles%20sur%20d'autres%20h%C3%B4tes.
https://docs.vmware.com/fr/VMware-vSphere/7.0/com.vmware.vsphere.avail.doc/GUID-33A65FF7-DA22-4DC5-8B18-5A7F97CCA536.html