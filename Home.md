Schreibabenteuer DemusOpalium Wiki

Dieses Wiki dokumentiert das Konzept, die Features, Implementierungsdetails, Bugfixes und zukünftigen Erweiterungen von Schreibabenteuer DemusOpalium – einem interaktiven Schreibspiel, das Kreativität und Tippgeschwindigkeit spielerisch fördert. Die Dokumentation richtet sich an Entwickler, Mitwirkende und Interessierte.
1. Überblick
Projektbeschreibung

Schreibabenteuer DemusOpalium ist eine Open‑Source-Webanwendung, die den Spieler in verschiedene Schreibmodi eintauchen lässt – von freiem Schreiben über herausfordernde Copy Challenges bis hin zu spannenden Bosskämpfen im Adventure-Modus. Ziel ist es, den Schreibfluss zu fördern, die Tippgeschwindigkeit zu steigern und gleichzeitig durch Gamification-Elemente wie XP, Wissenspunkte, Achievements und ein Shop‑System für kosmetische Upgrades zu motivieren.
Zielsetzung

    Kreatives Schreiben fördern: Verschiedene Modi (Freewrite, Hardcore, Kreativ, Adventure, Copy Challenge) bieten unterschiedliche Herausforderungen.

    Gamification: Durch XP, Level‑System, Wissenspunkte (ehemals Credits) und Achievements wird der Fortschritt belohnt.

    Personalisierung: Spieler können ihr Profil individuell anpassen, Items im Shop erwerben und ihr Inventar verwalten.

    Open Source & Community: Das Projekt ist quelloffen, sodass Beiträge, Feedback und Erweiterungen von der Community willkommen sind.

2. Inhalte & Funktionen
2.1 Spielmodi

    Freewrite: Unbegrenztes, freies Schreiben ohne Strafmechanismen.

    Hardcore: Inaktivität oder Fehler führen zum Löschen des gesamten Textes.

    Kreativ: Ein Schreibimpuls-Popup (mit Countdown) inspiriert den kreativen Schreibfluss.

    Adventure-Modus: Hier kämpft der Spieler gegen den „Wort-Boss“. Durch das Schreiben (inklusive Hot‑Streak-Boni) wird der Boss Schaden zugefügt. Bei Sieg gibt es Bonus-XP und spezielle Rewards.

    Copy Challenge: Der Spieler muss einen vorgegebenen Satz exakt nachtippen. Die Punktevergabe basiert auf Genauigkeit, Tippgeschwindigkeit und erreichten Copy Scores.

2.2 Profil & Inventar

    Profilbereich: Anzeige von Spielername, Rang (Bronze, Silber, Gold – basierend auf gesammelten XP) und aktuellen Wissenspunkten.

    Namensänderung: Direkte Möglichkeit zur Änderung des Profilnamens.

    Inventar: Übersicht der gekauften Items (Profilbilder, „Glücksbringer“ – ehemals Cursoren) und deren Aktivierung im Spiel.

2.3 Shop & Belohnungssystem

    Shop: Spieler können mit ihren Wissenspunkten neue Profilbilder, Glücksbringer und weitere kosmetische Upgrades kaufen.

    Belohnungen: Erfolge und Achievements werden dynamisch freigeschaltet (z. B. Bronze, Silber, Gold) und mit animierten Popups angezeigt.

    Levelsystem: Mit jedem Level-Up werden Bonus-Wissenspunkte sowie spezielle Rewards freigeschaltet.

2.4 Satzbibliotheken & Copy Challenge

    Satzbibliotheken: Unterschiedliche Kategorien (Standard, Realschule, Gymnasium, Medizin, Bank, Tierwelt) mit jeweils Sätzen in den Schwierigkeitsgraden Easy, Normal und Hard.

    Copy Challenge: Zufällige Auswahl eines Ziel-Satzes aus der Bibliothek, exakte Texteingabe erforderlich. Bei korrekter Eingabe werden Punkte, XP und Copy Achievements vergeben.

2.5 Timer & Session-Management

    Session-Steuerung: Start einer Schreibsession (per Enter-Taste), Timer-Countdown, dynamische Aktualisierung von Wortanzahl, WPM (Wörter pro Minute) und APM (Tastenanschläge pro Minute).

    Idle-Warnungen: Visuelle und akustische Hinweise bei zu langer Inaktivität (im Hardcore-Modus führt dies zum Löschen des Textes).

