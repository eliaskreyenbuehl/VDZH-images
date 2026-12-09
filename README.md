# VDZH-images

Erkannte Bildregionen in Zürcher Drucken bis 1600 (VD Zürich), als IIIF-Manifeste mit Web Annotations.

**Stand:** Prototyp mit 50 Drucken aus e-rara (Zentralbibliothek Zürich), im Aufbau seit 08.12.2026.
Die Annotationen sind **maschinell erzeugt und ungeprüft**.

## Was hier liegt

- `manifests/` – je Druck ein alternatives IIIF-Manifest (Presentation API 3.0). Es übernimmt die Canvases und
  Bilder des Originalmanifests von e-rara und hängt an jede Seite die erkannten Bildregionen als Annotationen,
  je Modell eine AnnotationPage. Das Originalmanifest steht in `seeAlso`, die Katalogaufnahme in swisscovery und
  das Digitalisat in e-rara stehen in `homepage`.
- `drucke.csv` – die Auswahl mit Signatur, MMS-ID, Jahr, Offizin, Link zu swisscovery, e-rara und den Manifesten.

Die Bilder selbst liegen nicht hier. Sie kommen über IIIF direkt von e-rara.

## Modelle

| Modell | Art | Ausgabe |
|---|---|---|
| HORAE YOLO12l (nur A; fein) | Objekterkennung, Buchmalerei | Rahmen, Klasse, Konfidenz |
| SegmOnto Capricciosa X (YOLO) | Objekterkennung, Seitenlayout | Rahmen, Klasse, Konfidenz |
| Britannica Illustration Detector Seg v2 (RF-DETR) | Instanzsegmentierung | Rahmen, Maske als Polygon, Konfidenz |

| Historical Illustration Detector (MobileNetV2) | Seitenklassifikator | p(illustriert) je Seite; Annotation auf die ganze Seite ab 0,3, Wert jeder Seite in den Canvas-Metadaten |

Jede Annotation nennt das Modell (`generator`), die Klasse (`tagging`) und die Konfidenz.

## Vorbilder

- IIIF Cookbook: [0021 Tagging](https://iiif.io/api/cookbook/recipe/0021-tagging),
  [0261 Non-Rectangular Polygon](https://iiif.io/api/cookbook/recipe/0261-non-rectangular-commenting/),
  [0326 Annotating an Image Layer](https://iiif.io/api/cookbook/recipe/0326-annotating-image-layer/)
- Projekt PIA (Universität Basel, SGV): Objekterkennung als Web Annotations zu IIIF-Manifesten
  ([Raemy et al., arXiv 2312.11116](https://arxiv.org/abs/2312.11116))

## Lizenz

Manifeste, Annotationen und Tabellen: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) (siehe `LICENSE`).
Für die Bilder gelten die Angaben von e-rara.
