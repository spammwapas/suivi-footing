# Suivi Footing

Analysez vos séances de course à pied dans une simple page web. Pas de compte, pas d'installation, pas de serveur : tout tient dans un fichier, et vos séances restent dans votre navigateur.

*A single-file web page (in French) to analyse your runs from Strava, Garmin, Mi Fitness, FIT, TCX or GPX files. No account, no server: your data stays in your browser.*

![Tableau de bord, avec des séances inventées](captures/tableau-de-bord.png)

## Ce que fait la page

- **Import** : export complet de Strava, Garmin ou Mi Fitness (Xiaomi), et fichiers FIT, TCX ou GPX des autres montres. Une course enregistrée par deux appareils n'est comptée qu'une fois.
- **Séances** : allure, fréquence cardiaque, relief et trajet, avec repérage de l'échauffement, des fractionnés et du retour au calme.
- **Analyses** : progression, records, charge, estimation de la VMA et de la VO2max, parcours habituels.
- **Carte** : tous vos circuits, et comparaison des passages.
- **Créer un trajet** : des boucles de la distance voulue, en évitant les grands axes en campagne. Vous pouvez autoriser une route sur la carte.
- **Objectif** : préparation d'une course, prochaines sorties et coach (facultatif) qui propose le contenu des séances : endurance, sortie longue, fractionné, seuil, côtes, sprints, allure de course.

## Utilisation

1. Téléchargez `index.html` et ouvrez-le dans un navigateur récent (ou ouvrez la version en ligne, si ce dépôt en propose une).
2. Onglet **Importer** : déposez vos fichiers. La page explique où les trouver pour chaque marque.
3. Cliquez de temps en temps sur **Sauvegarde**. Vos données sont dans ce navigateur : s'il est nettoyé, elles sont perdues.

**Changer de version, d'appareil ou d'adresse** : faites une **Sauvegarde**, ouvrez la nouvelle page, puis **Restaurer**.

## Vie privée

Vos séances ne sont envoyées à personne. La page contacte Internet seulement dans ces cas :

| Quand | Ce qui est envoyé | À qui |
|---|---|---|
| Une carte avec fond est affichée | la zone affichée | IGN |
| Vous cherchez une adresse | l'adresse saisie | IGN |
| Vous cherchez ou modifiez un trajet | le départ et les points du trajet | IGN |
| Vous affichez les grands axes | la zone affichée | IGN |
| Vous demandez le dénivelé (automatique à l'import si vous cochez la case) | les positions du trajet, sans nom ni date | IGN |
| Vous récupérez des tracés Mi Fitness | les liens contenus dans votre export | Xiaomi |

Comme pour tout site, ces services voient aussi votre adresse IP.

**Avant de publier quoi que ce soit ici** (signalement de problème, proposition de code) : ne joignez ni votre sauvegarde, ni vos exports, ni une capture de carte avec vos vrais trajets. Ils montrent où vous habitez.

## Limites

- Les estimations (VMA, VO2max, temps de course, charge) sont indicatives. Ce n'est **pas un avis médical**.
- Un trajet proposé doit être **vérifié avant de partir** : la page ne connaît ni la circulation, ni les accotements, ni l'état des chemins.
- Le fond de carte, la recherche de trajets et le dénivelé s'appuient sur l'IGN et couvrent la **France**.
- L'import a été essayé avec de vrais fichiers Strava et Mi Fitness. Celui des exports Garmin **n'a pas encore été essayé avec de vrais fichiers** : vos retours sont bienvenus.

## Participer

Signalez un problème dans l'onglet **Issues** en précisant le navigateur, la marque de la montre et la version (affichée en bas de la page). Tout le code est dans `index.html`, sans dépendance ni étape de construction. Il a été écrit en grande partie avec l'aide d'une IA.

## Licence

Code sous licence [GNU GPL v3](LICENSE) : vous pouvez l'utiliser, le modifier et le redistribuer, à condition de garder la même licence pour les versions que vous redistribuez. Fourni sans aucune garantie.

Cartes, routes et altitudes : © IGN – Géoplateforme, selon les conditions de l'IGN. Elles ne sont pas couvertes par la licence du code.

Projet indépendant, sans lien avec Strava, Garmin, Xiaomi, l'IGN ni les autres marques citées.
