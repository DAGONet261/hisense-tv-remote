# Nouveautés de VIDAA - Hisense

Une section par version, la plus récente en haut. Le titre de section doit être exactement le numéro de version (`## 1.0.0.2`) : son contenu est repris tel quel en tête de la Release GitHub (« Nouveautés »), avant le détail des changements techniques.

## 1.0.0.4

- Correction : fermer la fenêtre « Partager » pendant une lecture pouvait provoquer une erreur (signalée dans le journal des erreurs).
- L'application passe à **.NET 10** (le support de .NET 8 a pris fin en novembre 2026) : correctifs de sécurité de Microsoft assurés jusqu'en 2028. Rien à installer en plus : .NET est inclus dans l'installeur.
- Bibliothèques mises à jour, dont celle qui dialogue avec la TV (MQTTnet 5).

## 1.0.0.3

- **Envoyer un lien YouTube** (nouveau) : bouton **YouTube** ou **Ctrl + Y**, collez le lien d'une vidéo (youtube.com, youtu.be, Shorts…) : YouTube s'ouvre sur la TV et la lit, comme le bouton « caster » du téléphone. Possibilité d'ajouter des vidéos à la file. Le lien copié dans le presse-papiers est proposé d'office.
- Le projet est désormais **public et libre** (licence MIT) : le fichier de licence est installé avec l'application.
- **Pare-feu** : l'installeur propose d'autoriser le partage vers la TV (case cochée par défaut), y compris pour une installation « pour moi seul », vérifie que c'est fait et signale un réseau classé « Public ». L'application détecte aussi le réseau « Public » et ouvre les paramètres réseau en un clic.
- Mention « projet indépendant, non affilié à Hisense » dans l'installeur et dans « TV et réglages », avec le numéro de version.
- Installation sur ses propres postes : le certificat client VIDAA peut être intégré à un installeur personnel (jamais aux installeurs publics) et s'installe tout seul au premier lancement.

## 1.0.0.2

### Partager vers la TV (nouveau)

Bouton **Partager** (ou **Ctrl + P**), ou glissez des fichiers sur la télécommande : vos photos, vidéos et musiques du PC s'affichent sur la TV.

- **Photos** : suivante / précédente avec les flèches, **diaporama** (3 à 60 s par photo). Les photos de téléphone sont redressées automatiquement ; les **HEIC** (iPhone…) sont converties à la volée.
- **Vidéos et musique** : lecture, pause, stop, **−30 / −10 / +10 / +30 s**, et une **barre de progression** comme sur YouTube : cliquez ou faites glisser pour aller à un moment précis ; la partie déjà chargée par la TV s'affiche en gris clair. Le fichier suivant de la liste s'enchaîne à la fin.
- **Lecture fluide des MP4** : les vidéos sont réorganisées à la volée pour la TV (sans copie ni perte de qualité) — fini les saccades et les micro-chargements.
- **Vidéos TS et AVI** : préparées automatiquement pour la TV dès leur ajout à la liste (sans perte de qualité de l'image), avec leur état affiché (« Préparation 45 % », « Prête pour la TV »).
- Les fichiers **MKV** ne sont pas pris en charge : utilisez une vidéo MP4 ou TS.
- **Pare-feu Windows** : l'installeur autorise le partage sur le réseau privé ; sinon, l'application le détecte et propose de l'autoriser en un clic.

### Installation et mises à jour

- Chaque version est désormais compilée, testée et publiée automatiquement sur GitHub, avec son installeur.

## 1.0.0.1

- **Rembobiner** fonctionne (lecteur USB, YouTube…) : la TV attendait une autre touche que celle utilisée jusqu'ici.

## 1.0.0.0

- Première version : télécommande complète, applications avec logos, sources, plusieurs téléviseurs, appairage par code PIN, journal, raccourcis clavier, molette pour le volume, mode souris plein écran, installeur Windows en français.
