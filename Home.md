Welcome to the note-cli wiki!
# Architektur und Aufbau

`note-cli` ist ein kleines Kommandozeilenwerkzeug zum Speichern und Verwalten von Notizen. Das Tool ist als einzelnes Bash-Skript umgesetzt und benötigt außerhalb der Standardwerkzeuge keine Bibliotheken.

## Repository-Aufbau

| Datei | Aufgabe |
| --- | --- |
| `note` | Hauptprogramm und einziger Quellcode; enthält Befehlsauswertung, Hash-Erzeugung und Dateioperationen |
| `README.md` | Installation, grundlegende Verwendung und Beispiele |
| `.gitignore` | Schließt `.notes/` und `.DS_Store` aus der Versionsverwaltung aus |
| `test.md` | Momentan leere Datei im Repository |

Das Laufzeitverzeichnis `.notes/db/` gehört nicht zum Repository. Es wird beim Hinzufügen einer Notiz relativ zum aktuellen Arbeitsverzeichnis erzeugt.

## Befehlsablauf

Der Einstiegspunkt ist `main` in `note`:

```text
Shell
  -> main()
     -> add  -> cmd_add()  -> hash_content() -> .notes/db/<hash>
     -> list -> cmd_list() -> Ausgabe aller gespeicherten Notizen
     -> delete -> cmd_delete() -> Loeschen einer Notizdatei
     -> sonstiger Befehl oder fehlende Argumente -> usage()
```

Beim Start prüft `main`, ob mindestens ein Argument vorhanden ist. Danach wird das erste Argument als Unterbefehl ausgewertet:

- `add`: akzeptiert beliebig viele Argumente und setzt sie mit Leerzeichen getrennt zusammen.
- `list`: liest alle Dateien unter `.notes/db/`.
- `delete`: erwartet einen vollständigen Hash als Argument.
- Alle anderen Befehle oder fehlende Argumente führen zur Ausgabe der Verwendung und einem Fehlerstatus.