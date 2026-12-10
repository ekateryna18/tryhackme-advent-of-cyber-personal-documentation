# Event IDs de sécurité Windows

Ceux que j'ai rencontrés jusqu'ici, plus ceux qui y sont liés et qu'il vaut mieux connaître. Mis à jour au fur et à mesure.

## Connexions

| ID | Signification | Pourquoi c'est important |
| --- | --- | --- |
| **4624** | Un compte s'est connecté avec succès | Qui s'est connecté, quand, comment (Logon Type) et d'où. Journalisé sur la machine à laquelle on accède |
| 4625 | Échec de connexion d'un compte | Beaucoup à la suite = possible brute force ou devinette de mot de passe |

Codes d'erreur utiles du 4625 :

| Code | Signification |
| --- | --- |
| `0xC0000064` | Nom d'utilisateur inexistant (répété = possible énumération d'utilisateurs) |
| `0xC000006A` | Mauvais mot de passe (répété = possible devinette de mot de passe) |
| `0xC0000072` | Compte désactivé |
| `0xC0000234` | Compte verrouillé |

## Gestion des comptes

| ID | Signification |
| --- | --- |
| **4720** | Un compte utilisateur a été créé |
| 4722 | Un compte utilisateur a été activé |
| 4724 | Tentative de réinitialisation du mot de passe d'un compte |
| 4725 | Un compte utilisateur a été désactivé |
| 4726 | Un compte utilisateur a été supprimé |
| 4738 | Un compte utilisateur a été modifié |
| 4740 | Un compte utilisateur a été verrouillé |

## Appartenance aux groupes

| ID | Signification |
| --- | --- |
| 4732 | Un membre a été ajouté à un groupe **local** de sécurité (par ex. Administrateurs) |
| 4733 | Un membre a été retiré d'un groupe local de sécurité |
| 4728 | Un membre a été ajouté à un groupe **global** de sécurité (domaine) |

## Astuce de corrélation

Le **Logon ID** relie les événements d'une même session. Le Logon ID du Subject d'un 4720 peut être retrouvé dans le 4624 qui a ouvert cette session : on sait alors quelle connexion a créé le compte.

## Sources

- Microsoft Learn – Event 4624 : https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624
- Microsoft Learn – Event 4625 : https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625
- Microsoft Learn – Event 4720 : https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720
- Microsoft Learn – Audit User Account Management (liste complète) : https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-user-account-management
- Microsoft Learn – Audit Security Group Management : https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-security-group-management
