# Loop Wars — Arquitectura Técnica (V1)

## 1. Objetivo

Procesar actividades de Strava de forma automática, idempotente y escalable para convertir recorridos en estados de territorio de juego.

## 2. Componentes

1. **Mobile App (iOS/Android)**
   - Login, mapa, ranking, poderes.
2. **API Gateway**
   - Autenticación, endpoints cliente.
3. **Auth Service**
   - OAuth Strava, refresh tokens.
4. **Strava Sync Service**
   - Webhooks y fetch de actividades.
5. **Geo Engine Service**
   - Validación loop + cálculos geoespaciales.
6. **Game Rules Service**
   - Conquista, disputa, poderes, scoring.
7. **Leaderboard Service**
   - Ranking en tiempo real + cierre semanal.
8. **Notification Service**
   - Push y mensajes in-app.
9. **Moderation/Admin Service**
   - Anti-cheat y soporte.

## 3. Stack recomendado

- Backend: Node.js (NestJS).
- DB: PostgreSQL + PostGIS.
- Queue: Redis + BullMQ.
- Cache: Redis.
- Infra: Docker + Kubernetes (o ECS para V1).
- Observabilidad: OpenTelemetry + Grafana.

## 4. Eventos principales

- `strava.activity.created`
- `activity.synced`
- `activity.validated`
- `territory.updated`
- `dispute.opened`
- `dispute.resolved`
- `weekly.season.closed`

## 5. Flujo de sincronización

1. Strava envía webhook de nueva actividad.
2. `Strava Sync Service` encola trabajo idempotente (`athlete_id + activity_id`).
3. Descarga metadata + stream GPS.
4. `Geo Engine` valida loop.
5. `Game Rules` calcula impacto territorial.
6. Se persiste resultado y se emite evento de actualización.
7. Se notifica al usuario.

## 6. Modelo de datos mínimo

### 6.1 Tablas principales

- `users`
- `strava_connections`
- `activities`
- `activity_stream_points`
- `cities`
- `hex_cells`
- `cell_ownership`
- `disputes`
- `powers_inventory`
- `weekly_scores`

### 6.2 Índices críticos

- `activities(strava_activity_id)` unique.
- GIST en geometrías (`cities`, `hex_cells`, loops).
- Índices por `city_id`, `week_id`, `user_id` en score/ownership.

## 7. Idempotencia y consistencia

- Rechazar duplicados por `strava_activity_id`.
- Todas las mutaciones territoriales dentro de transacción.
- Lock lógico por ciudad en resolución de disputa.

## 8. Seguridad y privacidad

- Encriptar tokens Strava en repositorio seguro.
- Mínimo scope necesario.
- Política de borrado de datos y derecho al olvido.
- No exponer track completo de usuario públicamente.

