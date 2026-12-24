# Objekte erkennen und verfolgen mit YOLOv8

[English](README.md) · **Deutsch**

Zwei Notebooks aus dem Jahr 2023, als Python-Dateien exportiert: Eines verfolgt Objekte in einem Video, das andere trainiert eine Gesichtserkennung mit eigenen Daten.

| Datei | Inhalt |
|---|---|
| `obj_tracking.py` | findet Personen mit YOLOv8, verfolgt sie mit ByteTrack und schreibt ein Video mit Markierungen |
| `Face tracking.py` | lädt einen Datensatz von Roboflow und trainiert YOLOv8 damit |
| `Detecting.mp4`, `Tracking.mp4` | Beispielvideos |

**Technik:** Python, Ultralytics YOLOv8, ByteTrack, supervision, Roboflow

## Starten

Die Dateien enthalten Colab-Befehle wie `!pip install`. Am besten in Google Colab öffnen und die Teile in Zellen kopieren.

In `Face tracking.py` den Platzhalter `YOUR_ROBOFLOW_API_KEY` durch den eigenen Schlüssel ersetzen und einen eigenen Datensatz wählen. Den Schlüssel nie veröffentlichen.
