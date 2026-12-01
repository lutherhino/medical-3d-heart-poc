# Medical 3D Heart PoC

Interaktiver Three.js-Proof-of-Concept zur Herzanatomie. Das Modul lädt **Realistic Human Heart** von **neshallads** via Sketchfab (CC-BY). Ein anklickbares Herzschema ist sofort verfügbar. Der BPM-Regler steuert die schematische Pulsation.

## Lokal starten

```sh
python3 -m http.server 8000
```

Öffne http://localhost:8000/ in einem Browser mit WebGL 2 und Internetzugang zu unpkg.com. Für GitHub Pages wähle unter **Settings → Pages** die Quelle **Deploy from a branch** mit **main** und **/ (root)**.

## Modell einbinden

1. Lade [Realistic Human Heart](https://sketchfab.com/3d-models/realistic-human-heart-3f8072336ce94d18b3d0d055a1ece089) von neshallads über Sketchfab als GLB herunter.
2. Lege die Datei als `assets/realistic_human_heart_neshallads.glb` ab.
3. Prüfe in der Browserkonsole die Mesh-Namen. Für anatomische Treffer kann `partForObject` in `index.html` bei Bedarf um die geprüften Namen ergänzt werden. Bei einem unbenannten oder zusammengefassten Mesh öffnet ein Klick die Herz-Übersicht. Die Anatomie-Schaltflächen bleiben verfügbar.

Modelllizenz: [Creative Commons Attribution](https://creativecommons.org/licenses/by/4.0/). Die Darstellung zentriert und skaliert das Modell zur Laufzeit und animiert seine Größe.

Anatomietexte: NHLBI, [Herzanatomie](https://www.nhlbi.nih.gov/health/heart/anatomy) und [Blutfluss](https://www.nhlbi.nih.gov/health/heart/blood-flow).
