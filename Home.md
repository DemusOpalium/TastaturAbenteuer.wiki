Schreibabenteuer DemusOpalium

Erstellt am: 27. März 2025

Projektbeschreibung:
Schreibabenteuer DemusOpalium ist ein interaktives, webbasiertes Schreibspiel, das Spieler in verschiedene Modi (Freewrite, Hardcore, Kreativ, Adventure, Copy Challenge) eintauchen lässt. Ziel des Projekts ist es, den Schreibfluss zu fördern, die Tippgeschwindigkeit spielerisch zu trainieren und durch ein umfangreiches Belohnungssystem – inklusive XP, Wissenspunkten und freischaltbaren Rewards – zu motivieren. Dabei können Spieler ihr Profil personalisieren, Items im Shop erwerben und ihren Fortschritt über ein lokales Leaderboard verfolgen.
Inhaltsverzeichnis

    [Projektüberblick](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#projekt%C3%BCberblick)

    [Kernfunktionen](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#kernfunktionen)

        [Spielmodi](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#spielmodi)

        [Punktesystem & Level-Up](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#punktesystem--level-up)

        [Profil, Shop & Inventar](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#profil-shop--inventar)

    [Benutzeroberfläche und Design](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#benutzeroberfl%C3%A4che-und-design)

        [Themes und Schriftarten](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#themes-und-schriftarten)

        [Statusleiste und Steuerungselemente](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#statusleiste-und-steuerungselemente)

    [Technische Umsetzung](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#technische-umsetzung)

        [Code-Struktur & Frontend](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#code-struktur--frontend)

        [Satzbibliotheken](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#satzbibliotheken)

        [Session-Management und Timer](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#session-management-und-timer)

    [Bugfixes und Code-Optimierungen](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#bugfixes-und-code-optimierungen)

    [Erweiterungsmöglichkeiten und zukünftige Features](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#erweiterungsm%C3%B6glichkeiten-und-zuk%C3%BCnftige-features)

    [Mehrsprachigkeit](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#mehrsprachigkeit)

    [Dokumentations- und Community-Ressourcen](https://github.com/DemusOpalium/TastaturAbenteuer/wiki/Home/_edit#dokumentations--und-community-ressourcen)

1. Projektüberblick

"Schreibabenteuer DemusOpalium" wurde entwickelt, um den kreativen Schreibprozess spielerisch zu fördern. Neben klassischen Schreibübungen (Freewrite) bietet das Spiel herausfordernde Modi wie den Hardcore-Modus (bei Inaktivität wird der Text gelöscht), den Adventure-Modus (Kampf gegen einen „Wort-Boss“ mit dynamischer Schadensberechnung) sowie den Copy Challenge-Modus, in dem exakt vorgegebene Sätze nachgetippt werden müssen.

Das Projekt umfasst darüber hinaus:

    Ein Belohnungssystem (XP, Wissenspunkte, Level-Up, Rewards)

    Ein Profil- und Inventarsystem zur Personalisierung (Profilbilder, Glücksbringer)

    Ein Shop, in dem Items erworben werden können

    Ein Leaderboard zur Anzeige der besten Ergebnisse

    Eine Mehrsprachigkeit (Deutsch, Englisch, Kiswahili)

2. Kernfunktionen
Spielmodi

    Freewrite:
    Ungehindertes, freies Schreiben ohne jegliche Strafen oder Inaktivitätsmaßnahmen.

    Hardcore:
    Jede Inaktivität oder Fehler führt zum Löschen des bisherigen Textes – ein Modus für die besonders motivierten Schreiber.

    Kreativ:
    Beim Starten der Session wird ein zufälliger Schreibimpuls (Prompt) eingeblendet, der für 10–20 Sekunden erscheint, ohne den Schreibfluss zu blockieren.

    Adventure:
    Spieler treten gegen einen „Wort-Boss“ an. Durch das Schreiben (inklusive Hot-Streak-Boni) wird dem Boss Schaden zugefügt. Bei dessen Niederlage erhalten die Spieler Bonus-XP und besondere Rewards.

    Copy Challenge:
    Der Spieler muss einen vorgegebenen Satz exakt nachtippen. Korrekte Eingaben erhöhen den Copy Score und schalten Erfolge (Bronze, Silber, Gold) frei.

Punktesystem & Level-Up

    XP & Wissenspunkte:

        XP werden durch das Erreichen von Wortzielen und das fehlerfreie Schreiben vergeben.

        Wissenspunkte dienen als In-Game-Währung für den Shop.

    Level-Up:
    Bei Erreichen bestimmter XP-Schwellen steigen Spieler im Level auf, was zusätzlich zu Bonus-Wissenspunkten und freigeschalteten Rewards (z. B. Emoji-Profile) führt.

    Kombinationseffekte:
    Bonuspunkte werden bei hoher Tippgeschwindigkeit (WPM) und fehlerfreiem Tippen (Combo-Boni) sowie im Adventure-Modus (Hot-Streak und Bonuswürfel) vergeben.

Profil, Shop & Inventar

    Profil:
    Zeigt den Spielernamen, den aktuellen Rang (z. B. Bronze, Silber, Gold) sowie die gesammelten Wissenspunkte an.

    Namensänderung:
    Nutzer können ihren Spielernamen über ein Eingabefeld ändern.

    Shop:
    Zwei Bereiche – einer für Profilbilder und einer für „Glücksbringer“ (früher Cursoren) – in denen Items gegen Wissenspunkte erworben werden können.

    Inventar:
    Gekaufte Items werden im Inventar gespeichert und können jederzeit aktiviert werden.

3. Benutzeroberfläche und Design
Themes und Schriftarten

Die Benutzeroberfläche unterstützt mehrere Themes, die per Dropdown ausgewählt werden können. Verfügbare Themes sind:

    Dark

    Light

    Vintage

    Neon

    Pastel

    Ocean

    Forest

    Sunset

Zudem können verschiedene Schriftarten gewählt werden (Roboto, Lora, Merriweather, Open Sans, Courier New), um das Layout individuell anzupassen.
Statusleiste und Steuerungselemente

    Statusleiste:
    Zeigt wichtige Informationen wie verbleibende Zeit, Wortanzahl, Zielvorgabe, XP, Level, WPM, APM, Hot-Streak und – im Copy Challenge-Modus – den Copy Score an.

    Steuerungselemente:
    Dropdowns und Buttons zur Auswahl des Modus, der Zeitdauer, des Schwierigkeitsgrades sowie der Kategorie (Standard, Realschule, Gymnasium, Medizin, Bank, Tierwelt, Code/Python). Zudem gibt es Buttons zum Starten, Resetten und für den Aufruf des Schreibimpuls-Popups.

    Modal & Info-Bereich:
    Ein Info-Button öffnet ein Modal mit Projektübersicht, Spielregeln und Hinweisen (z. B. kein Copy-Paste).

4. Technische Umsetzung
Code-Struktur & Frontend

Der Code gliedert sich in folgende Bereiche:

    HTML:
    Enthält die Struktur für Profil, Shop, Inventar, Schreibbereich, Modal, Statusleiste, Steuerungselemente, Leaderboard, Achievements und weitere UI-Komponenten.

    CSS:
    Definiert Basis-Reset, Layouts, Themes, Animationen (z. B. für Würfel-Popups, Hot-Streak-Indikatoren) sowie responsive Design-Anpassungen.

    JavaScript:
    Verantwortlich für:

        Übersetzungsobjekt und Sprachumschaltung (DE, EN, SW)

        Session-Management (Timer, Wortzählung, Inaktivitätswarnung)

        Verwaltung des Punktesystems, XP- und Level-Berechnung

        Shop-, Profil- und Inventarfunktionen (inklusive Checksumme-Sicherheit)

        Modus-spezifische Logik (Adventure-Modus, Copy Challenge)

        Dynamische UI-Anpassungen (Themes, Schriftarten)

Satzbibliotheken

Die Satzbibliotheken sind modular aufgebaut und unterteilt in Kategorien:

    Standard (mit den Schwierigkeitsgraden: easy, normal, hard)

    Realschule

    Gymnasium

    Medizin

    Bank

    Tierwelt

    Code/Python (als zusätzliche Lernsektion)

Beispiel:

    Standard – easy: Enthält einfache, kurze Sätze wie „Der Vogel singt im Morgenlicht.“

    Standard – hard: Enthält komplexe, poetische Sätze zur Steigerung der Herausforderung.

Session-Management und Timer

    Session-Start:
    Der Spieler startet eine Session, indem er auf „Spiel vorbereiten“ klickt oder per Enter-Taste den Start signalisiert.

    Timer:
    Ein JavaScript-Intervall zählt die verbleibende Zeit (basierend auf der Auswahl des Zeitmodus, z. B. 5 Minuten).

    Inaktivitätswarnungen:
    Wird der Schreibbereich zu lange inaktiv, wird dieser visuell hervorgehoben (Shake-Animation, Farbwechsel) und – im Hardcore-Modus – wird der Text gelöscht.

5. Bugfixes und Code-Optimierungen

Im Laufe der Entwicklung wurden diverse Bugs behoben und Optimierungen vorgenommen:

    Modal-Problem:
    Doppelte CSS-Deklarationen bezüglich der Display-Eigenschaften wurden bereinigt, sodass das Info-Popup nur bei Bedarf (per Button) sichtbar wird.

    Copy Challenge:
    Probleme beim Reset (gleicher Satz wurde mehrfach verwendet) wurden durch Zufallsauswahl in der Funktion generateCopySentence() gelöst.

    Profil-Speicherung:
    Ein Prüfsummen-Mechanismus wurde implementiert, um Manipulationen beim Laden von Profilen zu verhindern.

    Hot-Streak und Bonuswürfel:
    Die Logik für zusätzliche Boni bei schnellem Tippen wurde optimiert, einschließlich eines animierten Würfel-Popups.

    Code-Cleanup:
    Redundante CSS- und JavaScript-Elemente wurden entfernt, um die Lesbarkeit und Wartbarkeit zu verbessern.

6. Erweiterungsmöglichkeiten und zukünftige Features

Geplante Erweiterungen und Ideen:

    Erweiterung der Satzbibliotheken:
    Zusätzliche Kategorien und Schwierigkeitsgrade, um den Copy Challenge-Modus noch abwechslungsreicher zu gestalten.

    Neue Spielmodi:
    Mögliche Integration weiterer Modi oder Anpassung bestehender Modi basierend auf Nutzerfeedback.

    Backend-Integration:
    Eine Serveranbindung zur persistenten Speicherung von Profilen, Highscores und Fortschritten.

    Erweiterte Mehrsprachigkeit:
    Weitere Sprachen hinzufügen, um das Spiel einem internationalen Publikum zugänglich zu machen.

    Optimierung der Performance:
    Weitere Code-Optimierungen und Ladezeitverbesserungen.

    Soziale Features:
    Integration von Freundeslisten, Chat- oder Kommentarfunktionen und Online-Leaderboards zur Förderung der Community.

7. Mehrsprachigkeit

Das Spiel unterstützt aktuell drei Sprachen:

    Deutsch (de)

    Englisch (en)

    Swahili (sw)

Die Sprachumschaltung erfolgt über einen fix positionierten Button (oben links) und aktualisiert dynamisch alle Textelemente im Interface. Das Übersetzungsobjekt im JavaScript-Code enthält alle relevanten Schlüssel für die unterschiedlichen Sprachen.
8. Dokumentations- und Community-Ressourcen

    GitHub Repository:
    Der gesamte Quellcode ist als Open Source verfügbar. Beiträge (Bugreports, Pull Requests, Feature-Vorschläge) sind ausdrücklich erwünscht.

    Wiki-Struktur:
    Dieses Dokument dient als Grundlage für das GitHub Wiki und wird fortlaufend um neue Funktionen, Bugfixes und Erweiterungen ergänzt.

    Community-Feedback:
    Nutzer und Entwickler werden ermutigt, ihre Erfahrungen zu teilen und zur Weiterentwicklung des Projekts beizutragen.

    Changelog:
    Alle Änderungen werden versioniert und in einem Changelog dokumentiert (z. B. Datum, umgesetzte Features, Bugfixes).

„Schreibabenteuer DemusOpalium“ kombiniert kreatives Schreiben mit interaktiven, spielerischen Elementen – ein Projekt, das sich kontinuierlich weiterentwickelt. Dieses Wiki soll allen Mitwirkenden und Nutzern als lebendige Dokumentation dienen, um den aktuellen Stand des Projekts nachzuvollziehen, Ideen zu teilen und gemeinsam an weiteren Verbesserungen zu arbeiten.

Viel Spaß beim Schreiben, Entwickeln und Mitgestalten!
