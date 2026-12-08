# NEXUS — Worklog compartido

---
Task ID: 0
Agent: main (z.ai)
Task: FASE 0 — Cimientos y diseño (docs, esquema Prisma completo, tokens NEXUS Light, fuentes locales, es.json, shell, paleta de comandos, ErrorBoundary, chips, seed demo, Centro de Mando con datos reales)

Work Log:
- Completada (ver historial en git/entregas anteriores). Centro de Mando con datos reales, tokens NEXUS Light, esquema Prisma completo, seed demo.

Stage Summary:
- FASE 0 COMPLETADA. Base lista para FASE 1.

---
Task ID: 1-2
Agent: main (z.ai)
Task: FASE 1 (identidad y acceso) + FASE 2 (proyectos, archivos y editor colaborativo) + pantalla de acceso funcional con 3 modos (Administrador / Código de invitación / Agente por API) y llave de acceso (PAT)

Work Log:
- Leído docs/STATE.md y re-leídas reglas/diseño del maestro antes de empezar.
- Pantalla de acceso construida desde el export de Stitch (nexus_acceso_al_centro_de_mando) con las 3 pestañas funcionales; gating de sesión en page.tsx (401 → acceso).
- Seguridad: @node-rs/argon2 (argon2id), sesiones con rotación+revocación, rate limit 5/min/IP (login, canje, connect-api, provider-test), CSRF con Sec-Fetch-Site+Origin/Host (gateway reescribe Host), AES-256-GCM con NEXUS_MASTER_KEY (auto-generada en .env), códigos NX-XXXX-XXXX-XXXX con hash SHA-256 y canje atómico en transacción, PAT con rotación/revocación.
- APIs: /api/auth/{login,logout,me,redeem,connect-api,sessions,sessions/revoke-others}, /api/providers{,/[id],[id]/test,test}, /api/invitations{,/[id]/revoke}, /api/tokens{,/[id]/revoke,[id]/rotate}, /api/join-requests{,/[id]/resolve}, /api/users, /api/admin/audit, /api/projects (plantillas, export/import ZIP, archive/restore/delete, members, settings, save-template), /api/project-templates, /api/trash{,/[id]/restore}, /api/files/[id]{,/versions,/versions/[version]/restore,/download}, /api/projects/[id]/{files,folders,upload}. Todas con zod + envelope + RBAC (requireProjectAccess).
- Esquema: +File.content (aditivo), respaldo db/backup-fase1.db, db push sin --accept-data-loss, SCHEMA.md regenerado.
- Mini-servicio collab: Hocuspocus :3005 (gateway ?XTransformPort=3005) + HTTP interno :3105 con NEXUS_INTERNAL_SECRET (/health, /internal/restore para empujar restauraciones al documento vivo). Corre bajo Node 24 (crossws rechaza Bun). Comparte Prisma (D-016). Auth por cookie de sesión con connectionConfig.readOnly para viewers + candado beforeHandleMessage; PAT actúa como su usuario propietario.
- Editor: Monaco 0.52.2 local en public/monaco/vs (AMD), loader configurado a nivel de módulo, worker con URL absoluta, tema nexus-light, JetBrains Mono + remeasureFonts, sin ligaduras; NexusMonacoBinding propio (sin y-monaco para no arrastrar monaco ESM al bundle): mutex anti-eco, cursores/selecciones remotas por awareness con colores por agente, destroy() total. Estado real: En sincronía/Resolviendo/Sin conexión offline. Ctrl+S → FileVersion. Vista previa Markdown con rehype-sanitize + resaltado y respaldo <pre>.
- UI: Proyectos (grid, crear con plantillas, importar ZIP, archivar/restaurar/eliminar, guardar como plantilla), workspace (#/proyectos/ID/archivos) con árbol contextual, miembros (#/proyectos/ID/miembros), Conexiones (proveedores/invitaciones/tokens/solicitudes), Administración (auditoría, sesiones), menú de usuario con logout, papelera en el workspace.
- Correcciones durante pruebas: statusForCode 401/429; assertSameOrigin como guard (sin throw) tras descubrir que Caddy reescribe Host; y-monaco sustituido por binding propio (firma real (ytext,model,editors,awareness) + OOM del bundle); loader de Monaco configurado antes del mount; importScripts del worker con URL absoluta; seed con File.content + contraseña admin; tList() para arrays del catálogo; lint excluye public/upload/mini-services.
- Pruebas: scripts/fase1-tests.sh → 23/23 OK (401s, credenciales genéricas, 429 rate limit, canje/doble canje, error exacto de proveedor, PAT revocado, 403 entre proyectos y viewer, ZIP export→import, versiones+restaurar, papelera, CSRF). scripts/fase2-tests.mjs (dos clientes Yjs reales) → 6/6 OK: (A) edición simultánea converge, (B) 5000 líneas convergen, (C) offline fusiona exacto, (D) HTML+JS 346 líneas alineado, (E) 50 ciclos de pestañas sin fugas, (F) viewer bloqueado en servidor.
- Navegador verificado: acceso fiel al Stitch, login OK vía gateway :81, editor "En sincronía" con contenido y resaltado, edición en vivo persistida vía CRDT (verificada en BD), vista previa Markdown correcta, Conexiones/Administración con datos reales. Limpieza de artefactos de prueba; solo queda Atlas (demo).
- bun run lint sin errores. docs/STATE.md, docs/DECISIONS.md (D-014…D-020) y docs/SCHEMA.md actualizados.

Stage Summary:
- FASE 1 y FASE 2 COMPLETADAS (incluida la fase bloqueante del editor colaborativo con sus 6 pruebas de aceptación en verde).
- Llave de acceso funcional: invitaciones NX-… con canje atómico y PAT con rotación/revocación instantánea; agentes por API con prueba de conexión real.
- Servicios vivos: Next :3000 + collab :3005/:3105. Próximas fases pueden apoyarse en requireProjectAccess y el envelope estándar sin cambios de esquema (solo aditivos).
