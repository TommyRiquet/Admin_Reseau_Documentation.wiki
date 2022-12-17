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


$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

Foreach($Utilisateur in $CSVData){
    $UtilisateurUsername = $Utilisateur.Username
    $UtilisateurPrenom = $Utilisateur.Prenom
    $UtilisateurNom = $Utilisateur.Nom
    $UtilisateurPassWord = $Utilisateur.Password
}

# On vérifie l'existance d'un utilisateur 
if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurLogin})
{
   # Si l'utilisateur existe
   Write-Warning "L'identifiant $UtilisateurUsername existe déjà dans l'AD"
}
else
{
     # Si l'utilisateur n'existe pas
             New-ADUser -Name "$UtilisateurNom $UtilisateurPrenom" `
                    -DisplayName "$UtilisateurNom $UtilisateurPrenom" `
                    -GivenName $UtilisateurPrenom `
                    -Surname $UtilisateurNom `
                    -SamAccountName $UtilisateurLogin `
                    -UserPrincipalName "$UtilisateurLogin@it-connect.local" `
                    -EmailAddress $UtilisateurEmail `
                    -Title $UtilisateurFonction `
                    -Path "OU=utilisateurs,DC=L2-2,DC=lab" `
                    -AccountPassword(ConvertTo-SecureString $UtilisateurMotDePasse -AsPlainText -Force) `
                    -ChangePasswordAtLogon $true `
                    -Enabled $true

        Write-Output "Création de l'utilisateur : $UtilisateurUsername ($UtilisateurNom $UtilisateurPrenom)"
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

test

```

</details>

### Script 3 : Déblocage des comptes utilisateurs
Ce script est utilisé pour gérer le déblocage de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Chemin-vers-le-csv>.csv```

<details>
<summary>Script 3</summary>

```ps1

test

```

</details>

### Script 4 : Modification des infos de comptes utilisateurs
Ce script est utilisé pour gérer la modification de comptes utilisateurs dans un fichier CSV.  
Le fichier CSV est structuré de la manière suivante ; nom d'utilisateur, prénom, nom de famille et le mot de passe.  
Pour exécuter le script manuellement :  ``` powershell ./<Chemin-vers-le-script>.ps1 <Chemin-vers-le-csv>.csv```

<details>
<summary>Script 4</summary>

```ps1

test

```

</details>


## Automatisation
