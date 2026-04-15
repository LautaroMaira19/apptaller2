# Loop Wars — API Contract (Borrador V1)

## Auth

### `POST /auth/strava/connect`
Inicia OAuth con Strava.

### `GET /auth/strava/callback`
Procesa callback y guarda tokens.

### `POST /auth/logout`
Cierra sesión local.

---

## Actividades

### `GET /activities`
Lista actividades sincronizadas del usuario.

**Response item**
```json
{
  "id": "act_123",
  "stravaActivityId": 987654321,
  "status": "validated",
  "isConquest": true,
  "distanceKm": 24.6,
  "movingTimeSec": 3620,
  "conqueredAreaKm2": 1.8,
  "createdAt": "2026-04-14T10:00:00Z"
}
```

### `GET /activities/:id/result`
Devuelve detalle de validación y razones de aceptación/rechazo.

---

## Mapa

### `GET /map/cities`
Lista ciudades activas.

### `GET /map/:cityId/state`
Estado territorial de la ciudad (hex ownership + disputas).

### `GET /map/:cityId/summary`
Resumen: % control personal, rival principal, celdas disputadas.

---

## Ranking

### `GET /leaderboard/:cityId/weekly?scope=individual`
Ranking individual semanal.

### `GET /leaderboard/:cityId/weekly?scope=team`
Ranking por equipo.

---

## Poderes

### `GET /powers/inventory`
Inventario de fichas/poderes del usuario.

### `POST /powers/use`
Usa poder táctico.

**Request**
```json
{
  "powerType": "FORTIFY",
  "cityId": "mdq",
  "targetCellId": "8a2a1072b59ffff"
}
```

---

## Admin (interno)

### `POST /internal/strava/webhook`
Recepción de webhook oficial de Strava.

### `POST /internal/jobs/reprocess/:activityId`
Reprocesa una actividad (uso soporte/moderación).

