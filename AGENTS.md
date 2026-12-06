# AGENTS.md

Guidance for Codex and other coding agents working in this repository.

**Read `CLAUDE.md` first.** It is the single source of truth for architecture, commands,
data model, API routes, prompt system and deployment. This file only adds agent-specific notes
so the two documents cannot drift apart.

## Coding-Grundregeln

1. **Keine Rückwärtskompatibilität im Code.** Obsoleten Code löschen statt Kompatibilitäts-Shims, Adapter, Feature-Flags oder Rollback-Pfade für alten Code zu schreiben.
   - **Schema-Migrationen bleiben Pflicht:** Notwendige Datenbank-Schema-Migrationen (z. B. Alembic, Prisma, Liquibase) werden weiterhin geschrieben und mitcommittet. Regel 1 betrifft nur Code, nicht das Datenbankschema.
   - **Produktions-Ausnahme (hart):** In Produktivsystemen nie Produktivdaten oder Datenbanktabellen löschen, keine destruktiven Migrationen ohne Backup, und kein Deploy ohne Rückweg (vorherige Revision/Release muss wiederherstellbar sein).
   - Bestehende Destructive-Guards (z. B. kein rsync/robocopy --delete oder /MIR gegen Systemwurzeln oder potenziell leere Ziele) bleiben unverändert in Kraft.
2. **Minimalismus.** Die einfachste Lösung, die den aktuellen Bedarf erfüllt. Nichts Spekulatives für mögliche Zukunftsfälle.
3. **Kleine Schritte.** Kleine, überprüfbare Änderungen; nach jedem Schritt testen/verifizieren.
4. **Modularität.** Klare, kleine Module mit einer Verantwortung; keine Riesendateien.
5. **Das Rad nicht neu erfinden.** Bewährte Libraries, Framework-Features und Plattform-Funktionen nutzen, bevor Eigenes gebaut wird.
6. **Erst prüfen, dann schreiben.** Vor neuem Code im Repo suchen, ob es das schon gibt (Helper, Komponenten, Utilities), und vorhandene Konventionen übernehmen.
7. **Weitsichtige Architektur.** Strukturentscheidungen so treffen, dass sie Wachstum tragen, ohne heute Überbau zu bauen (Regel 2 bleibt vorrangig).
8. **Bewährte Muster kopieren.** Bei Unsicherheit Muster aus ausgereiften Produkten/Referenzprojekten übernehmen statt zu experimentieren.

## Working agreements

- Code, comments, commits, tests and docs are written in English; product copy shown to users is German.
- Run the inner loop before handing work back: `npm run lint && npm run typecheck && npm test`.
- Run `DATABASE_URL=file:./ci.db npm run build` before a release commit.
- Schema changes need a hand-written SQL migration in `prisma/migrations/` plus `npx prisma generate`.
  CI verifies that migrations and `schema.prisma` match (`prisma migrate diff`).
- Never commit `.env`, `.codex-deploy/` (SSH deploy key, deploy config) or `DB-BACKUPS/`.
- Production deploys go through `scripts/deploy.sh <branch>`; the host configuration lives in
  `.codex-deploy/deploy.env` (gitignored).
