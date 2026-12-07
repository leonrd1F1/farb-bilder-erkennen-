# Colour Assistant

Streamlit-Webapp zur Unterstützung bei der Unterscheidung von Farben. Die App enthält einen Farbtest, eine Farbsimulation, eine Kontrastprüfung und eine KI-Farberkennung.

## Einfache Ordnerstruktur

```text
Colour-Assistant/
├── Colour_Assistant.py   # App + eingebautes Keras-KI-Modell
├── requirements.txt      # benötigte Python-Bibliotheken
└── README.md             # diese Anleitung
```

Das Keras-Modell (`keras_model.h5`) und die sieben Klassen sind direkt in `Colour_Assistant.py` eingebettet. Du musst keine weitere Modell-Datei oder einen `model/`-Ordner hochladen.

## KI-Klassen

```text
0 Rote Ampel
1 Gelbe Ampel
2 Grüne Ampel
3 Rotes Kabel
4 Grünes Kabel
5 Blaues Kabel
6 Sonstiges
```

Das Modell erwartet Bilder mit 224 × 224 Pixeln und drei RGB-Farbkanälen. Es hat sieben Ausgabeklassen.

## Lokal starten

Empfohlen wird Python 3.11.

### Windows (PowerShell)

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
streamlit run Colour_Assistant.py
```

### macOS / Linux

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
streamlit run Colour_Assistant.py
```

Danach öffnet Streamlit die App normalerweise unter `http://localhost:8501`.

## GitHub und Streamlit Community Cloud

1. Erstelle ein neues GitHub-Repository.
2. Lade die drei Dateien aus diesem Ordner hoch.
3. Verbinde das Repository mit Streamlit Community Cloud.
4. Wähle `Colour_Assistant.py` als **Main file path**.
5. Stelle Python 3.11 ein und starte das Deployment.

## Sicherheitshinweis

Die KI-Ausgabe ist eine modellbasierte Einschätzung und kann durch Licht, Perspektive, Bildqualität und Trainingsdaten beeinflusst werden. Sie ist keine zertifizierte Verkehrs- oder Elektrosicherheitsanwendung. Verlasse dich bei Ampeln, im Straßenverkehr oder bei elektrischen Arbeiten niemals allein auf die App.
