# Aufgabenbeschreibung

# Ziel
Entwicklung eines Ausschreibungstextes für Informatikstudenten zur Weiterentwicklung einer Django-basierten Verwaltungsdatenbank (PRM) der FH Reutlingen gemäß standortspezifischer Anforderungen.

# Ausgangslage
Das Institut für Allgemeinmedizin der TU Dresden nutzt den Praxen Register Manager (PRM) der FH Reutlingen zur Verwaltung von Forschungspraxen. Die Software soll zur umfassenden Institutsdatenbank (Lehrpraxen, Veranstaltungen, Blockpraktika, Aufgabenverwaltung) ausgebaut werden. PRM ist Open Source für allgemeinmedizinische Universitäten; Betrieb bis 2030 in Reutlingen gesichert. Kapazitäten für standortspezifische Weiterentwicklungen sind jedoch nicht vorhanden.


## Anforderungen an den Studenten
  - eigenverantwortliches selbstständiges Arbeiten
  - zielführende Kommunikation mit Nutzern und Betreibern
  - grundlegendes Wissen in Python und Django
  - Datenbankkenntnisse: SQL, Datenbankdesign, Migrationen
  - Versionierung: Erfahrung mit Git und GitHub/GitLab
  - Softwarearchitektur: Verständnis von MVC-Pattern, REST-APIs
  - Dokumentation: Fähigkeit, Code und Prozesse zu dokumentieren
  - Testing: Kenntnisse in Unit- und Integrationstests
  - Interdisziplinäre Kommunikation: Verständnis für die Versorgungsforschung, das Setting und ihre Stakeholder

## Mögliche Abschlussarbeiten
Einschätzungen bitte nach den Kriterien:

* Sinnvolle Ergänzung/Erweiterung des PRM
* Im Rahmen einer Abschlussarbeit sinnvoll zu behandelndes Thema

### Bachelor-Themen

| Thema | Einschätzung  Steve                                                                | Einschätzung Arthur |
|-------|---------------------------------------------------------------------------------|---------------------|
| Implementierung eines Moduls für Lehrpraxisverwaltung | Anforderungen sind implizit in Form einer eigenen MS-Access Datenbank vorhanden | Sinnvolle Erweiterung, gut abgrenzbar von bestehenden Komponenten, Aufwand groß |
| Entwicklung eines Rollen- und Rechtesystems | Im Rahmen der Implementierung des Lehrpraxenmoduls notwendig                    | Sinnvoll. Rollen/Rechtesystem existiert als Grundlage, muss aber sicher an neue Anforderungen angepasst werden. |
| Migration von MS-Access-Datenstruktur in Django-Models | Mapping von MS-Access Datenmodell in Django notwendig                           | Sinnvoll |
| Aufbau eines Dashboards für Statistiken und Berichte | nachrangiges Thema                                                              | Sehr unklares Thema, Wunsch nach visuell schön aufbereitetem Dashboard wurde geäußert, z.B. Anforderungsanalysen mit Stakeholdern aus DEGAM-ForNet denkbar |
| Entwicklung einer API für externe Anbindungen | wichtig aber nachrangig, KI-Schnittstelle wäre hingegen spannend                | Sinnvoll, benötigt aber konkreten Anwendungsfall. KI spannend aber aufwendig, Nutzen unklar, was ist die Vision? |
| Implementierung eines Audit-Logs für Datenänderungen | niedrige Priorität                                                              | Sinnvoll, bisher ungenügend umgesetzt, sehr großes Thema. Aber schon Klärung notwendiger Prozesse und Planung einer Umsetzung wäre sehr hilfreich |
| Aufbau eines Testautomatisierungs-Frameworks | nach Bedarf                                                                     | Sinnvoll - Status Quo: CI/CD-Pipeline mit einigen relevanten Unittests und Vulnerability-Scanning. Höhere Coverage und Integrationstests wären wertvoll. |

### Master-Themen

| Thema | Einschätzung   Steve                       | Einschätzung Arthur |
|-------|--------------------------------------------|---------------------|
| Design eines Plugin-Systems für standortspezifische Erweiterungen | Das wäre m.M. gut und wichtig              | Stimme ich zu, meiner Meinung nach das wichtigste Thema! |
| Strategie für Data-Sync zwischen verteilten Instanzen | nachrangig                                 | War bisher nicht vorgesehen, Aggregation geplant über das DEGAM-ForNet-Portal. |
| Evaluation von Microservices vs. Monolith für dieses Szenario | Spannende Frage                            | Verstehe ich nicht - ZFM ist Monolith, Data-Sync wäre Schnittstelle zwischen Instanzen? Oder geht es um die Frage "eine Instanz pro Standort" vs "eine Instanz für alle"? |
| Entwicklung eines Governance-Modells für dezentrale OSS-Entwicklung | Wichtiges Thema                            | Wichtig, sollten aber das Rad nicht neu erfinden. Sehe das als Recherchethema, um bestehende Ansätze zu sammeln und zu evaluieren. |
| Automatisierte Code-Qualitäts-Sicherung und Review-Prozesse | Wäre dann auch gut                         | Sinnvoll, aber auch hier sollten wir uns an existierenden Standards orientieren. Ich bin mir nicht sicher, ob das Thema genug für eine Masterarbeit hergibt. |
| Konzept für Datenbank-Schema-Evolution ohne Downtime | Wäre hier wahrscheinlich nicht soo wichtig | Nicht sinnvoll, der Nutzen steht in keinem Verhältnis zum hohen Umsetzungsaufwand |


## Alternative Anstellung als SHK 

Falls sich eine Entwicklung über das Konzept Abschlussarbeiten nicht anbietet, besteht die Möglichkeit einer direkten Anstellung als SHK.

### Rahmenbedingungen
 - Studensatz von 15,20€
 - theoretisch maximal 19h die Woche
 - Mindestanstellungsdauer von 1 Jahr


 ### KI Aufgabe


 Erstelle eine Ausschreibungstext adressiert an Studenten, welche die Aufgabe als SHK erledigen sollen.

 Erstelle einen Text der die Aufgabe an potenzielle Betreuer in den informatischen Instituten von Hochschulen erklärt und nach Einer Einschätzung der Eignung für Abschlussarbeiten fragt sowie die Bereitschaft der potenziellen Betreuer.

 speichere die beiden Text in 'Ausschreibung_Student.md' bzw in Ausschreibung_Abschluss.md'