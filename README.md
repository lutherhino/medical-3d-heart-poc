# Herzanatomie in 3D

Interaktiver Three.js-PoC für die LMU Health Academy. Der GLTFLoader lädt das Originalmodell aus `assets/realistic_human_heart_neshallads.glb`. Drei nummerierte Lernpunkte markieren den Aortenbogen sowie die Oberflächenregionen beider Ventrikel. Die Lernenden können das Modell drehen, zoomen, die schematische Pulsation zwischen 40 und 160 BPM verändern, sie pausieren und eine Frage zum Lungenkreislauf beantworten.

## Betrieb

Im Projektverzeichnis `python3 -m http.server 8000` starten und http://localhost:8000 öffnen. GitHub Pages veröffentlicht den Root von `main`. Three.js 0.180.0 wird per Import Map über unpkg geladen. Modell, Vorschaubild und Roboto liegen lokal. Ohne WebGL oder bei Ausfall der JavaScript-Module stehen ein gerendertes Standbild, die Strukturliste und die Wissensfrage zur Verfügung. Bei einem isolierten Ladefehler der GLB erscheint ein schematisches Ersatzmodell.

## Modell und Gestaltung

[Realistic Human Heart](https://sketchfab.com/3d-models/realistic-human-heart-3f8072336ce94d18b3d0d055a1ece089) von [neshallads](https://sketchfab.com/neshallads), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Die [GLB-Kopie](https://github.com/sukrit-th/3d-model/blob/HEAD/heart.glb) trägt Modell-ID, Autor und Lizenz in den eingebetteten glTF-Metadaten. Die unveränderte Datei enthält ein texturiertes Oberflächenmesh. Lernpunkte sind auf der Modelloberfläche verankert. Innenräume und Klappen sind nicht segmentiert. Skalierung, Beleuchtung, Markierungen und die didaktisch vereinfachte Pulsation entstehen zur Laufzeit. Das Standbild wurde aus dem Modell gerendert.

Die Oberfläche verwendet Roboto und die Academy-Farben Grün (#047635), Dunkelgrün (#334336) und Hellblau (#41C0EC). [Roboto](https://fontsource.org/fonts/roboto) wird mit der [Fontlizenz](assets/Roboto-Lizenz.txt) ausgeliefert.

Anatomische Grundlagen: NHLBI, [Herzanatomie](https://www.nhlbi.nih.gov/health/heart/anatomy) und [Blutfluss](https://www.nhlbi.nih.gov/health/heart/blood-flow).
