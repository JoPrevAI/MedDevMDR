# MedDevMDR

Repository von JoPrevAI, dem Namen nach ein Projekt rund um Medizinprodukte und die
EU-Medizinprodukteverordnung (MDR, Verordnung (EU) 2017/745). Das Repo wurde am
23.02.2026 angelegt und ist bislang leer — dieser Commit ist der erste Inhalt.

## Überblick

- Noch kein Code, keine README, keine Doku vorhanden; Zweck und Stack sind noch
  nicht festgelegt bzw. nirgends dokumentiert.
- Der Repo-Name deutet auf ein Vorhaben im Bereich Medical Devices / MDR-Compliance
  hin (z. B. Regulatorik, technische Dokumentation oder ein Tool dazu) — das ist
  eine Ableitung aus dem Namen, nicht aus Inhalten.
- Öffentliches GitHub-Repo ohne Beschreibung; Default-Branch: `main`.

## Aktueller Stand

- Das Repo enthält ausschließlich die Wissenspflege-Ausstattung des persönlichen
  Assistenten: diese `WISSEN.md`, eine `CLAUDE.md` mit Pflege-Regel und den Skill
  `.claude/skills/wissen-pflege/`.
- Es gibt noch keine Funktionalität — nichts „funktioniert" oder „funktioniert
  nicht", weil noch kein Projektinhalt existiert.
- Zuletzt (und einzig) gearbeitet wurde an: Einrichtung der Wissenspflege
  (04.07.2026).

## Architektur-Notizen

- Noch keine Architekturentscheidungen getroffen.
- Konvention ab jetzt: `WISSEN.md` im Repo-Root ist die destillierte Wissensseite
  des Projekts. Der persönliche Assistent von Johannes spiegelt sie bei jedem Push
  automatisch (tokenfrei) in seine Wissensbasis.
- `CLAUDE.md` verpflichtet Claude Code, `WISSEN.md` bei substanziellen Änderungen
  vor dem Commit zu aktualisieren; das Vorgehen steht im Skill
  `.claude/skills/wissen-pflege/SKILL.md`.
- Verzeichnisse: bislang nur `.claude/` (Tooling); Quellcode-Struktur entsteht mit
  dem ersten inhaltlichen Commit.

## Letzte Änderungen

- 2026-07-04: Wissenspflege eingerichtet — WISSEN.md, CLAUDE.md-Regel und Skill
  `wissen-pflege` als erster Commit des Repos.

## Offene Punkte

- Projektzweck, Zielgruppe und Scope definieren und in README/WISSEN.md festhalten.
- Tech-Stack wählen und Grundgerüst (Quellcode, Build, Tests) anlegen.
- GitHub-Repo-Beschreibung ergänzen.
- Nach dem ersten inhaltlichen Stand: Überblick, Aktueller Stand und
  Architektur-Notizen in dieser Datei ersetzen (aktuell Platzhalter für ein
  leeres Repo).
