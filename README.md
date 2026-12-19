# Lokales Coden

![Ablauf von Lokales Coden](docs/bilder/ablauf.png)

Arbeitsweise für ein lokales Modell, das in einem Projektordner programmiert (aos CLI mit
Qwen3.6 auf `llama-server`). Die Regeln sind absichtlich klein und streng: erst lesen, dann
planen, ein Modul nach dem anderen bauen, nach jeder Änderung testen und Erfolg nur mit
grünem Testlauf melden.

## Grundregeln

- **Erst lesen, dann schreiben.** Aufgabe und jede betroffene Datei öffnen, bevor Code
  entsteht.
- **Ein Modul pro Schritt.** Schreiben, Test ergänzen, Test laufen lassen, Fehler sofort
  beheben.
- **Beweis statt Behauptung.** „Fertig“ gilt nur nach einem grünen Lauf mit konkreten Zahlen
  wie `Tests: 7/7 bestanden`.
- **Keine erfundenen APIs.** Nur nutzen, was im Projekt oder in der Laufzeit nachweislich
  vorhanden ist; im Zweifel mit einem kurzen Befehl prüfen.
- **Drei Fehlversuche.** Bleibt derselbe Test nach drei Korrekturen rot, aufhören, das
  Problem festhalten und an ein stärkeres Modell oder den Nutzer übergeben.
- **Vorgegebene Tests sind die Spezifikation.** Tests nicht abschwächen, um grün zu werden.
- **Nichts löschen.** Dateien mit `edit_file` ändern statt löschen.
- **Einstiegspunkte wirklich starten.** CLI oder Server einmal mit einem echten Aufruf in
  einem frischen Ordner starten und die Ausgabe lesen.

## Ablauf

1. **Verstehen** – Aufgabe lesen, offene Fragen klären.
2. **Überblick** – Projektstruktur, vorhandenen Code und Testbefehl suchen.
3. **Plan** – kurze Checkliste: Module, Signaturen, zuständige Tests.
4. **Bauen** – Modul, Test, automatischer Testlauf, Fehler beheben; Sonderfälle wie leere
   Eingaben, fehlende Dateien und Neustarts ausdrücklich testen.
5. **Anschließen** – Einstiegspunkt schreiben und einmal echt starten.
6. **Abgleichen** – jede Anforderung der Aufgabe dem passenden Test zuordnen.
7. **Berichten** – Dateien, Ergebnis, letzte Testzahlen, offene Punkte.

## Installation

Den Ordner `lokales-coden` mit `SKILL.md` in das Skill-Verzeichnis der verwendeten
Agenten-Laufzeit kopieren. Die Beschreibung in `SKILL.md` aktiviert die Arbeitsweise bei
Aufgaben wie „programmier“, „bau das Projekt“, „setz die Aufgabe um“, „fix den Fehler“ oder
bei Coding-Aufgaben in `aos`.

## Geeignet für

Kleine und mittlere Projekte mit klarer Aufgabe und ausführbaren Tests. Die Arbeitsweise
ersetzt keine Architekturentscheidung durch den Menschen: Ziel, Umfang und Grenzen müssen
in der Aufgabe stehen.
