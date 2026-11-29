# Sign Creator – Rollverkehrszeichen-Generator

Webanwendung zum Entwerfen und Bemaßen von Rollverkehrszeichen (Airfield Guidance Signs) nach **ICAO Annex 14 Vol. I** und **EASA CS-ADR-DSN**.

**Live:** https://tkt6sbddfm-a11y.github.io/sign-creator/

- Vorlagen-Galerie mit Norm-, Kategorie-, Code- und Schrifthöhenfilter
- Panels: Rollhalteort, CAT I/II/III, NO ENTRY, Standort, Richtung, Ziel, Runway exit, Runway vacated, Intersection take-off, Distance remaining
- Zeichenbreiten und -abstände nach ICAO Annex 14 App. 4 Tab. A4-1, Schildhöhe je Norm (ICAO 1,5 H / EASA 2 H)
- Maßkette je Panel, Compliance-Prüfungen, Gesamtübersicht mit CSV
- Export als Einzel- oder Sammel-PDF, SVG, Projekt als JSON

Die Anwendung ist eine einzelne HTML-Datei (`index.html`) ohne Build-Schritt und läuft auch lokal per Doppelklick. Eingebettet in SharePoint (IV TeamSharing › Sign Creator).

*Prototyp – Maße vor Fertigung gegen die gültige Norm prüfen.*

## PAPI / A-PAPI Standortberechnung (`papi/`)

Standort- und Beinlängenberechnung für PAPI/A-PAPI nach ICAO Annex 14 / Doc 9157 / EASA CS-ADR-DSN, Lageplan und Höhenprofil, Aufstellungsplan A3, Plan-/PDF-Import, Wartungsprotokolle je Kunde. Projekte und Protokolle werden automatisch in SharePoint (IV TeamSharing) gespeichert.

**Live:** https://tkt6sbddfm-a11y.github.io/sign-creator/papi/

## Kreisleistungsberechnung (`/kreisberechnung/`)

Rechner für Serienkreise 6,6 A (Befeuerung): Kreisleistung, Kabelverluste, CCR-Auslegung, Stationsverluste, Netzstrom, Sekundärlastprüfung je Lampentrafo und Gegenrechnung nach Kurzverfahren (Normtrafo, Reglerstrom, FLYCY-Spannungsklasse). Rechenweg identisch zur Innovence-Excel „Stromkreisberechnung“; Import des Blatts „Berechnung“, Export CSV/JSON und Kopie für die SharePoint-Liste „Kreisleistungsberechnung“.

**Live:** https://tkt6sbddfm-a11y.github.io/sign-creator/kreisberechnung/ – eingebettet in SharePoint (IV TeamSharing › Kreisleistungsberechnung).
Weitere Apps im Repo: aes/, tracker/, wct-panel/, kreisberechnung/, papi/, aufmass/.

## Lager-App IV – Web-Lagerplan (`lager/`)
Breite Browser-Ansicht der Lager-App (gleiche SharePoint-Liste „LagerListe PowerApps“). Lagerplan mit Fachregalen 1–8 und Palettenregal A/B/C, Draufsicht, Artikelliste, Warenbewegung, Buchen und Umlagern per Drag & Drop. Daten über Power-Automate-Flows „Lager Web - Lesen/Schreiben“ (URLs per `#r=…&w=…` übergeben).

## Aufmaß nach Plan (`aufmass/`)
Aufmaß für Kabelzug und Befeuerung: PDF-Pläne einlesen und automatisch in Gauß-Krüger einpassen (über gleiche CAD-Ebenen bereits eingepasster Pläne; sonst zwei Punkte oder Nachbarblatt), Schächte und Feuer aus dem Plan anwählen, Trassen und Kabelwege messen, Schachtausbau je Stromkreis, Feuer mit Leistungspaket, Teil-/Gesamtaufmaß, Abrechnung gegen LV (X83/Excel/CSV), Fremdaufmaße (PDF/Excel/CSV/D12), Prüfung mit Fehlmeldungen, Ansicht je Stromkreis/System, drehbare Karte, Export D12 (REB 23.004 für BauManager).

**Live:** https://tkt6sbddfm-a11y.github.io/sign-creator/aufmass/ – eingebettet in SharePoint (IV TeamSharing › Aufmaß nach Plan). Projektdaten und Pläne liegen nach Microsoft-Anmeldung in SharePoint (IV TeamSharing › Bibliothek „Aufmass nach Plan Projekte“, je Projekt eine JSON-Datei, Pläne unter Plaene/<Projekt>/); ohne Anmeldung lokal im Browser. Kundendaten gehören nicht ins Repo.
