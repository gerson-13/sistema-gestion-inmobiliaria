# Acta de reunión – Sprint 6 (retrospectiva)

| Campo | Detalle |
|---|---|
| Sprint | 6 (semanas 14 y 15) |
| Hito | APF3 – gestión del servicio y versión final |
| Tipo de reunión | Retrospectiva del sprint |
| Participantes | Scrum Team |
| Fuente | Retrospectiva registrada en el avance APF3 |

## Objetivo del sprint

HU-07 (clientes y prospectos) y gestión de incidentes.

## Resultados positivos

- El flujo de autenticación, listado y filtrado funciona de extremo a extremo,
  con CORS, cabeceras de autorización y manejo de errores validados.
- La concurrencia en los cambios de estado se resolvió con bloqueo pesimista.

## Impedimentos

- Configuración inicial de CORS.
- Lecturas no repetibles en pruebas con transacciones anidadas.
- Espera en el pool de conexiones con más de cinco solicitudes concurrentes;
  se resolvió ajustando HikariCP a 10 conexiones por nodo.

## Plan de mejora acordado

| N.º | Acuerdo |
|---|---|
| 1 | Monitoreo del sistema en producción. |
| 2 | Optimización de consultas. |
| 3 | Mayor cobertura de pruebas automatizadas. |
| 4 | Sesión de validación con el cliente. |
