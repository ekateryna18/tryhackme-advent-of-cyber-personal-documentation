# Enquêter sur une activité de compte suspecte sous Windows

Une méthode pour quand on soupçonne qu'un compte a été créé ou utilisé de façon malveillante. Basée sur ce que j'ai pratiqué le jour 1, avec les Event IDs tirés de la documentation Microsoft.

## Pourquoi c'est important

Créer un compte est une façon classique pour un attaquant de garder l'accès à une machine sans rien installer (MITRE ATT&CK **T1136.001 – Create Account: Local Account**). Se connecter avec un compte existant et légitime en est une autre (MITRE ATT&CK **T1078 – Valid Accounts**). Les deux se fondent dans l'activité normale, donc les logs sont souvent le seul moyen de les repérer.

## Étapes

### 1. Savoir à quoi ressemble la normale
Lister les utilisateurs et les groupes de la machine (`net user`, `net localgroup Administrators`). Noter qui sont les admins et quels comptes sont attendus.

### 2. Chercher les anomalies
Dans l'Observateur d'événements → Sécurité, filtrer sur les IDs utiles :
- **4720** : comptes créés
- **4732** : comptes ajoutés à un groupe local (surtout Administrateurs)
- **4624** : connexions réussies

Ce qui doit attirer l'attention :
- des comptes nouveaux ou que personne ne reconnaît
- de l'activité à des **heures inhabituelles** (nuit, week-end)
- un compte créé par quelqu'un qui ne fait habituellement pas d'administration
- un nouveau compte ajouté directement aux Administrateurs

### 3. Vérifier l'"alibi"
Inhabituel ne veut pas dire malveillant. Avant de conclure, vérifier s'il existe une explication légitime : un changement prévu, un admin qui travaille tard, une arrivée d'employé. Dans un vrai SOC, ça veut dire consulter les tickets ou demander à l'équipe. Cette étape évite les faux positifs.

### 4. Corréler les événements
Un événement montre *ce qui* s'est passé. En relier plusieurs montre *qui* l'a fait et *comment* :
- Dans un 4720, le **Subject** est le compte qui a créé le nouveau compte, et il porte un **Logon ID**.
- Retrouver le **4624** avec le même Logon ID : il indique quand et comment cette session a commencé (Logon Type, adresse source).
- Puis regarder ce qu'a fait le nouveau compte ensuite : s'est-il connecté (4624) ? A-t-il été ajouté à un groupe (4732) ?

On obtient ainsi une **chronologie** : connexion → création du compte → modification de groupe → utilisation du nouveau compte.

### 5. Conclure et rapporter
Résumer qui a fait quoi, quand, avec les preuves (Event IDs, horodatages, Logon IDs). Si c'est malveillant, les suites habituelles sont : désactiver le compte, enquêter sur la session qui l'a créé, et chercher d'autres mécanismes de persistance.

## Sources

- Microsoft Learn – Event 4720 : https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720
- Microsoft Learn – Event 4624 : https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624
- Microsoft Learn – Event 4732 : https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4732
- MITRE ATT&CK – T1136.001 Create Account: Local Account : https://attack.mitre.org/techniques/T1136/001/
- MITRE ATT&CK – T1078 Valid Accounts : https://attack.mitre.org/techniques/T1078/
