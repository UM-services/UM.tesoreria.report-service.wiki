# Issues Activos - Servicio de Reportes

## #26: Refactorización de Endpoints y Manejo de Planes en Reportes de Chequeras
**Creado:** 2025-04-21T17:21:01+00:00

**Milestone:** Gestión de chequeras

**Labels:** enhancement

Title: Refactorización de Endpoints y Manejo de Planes en Reportes de Chequeras

Description:
Se requiere refactorizar los endpoints y el manejo de planes en el servicio de reportes de chequeras para mejorar la consistencia y robustez del código.

Cambios realizados:
1. Modificación de endpoints:
   - Eliminación del parámetro geograficaId del endpoint /planilla/detalle
   - Actualización del ChequeraSerieClient para reflejar el cambio en el endpoint

2. Mejoras en el manejo de planes:
   - Adición de validación nula para el plan en la generación de reportes
   - Mejora en el formato de la carrera para evitar NullPointerException

Tareas:
- [ ] Actualizar la documentación de la API
- [ ] Actualizar las pruebas unitarias
- [ ] Verificar la compatibilidad con los servicios dependientes
- [ ] Actualizar el CHANGELOG.md

Criterios de Aceptación:
- Los endpoints deben funcionar correctamente sin el parámetro geograficaId
- El reporte debe manejar correctamente los casos donde el plan es nulo
- Las pruebas unitarias deben pasar
- La documentación debe estar actualizada
- No debe haber regresiones en la funcionalidad existente

Labels:
- refactor
- bugfix
- api

---

