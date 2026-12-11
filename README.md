<div align="center">

# RUMMZ  
### Rapide Untergrund Material Modellierung und Zonierung  
**BIM‑Baugrundmodell aus Bodeninformationen**
Preisträger 12/2025 – Dr. Stefan Weiße Stiftung, Dresden

---

![Status](https://img.shields.io/badge/Status-MVP-orange)
![Build](https://img.shields.io/badge/Build-Static%20WebApp-green)
![License](https://img.shields.io/badge/License-CC%20BY%204.0-blue)
![Privacy](https://img.shields.io/badge/Data%20Storage-Local%20Only-9cf)

![WebGL](https://img.shields.io/badge/WebGL-Enabled-red)
![IFC4](https://img.shields.io/badge/Export-IFC4-success)
![Three.js](https://img.shields.io/badge/Three.js-WebGL-f5a623)
![Leaflet](https://img.shields.io/badge/Leaflet-Maps-3499db)
![IFC.js](https://img.shields.io/badge/IFC.js-Model%20Export-blueviolet)

![OpenSource](https://img.shields.io/badge/Open%20Source-Yes-brightgreen)
![DSGVO](https://img.shields.io/badge/DSGVO-Compliant-green)
![BIM](https://img.shields.io/badge/BIM-Ready-0A66C2)

---

</div>


RUMMZ ist eine smarte Single-Page-Webanwendung (SPA), die kommunale Verwaltungen bei der digitalen Transformation im Bereich der Baugrunduntersuchung unterstützt. Ab 2026 müssen öffentliche Infrastrukturprojekte BIM-konform geplant werden. RUMMZ ermöglicht die schnelle, normgerechte und digitale Umwandlung geotechnischer Baugrundinformationen in das IFC4-Format.

Die [Landing-Page](index.html) ist der Einstieg auf der Website. Von dort führt der Link zur Web-App in [app.html](app.html).

---

## 🚀 Ziel
Stärkung der digitalen Souveränität kommunaler Verwaltungen durch:
- selbstständige, zeitsparende und gesetzeskonforme IFC-Erstellung,
- Reduktion externer Abhängigkeiten,
- Förderung sparsamer Mittelverwendung und Baubeschleunigung,
- Nutzung offener Standards (IFC) und DSGVO-konformer Datenverarbeitung.

---

## 🧩 Funktionsumfang

### 1. **Baugrunddaten erfassen**
- Bohrpunkte auf rummz.de eintragen  
- Schichten, Höhen, Farbcodes und Materialinformationen definieren

### 2. **3D-Auswertung**
- Live-Visualisierung des Baugrundmodells im Browser (WebGL)
- Dynamische Auswertung der Bodeninformationen im Dashboard

### 3. **Export**
- IFC4-Export für BIM-konforme Weiterverarbeitung (z. B. CDE)
- JSON-Export für spätere Sessions

---

## 🛠️ Technische Architektur

### Browserbasiert & DSGVO-konform
- Vollständig lokal im Browser-Cache ausgeführt
- Keine externe Datenspeicherung
- Keine Installation notwendig

### Technologien
- **JavaScript (native)** für schnelle Ladezeiten und direkte DOM-Aktualisierung  
- **Three.js** für 3D-Visualisierung  
- **Leaflet.js** für Karten  
- **Proj4.js** für Geodaten  
- **Bootstrap.js** für UI  
- **Chart.js** für Auswertungen
- **RUMMZ-IFC** für Open-BIM

### Skalierbarkeit
- MVP bewusst ohne komplexe Frameworks  
- Optionale Erweiterungen:
  - Python-Microservices für geotechnische Interpolation  
  - Frontend/Backend-Setup mit Next.js + Node.js  

---

## 🎯 Nutzen für Kommunen

- Sofort einsatzbereit, intuitiv bedienbar  
- Entlastet kommunale Rechenzentren    
- Schließt die Lücke, die freie Software wie QGIS nicht abdeckt  
- Unterstützt nachhaltige Infrastrukturplanung und Umgang mit Boden als endliche Ressource  

---

## 📈 Markt & Bedarf

In Deutschland entstehen jährlich ca. **200.000 Baugrundgutachten** (Statista: Baugenehmigungen Neubauten 2024).  
Diese müssen BIM-konform digitalisiert werden – bisher meist durch kostenintensive externe Vergaben.

RUMMZ bietet:
- eine kostenfreie, sichere, und souverän einfache Alternative,
- digitale Selbstbestimmung für öffentliche Akteure,
- schnellere und transparentere Planungsprozesse.

---

## 🧭 Projektentwicklung & Roadmap

### 2026 – Weiterentwicklung zum MVP & Launch
- UG benötigt zahlungsbereite Kunden  
- Zielgruppen: Behörden, GmbHs  
- LOIs einholen

### KMU-innovativ (Förderprogramm)
- 100 % Förderung für Hochschulen (200–500 TSD €)  
- 60 % Förderung für KMU  
- Bewerbungsfristen: 15. April / 15. Oktober  
- Laufzeit: 3 Jahre  
- Geringer bürokratischer Aufwand  
- Fokus auf Entwicklung

### 2027–2029
- UG-Gründung (Fixkosten beachten)  
- Risiken bei Verwertungsrechten bei externen KMU  
- Programm deckt nur 60 % der KMU-Kosten  

---

## 👤 Kontakt

**Stefan Stoehr, M.A., B.Sc.**  
buildingSMART Professional Certification – Foundation (VDI/bS-MT 2552 8.1.)  

Brandenburgische Technische Universität Cottbus-Senftenberg (BTU)

Konrad-Wachsmann-Allee 13

03046 Cottbus  

- Website: https://rummz.de  
- E-Mail: dev@rummz.de  
- Telefon: +49 (0)355 30109963  
- GitHub: https://github.com/stefanstoehr/rummz  
- Mastodon: https://mastodon.social/@einsnull2  
- Video: https://youtu.be/PG060WE8BRk?si=ksI-XGB9w79RaoWt

---

## 🏷️ Lizenz und Marken
Die von Stefan Stoehr geschaffenen Originalbestandteile dieses Projekts stehen unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Drittanbieter-Komponenten unterliegen ihren jeweiligen Lizenzen; Details stehen in [LICENSE.md](LICENSE.md).

Darüber hinaus gelten Markenrechte: Der Name „RUMMZ“ sowie das zugehörige Logo und Branding sind Marken von Stefan Stoehr. Der Open-Source-Code darf genutzt, angepasst und verbreitet werden, sofern die Bedingungen von CC BY 4.0 eingehalten werden. Forks oder abgeleitete Werke dürfen jedoch nicht so wirken, als seien sie offiziell, unterstützt oder von Stefan Stoehr autorisiert. Eine Verwechslung der Marke mit dem Projekt oder einer offiziellen Version ist nicht gestattet.

Weitere Details zur Marken-Nutzung finden Sie in [TRADEMARK.md](TRADEMARK.md).
