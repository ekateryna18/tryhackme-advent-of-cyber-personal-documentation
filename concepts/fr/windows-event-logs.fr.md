# Les journaux d'événements Windows

## Ce que c'est

Windows enregistre ce qui se passe sur le système sous forme d'**événements**. Chaque événement a un **Event ID** (un numéro qui correspond au type d'événement), un horodatage, la machine concernée et des détails sur qui a fait quoi.

Les principaux journaux, dans *Journaux Windows* de l'Observateur d'événements :

- **Sécurité** : connexions, modifications de comptes, utilisation de privilèges. C'est le plus important pour une investigation.
- **Système** : événements des composants et services Windows.
- **Application** : événements des applications installées.

Ce qui apparaît dans le journal Sécurité dépend de la **stratégie d'audit**. Par exemple, la création de compte n'est journalisée que si "Audit User Account Management" est activé.

## L'Observateur d'événements

- Ouverture : `eventvwr.msc`
- Journaux Windows → Sécurité
- **Filtrer le journal actuel…** → saisir un ou plusieurs Event IDs (par ex. `4720,4624`) pour ne garder que l'essentiel
- Chaque événement a un onglet *Général* (texte lisible) et un onglet *Détails* (XML, avec les noms exacts des champs)

## Les champs utiles pour une investigation

- **Subject (Sujet)** : le compte qui a *effectué* l'action
- **New Account / Target / New Logon** : le compte *visé* par l'action, ou la session créée
- **Logon ID** : l'identifiant d'une session de connexion. Le même Logon ID apparaît dans tous les événements générés par cette session, c'est donc la clé pour relier les événements entre eux. Par exemple, le Logon ID du Subject dans un 4720 (compte créé) peut être retrouvé dans un 4624 (connexion) pour identifier la session qui a créé le compte.
- **Logon Type** (dans 4624/4625) : *comment* la connexion a eu lieu. Par exemple, 2 = devant la machine, 3 = via le réseau, 10 = Bureau à distance.

## Types de connexion (4624 / 4625)

| Type | Nom | Signification |
| --- | --- | --- |
| 2 | Interactive | Connexion directement sur la machine |
| 3 | Network | Accès depuis le réseau (par ex. un dossier partagé) |
| 4 | Batch | Tâche planifiée |
| 5 | Service | Démarrée par un service |
| 7 | Unlock | Déverrouillage du poste |
| 10 | RemoteInteractive | Bureau à distance (RDP) |
| 11 | CachedInteractive | Connexion avec des identifiants en cache (contrôleur de domaine non contacté) |

## Sources

- Microsoft Learn – Event 4624 : https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624
- Microsoft Learn – Event 4720 : https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720
- Microsoft Learn – Audit User Account Management : https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-user-account-management
