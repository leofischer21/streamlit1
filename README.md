# Geospatial & Data Visualization Collection

Dieses Repository enthaelt eine Sammlung von Skripten und Web-Dashboards zur Datenvisualisierung mit Python, Streamlit, PyDeck und Plotly.

## Enthaltene Skripte

### 1. Geospatial Data Explorer (`geospatial_explorer.py`)
Eine Streamlit-Anwendung zur Anzeige globaler Staedte mit verschiedenen Kartenstilen.
- Auswahl aus 9 Staedten und 5 Karten-Layouts (Carto, Stamen).
- Verwendet `streamlit` und `pydeck` (inklusive `BitmapLayer` fuer Raster-Overlays).

### 2. U.S. City Salary Map (`us_salary_map.py`)
Eine Streamlit-Anwendung zur Visualisierung von Durchschnittsgehaeltern in den 10 groessten US-Staedten.
- 3D-Kartenansicht (`pitch=50`) mit farblich abgestuften Punkten basierend auf dem normalisierten Gehalt (`ScatterplotLayer`).
- Interaktive Tooltips und Zentrierungsfunktion fuer ausgewaehlte Staedte.
- Verwendet `streamlit`, `pydeck`, `pandas` und `numpy`.

### 3. Animated GDP Choropleth Map (`gapminder_choropleth.py`)
Ein Python-Skript zur Erstellung einer animierten Weltkarte, die das Bruttoinlandsprodukt (BIP) pro Kopf von 1952 bis 2007 zeigt.
- Laedt den Gapminder-Datensatz direkt von GitHub.
- Beinhaltet einen Zeit-Slider (`animation_frame`) und nutzt die `natural earth`-Projektion.
- Verwendet `plotly.express` und `pandas`.

### 4. NYC Payroll Data Explorer (`nyc_payroll_explorer.py`)
Ein Streamlit-Dashboard zur Analyse von Gehalts-, Ueberstunden- und Abteilungsdaten anhand synthetisch generierter Beispieldaten.
- Filterung nach Jahr und Abteilung.
- Anzeige von Kennzahlen (Durchschnittsgehalt, Ueberstunden, Mitarbeiteranzahl), Histogramm zur Gehaltsverteilung, Tabelle der Top-10-Verdiener und Abteilungsvergleich.
- Verwendet `streamlit`, `plotly.express`, `pandas` und `numpy`.

## Installation

Voraussetzung ist Python 3.8 oder neuer.

1. Repository klonen:
   ```bash
   git clone https://github.com/dein-benutzername/dein-repository-name.git
   cd dein-repository-name
   ```

2. Virtuelle Umgebung erstellen und aktivieren:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```

3. Abhaengigkeiten installieren:
   ```bash
   pip install streamlit pydeck pandas numpy plotly
   ```

## Verwendung

Die Streamlit-Anwendungen werden ueber die Kommandozeile gestartet:

```bash
streamlit run geospatial_explorer.py
streamlit run us_salary_map.py
streamlit run nyc_payroll_explorer.py
```

Das Plotly-Skript wird direkt mit Python ausgefuehrt und oeffnet die Grafik im Browser:

```bash
python gapminder_choropleth.py
```

## Hinweise

- **Karten-Provider:** Die *U.S. City Salary Map* verwendet einen Mapbox-Style (`mapbox://styles/mapbox/light-v9`). Falls die Karte nicht laedt, muss ein Mapbox-API-Key ueber die Umgebungsvariable `MAPBOX_API_KEY` gesetzt oder ein freier Carto-Style verwendet werden.
- **Datengrundlage:** Die Daten in der *U.S. City Salary Map* und im *NYC Payroll Explorer* sind vereinfacht bzw. zufaellig generiert und dienen nur Demonstrationszwecken.
