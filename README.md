# Pollapp

Pollapp ist eine Angular-Anwendung zum Erstellen und Ausfüllen von Umfragen. Auf der Startseite lassen sich neue Umfragen anlegen, laufende und abgelaufene Umfragen filtern und einzelne Umfragen beantworten. Antworten und Ergebnisse liegen in Supabase.

## Funktionen

- Startseite mit Einstieg „Collect Feedback, Unlock Ideas“
- Liste der drei Umfragen, die als Nächstes enden
- Alle Umfragen, filterbar nach aktiv oder abgelaufen und nach Kategorie
- Neue Umfrage als Dialog: Name, Kategorie, optionales Enddatum, Beschreibung
- Bis zu 6 Fragen mit je bis zu 6 Antwortoptionen
- Einzelfrage oder Mehrfachauswahl, mindestens zwei Antworten pro Frage
- Detailseite unter `/survey/:id` zum Ausfüllen
- Live-Ergebnisse als Prozentbalken
- Abgelaufene Umfragen lassen sich nicht mehr beantworten

Kategorien:

- Team activity
- Health & Wellness
- Gaming & Entertainment
- Education & Learning
- Lifestyle & Preferences
- Technology & Innovation

## Technologien

- Angular 21
- TypeScript
- SCSS
- Supabase
- RxJS

## Projekt starten

Abhängigkeiten installieren:

```bash
npm install
```

Entwicklungsserver starten. Die App öffnet sich unter `http://localhost:4200/`.

```bash
npm start
```

Produktionsbuild:

```bash
npm run build
```

Tests:

```bash
npm test
```

## Konfiguration

Supabase-URL und Schlüssel stehen in `src/environments/environment.ts`:

```ts
export const environment = {
  production: false,
  supabaseUrl: 'https://<project>.supabase.co',
  supabaseKey: '<anon-key>',
};
```

Der Client wird in `src/app/supabase.ts` erzeugt. Die App erwartet diese Tabellen:

| Tabelle | Inhalt |
| --- | --- |
| `surveys` | Name, Kategorie, Beschreibung, Status, Enddatum (`end_data`) |
| `question` | Fragetext, Mehrfachauswahl, Reihenfolge, Antwortoptionen |
| `answer` | gewählte Option je Frage (`survey_id`, `question_id`, `option_index`) |

## Aufbau

```text
src/app
├── layout/header          Kopfzeile und „Create Survey“
├── main_page              Startseite, bald endende und alle Umfragen
├── new_survey             Dialog zum Anlegen einer Umfrage
├── survey_detail          Ausfüllen und Ergebnisse
└── shared                 SurveyService und Datenmodelle
```

Routen:

| Pfad | Seite |
| --- | --- |
| `/` | Startseite |
| `/survey/:id` | Umfrage mit Ergebnissen |

Der Erstellen-Dialog ist kein eigener Pfad. Er liegt über der Startseite.
