# Les territoires

Un **territoire** (ou *claim*) est une zone protégée autour de ta base. Il n'existe que dans le **monde Construction** (`world`).

La commande principale est `/territoire` (alias `/claim`, `/claims`, `/territoires`).

## Les règles de base

* Les territoires existent **uniquement dans le monde Construction**.
* Tu ne peux **pas** créer de territoire à moins de **190 blocs du spawn**.
* Hors de ton territoire, dans le monde Construction :
  * tu ne peux **pas casser** de blocs ;
  * tu ne peux **pas poser** de blocs ;
  * le **PvP est désactivé**.
* Ton premier chunk est **gratuit**.
* Chaque chunk suivant coûte **60 minutes + 10 minutes × (n − 1)**, où n est le numéro du chunk ajouté. Autrement dit : 60 min pour le 2e, 70 min pour le 3e, 80 min pour le 4e, etc.
* Le coût est payé en **Temps de vie**.
* Tu peux posséder jusqu'à **100 chunks**.
* Chaque nouveau chunk doit être **adjacent** à ton territoire existant.

Le nombre de territoires que tu peux posséder dépend de ton grade de survie : de 1 au départ jusqu'à 5 au grade Éternel. Voir [Les grades de survie](grades.md).

## Les flags de territoire

Chaque territoire possède des options (flags) que tu peux activer ou désactiver depuis le menu `/territoire` :

| Flag | Effet |
| --- | --- |
| **PvP** | Autoriser les combats entre joueurs dans le territoire |
| **Explosions** | Autoriser les TNT et explosions |
| **Apparition des monstres** | Autoriser les monstres à apparaître |
| **Feu** | Autoriser la propagation du feu |
| **Vol (Fly)** | Autoriser le vol dans le territoire |

## Les membres et les permissions

Tu peux ajouter des joueurs à ton territoire et leur donner des permissions (casser, poser, ouvrir les coffres, etc.) depuis le menu. Tu peux aussi retirer un membre à tout moment.

## Le vol dans son territoire

Avec le grade 18 (**Éternel**) ou la permission spéciale `territory.fly`, tu peux activer `/territoire fly` pour voler dans ton territoire.

## Le menu d'administration

Les administrateurs disposent d'un menu réservé (`territory.admin`) pour inspecter et gérer les territoires des joueurs.

## En résumé

1. Trouve un coin à plus de 190 blocs du spawn dans le monde Construction.
2. Crée ton premier chunk gratuit avec `/territoire`.
3. Agrandis ton territoire chunk par chunk avec de l'argent de temps.
4. Ajoute tes amis comme membres avec les bonnes permissions.