2.6 Boss-Kampfsystem (Adventure-Modus)

    Boss-Initialisierung: Ein „Wort-Boss“ mit definierten Lebenspunkten wird gestartet.

    Schadensberechnung: Der Schaden basiert auf der geschriebenen Wortlänge, ergänzt durch Hot‑Streak-Boni (zusätzlich durch Bonuswürfel, z. B. rollBonus()).

    Belohnung: Bei Boss-Sieg werden zusätzliche XP, Wissenspunkte und spezielle Rewards (z. B. Emoji-Profile) vergeben.

3. Technische Details
3.1 Architektur & Technologie-Stack

    Frontend: HTML, CSS und JavaScript (mit responsivem Design, Google Fonts und Animate.css)

    Modularität: Der Code ist in logische Module gegliedert (UI, Logik, Datenhaltung), um Wartbarkeit und Erweiterbarkeit zu gewährleisten.

    Lokaler Speicher: Verwendung von Local Storage zur Speicherung von Profilen, Leaderboard-Daten und Inventar.

    Mehrsprachigkeit: Übersetzungsobjekte unterstützen aktuell Deutsch, Englisch und Kiswahili.

3.2 Sicherheitsmaßnahmen

    Profilvalidierung: Beim Speichern des Benutzerprofils wird eine Checksumme (inkl. Inventardaten) generiert, um Manipulationen zu verhindern.

    Anti-Cheat: Copy-Paste wird in den Schreibbereichen blockiert, um Schummeln zu vermeiden.

4. Bugfixes & Verbesserungen
Bekannte und behobene Probleme

    Modal-Problem: Das Info-Popup wurde überarbeitet – es erscheint jetzt nur auf Klick und schließt sich zuverlässig.

    Copy Challenge: Probleme beim Reset (gleicher Satz wurde wiederholt) und Start per Enter-Taste wurden behoben, sodass stets ein neuer Satz generiert wird.

    Adventure-Modus: Fehler in der Punktevergabe nach Boss-Sieg wurden korrigiert (XP und Wissenspunkte werden nun korrekt zugewiesen).

Code-Cleanup

    Redundante CSS-Deklarationen wurden entfernt und der Code klar strukturiert.

    Funktionen für Timer, Session-Management, Shop, Profilverwaltung und die verschiedenen Spielmodi sind modular und gut dokumentiert.

5. Erweiterungen & Zukunft
Zukünftige Features

    Erweiterung der Satzbibliotheken: Mehr Kategorien und zusätzliche Sätze in unterschiedlichen Schwierigkeitsgraden.

    Neue Spielmodi: Weitere Modi oder Anpassungen bestehender Modi basierend auf Nutzerfeedback.

    Backend-Integration: Möglichkeit, Fortschritte, Profile und Leaderboards persistent auf einem Server zu speichern.

    Multilingualer Support: Vollständige Implementierung eines Sprachschalters (DE/EN/SW und weitere Sprachen).

    Erweiterte Achievements: Zusätzliche Belohnungen, visuelle Animationen und ein erweitertes Ranking-System.

    Community-Features: Integration von sozialen Funktionen wie Freundeslisten und globalen Leaderboards.

6. Roadmap & Contributing
Roadmap

    Kurzfristig: Fertigstellung des mehrsprachigen Systems, Optimierung der UI für mobile Geräte, weitere Bugfixes.

    Mittelfristig: Einführung neuer Spielmodi, Backend-Anbindung für persistente Daten, erweiterte Achievements.

    Langfristig: Ausbau der Community-Funktionen, Integration von Social-Features und eventuell ein globales Ranking.

Contributing

Beiträge und Pull Requests sind willkommen! Bitte befolge die im CONTRIBUTING.md beschriebenen Richtlinien, um sicherzustellen, dass alle Änderungen konsistent und gut dokumentiert sind.
7. Ressourcen & Dokumentation

    [Repository Link](https://github.com/DemusOpalium/TastaturAbenteuer)

    [Issues & Bugtracker](https://github.com/DemusOpalium/TastaturAbenteuer/issues)

    CONTRIBUTING.md

    Weitere Dokumentationen: Detaillierte technische Dokumente, Code-Snippets und API-Beschreibungen befinden sich im /docs-Verzeichnis des Repositories.

8. Abschließende Worte

„Schreibabenteuer DemusOpalium“ kombiniert kreatives Schreiben mit interaktiven, spielerischen Elementen – ein Projekt, das sich kontinuierlich weiterentwickelt. Dieses Wiki soll allen Mitwirkenden und Nutzern als lebendige Dokumentation dienen, um den aktuellen Stand des Projekts nachzuvollziehen, Ideen zu teilen und gemeinsam an weiteren Verbesserungen zu arbeiten.

Viel Spaß beim Schreiben, Entwickeln und Mitgestalten!
