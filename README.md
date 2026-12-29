# Étincelle

Application web statique, gratuite et sans clé API. À publier avec GitHub Pages.

- Illustrations vectorielles créées selon le texte saisi, directement dans la page.
- Voix française générée localement par eSpeak NG.
- Sous-titres dessinés dans les images de la vidéo.
- Export MP4 sur l’appareil par Mediabunny et les encodeurs navigateur H.264/AAC.
- Formats paysage 16:9, portrait 9:16 et carré 1:1.

Aucune vidéo, voix off ou idée saisie n’est envoyée au serveur. Le téléchargement d’une petite bibliothèque d’assemblage peut utiliser des données mobiles. L’export MP4 dépend des codecs disponibles dans Chrome sur l’appareil.

## Attribution

La voix est fournie par eSpeak NG et son port navigateur espeakng.js, sous GPL-3.0. Code et données de voix sont fournis par les fichiers espeakng-* à la racine. Projet source : https://github.com/steveseguin/espeakng.js

L’assemblage utilise Mediabunny (MPL-2.0), chargé depuis jsDelivr lors de l’export. Projet source : https://github.com/Vanilagy/mediabunny

