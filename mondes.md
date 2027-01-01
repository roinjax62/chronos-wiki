# Les mondes

Le serveur est découpé en plusieurs mondes. Tu les choisis avec `/monde`, ou directement dans le menu appelé **Sélecteur de Mondes**.

## Le monde Construction

C'est le monde principal : ta base, ton territoire, ta guilde.

* Casse et pose : **uniquement dans un territoire** (sauf pour le staff).
* PvP : **désactivé** hors territoire.
* Taille : illimitée.
* C'est aussi là que se trouvent le **spawn**, les **boutiques**, les **caisses** et le **Marché Noir**.
* Le monde s'appelle `world`.

## Le monde Ressource (Overworld)

Réservé au minage et au farm.

* Casse et pose : **libres**.
* PvP : **activé**.
* Limite : **10 000 × 10 000** blocs.
* Reset : régulier.
* Accès : `/monde ressource` (téléportation aléatoire dans un endroit sûr).
* Monde : `world_ressource`.

## Le Nether

Pour le quartz, la netherite et les forteresses.

* Casse et pose : libres.
* PvP : activé.
* Limite : **5 000 × 5 000** blocs.
* Reset : régulier.
* Accès : `/monde nether` — **grade 3 (Vagabond) requis**.
* Monde : `world_nether`.

## L'End

Pour les Élytras, les shulkers et l'XP.

* Casse et pose : libres.
* PvP : activé.
* Limite : **5 000 × 5 000** blocs.
* Reset : régulier.
* Accès : `/monde end` — **grade 8 (Clepsydre) requis**.
* Monde : `world_the_end`.

## La Warzone

L'arène PvP du serveur.

* Casse et pose : interdites (sauf staff).
* PvP : activé en permanence.
* Accès : `/warzone` — **grade 4 (Survivant) requis**.
* Le menu `/monde` affiche le nombre de joueurs présents en temps réel.

Voir la page [La Warzone](warzone.md).

## Le monde AFK (Stase)

Un sanctuaire vide où le temps s'arrête.

* Accès : `/afk` depuis le spawn.
* Le Temps de vie n'y baisse pas.
* Le monde `afk` est exclu du Battle Pass.

Voir [AFK, Stase et gel du temps](afk-stase.md).

## Les mondes d'événements

Ces mondes ne servent que pour des événements ponctuels :

| Monde | Usage |
| --- | --- |
| L'**Arène des Boss** (`AreneBoss`) | L'arène des combats de boss |
| Le **Château de l'End** (`EndQuestCastle`) | Un château dans le thème de l'End |
| La **Zone Noël** (`noel`) | Le village hivernal de l'événement de Noël 2026 |
| La **Faille du Temps** | L'arène du Gardien du Temps (Saison 2) |

## Bon à savoir

* Dans le monde Construction, un joueur sans permission spéciale ne peut pas casser ou poser un bloc hors d'un territoire, ni attaquer un autre joueur.
* Si tu entres dans le Nether, la Warzone ou l'End sans le grade requis, le serveur te téléporte au spawn du monde Construction avec un message d'explication.
* Les membres du staff et les joueurs avec la permission `ranks.bypass.worlds` ne sont pas concernés par ces restrictions.
