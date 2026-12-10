# Jour 1 – Comptes Windows et journaux de sécurité

**Sujet :** utilisateurs et groupes Windows, Observateur d'événements, Event IDs de sécurité
**Outils :** Utilisateurs et groupes locaux, Observateur d'événements (Event Viewer)

## De quoi ça parlait

Prendre en main la gestion des comptes sous Windows (utilisateurs, groupes, propriétés des comptes) et voir comment l'activité des comptes apparaît dans le journal Sécurité. L'exercice était une petite investigation : il s'était passé quelque chose de suspect avec des comptes sur une machine, et il fallait retrouver qui était derrière uniquement à partir des logs.

## Ce que j'ai appris

- Consulter les utilisateurs, les groupes et les propriétés des comptes sur une machine Windows
- Naviguer dans l'Observateur d'événements et filtrer le journal Sécurité par Event ID
- Deux Event IDs essentiels pour enquêter sur des comptes :
  - **4720** – un compte utilisateur a été créé
  - **4624** – un compte s'est connecté avec succès
- Un événement seul raconte rarement toute l'histoire. L'intéressant, c'est de **corréler** les événements entre eux.

## Ma démarche

1. Lister les comptes et les groupes pour savoir à quoi ressemble la situation "normale" sur la machine.
2. Chercher ce qui sort de l'ordinaire : comptes créés récemment, activité à des heures inhabituelles.
3. Vérifier s'il y avait une raison légitime à chaque action (l'étape "alibi"). Tout ce qui est inhabituel n'est pas forcément malveillant.
4. Corréler les événements de création de compte (4720) avec les connexions réussies (4624), pour relier la création d'un compte à la personne connectée qui l'a effectuée.

La méthode complète est dans [methodology/investigating-suspicious-accounts.fr.md](../methodology/investigating-suspicious-accounts.fr.md).

## Point de vue SOC

- La création de compte est une technique de persistance connue (MITRE ATT&CK **T1136.001 – Create Account: Local Account**). Un attaquant crée un compte pour pouvoir revenir plus tard sans avoir besoin de malware.
- Chaque 4720 mérite un coup d'œil, surtout en dehors des heures de travail, ou quand le compte est créé par quelqu'un qui ne fait normalement pas d'administration.
- Bon réflexe après un 4720 : vérifier si le nouveau compte a été ajouté à un groupe privilégié (événement **4732**, par ex. Administrateurs locaux).
- Chaque événement contient un champ **Logon ID**. C'est lui qui permet de relier une action (comme la création d'un compte) à la session de connexion qui l'a effectuée.

## Notes liées

- [concepts/windows-users-and-groups.fr.md](../concepts/windows-users-and-groups.fr.md)
- [concepts/windows-event-logs.fr.md](../concepts/windows-event-logs.fr.md)
- [cheatsheets/windows-event-ids.fr.md](../cheatsheets/windows-event-ids.fr.md)
- [methodology/investigating-suspicious-accounts.fr.md](../methodology/investigating-suspicious-accounts.fr.md)
