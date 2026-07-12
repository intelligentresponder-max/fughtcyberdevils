# CYBERCHECK — Hilfe-Tool bei Verdacht auf Cyberangriff / Identitätsklau / Bedrohung
> Konzept-Stand: 12.07.2026 · Erarbeitet aus realem anonymisiertem Fall
> Geplant: eigenes Repo "cybercheck" (öffentlich, GitHub Pages, ASGlobal-Stil)
> KEINE echten Namen, KEINE Falldetails ins öffentliche Repo!

## Zielgruppe
Privatpersonen, die akut betroffen oder verunsichert sind — oft überfordert,
traumatisiert, mit wenig Technik-Wissen. Ton: beruhigend, Schritt für Schritt,
keine Panik, keine Fachbegriffe ohne Erklärung.

## Kernprinzip (aus dem Fall gelernt)
1. SICHERHEIT VON MENSCHEN ZUERST — digitale Themen sind zweitrangig,
   wenn sich jemand zuhause bedroht fühlt (Person vor der Tür etc.)
2. Fakten von Vermutungen trennen — belegbare Punkte sammeln
   (Aktenzeichen, Rechnungen, Login-Logs) statt Spekulation
3. Beweise sichern BEVOR aufgeräumt wird
4. Betroffene Angehörige mitdenken (z.B. pflegebedürftige Partner)

## Geplante Module / Seitenstruktur

### 1. SOFORT-CHECK (Startseite)
- "Fühlst du dich JETZT bedroht?" → 110, Punkt.
- "Ist der Vorfall vorbei?" → weiter zu Dokumentation
- Opfer-Telefon WEISSER RING: 116 006 (kostenlos, anonym, täglich)

### 2. DOKUMENTATIONS-CHECKLISTE (Herzstück)
Aus dem Fall abgeleitete 10 Kernfragen:
1. Aktenzeichen der Polizei notiert?
2. Handwerker/Techniker-Besuche: Name, Firma, Rechnung vorhanden?
3. Selbst bestellt oder unaufgefordert erschienen?
4. Bei Stromausfall: Nur eigene Wohnung oder auch Nachbarn? (nachfragen!)
5. Sicherungskasten von außen zugänglich? Selbst wieder eingeschaltet?
6. Verdächtige Personen: Beschreibung SOFORT aufschreiben (Größe,
   Kleidung, Richtung). Klingel-/Hauskamera vorhanden?
7. Messenger/Accounts: "Neues Gerät angemeldet"-Meldungen? 2FA aktiv?
8. Support-Anrufe: Selbst angerufen oder angerufen worden?
   (Apple/Microsoft/Banken rufen NIE unaufgefordert an!)
9. Alle Fotos/Videos/Beweise in EINEN Ordner, nichts löschen,
   nichts aufräumen vor der Dokumentation
10. Unsicherheitsgefühl zuhause? Der Polizei WÖRTLICH so sagen.

### 3. TYPISCHE MASCHEN (Aufklärung)
- Fake-Support-Anrufe ("Apple Care", "Microsoft") — Unternehmen rufen nie zuerst an
- Falsche Techniker (unbekannte Firma, unaufgefordert)
- Physische + digitale Angriffe kombiniert denken

### 4. HILFE-ADRESSEN (verifiziert 12.07.2026)
- Notruf: 110
- Opfer-Telefon WEISSER RING: 116 006
- Weisser Ring Außenstellensuche: weisser-ring.de (400 Außenstellen,
  Begleitung zu Polizei/Gericht, Hilfescheck Anwalt-Erstberatung)
- NO STALK App (Weisser Ring): beweissichere Vorfalls-Dokumentation
- Onlinewache Hessen: https://portal.onlinewache.polizei.de/de/he/
  (andere Bundesländer über Portal wählbar)
- Kriminalpolizeiliche Beratungsstelle: kostenloser, herstellerneutraler
  Sicherheits-Check der Wohnung — https://www.polizei.hessen.de/service/sicherheitsportal
- Bei konkreter Person: Gefährderansprache durch Polizei möglich,
  danach ggf. einstweilige Anordnung nach Gewaltschutzgesetz (Familiengericht)

### 5. FÜR ANGEHÖRIGE/HELFER
- Wie unterstütze ich Betroffene ohne zu bewerten?
- Fragen stellen statt Diagnosen ("Was ist belegbar?")
- Auf Überforderung achten, professionelle Hilfe normalisieren

## Design-Idee
ASGlobal-Stil, ruhige Farben (kein Alarm-Rot als Grundton),
mobile-first (Betroffene sind am Handy), DE zuerst, EN später.
Klare große Buttons: "Ich bin in Gefahr" / "Ich will dokumentieren" /
"Ich helfe jemandem".

## Offene Punkte
- Repo-Name: cybercheck (André legt an)
- Interaktive Checkliste mit localStorage-Häkchen? (Lesson aus HSK:
  localStorage ist pro Browser — hier okay, da Einzelnutzer)
- PDF-Export der ausgefüllten Checkliste für Polizei-Termin?
