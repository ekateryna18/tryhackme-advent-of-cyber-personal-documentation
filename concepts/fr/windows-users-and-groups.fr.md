# Utilisateurs et groupes Windows

## Les comptes

Un compte utilisateur est une identité sur le système. En interne, Windows ne s'appuie pas vraiment sur le nom : chaque compte a un **SID** (Security Identifier) unique. Les permissions et les logs sont liés au SID, le nom n'est que ce qui est affiché.

Deux types de comptes :

- **Comptes locaux** : stockés sur la machine elle-même, valables uniquement sur cette machine.
- **Comptes de domaine** : stockés dans Active Directory, utilisables sur n'importe quelle machine du domaine.

Windows a aussi des comptes locaux intégrés, par exemple **Administrateur** et **Invité** (Invité est désactivé par défaut).

## Les groupes

Plutôt que de donner des droits à chaque utilisateur un par un, Windows les donne à des **groupes**, et les utilisateurs héritent des droits des groupes dont ils sont membres. Quelques groupes locaux importants :

- **Administrateurs** : contrôle total de la machine
- **Utilisateurs** : droits standards, limités
- **Utilisateurs du Bureau à distance** : autorisés à se connecter en RDP

L'appartenance aux groupes est un enjeu de sécurité majeur. Ajouter un compte aux Administrateurs lui donne le contrôle total de la machine, c'est pourquoi ce changement est journalisé (événement 4732) et surveillé de près.

## Propriétés d'un compte à vérifier

Pour un compte, les propriétés utiles sont : activé ou désactivé, date du dernier changement de mot de passe, expiration ou non du mot de passe, et les groupes auxquels il appartient.

## Où regarder

- **Interface graphique :** `lusrmgr.msc` (Utilisateurs et groupes locaux), ou Gestion de l'ordinateur → Utilisateurs et groupes locaux
- **Ligne de commande :**

```powershell
net user                 # lister les utilisateurs locaux
net user <nom>           # détails d'un compte (groupes, dernière connexion, mot de passe)
net localgroup           # lister les groupes locaux
net localgroup Administrators   # membres d'un groupe

Get-LocalUser            # équivalent PowerShell
Get-LocalGroupMember Administrators
```

Sur un Windows en français, le groupe s'appelle `Administrateurs` dans les commandes `net`.

## Sources

- Microsoft Learn – Local accounts : https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts
- Microsoft Learn – Security identifiers : https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/security-identifiers
- Microsoft Learn – `net user` : https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc771865(v=ws.11)
- Microsoft Learn – `Get-LocalUser` : https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser
- Microsoft Learn – Event 4732 : https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4732
