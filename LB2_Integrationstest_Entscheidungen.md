# LB2 Integrationstesting: unsere Entscheidungen

Dieses Dokument hält fest, was wir für den Auftrag LB2 (Modul 450) entschieden haben. Das ausführliche Testkonzept steht in `LB2_Testkonzept_Integration.docx`.

## Testobjekt

Wir testen die ShootingTrackerApplication aus LB1 (Ordner `my-app`). Die Anwendung ist in Java mit Spring Boot und Vaadin geschrieben und speichert alles in einer MySQL-Datenbank (Schema `lab4`, `localhost:3306`). Getestet wird die Integration zwischen dem Programmcode und der Datenbank.

Die Vorgabe von mindestens drei Tabellen ist erfüllt:

| Tabelle | Inhalt |
| --- | --- |
| `sample_person` | Spieler |
| `basketball_stats` | Wurfstatistiken pro Spieler (Fremdschlüssel `player_id`) |
| `basketball_session` | Trainingseinheiten mit Würfen und Treffern |
| `skill` | Skills mit Beschreibung und Videodatei |
| `profile` | Trainingsprofil pro Spieler (`player_id` eindeutig) |
| `profile_skills` | Verbindungstabelle zwischen Profil und Skill |
| `idgenerator` | Sequenz für die IDs |

## Die drei Schwerpunkte

1. Datenbankverbindung
2. Transaktionsprüfungen / CRUD
3. Datenintegrität

### Warum diese drei

Datenbankverbindung: Alle Daten liegen in MySQL. Die Unit-Tests aus LB1 haben die Repositories gemockt, die echte Verbindung hat also noch nie jemand geprüft. Die Zugangsdaten stehen in `application.properties`, und die Anwendung legt beim Start Tabellen an (`ddl-auto=update`, `data.sql`). Das klappt nur mit einer funktionierenden Verbindung.

Transaktionsprüfungen / CRUD: `BasketballStatsService` und `ProfileService` arbeiten mit `@Transactional`, zum Beispiel beim Speichern einer Statistik oder beim Zuweisen eines Skills. Alle Entitäten haben ein `@Version`-Feld für Optimistic Locking, und die `MasterDetailView` fängt die passende Exception ab. Mit Mocks sehen wir nur, dass der Service das Repository aufruft. Ob die Daten wirklich in der Datenbank ankommen, sehen wir so nicht.

Datenintegrität: Die Tabellen hängen über Fremdschlüssel zusammen. Die Regel, dass Treffer nicht grösser als Würfe sein dürfen, steht nur in `BasketballSessionService.calculateHitRate` und nicht in der Datenbank. Ein falscher Eintrag wird gespeichert und führt erst bei der Berechnung der Trefferquote zu einer Exception. Das wollen wir mit echten Daten prüfen.

### Warum nicht die anderen

Fehlerbehandlung prüfen wir innerhalb der drei Schwerpunkte mit, zum Beispiel die Meldung bei nicht erreichbarer Datenbank. Eine Sicherheitsüberprüfung machen wir nicht, weil die Anwendung keinen Login hat und für einen Benutzer auf dem eigenen Rechner gedacht ist. Datenvalidierung behandeln wir im Schwerpunkt Datenintegrität.

## Testumgebung (Kurzfassung)

- Java 21, Spring Boot 3.5.6, Vaadin 24.9.1, Spring Data JPA mit Hibernate
- MySQL 8 mit MySQL Connector/J, Schema `lab4` auf demselben Rechner
- JUnit 5, Mockito, Maven Wrapper, IntelliJ IDEA
- Hardware: noch einzutragen (Gerät, Prozessor, Arbeitsspeicher, Betriebssystem)

## Aufgabenverteilung

| Kriterium im Bewertungsraster | Wer |
| --- | --- |
| Struktur und Formatierung | Noah |
| Beschreibung der Testumgebung | Noah |
| Auswahl der Schwerpunkte und Begründung | Noah |
| Schwerpunkt 1: Testfälle, Durchführung und Resultate | Deshan |
| Schwerpunkt 2: Testfälle, Durchführung und Resultate | Deshan / Aleandro |
| Schwerpunkt 3: Testfälle, Durchführung und Resultate | Aleandro |

Pro Schwerpunkt braucht es 3 bis 5 Testfälle mit eindeutiger ID, In-Scope und Out-of-Scope, Mängelklasse und Beschreibung der Ausführung.

## Mögliche Testideen für die Teammitglieder

Das sind nur Anregungen, die Testfälle müssen noch ausgearbeitet und durchgeführt werden.

- Datenbankverbindung: Start mit laufender Datenbank, Start mit gestoppter Datenbank, Start mit falschem Passwort, Datenbank während des Betriebs stoppen und wieder starten.
- Transaktionsprüfungen / CRUD: Statistik speichern und wieder laden, Statistik ändern und löschen, Skill einem Profil zuweisen und wieder entfernen, Rollback bei einem Fehler, Optimistic Locking mit zwei gleichzeitig geöffneten Spielern.
- Datenintegrität: Statistik ohne Spieler speichern, Spieler mit vorhandenen Statistiken löschen, zweites Profil für denselben Spieler anlegen, Session mit mehr Treffern als Würfen speichern.

## Auffälligkeiten im Code

- `data.sql` legt die Tabelle `profile_skill` an, die Entität `Profile` verwendet aber `profile_skills`. Hibernate erzeugt die zweite Tabelle selbst, die erste bleibt vermutlich ungenutzt.
- `data.sql` enthält keine Tabelle `basketball_stats`, diese entsteht nur durch Hibernate.
- In `application.properties` steht ein Platzhalter als Passwort (`YOUR_MYSQL_PASSWORD`). Jeder muss ihn lokal anpassen, das gehört in die Testvorbedingungen.

## Offene Punkte

- Hardware der Testrechner eintragen.
- Namen der Teammitglieder und die Verteilung der Schwerpunkte bestätigen.
- Abgabe an die Lehrperson am sechsten Unterrichtstag.
