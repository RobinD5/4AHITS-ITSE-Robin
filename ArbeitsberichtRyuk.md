# Arbeitsbericht ITSE-Labor: Ryuk-Ransomware

## Rahmendaten

- **Name:** Robin Dicker
- **Klasse:** 4AHITS
- **Thema:** Ryuk-Ransomware – Funktionsweise, Risiken und Schutzmaßnahmen
- **Datum:** 27.11.2026
- **Aufgabenstellung:** [Ryuk-Labor (Franz Matejka)](https://www.franzmatejka.at/htl/doc/ITSI/lab/ransom_ryuk/01_ryuk.html)
- **Abgabehinweise:** [Abgaben ITSI 3](https://www.franzmatejka.at/htl/doc/ITSI_3/abgaben.html)

> **Wichtig:** Dieser Bericht dokumentiert die Theorie und einen sicheren Analyseansatz. Es werden keine echten Schadprogramme ausgeführt. Die konkreten Ergebnisse der praktischen Aufgaben, Screenshots und Beobachtungen müssen nach dem eigenen, von der Lehrperson freigegebenen Labor ergänzt werden. Es werden keine Resultate oder Versuche erfunden.

## Ziel der Übung

Ziel ist, die Auswirkungen von Ransomware am Beispiel Ryuk zu verstehen, grundlegende Beobachtungen aus einer sicheren Laborumgebung zu dokumentieren und geeignete Schutz- und Reaktionsmaßnahmen zu erläutern. Im Mittelpunkt stehen Analyse und Verteidigung, nicht das Erstellen oder Verbreiten von Schadsoftware.

## Theorie

### Was ist Ransomware?

Ransomware ist Schadsoftware, die den Zugriff auf Daten oder Systeme einschränkt und anschließend Lösegeld fordert. Bei dateiverschlüsselnder Ransomware werden Dateien unlesbar gemacht. Eine Zahlung garantiert weder die Wiederherstellung der Daten noch, dass gestohlene Daten gelöscht werden.

### Ryuk

Ryuk ist eine seit 2018 bekannte Ransomware-Familie, die vor allem bei gezielten Angriffen auf Organisationen eingesetzt wurde. Angreifer verschafften sich häufig zunächst Zugang zu einem Netzwerk und breiteten sich anschließend weiter aus, bevor sie Daten verschlüsselten. Dadurch waren oft mehrere Systeme und gemeinsam genutzte Ressourcen betroffen.

Bei dateiverschlüsselnder Ransomware wird üblicherweise eine schnelle symmetrische Verschlüsselung für Dateien mit einem asymmetrischen Verfahren zum Schutz des Schlüssels kombiniert. Ohne den passenden Schlüssel kann eine Wiederherstellung schwierig oder unmöglich sein. Die genauen Abläufe können je nach Variante und Angriff unterschiedlich sein.

### Mögliche Auswirkungen

- Dateien und gemeinsam genutzte Daten sind nicht mehr verfügbar.
- Geschäfts- und Schulabläufe können ausfallen.
- Wiederherstellung und Untersuchung verursachen Zeit- und Kostenaufwand.
- Bei Datendiebstahl können zusätzlich Datenschutz- und Meldepflichten betroffen sein.
- Lösegeldzahlung ist keine verlässliche Wiederherstellungsstrategie.

### Erkennungsmerkmale und Grenzen

Mögliche Hinweise sind ungewöhnliche Änderungen vieler Dateien in kurzer Zeit, unerwartete Lösegeldforderungen, auffällige Zugriffe auf freigegebene Ordner oder Sicherheitsmeldungen des Endgeräteschutzes. Einzelne Hinweise beweisen jedoch keinen Ryuk-Befall. Für eine belastbare Zuordnung braucht es eine fachkundige Untersuchung; Dateiendungen oder Erpressernachrichten allein reichen nicht aus.

## Sicherer Analyse- und Laboransatz

Eine Untersuchung darf nur in einer ausdrücklich dafür vorgesehenen, isolierten und von der Lehrperson freigegebenen Laborumgebung stattfinden. Ein echtes Sample darf nicht auf einem privaten oder produktiven Rechner geöffnet werden. Keine Verbindung zu Schul-, Heim- oder Unternehmensnetzwerken herstellen und keine Weitergabe des Samples.

Sichere Dokumentation kann – abhängig von der Aufgabenstellung – umfassen:

1. Zweck, Laborumgebung und Sicherheitsvorkehrungen beschreiben.
2. Nur freigegebene, nicht ausführbare Informationen oder vorbereitete Laborartefakte untersuchen.
3. Beobachtungen mit Zeit, Screenshot und kurzer Erklärung festhalten.
4. Beobachtungen von Vermutungen unterscheiden.
5. Nach der Untersuchung die Umgebung nach Anweisung der Lehrperson zurücksetzen.

**Keine echte Schadsoftware wurde für diesen Bericht ausgeführt.** Praktische Versuche nur nach Anweisung und unter Aufsicht durchführen.

## Praktischer Teil – eigene Beobachtungen ergänzen

Die folgenden Felder sind absichtlich offen. Trage nur tatsächlich durchgeführte und beobachtete Schritte ein. Wenn ein Schritt nicht durchgeführt wurde, dokumentiere das ehrlich.

| Schritt / Frage aus der Aufgabenstellung | Tatsächlicher Versuch und Umgebung | Beobachtung / Ergebnis | Screenshot oder Beleg |
|---|---|---|---|
| [Aufgabenschritt 1 ergänzen] | [Nur tatsächlich durchgeführte Schritte] | [Beobachtung oder „nicht durchgeführt“] | [Dateiname / keine] |
| [Aufgabenschritt 2 ergänzen] | [Nur tatsächlich durchgeführte Schritte] | [Beobachtung oder „nicht durchgeführt“] | [Dateiname / keine] |
| [Aufgabenschritt 3 ergänzen] | [Nur tatsächlich durchgeführte Schritte] | [Beobachtung oder „nicht durchgeführt“] | [Dateiname / keine] |

### Auswertung

- **Was konnte ich beobachten?** [Eigene Beobachtung ergänzen]
- **Was konnte ich nicht feststellen?** [Grenzen und nicht durchgeführte Schritte ergänzen]
- **Welche Sicherheitsmaßnahmen waren wichtig?** [Eigene Antwort ergänzen]

## Schutzmaßnahmen

- Regelmäßige, getestete und vom Netz getrennte Backups nach dem 3-2-1-Prinzip.
- Betriebssysteme und Anwendungen zeitnah aktualisieren.
- Mehr-Faktor-Authentifizierung und starke, individuelle Zugangsdaten verwenden.
- Zugriffsrechte auf das notwendige Minimum beschränken.
- E-Mail-Anhänge und Links kritisch behandeln und Mitarbeitende sensibilisieren.
- Endgeräteschutz sowie zentrale Protokollierung und Alarmierung einsetzen.
- Netzwerke segmentieren, damit ein Vorfall nicht ohne Weiteres auf weitere Systeme übergreift.
- Wiederherstellungspläne regelmäßig testen.

## Verhalten bei einem vermuteten Vorfall

1. Betroffene Geräte nach dem internen Notfallplan vom Netzwerk trennen; nicht eigenmächtig ausschalten, wenn dadurch wichtige Beweise verloren gehen könnten.
2. IT-Sicherheitsverantwortliche bzw. Lehrperson sofort informieren.
3. Keine Erpressernachricht beantworten und keine Zahlung ohne zuständige Fachberatung veranlassen.
4. Zeitpunkt, betroffene Systeme und sichtbare Meldungen dokumentieren, ohne Dateien zu verändern.
5. Wiederherstellung erst nach Eindämmung und Prüfung aus sauberen Backups durchführen.

## Fazit

Ryuk zeigt, dass Ransomware nicht nur einzelne Dateien, sondern ganze Organisationen und gemeinsam genutzte Ressourcen beeinträchtigen kann. Besonders wichtig sind vorbeugende Maßnahmen, getestete Offline-Backups, eingeschränkte Berechtigungen und ein klarer Notfallplan. Eine sichere Analyse muss in einer kontrollierten Laborumgebung stattfinden. Die praktischen Ergebnisse dieses Berichts sind erst nach dem eigenen Versuch zu ergänzen.

## Quellen

- [Aufgabenstellung: Ryuk-Labor](https://www.franzmatejka.at/htl/doc/ITSI/lab/ransom_ryuk/01_ryuk.html)
- [Abgabehinweise ITSI 3](https://www.franzmatejka.at/htl/doc/ITSI_3/abgaben.html)
- [CISA – StopRansomware](https://www.cisa.gov/stopransomware)
- [MITRE ATT&CK – Ryuk (Software S0446)](https://attack.mitre.org/software/S0446/)
