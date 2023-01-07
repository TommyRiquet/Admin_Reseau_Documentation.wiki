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

Le script 1 de création de nouveaux utilisateurs doit être automatisé pour se lancer toutes les heures. Il va récupérer le fichier à un endroit défini et créer les utilisateurs qui s'y trouvent.

<details>
<summary>screenshots</summary>

- Ouvrez le planificateur de tâches  

![image](https://user-images.githubusercontent.com/74317937/211167858-42807702-829d-45fc-8df7-3ab6a05d32fb.png)

- Dans l'onglet **Actions** à droite, choisissez **Créez une tâche**  

![image](https://user-images.githubusercontent.com/74317937/211168266-6e6f6882-0bb3-4afb-8c2c-6e0102aa6239.png) 

- Dans l'onglet **Général**, donnez un nom à votre tâche, éventuellement une description et cochez **Exécuter même si l'utilisateur n'est pas connecté**

![image](https://user-images.githubusercontent.com/74317937/211168488-1a5735e8-ce4c-4f3f-934e-f9809271a9ac.png)

- Dans l'onglet **Déclencheurs**, cliquez sur **Nouveau**  

![image](https://user-images.githubusercontent.com/74317937/211169319-a742a1c0-e2df-475d-aa12-fce0220116cd.png)

- Choisissez les paramètres qui caractériseront votre tâche  

![image](https://user-images.githubusercontent.com/74317937/211169384-a684e846-1857-45f7-84d2-d102de4e7be2.png)

- Et cliquez sur **OK**   

![image](https://user-images.githubusercontent.com/74317937/211168471-c520cbe6-9654-4b4b-b347-68b472007e04.png)

- Dans l'onglet **Nouvelle Action**, cliquez sur **Nouveau**  

![image](https://user-images.githubusercontent.com/74317937/211168467-dc1067b4-83fc-416b-9301-467c0f2780c4.png)

- Spécifiez l'action à exécuter   

![image](https://user-images.githubusercontent.com/74317937/211169619-163b5bcb-6dbd-4c2e-8d70-f62b751a2bf1.png)
 
- Précisez le chemin vers votre script.   
⚠️ Le chemin du programme doit être celui de powershell puisque le script est lancé à partir de là et dans **Ajouter des arguments**, complétez avec le chemin absolu du script en question ⚠️   
Cliquez sur **Ok**   

![image](https://user-images.githubusercontent.com/74317937/211170927-d22af5a1-2cc2-40a3-96c5-687396de384f.png)

- Dans l'onglet **Paramètres**, décochez **Arrêter la tâche si elle s'exécute plus : ** 

![image](https://user-images.githubusercontent.com/74317937/211170312-6aface00-c59f-4914-920b-4f401acf5a96.png)

- Si vous n'avez pas d'autres conditions ou paramètres à préciser qui pourraient influer sur le comportement de la tâche, cliquez sur **OK**

![image](https://user-images.githubusercontent.com/74317937/211170943-adb9eb4d-55d9-4803-996b-ff813feaee7b.png)

- Entrez votre identifiant d'administrateur et votre mot de passe

![image](https://user-images.githubusercontent.com/74317937/211168523-1f6c44e3-c5f9-495c-b65f-2869d702d5c7.png)

- Dans le résumé du Planificateur de tâches, on peut vérifier que la tâche est bien encodées et active  

![image](https://user-images.githubusercontent.com/74317937/211168600-fba8870a-ed8d-4d3b-8276-8e23889f18e9.png)

</details>








