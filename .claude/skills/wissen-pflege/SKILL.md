---
name: wissen-pflege
description: WISSEN.md des Repos aktualisieren — nach jeder substanziellen Code-Änderung, VOR dem Commit. Nutzen, wenn Features, Architektur oder Verhalten sich geändert haben, oder wenn nach dem "Stand der App" gefragt wird.
---

# WISSEN.md pflegen

`WISSEN.md` (Repo-Root) ist die destillierte Wissensseite dieser App. Das Backend des
persönlichen Assistenten spiegelt sie bei jedem Push automatisch in seine Wissensbasis
(`wiki/apps/<repo>.md`, siehe Plan-Gedaechtnis.md) — **ohne LLM-Kosten**. Deshalb passiert
die Destillation hier, in der Claude-Code-Session, wo der Kontext ohnehin schon ist.
Pushes ohne WISSEN.md-Update landen beim Assistenten nur als rohe Commit-Zeilen.

## Wann aktualisieren

- Neues Feature, entfernte Funktionalität, geändertes Verhalten
- API-/Schema-/Konfig-Änderungen, neue Integrationen oder Abhängigkeiten
- Architektur- oder Grundsatzentscheidungen
- NICHT nötig: reine Doku-/Kommentar-Änderungen, Formatierung, triviale Fixes ohne Verhaltensänderung

## Wie

1. `WISSEN.md` lesen. Feste Abschnitte: **Überblick · Aktueller Stand · Architektur-Notizen ·
   Letzte Änderungen · Offene Punkte**.
2. **Aktualisieren statt duplizieren** — veraltete Aussagen korrigieren oder löschen.
3. **Letzte Änderungen**: neue Zeile OBEN einfügen (`- YYYY-MM-DD: <was sich geändert hat>`),
   Liste auf max. 10 Einträge kürzen.
4. **Aktueller Stand** muss nach dem Update stimmen — das liest der Assistent, wenn der Nutzer
   fragt „wo steht die App?".
5. Kompakt halten (Soft-Cap ~150 Zeilen): Prosa fürs Warum, keine Code-Listings,
   **niemals Secrets/Tokens/Zugangsdaten**.
6. WISSEN.md **im selben Commit** wie die Änderung committen.
