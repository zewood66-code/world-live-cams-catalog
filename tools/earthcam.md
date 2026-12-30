# Caméras EarthCam à vérifier

Écrit par `tools/watch_earthcam.py` (workflow horaire) à partir du répertoire EarthCam et des pages
EarthCam du catalogue. Les caméras d'événement sont ajoutées à la rangée `events` et retirées toutes
seules ; ajouts, retraits et nouvelles lignes sont signalés sur l'issue « Caméras EarthCam ».

## Nouvelles caméras en ligne

Caméras allumées, absentes du catalogue et de `tools/earthcam_ignored.txt`, que le script n'a pas ajoutées (pas l'air d'un événement, ou pas de flux ni de coordonnées). À ajouter à la main avec le formulaire « Ajouter une caméra », ou à écarter en mettant leur identifiant (le texte entre `<!--` et `|`) dans `tools/earthcam_ignored.txt`.

- **florida** : [Duval Street Cam](https://www.earthcam.com/usa/florida/keywest/) (Key West, FL) <!-- https://www.earthcam.com/usa/florida/keywest/ | répertoire US-FL -->
- **florida** : [Fort Myers Riverfront Cam](https://www.earthcam.com/usa/florida/fortmyers/riverfront/) (Fort Myers, FL) <!-- https://www.earthcam.com/usa/florida/fortmyers/riverfront/ | répertoire US-FL -->
- **florida** : [Naples Beach Cam](https://www.earthcam.com/usa/florida/naples/beach/) (Naples, FL) <!-- https://www.earthcam.com/usa/florida/naples/beach/ | répertoire US-FL -->

## Caméras d'événement coupées

Caméras EarthCam de la rangée `events` hors ligne ou retirées de leur page.

- **nyc** : `ec-earthcamhq_yuleglobe` Yule Globe Cam (hors ligne, retirée au prochain passage si elle l'est encore) <!-- ec-earthcamhq_yuleglobe | /events/christmascams/ -->
