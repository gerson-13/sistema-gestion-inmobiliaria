# Acta de reunión – Sprint 7 (cierre del proyecto)

| Campo | Detalle |
|---|---|
| Sprint | 7 (semanas 15 a 18) |
| Hito | Proyecto Final |
| Tipo de reunión | Revisión y retrospectiva de cierre |
| Participantes | Scrum Team |
| Fuente | Pull Requests #17 a #22 del repositorio y resultados de la integración continua |

## Objetivo del sprint

HU-08 (panel y reportes), monitoreo y eventos, continuidad y alta
disponibilidad, y cierre de las observaciones de los avances anteriores.

## Resultados

| PR | Contenido |
|---|---|
| #17 | Integración continua con GitHub Actions, documentación Swagger, límite de intentos de inicio de sesión y script de carga k6 |
| #18 | Alta disponibilidad (dos nodos con Nginx), MySQL Master/Replica en docker-compose y respaldos cifrados e inmutables |
| #19 | Control de concurrencia optimista (`@Version`) en propiedades |
| #20 | Gestión de usuarios y agentes, y reportes con exportación CSV |
| #21 | Corrección de la codificación de caracteres (utf8mb4) |
| #22 | Carga en lote en el catálogo (eliminación del problema N+1) |

- Las tuberías de integración continua de los seis Pull Requests terminaron en verde.
- Nuevo despliegue en Render (API en Virginia) con base de datos MySQL en Aiven.
- Prueba de carga con k6 (30 usuarios, 9 minutos): errores de 59.2 % a 0 % y
  P95 de 6.50 s a 0.97 s después de las correcciones.

## Impedimentos

| Impedimento | Cómo se resolvió |
|---|---|
| El servicio de Render del equipo dejó de estar disponible | Nuevo despliegue con render.yaml en otra cuenta |
| Tildes mal guardadas en la base de datos | Carga de los scripts en utf8mb4 y conversor tolerante (PR #21) |
| Errores y lentitud en la prueba de carga | Carga en lote, health check en `/actuator/health/liveness` y API en la misma región que la base de datos |

## Pendientes y acuerdos

| N.º | Acuerdo | Responsable |
|---|---|---|
| 1 | Revisar, aprobar y fusionar los PR en el orden #17, #18, #21, #20, #19 y #22 | Scrum Master |
| 2 | Alcanzar la meta de P95 ≤ 600 ms del SLA en una infraestructura de pago | Equipo |
| 3 | Validación formal del sistema con el cliente | Product Owner |
