# Le staff

L'équipe de Chronos MC modère le serveur, aide les joueurs et organise les événements.

## Les rôles

| Rôle | Rôle en jeu |
| --- | --- |
| **Fondateur** | RoinjaX62, créateur du serveur |
| **Administrateur** (`admin`, `respadmin`) | Gestion technique et administrative du serveur |
| **Responsable Staff** (`respstaff`) | Gestion de l'équipe et des sanctions |
| **Modérateur** (`moderateur`) | Sanctions, inspection des joueurs, vanish |
| **Helper** (`helper`) | Aide aux joueurs, premier niveau de modération |

Les grades du staff sont séparés des grades de survie : tu peux être Joueur avec un grade de survie élevé et être membre du staff, ou l'inverse.

## Le mode Staff (`/staff`)

Un membre du staff entre en service avec `/staff` :

* son **Temps de vie est gelé** pendant le service ;
* son inventaire est sauvegardé et remplacé par une barre d'outils de modération :
  * boussole : téléportation aléatoire ;
  * glace compactée : geler / dégeler un joueur ;
  * coffre : inspecter un joueur ;
  * étoile du Nether : menu staff ;
  * œil de l'End : mode spectateur ;
  * poudre lumineuse : vanish ;
  * lit rouge : quitter le service.
* Les modérateurs sont en **vanish** à la prise de service : ils sont invisibles pour les joueurs, mais visibles par le staff.

À la fin du service, `/staff` restaure l'inventaire, l'armure, la vie et la nourriture.

## Le panneau de modération (`/staffgui`)

Une fois en service, `/staffgui` ouvre le panneau :

* activer ou désactiver le vanish ;
* se téléporter sur un joueur au hasard ;
* se téléporter à un joueur précis ;
* consulter les tickets et signalements (`/report`) ;
* pour le Responsable Staff : tableau de bord et gestion de l'équipe ;
* quitter le mode staff.

## Les outils de modération

Sur un joueur ciblé, le staff peut :

* inspecter l'inventaire et le coffre de l'End ;
* geler ou dégeler le joueur ;
* se téléporter sur lui ;
* l'avertir (warn) ;
* le réduire au silence (mute) ;
* l'expulser (kick) ou le bannir ;
* consulter son historique de sanctions (Responsable Staff).

Un joueur gelé ne peut plus bouger et ne peut utiliser que les commandes de message privé (`/msg`, `/r`, `/helpop`, `/sc`).

## Les tickets et signalements

* `/report` en jeu signale un joueur à l'équipe.
* Les signalements arrivent dans le panneau `/staffgui`.

## Contacter le staff

* En jeu : `/helpop` ou `/report`.
* Sur le Discord : https://discord.gg/DHjVsZeRTb (ouvre un ticket auprès de l'équipe).
* Ne contacte pas un membre du staff en privé pour un problème que le règlement peut régler.

## Voir aussi

* [Règles et sécurité](regles-securite.md)
* [Questions fréquentes](faq.md)
