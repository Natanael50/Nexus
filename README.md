# NEXUS — Centro de Mando Humano + IA

> "Ver todo. Aprobar lo importante. Deshacer cualquier cosa."

Centro de mando local-first para equipos de humanos y agentes de IA: proyectos,
editor colaborativo (CRDT), ejecuciones de agentes con aprobación humana,
checkpoints y deshacer, y pasarela de modelos con costos reales.

## Stack

- Next.js 16 + React 19 + TypeScript + Tailwind 4 + shadcn/ui — app de una sola
  página `/` con zustand y deep-links por hash
- Prisma + SQLite (`db/custom.db`), ejecutado con Bun
- Mini-servicios (D-016, comparten el mismo Prisma): realtime `:3003`,
  terminal `:3004`, collab `:3005` (Hocuspocus), runner `:3006`
- Monaco Editor 0.52.2 local (AMD) para el editor de archivos

## Arranque rápido

```bash
bun install
cp .env.example .env          # DATABASE_URL con ruta absoluta
bunx prisma db push           # crea el esquema (nunca --accept-data-loss)
bun prisma/seed.ts            # demo opcional (ana@nexus.local / nexus1234)
bun run dev                   # http://localhost:3000
```

Producción local: `bun run build` y `bun run start`.

## Restaurar Monaco vendido

`public/monaco/` (~14 MB) no viaja en el repo. Se restaura desde la
dependencia ya instalada:

```bash
mkdir -p public/monaco && cp -r node_modules/monaco-editor/min/vs public/monaco/vs
```

## Seguridad y secretos (no incluidos en este repo)

- `.env` — local; usa `.env.example` como plantilla.
- `db/.nexus-master-key` y `db/.nexus-internal-secret` — se regeneran al primer
  arranque (D-014, local-first).
- `db/*.db` — bases de datos locales y respaldos por fase.

## Documentación del proyecto

- `docs/STATE.md` — estado vivo por fase.
- `docs/DECISIONS.md` — decisiones arquitectónicas (D-xxx).
- `docs/SCHEMA.md` — esquema de datos regenerado.
