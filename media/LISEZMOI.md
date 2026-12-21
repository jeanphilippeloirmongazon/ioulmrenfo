# Vidéos réelles (facultatif)

Déposez ici des vidéos de vraies personnes qui font les exercices : l'application les affiche à la place des personnages animés, en choisissant la femme ou l'homme selon le profil.

1. Nommez les fichiers avec l'identifiant de l'exercice, par exemple `squat-f.mp4` (femme) et `squat-h.mp4` (homme). Les identifiants sont dans `index.html`, liste `EX_RAW` (premier élément de chaque ligne : `squat`, `burpee`, `planche-avion`…).
2. Déclarez-les dans `index.json` :

```json
{
  "squat":   { "f": "squat-f.mp4",   "h": "squat-h.mp4" },
  "burpee":  { "f": "burpee-f.mp4",  "h": "burpee-h.mp4" }
}
```

Formats acceptés : vidéo MP4 (H.264) en boucle sans son, ou image animée GIF / WebP, ou image fixe JPG / PNG. Conseillé : 5 à 10 secondes, moins de 2 Mo.

Pour obtenir des démonstrations filmées ou en 3D anatomique comme dans les applications du commerce, il faut une banque d'animations sous licence (par exemple un abonnement à une base d'exercices animés) ou vos propres tournages : placez ensuite les fichiers ici. Utilisez uniquement des vidéos que vous avez le droit de diffuser : filmées par vous, achetées sous licence ou générées par une IA dont les conditions le permettent.

## Tournage maison

- Liste de tournage (angle, accessoires, durée, nom de fichier) : `outils/liste-de-tournage.html`.
- Repères articulaires (points verts et pointillés blancs) ajoutés automatiquement avec `outils/ajouter-reperes.py` :
  `python3 ajouter-reperes.py squat-f.mp4 media/squat-f.mp4 pose.task`
  (nécessite `pip install mediapipe opencv-python-headless imageio-ffmpeg` et le modèle MediaPipe « pose_landmarker_full.task »).
