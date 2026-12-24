# Object Detection and Tracking with YOLOv8

**English** · [Deutsch](README.de.md)

Two notebooks from 2023, exported as Python files: one follows objects in a video, the other trains a face detector on its own data.

| File | Content |
|---|---|
| `obj_tracking.py` | finds people with YOLOv8, follows them with ByteTrack and writes a video with markings |
| `Face tracking.py` | downloads a data set from Roboflow and trains YOLOv8 with it |
| `Detecting.mp4`, `Tracking.mp4` | example videos |

**Stack:** Python, Ultralytics YOLOv8, ByteTrack, supervision, Roboflow

## Run it

The files contain Colab commands such as `!pip install`, so open them in Google Colab and copy the parts into cells.

For `Face tracking.py`, replace `YOUR_ROBOFLOW_API_KEY` with your own key and choose your own data set. Never publish the key.
