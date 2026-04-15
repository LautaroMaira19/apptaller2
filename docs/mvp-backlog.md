# Loop Wars — MVP Backlog (10–14 semanas)

## Sprint 0 — Fundación (1 semana)
- [ ] Setup repositorio y CI.
- [ ] Definir esquema DB inicial.
- [ ] Configurar observabilidad base.

## Sprint 1 — Onboarding + Strava (2 semanas)
- [ ] Login de usuario.
- [ ] OAuth Strava end-to-end.
- [ ] Guardado seguro de tokens.
- [ ] Webhook receiver de actividades.

## Sprint 2 — Ingesta y validación geoespacial (2 semanas)
- [ ] Fetch de detalles y stream GPS.
- [ ] Pipeline de limpieza y validación loop.
- [ ] Cálculo de área y límites.
- [ ] Registro de razones de rechazo.

## Sprint 3 — Motor territorial (2 semanas)
- [ ] Generación de hex grid por ciudad.
- [ ] Conversión loop -> celdas.
- [ ] Estados de ownership y disputa.
- [ ] Ranking individual básico.

## Sprint 4 — App mobile núcleo (2 semanas)
- [ ] Home + estado semanal.
- [ ] Mapa táctico por ciudad.
- [ ] Pantalla actividad y resultado.
- [ ] Ranking semanal.

## Sprint 5 — Poderes y cierre semanal (2 semanas)
- [ ] Inventario de fichas.
- [ ] 3 poderes iniciales.
- [ ] Job de cierre semanal y títulos.
- [ ] Push notifications de conquista.

## Sprint 6 — Hardening (1–2 semanas)
- [ ] Anti-trampa base.
- [ ] Ajuste de balance y caps.
- [ ] QA de edge cases.
- [ ] Release candidate piloto (1 ciudad).

## Criterios de salida MVP
- [ ] Un usuario conecta Strava y juega sin intervención manual.
- [ ] >= 95% de actividades procesadas sin error crítico.
- [ ] Ranking semanal cierra correctamente.
- [ ] Invalidaciones explicadas en UX.

