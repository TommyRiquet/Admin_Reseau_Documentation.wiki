# Scripting Active Directory


## Scripting

### Script 1 : Création des comptes utilisateurs
Ce script est utilisé pour gérer la création de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur, prénom, nom de famille et le mot de passe.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Chemin-vers-le-csv>.csv```

<details>
<summary>Script 1</summary>

```ps1
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$CSVFile = "C:\Scripts\AD_USERS\Utilisateurs.csv"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

Foreach($Utilisateur in $CSVData){
    $UtilisateurUsername = $Utilisateur.Username
    $UtilisateurPrenom = $Utilisateur.Prenom
    $UtilisateurNom = $Utilisateur.Nom
    $UtilisateurPassword = $Utilisateur.Password

   # On vérifie l'existence d'un utilisateur 
   if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername})
   {
      # Si l'utilisateur existe
      Write-Warning "L'identifiant $UtilisateurUsername existe déjà dans l'AD"
   }
   else
   {
     # Si l'utilisateur n'existe pas
             New-ADUser -Name "$UtilisateurNom $UtilisateurPrenom" `
                    -DisplayName "$UtilisateurNom $UtilisateurPrenom" `
                    -DisplayName "$UtilisateurNom $UtilisateurPrenom" `
                    -GivenName $UtilisateurPrenom `
                    -Surname $UtilisateurNom `
                    -SamAccountName $UtilisateurUsername `
                    -Path "OU=utilisateurs,DC=L2-2,DC=lab" `
                    -AccountPassword(ConvertTo-SecureString $UtilisateurPassword -AsPlainText -Force) `
                    -ChangePasswordAtLogon $false `
                    -PasswordNeverExpires $true `
                    -Enabled $true

        Write-Output "Création de l'utilisateur : $UtilisateurUsername ($UtilisateurNom $UtilisateurPrenom)"
   }
}

```

</details>

### Script 2 : Désactivation des comptes utilisateurs
Ce script est utilisé pour gérer la désactivation de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Chemin-vers-le-csv>.csv```


<details>
<summary>Script 2</summary>

```ps1
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$CSVFile = "C:\Scripts\DISABLE_AD_USERS\Utilisateurs.csv"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

Foreach($Utilisateur in $CSVData){
    $UtilisateurUsername = $Utilisateur.Username

   # On vérifie l'existence d'un utilisateur 
   if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername} -SearchBase "OU=utilisateurs,DC=l2-2,DC=lab")
   {
       # Si l'utilisateur existe
       Disable-ADAccount $UtilisateurUsername
       Write-Output "L'utilisateur $UtilisateurUsername a été désactivé"
   }
   else
   {
        # Si l'utilisateur n'existe pas
        Write-Warning "L'utilisateur $UtilisateurUsername n'existe pas"
   }
}

```

</details>

### Script 3 : Déblocage d'un compte utilisateur
Ce script est utilisé pour gérer le déblocage de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Username-à-débloquer>```

<details>
<summary>Script 3</summary>

```ps1
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$UtilisateurUsername = $args[0] 

# On vérifie l'existence d'un utilisateur 
if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername} -SearchBase "OU=utilisateurs,DC=l2-2,DC=lab")
{
    # Si l'utilisateur existe
    Unlock-ADAccount $UtilisateurUsername
    Write-Output "L'utilisateur $UtilisateurUsername a été débloqué"
}
else
{
    # Si l'utilisateur n'existe pas
    Write-Warning "L'utilisateur $UtilisateurUsername n'existe pas"
}

```

</details>

### Script 4 : Modification des infos de comptes utilisateurs
Ce script est utilisé pour gérer la modification de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur, prénom, nom de famille et le mot de passe.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Chemin-vers-le-csv>.csv```

<details>
<summary>Script 4</summary>

```ps1
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$CSVFile = "C:\Scripts\MODIFY_AD_USERS\Utilisateurs.csv"

$users = Import-Csv -Path $CSVFile -Header "Username", "NewFirstName", "NewLastName", "NewUsername"

Foreach($user in $users) {
    $Username= $user.Username
    $NewFirstName= $user.NewFirstName
    $NewLastName= $user.NewLastName
    $NewUsername= $user.NewUsername

    if (Get-ADUser -Filter {SamAccountName -eq $Username}) {
        try {
            Set-ADUser -Identity (Get-ADUser -Filter {SamAccountName -eq $Username}) -GivenName $NewFirstName -Surname $NewLastName -SamAccountName $NewUsername
            Write-Host "$Username a bien ete modifie"
        }
        catch {
            Write-Host "Une erreur s'est produite lors de la modification de $Username"
        }
    }
    else {
        Write-Host "Il n'y a pas d'utilisateur $Username"
    }
}

```

</details>


## Automatisation

Le script 1 de création de nouveaux utilisateurs doit être automatisé pour se lancer toutes les heures. Il doit récupérer le fichier à un endroit défini et créer les utilisateurs qui s'y trouvent.

