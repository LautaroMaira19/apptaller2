# Loop Wars — Game Design Base (V1)

## 1. Concepto general

Loop Wars combina ciclismo real + estrategia territorial asincrónica.

- El jugador usa Strava normalmente.
- Cada actividad válida se procesa en Loop Wars.
- Si el recorrido genera un loop válido, se transforma en conquista territorial.
- La competencia ocurre por ciudad y por semana.

## 2. Core gameplay loop

1. Conectar Strava.
2. Pedalear y subir actividad.
3. Sincronización automática por webhook.
4. Validación geoespacial del recorrido.
5. Conquista de hexágonos válidos.
6. Defensa/disputa con otros jugadores.
7. Cierre semanal con ranking y recompensas.

## 3. Reglas de actividad válida

- Tipo aceptado: `Ride`.
- Distancia mínima: `5 km`.
- Moving time mínimo: `20 min`.
- Cierre loop: distancia inicio-fin <= `120 m` o sub-loop por auto-intersección.
- Área mínima conquistable: `0.15 km²`.
- Área máxima por actividad: `25 km²` (cap).
- Debe estar >= 80% dentro de la ciudad activa.

## 4. Motor territorial

### 4.1 Representación del mapa

- La ciudad se divide en grilla hexagonal (H3 recomendado).
- Cada hex tiene estado: `neutral`, `controlado`, `fortificado`, `disputado`.

### 4.2 Conversión recorrido → territorio

1. Limpiar puntos GPS anómalos.
2. Simplificar trayecto.
3. Generar polígono loop.
4. Intersectar polígono con celdas hex.
5. Marcar celdas conquistadas según reglas.

### 4.3 Reglas de superposición

- Si una celda ya es del mismo jugador: rendimiento decreciente.
- Si es rival: pasa a `disputado` por 24h.
- Si no hay defensa en ventana de disputa, cambia de dueño.

## 5. Casos de borde

- Recorrido abierto: no conquista, sí XP de actividad.
- Loop muy pequeño: sin conquista, sí progreso de misión.
- Loop gigante: recorte por cap.
- Trayectos idénticos repetidos: penalización de valor territorial.

## 6. Competencia semanal

- Temporada: lunes 00:00 a domingo 23:59 (zona local).
- Ranking por ciudad:
  - % territorio efectivo.
  - Puntos por defensa/reconquista.
  - Bonus de consistencia.
- Premios:
  - Título semanal (ej. Rider Supremo).
  - Insignias históricas de temporada.

## 7. Rankings

- Individual.
- Equipos (squads de 3 a 8 jugadores).
- Clubes (integración con clubes Strava en V1.5).

## 8. Poderes y fichas (V1)

Las fichas se obtienen por actividad, no por pago.

### 8.1 Gatilhos de fichas

- 10 conquistas válidas en la semana.
- 4 días activos seguidos.
- 3 defensas exitosas.

### 8.2 Poderes base

1. **Fortificar frontera**: +defensa en hex objetivo por 24h.
2. **Reconquista rápida**: recupera un hex perdido recientemente.
3. **Asalto táctico**: conquista 1 hex adyacente sin salida real (1/semana).

## 9. Balance anti “solo gana el que más km hace”

- Cap de impacto por día.
- Diminishing returns por repetición de ruta.
- Bonus por expansión inteligente y defensa.
- Valor estratégico por nodos clave del mapa.

## 10. Progresión

- XP por actividad sincronizada y acciones tácticas.
- Niveles (1-50).
- Rangos semanales: Bronce, Plata, Oro, Diamante, Supremo.
- Logros de largo plazo (cartógrafo, defensor, reconquistador).

## 11. Anti-trampa

- Filtro velocidad imposible.
- Detección de saltos GPS inverosímiles.
- Exclusión de actividad virtual en ligas reales.
- Sistema de riesgo + revisión manual en casos extremos.

## 12. Principios de UX

- Cero fricción: conectar y jugar.
- Explicabilidad de invalidaciones (“faltaron 180m para cerrar loop”).
- Feedback instantáneo de cada sync.
- Mapa táctico simple y legible.

