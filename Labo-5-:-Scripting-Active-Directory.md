# Scripting Active Directory


## Scripting

### Script 1 : Création des comptes utilisateurs
Ce script est utilisé pour gérer la création de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur, prénom, nom de famille et le mot de passe.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Chemin-vers-le-csv>.csv```

[Script 1](https://github.com/TommyRiquet/Admin_Reseau_Documentation/blob/main/addUsers.ps1)

### Script 2 : Désactivation des comptes utilisateurs
Ce script est utilisé pour gérer la désactivation de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Chemin-vers-le-csv>.csv```

[Script 2](https://github.com/TommyRiquet/Admin_Reseau_Documentation/blob/main/disableUsers.ps1)


### Script 3 : Déblocage d'un compte utilisateur
Ce script est utilisé pour gérer le déblocage de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Username-à-débloquer>```

[Script 3](https://github.com/TommyRiquet/Admin_Reseau_Documentation/blob/main/unlockUser.ps1)


### Script 4 : Modification des infos de comptes utilisateurs
Ce script est utilisé pour gérer la modification de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur, prénom, nom de famille et le mot de passe.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Chemin-vers-le-csv>.csv```

[Script 4](https://github.com/TommyRiquet/Admin_Reseau_Documentation/blob/main/editUsers.ps1)

## Automatisation

Le script 1 de création de nouveaux utilisateurs doit être automatisé pour se lancer toutes les heures. Il doit récupérer le fichier à un endroit défini et créer les utilisateurs qui s'y trouvent.

Cherchez le planificateur de tâches
![image](https://user-images.githubusercontent.com/74317937/211167858-42807702-829d-45fc-8df7-3ab6a05d32fb.png)
![image](https://user-images.githubusercontent.com/74317937/211168266-6e6f6882-0bb3-4afb-8c2c-6e0102aa6239.png)
![image](https://user-images.githubusercontent.com/74317937/211168494-d51d028f-b450-4828-8192-a0756eb58cf4.png)

![image](https://user-images.githubusercontent.com/74317937/211168488-1a5735e8-ce4c-4f3f-934e-f9809271a9ac.png)

![image](https://user-images.githubusercontent.com/74317937/211168476-02abb5fa-0698-45b8-9f9c-abb52243a962.png)

![image](https://user-images.githubusercontent.com/74317937/211168471-c520cbe6-9654-4b4b-b347-68b472007e04.png)

![image](https://user-images.githubusercontent.com/74317937/211168467-dc1067b4-83fc-416b-9301-467c0f2780c4.png)

![image](https://user-images.githubusercontent.com/74317937/211168463-eb8ba255-7633-4985-b2ec-c417054e2360.png)

![image](https://user-images.githubusercontent.com/74317937/211168504-c803ef37-fb54-4dd4-b038-cdcd380802cf.png)

![image](https://user-images.githubusercontent.com/74317937/211168523-1f6c44e3-c5f9-495c-b65f-2869d702d5c7.png)

![image](https://user-images.githubusercontent.com/74317937/211168600-fba8870a-ed8d-4d3b-8276-8e23889f18e9.png)










