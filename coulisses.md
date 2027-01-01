# Les coulisses techniques

Cette page s'adresse aux curieux qui veulent comprendre comment le serveur est construit. Elle ne contient aucun secret d'administration.

## Le serveur

* **Minecraft Java 1.21.4**, sur **Paper**.
* Serveur en mode hors ligne pour accepter les comptes crack et premium.
* Capacité : 120 joueurs.
* Distance de vue : 6 chunks ; distance de simulation : 4 chunks.
* Presque toute la logique de jeu (Temps de vie, grades, métiers, quêtes, guildes, territoires, événements, boss, caisses) est écrite en **Skript**, le système de scripts du serveur.

## Le site et le launcher

* Le site (https://chronosmc.alwaysdata.net/) tourne sur **Azuriom**, relié au serveur par **AzLink** (actualités, votes, boutique).
* Le serveur et le site partagent les mêmes comptes de jeu (pseudo).
* Le **launcher Chronos MC** (version 1.5.0) est une application de bureau. Il télécharge Minecraft 1.21.4, installe Java 21 si besoin, se connecte automatiquement à `chronosmc.ddns.net:25565` et affiche les actualités, le statut du serveur et un compteur de votes.
* Le launcher fonctionne avec un simple pseudo (pas de compte Microsoft).
* Une licence bêta liée à l'appareil protège le launcher pendant la phase de test.

## Les sauvegardes et variables

* Le **Temps de vie** est stocké par joueur et synchronisé avec le solde d'économie (1 minute = 1).
* Les **ChronoCoins** sont stockés séparément.
* Les données de métiers, quêtes, guildes, territoires, passifs et Battle Pass sont conservées par le serveur.
* Les identifiants de joueurs utilisent l'UUID hors-ligne calculé depuis le pseudo, pour que les comptes crack et premium fonctionnent de la même façon.

## Les événements automatiques

* **Boost quotidien des métiers** : rotation à 00h00.
* **Prix des quêtes** : réinitialisation à 00h00.
* **Classement du farm** : réinitialisation le dimanche à 00h00.
* **Classement Warzone** : réinitialisation le dimanche.
* **Panthéon des guildes** : réinitialisation le 1er du mois.
* **Marché Noir** : rotation le dimanche à 21h.
* **Tournoi de Pêche** : 10h, 13h, 16h, 19h, 22h.
* **Course au Farm** : 11h, 14h, 17h, 20h, 23h.
* **KOTH** : toutes les 2 heures, de 12h à 22h.
* **Faille du Temps** : vendredi, samedi et dimanche à 20h30.

## Remarque

Certains réglages peuvent changer avec les mises à jour. Ce wiki décrit le serveur au début de la Saison 2 (janvier 2027).
