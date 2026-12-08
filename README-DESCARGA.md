# NEXUS — Centro de Mando Local
Código fuente completo del proyecto (sin `node_modules`, sin históricos de git, sin bases de datos ni claves locales).

## Requisitos
- Bun 1.x (o Node 20+ con npm) — el proyecto se desarrolló con Bun.
- No se necesitan servicios externos: todo es local-first (SQLite).

## Arranque rápido
```bash
bun install                # o: npm install
bunx prisma db push        # crea db/custom.db a partir de prisma/schema.prisma
bun prisma/seed.ts         # datos demo (opcional; usuario: ana@nexus.local / nexus1234)
bun run dev                # http://localhost:3000
```

## Producción local
```bash
bun run build
bun run start
```

## Servicios auxiliares (opcionales, puertos 3003-3006)
Carpeta `mini-services/`: realtime (3003), terminal (3004), collab (3005), runner (3006).
Sin ellos la app funciona; el panel de salud muestra "degradado".

## Notas
- `DATABASE_URL` vive en `.env` (incluido; apunta a `db/custom.db`).
- Claves que NO viajan en este ZIP (se regeneran solas al primer arranque):
  `db/.nexus-master-key`, `db/.nexus-internal-secret` (D-014, local-first).
- Las bases de datos `*.db` no se incluyen: créalas con `prisma db push` + seed.
  Si conservas tu `db/custom.db` original, cópialo en su lugar y no ejecutes seed.
