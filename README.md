# Online Pub Quiz

Eine Webseite für Online-Pub-Quizze. Teilnehmer brauchen kein Konto, sie melden sich anonym an. Der Admin meldet sich mit Google an. Gehostet wird die Seite auf GitHub Pages, die Daten liegen in Firebase.

## Dateien

- `index.html`: die Seite (Teilnehmer, Admin, Moderation, Auswertung)
- `config.js`: deine Firebase-Konfiguration (muss ausgefüllt werden)
- `database.rules.json`: die Sicherheitsregeln für die Firebase-Datenbank
- `questions.json`: die 47 Fragen aus der Excel-Datei (über den Admin-Bereich ladbar)

## Einrichtung

### 1. Firebase-Projekt

1. Auf https://console.firebase.google.com ein neues Projekt anlegen. Google Analytics kannst du abschalten.
2. **Build → Realtime Database → Datenbank erstellen.** Den Standort `europe-west1` wählen, dann bleibt die Verbindung in Deutschland schnell. Die Sicherheitsregeln zunächst im Testmodus lassen, du ersetzt sie in Schritt 4.
3. **Build → Authentication → Erste Schritte.** Unter „Anmeldemethode“ zwei Anbieter aktivieren:
   - **Anonym** (für die Teilnehmer)
   - **Google** (für dich als Admin, Support-E-Mail auswählen)
4. **Authentication → Einstellungen → Autorisierte Domains.** Dort `greengrocerx-eng.github.io` hinzufügen (nur die Domain, ohne Pfad). Ohne diesen Eintrag funktioniert die Google-Anmeldung auf GitHub Pages nicht.
5. **Projekteinstellungen → Allgemein → Ihre Apps → Web-App** (das `</>`-Symbol). Eine App registrieren. Die angezeigte Konfiguration kopierst du in `config.js`.
6. **Realtime Database → Regeln.** Den gesamten Inhalt von `database.rules.json` einfügen und veröffentlichen.

### 2. Admin festlegen

1. Die Seite öffnen und oben auf **Admin-Anmeldung** klicken, mit deinem Google-Konto anmelden.
2. In der Firebase-Konsole unter **Authentication → Benutzer** deine UID kopieren.
3. In der **Realtime Database** unter dem Knoten `admins` ein Kind mit dieser UID anlegen und den Wert `true` setzen. Danach lädt die Seite neu, und du siehst den Admin-Bereich.

### 3. GitHub Pages

1. Auf GitHub ein **öffentliches** Repository anlegen (kostenlose Konten brauchen das für GitHub Pages).
2. `index.html`, `config.js`, `database.rules.json`, `questions.json` und `README.md` hochladen.
3. **Settings → Pages → Source: Deploy from a branch → Branch `main`, Ordner `/ (root)`.**
4. Nach etwa einer Minute ist die Seite unter `https://greengrocerx-eng.github.io/pubquizrepository/` erreichbar.

### 4. Vor der Veranstaltung

- Im Admin-Bereich unter **Fragen** auf „Fragen aus questions.json laden“ klicken. Das lädt die 47 Fragen mit Kategorien und Schwierigkeit.
- Den Link an die Teilnehmer schicken. Sie öffnen ihn, wählen Name und Icon und sind angemeldet.

### 5. Nach der Veranstaltung

- **Ergebnisse** → CSV herunterladen.
- **Ergebnisse** → Sitzung zurücksetzen. Das löscht Anmeldungen, Antworten und Ergebnisse. Die Fragen bleiben erhalten.

## Datenschutz und Regeln

- Antworten sind während einer Frage nur für den Teilnehmer selbst und den Admin lesbar. Erst nach „Auflösen“ sehen alle die Antworten.
- Eine Antwort ist nur für die aktuell freigegebene Frage möglich, nur innerhalb der Antwortzeit und nur einmal. Die Zeit misst der Server, nicht das Gerät des Teilnehmers.
- Die Konfiguration in `config.js` ist öffentlich. Das ist bei Firebase so vorgesehen, geschützt wird über die Regeln.
- Die Regeln können nur Teilnehmer schützen, die die Seite benutzen. Wer Firebase-Zugangsdaten hat, kann die Datenbank direkt ansehen. Behalte deshalb die Admin-Liste klein.
