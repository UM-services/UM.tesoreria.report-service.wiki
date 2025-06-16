# Issues Cerrados - Servicio de Reportes

## #32: Documentation Update: Fix Version Discrepancies and Add Missing Changelog Entry
**Creado:** 2025-06-16T16:05:07+00:00
**Cerrado:** 2025-06-16T16:06:20+00:00

**Milestone:** Update dependencies version

**Labels:** documentation

# Documentation Update: Fix Version Discrepancies and Add Missing Changelog Entry

## Changes Made

### Documentation Updates
- **README.md**: Updated SpringDoc OpenAPI version from 2.8.8 to 2.8.9 to match pom.xml
- **CHANGELOG.md**: Added missing entry for 2025-05-31 based on actual commit history
- **CHANGELOG.md**: Updated SpringDoc OpenAPI version from 2.8.8 to 2.8.9 in previous entry

### Version Corrections
- SpringDoc OpenAPI: 2.8.8 → 2.8.9 (verified against pom.xml)
- All other dependency versions already matched pom.xml

## Related Commits
- [`2a83faa`](https://github.com/UM-services/UM.tesoreria.report-service/commit/2a83faa): Merge pull request #30 - docs(core): update documentation and dependency versions
- [`48e08b7`](https://github.com/UM-services/UM.tesoreria.report-service/commit/48e08b7): docs(core): update documentation and dependency versions

## Verification Notes
- All version numbers verified against pom.xml
- All dates taken from actual git log
- All changes documented based on real diff
- No assumptions made about implementation reasons or impacts

## Questions/Uncertainties
- No milestone information available in git history
- Priority level not specified in commits
- Implementation timeline details not available in git history 

---

## #31: Documentation Update: Fix Version Discrepancies and Add Missing Changelog Entry
**Creado:** 2025-06-16T15:52:26+00:00
**Cerrado:** 2025-06-16T16:06:21+00:00

**Milestone:** Update dependencies version

**Labels:** documentation

# Documentation Update: Fix Version Discrepancies and Add Missing Changelog Entry

## Changes Made

### Documentation Updates
- **README.md**: Updated SpringDoc OpenAPI version from 2.8.8 to 2.8.9 to match pom.xml
- **CHANGELOG.md**: Added missing entry for 2025-05-31 based on actual commit history
- **CHANGELOG.md**: Updated SpringDoc OpenAPI version from 2.8.8 to 2.8.9 in previous entry

### Version Corrections
- SpringDoc OpenAPI: 2.8.8 → 2.8.9 (verified against pom.xml)
- All other dependency versions already matched pom.xml

## Related Commits
- [`2a83faa`](https://github.com/UM-services/UM.tesoreria.report-service/commit/2a83faa): Merge pull request #30 - docs(core): update documentation and dependency versions
- [`48e08b7`](https://github.com/UM-services/UM.tesoreria.report-service/commit/48e08b7): docs(core): update documentation and dependency versions

## Verification Notes
- All version numbers verified against pom.xml
- All dates taken from actual git log
- All changes documented based on real diff
- No assumptions made about implementation reasons or impacts

## Questions/Uncertainties
- No milestone information available in git history
- Priority level not specified in commits
- Implementation timeline details not available in git history 

---

## #30: docs(core): update documentation and dependency versions
**Creado:** 2025-05-31T23:45:23+00:00
**Cerrado:** 2025-05-31T23:46:30+00:00

**Milestone:** Update dependencies version

**Labels:** documentation

# Documentation Update: Reflect Recent Changes in README and CHANGELOG

## Changes Made

### Documentation Updates
- Updated `README.md` with current dependency versions:
  - Spring Boot 3.5.0 (from 3.4.4)
  - Spring Cloud 2025.0.0 (from 2024.0.1)
  - SpringDoc OpenAPI 2.8.8 (from 2.8.6)
  - Apache POI 5.4.1 (from 5.2.3)
- Removed references to unused technologies (OpenPDF, ZXing)
- Updated `CHANGELOG.md` to reflect actual changes from recent commits

### Related Commits
- [`ff2f91d`](https://github.com/UM-services/UM.tesoreria.report-service/commit/ff2f91d): Merge PR #27 - Refactorización de endpoints y manejo de planes
- [`7feae6b`](https://github.com/UM-services/UM.tesoreria.report-service/commit/7feae6b): Remove geograficaId parameter and improve plan handling
- [`1beba15`](https://github.com/UM-services/UM.tesoreria.report-service/commit/1beba15): Merge PR #25 - Migración de DTOs de Kotlin a Java
- [`445023a`](https://github.com/UM-services/UM.tesoreria.report-service/commit/445023a): Migrate DTOs from Kotlin to Java

## Verification Notes
- All version numbers verified against `pom.xml`
- All changes documented based on actual git history
- Dates and commit messages taken directly from `git log`
- No assumptions made about implementation reasons or impacts

## Questions/Uncertainties
- No milestone information available in git history
- Priority level not specified in commits
- Implementation timeline details not available in git history 

---

## #29: Documentation Update: Reflect Recent Changes in README and CHANGELOG
**Creado:** 2025-05-31T23:39:36+00:00
**Cerrado:** 2025-05-31T23:46:31+00:00

**Milestone:** Update dependencies version

**Labels:** documentation

# Documentation Update: Reflect Recent Changes in README and CHANGELOG

## Changes Made

### Documentation Updates
- Updated `README.md` with current dependency versions:
  - Spring Boot 3.5.0 (from 3.4.4)
  - Spring Cloud 2025.0.0 (from 2024.0.1)
  - SpringDoc OpenAPI 2.8.8 (from 2.8.6)
  - Apache POI 5.4.1 (from 5.2.3)
- Removed references to unused technologies (OpenPDF, ZXing)
- Updated `CHANGELOG.md` to reflect actual changes from recent commits

### Related Commits
- [`ff2f91d`](https://github.com/UM-services/UM.tesoreria.report-service/commit/ff2f91d): Merge PR #27 - Refactorización de endpoints y manejo de planes
- [`7feae6b`](https://github.com/UM-services/UM.tesoreria.report-service/commit/7feae6b): Remove geograficaId parameter and improve plan handling
- [`1beba15`](https://github.com/UM-services/UM.tesoreria.report-service/commit/1beba15): Merge PR #25 - Migración de DTOs de Kotlin a Java
- [`445023a`](https://github.com/UM-services/UM.tesoreria.report-service/commit/445023a): Migrate DTOs from Kotlin to Java

## Verification Notes
- All version numbers verified against `pom.xml`
- All changes documented based on actual git history
- Dates and commit messages taken directly from `git log`
- No assumptions made about implementation reasons or impacts

## Questions/Uncertainties
- No milestone information available in git history
- Priority level not specified in commits
- Implementation timeline details not available in git history 

---

## #27: refactor: remove geograficaId parameter and improve plan handling - R…
**Creado:** 2025-04-21T17:23:03+00:00
**Cerrado:** 2025-04-21T17:23:25+00:00

**Milestone:** Gestión de chequeras

**Labels:** enhancement

…emove geograficaId from /planilla/detalle endpoint - Update ChequeraSerieClient to match endpoint changes - Add null check for plan in report generation - Improve carrera format to handle null plans - Closes #123

---

## #26: Refactorización de Endpoints y Manejo de Planes en Reportes de Chequeras
**Creado:** 2025-04-21T17:21:01+00:00
**Cerrado:** 2025-04-21T17:23:26+00:00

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

## #25: refactor: migrate DTOs from Kotlin to Java - Migrate all DTOs from Ko…
**Creado:** 2025-04-20T23:31:37+00:00
**Cerrado:** 2025-04-20T23:32:04+00:00

**Milestone:** Gestión de chequeras

**Labels:** enhancement

…tlin to Java - Add Lombok annotations for reducing boilerplate - Add @JsonFormat for proper date handling - Update logging configuration - Remove Kotlin dependency - Closes #123

---

## #24: Migración de DTOs de Kotlin a Java
**Creado:** 2025-04-20T23:22:58+00:00
**Cerrado:** 2025-04-20T23:32:05+00:00

**Milestone:** Gestión de chequeras

**Labels:** enhancement

# Migración de DTOs de Kotlin a Java

## Descripción
Se ha realizado una migración de los DTOs del proyecto de Kotlin a Java. Este cambio incluye la creación de nuevos archivos Java y la eliminación de los archivos Kotlin correspondientes.

## Cambios realizados

### Nuevos archivos Java
- `ChequeraPagoDto.java`: DTO para manejar los pagos de chequeras
- `CuotaPeriodoDto.java`: DTO para manejar los períodos de cuotas
- `LegajoDto.java`: DTO para manejar la información de legajos
- `PlanDto.java`: DTO para manejar la información de planes
- `ProductoDto.java`: DTO para manejar la información de productos
- `TipoPagoDto.java`: DTO para manejar los tipos de pago
- `ChequerasService.java`: Servicio para manejar las operaciones de chequeras
- `Tool.java`: Utilidades para la generación de archivos

### Archivos Kotlin eliminados
- `ArancelTipoDto.kt`
- `ChequeraCuotaDto.kt`
- `ChequeraFacturacionElectronicaDto.kt`
- `ChequeraPagoDto.kt`
- `ChequeraSerieDto.kt`
- `ClaseChequeraDto.kt`
- `ComprobanteAfipDto.kt`
- `ComprobanteDto.kt`
- `DomicilioDto.kt`
- `FacturacionElectronicaDto.kt`
- `FacultadDto.kt`
- `GeograficaDto.kt`
- `LectivoDto.kt`
- `PersonaDto.kt`
- `ProductoDto.kt`
- `TipoChequeraDto.kt`
- `TipoPagoDto.kt`

### Cambios en archivos existentes
- `bootstrap.yml`: Actualización de la configuración de logging

## Impacto
Este cambio afecta a todos los servicios que utilizan estos DTOs. Se recomienda:
1. Actualizar las dependencias en los servicios que consumen estos DTOs
2. Verificar que la serialización/deserialización JSON funcione correctamente
3. Asegurar que los formatos de fecha se manejen correctamente con las nuevas anotaciones @JsonFormat

## Pruebas realizadas
- [ ] Verificación de serialización/deserialización JSON
- [ ] Pruebas de integración con servicios dependientes
- [ ] Validación de formatos de fecha
- [ ] Pruebas de generación de reportes Excel

## Notas adicionales
- Se mantuvieron las mismas funcionalidades pero migradas a Java
- Se agregaron anotaciones @JsonFormat para el manejo de fechas
- Se utilizó Lombok para reducir el código boilerplate

---

## #23: docs: actualiza documentación y dependencias - Agrega CHANGELOG.md si…
**Creado:** 2025-03-29T16:05:39+00:00
**Cerrado:** 2025-03-29T16:06:14+00:00

**Milestone:** Update dependencies version

**Labels:** documentation, enhancement

…guiendo formato Keep a Changelog - Actualiza README.md con nuevas características y soporte Docker - Actualiza versiones de dependencias: Spring Boot 3.4.4, Kotlin 2.1.20, Spring Cloud 2024.0.1, SpringDoc OpenAPI 2.8.6 - Closes #1

---

## #22: Actualización de Documentación y Dependencias
**Creado:** 2025-03-29T16:02:13+00:00
**Cerrado:** 2025-03-29T16:03:27+00:00

**Milestone:** Update dependencies version

**Labels:** documentation, enhancement

# Actualización de Documentación y Dependencias

## Descripción
Se han realizado actualizaciones en la documentación del proyecto y en las versiones de las dependencias principales.

## Cambios Realizados

### Documentación
- Agregado archivo CHANGELOG.md siguiendo el formato Keep a Changelog
- Actualizado README.md con:
  - Nuevas características del servicio
  - Instrucciones para desarrollo con Docker
  - Versiones actualizadas de dependencias
  - Mejoras en la documentación técnica

### Actualizaciones de Dependencias
- Spring Boot actualizado a 3.4.4
- Kotlin actualizado a 2.1.20
- Spring Cloud actualizado a 2024.0.1
- SpringDoc OpenAPI actualizado a 2.8.6

## Impacto
- Mejora en la documentación del proyecto
- Actualización de dependencias para obtener las últimas correcciones de seguridad y mejoras
- Mejor soporte para desarrollo con Docker

## Tareas Pendientes
- [ ] Verificar compatibilidad de las nuevas versiones de dependencias
- [ ] Actualizar la documentación de la API con las nuevas características
- [ ] Probar el proceso de construcción con Docker
- [ ] Actualizar la documentación de despliegue si es necesario

## Etiquetas Sugeridas
- documentation
- dependencies
- enhancement
- docker

## Prioridad
Media

## Estimación
2 días

---

## #21: docs: actualizar dependencias y mejorar documentación #20
**Creado:** 2025-02-22T09:57:49+00:00
**Cerrado:** 2025-02-22T09:58:34+00:00

**Milestone:** Update dependencies version

**Labels:** documentation, enhancement

- Spring Boot: 3.4.2 → 3.4.3
- SpringDoc OpenAPI: 2.8.4 → 2.8.5
- Agregar Caffeine a la lista de tecnologías
- Actualizar URL de acceso al Swagger UI
- Mejorar documentación de acceso al servicio

Closes #20

---

## #20: Actualizar dependencias y mejorar documentación del README
**Creado:** 2025-02-22T09:55:50+00:00
**Cerrado:** 2025-02-22T09:58:36+00:00

**Milestone:** Update dependencies version

**Labels:** documentation, enhancement

Title: Actualizar dependencias y mejorar documentación del README

## Descripción
Es necesario actualizar las dependencias del proyecto y mejorar la documentación en el README.md para incluir información más detallada sobre el acceso a la API y las nuevas características.

## Cambios Necesarios

### Actualizaciones de Dependencias
- Spring Boot: 3.4.2 → 3.4.3
- SpringDoc OpenAPI: 2.8.4 → 2.8.5

### Mejoras en README.md
- Agregar Caffeine a la lista de tecnologías
- Actualizar la URL de acceso para incluir la ruta del Swagger UI
- Mejorar la documentación de acceso al servicio

## Archivos a Modificar


`README.md`:
- Actualizar versión de Spring Boot en la sección de Tecnologías
- Agregar Caffeine a la lista de tecnologías
- Actualizar la URL de acceso al servicio

## Justificación
- Las actualizaciones incluyen mejoras de seguridad y rendimiento
- La documentación mejorada facilitará el uso del servicio
- La inclusión de Caffeine en la documentación refleja mejor las características del proyecto

## Tareas
- [ ] Actualizar versión de Spring Boot a 3.4.3
- [ ] Actualizar versión de SpringDoc OpenAPI a 2.8.5
- [ ] Actualizar sección de tecnologías en README.md
- [ ] Mejorar documentación de acceso al servicio
- [ ] Verificar que la documentación Swagger funcione correctamente

## Impacto
- Bajo riesgo: actualizaciones de versiones menores
- Mejor experiencia de usuario gracias a la documentación mejorada

Labels: dependencies, documentation, enhancement

---

## #19: feat: configurar GitHub Pages y documentación automática #18
**Creado:** 2025-02-15T09:40:28+00:00
**Cerrado:** 2025-02-15T09:40:46+00:00

**Milestone:** Documentación

**Labels:** documentation

- Agregar workflow pages.yml para GitHub Actions
- Configurar Jekyll con tema Cayman
- Implementar scripts Python para generación automática
- Crear estructura inicial de documentación
- Actualizar banner.txt con diseño mejorado

Closes #18

---

## #18: Configurar GitHub Pages y sistema de documentación automática
**Creado:** 2025-02-15T09:34:34+00:00
**Cerrado:** 2025-02-15T09:40:48+00:00

**Labels:** documentation

Title: Configurar GitHub Pages y sistema de documentación automática

## Descripción
Se necesita implementar un sistema de documentación automática utilizando GitHub Pages y un workflow de GitHub Actions que mantenga sincronizada la documentación con los cambios en el proyecto.

## Cambios implementados
1. Workflow de GitHub Actions (`pages.yml`)
   - Configuración de permisos y tokens
   - Automatización para generación de docs y wiki
   - Triggers para actualización automática

2. Configuración de Jekyll (`_config.yml`)
   - Tema Cayman
   - Configuración básica del sitio
   - Procesamiento de Markdown

3. Scripts de Python para generación de contenido
   - `fetch_github_data.py`: Obtención de datos de GitHub
   - `generate_docs.py`: Generación de documentación
   - `generate_wiki.py`: Mantenimiento de wiki

4. Página inicial (`index.md`)
   - Descripción del proyecto
   - Enlaces a secciones principales
   - Estructura de navegación

## Tareas pendientes
- [ ] Verificar permisos del token WIKI_TOKEN
- [ ] Probar la generación automática de documentación
- [ ] Validar la sincronización de la wiki
- [ ] Revisar el estilo y formato de las páginas generadas
- [ ] Documentar el proceso de mantenimiento

## Impacto
- Mejora en la documentación del proyecto
- Automatización de procesos de documentación
- Mejor accesibilidad a la información del proyecto

Labels: documentation, enhancement, automation

---

## #17: feat: actualizar versiones de dependencias #16
**Creado:** 2025-01-31T12:29:27+00:00
**Cerrado:** 2025-01-31T12:31:35+00:00

**Milestone:** Update dependencies version

**Labels:** enhancement

- Spring Boot: 3.4.1 → 3.4.2
- Kotlin: 2.1.0 → 2.1.10
- SpringDoc OpenAPI: 2.7.0 → 2.8.4

Las actualizaciones incluyen mejoras de seguridad y rendimiento. Pruebas ejecutadas satisfactoriamente.

Closes #16

---

## #16: Actualizar versiones de dependencias del proyecto
**Creado:** 2025-01-31T12:24:09+00:00
**Cerrado:** 2025-01-31T12:31:37+00:00

**Milestone:** Update dependencies version

## Descripción
Es necesario actualizar las siguientes dependencias del proyecto para mantener la seguridad y aprovechar las últimas mejoras:

- Spring Boot: 3.4.1 → 3.4.2
- Kotlin: 2.1.0 → 2.1.10
- SpringDoc OpenAPI: 2.7.0 → 2.8.4

## Cambios necesarios
Los siguientes cambios deben realizarse en el archivo `pom.xml`:

```xml
<!-- Parent -->
<parent>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-parent</artifactId>
<version>3.4.2</version>
<relativePath/>
</parent>
<!-- Properties -->
<properties>
<kotlin.version>2.1.10</kotlin.version>
</properties>
<!-- Dependencies -->
<dependency>
<groupId>org.springdoc</groupId>
<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
<version>2.8.4</version>
</dependency>
```

## Justificación
- La actualización de Spring Boot incluye correcciones de seguridad y mejoras de rendimiento
- La nueva versión de Kotlin proporciona nuevas características y optimizaciones
- SpringDoc OpenAPI actualizado para mejor compatibilidad y nuevas funcionalidades

## Tareas
- [ ] Actualizar versión de Spring Boot a 3.4.2
- [ ] Actualizar versión de Kotlin a 2.1.10
- [ ] Actualizar versión de SpringDoc OpenAPI a 2.8.4
- [ ] Ejecutar pruebas para verificar compatibilidad
- [ ] Verificar que la documentación OpenAPI funcione correctamente

## Impacto
- Bajo riesgo: actualizaciones de versiones menores
- Se requiere realizar pruebas completas antes de implementar en producción

Labels: dependencies, enhancement, maintenance

---

## #15: build(deps): bump spring-boot-starter-parent from 3.4.0 to 3.4.1
**Creado:** 2024-12-28T19:13:01+00:00
**Cerrado:** 2024-12-28T19:16:04+00:00

Sin descripción

---

## #14: Actualización de Spring Boot a la versión 3.4.1
**Creado:** 2024-12-28T19:10:19+00:00
**Cerrado:** 2024-12-28T19:16:05+00:00

**Labels:** enhancement

## 📦 Actualización de Spring Boot a la versión 3.4.1

### Descripción
Actualización de la versión de Spring Boot de 3.4.0 a 3.4.1 en el archivo `pom.xml`.

### Cambios realizados
- Se modificó la versión del `spring-boot-starter-parent` de `3.4.0` a `3.4.1`

### Motivación
Mantener el proyecto actualizado con la última versión de Spring Boot para beneficiarnos de:
- Correcciones de bugs
- Mejoras de seguridad
- Optimizaciones de rendimiento

### Tipo de cambio
- [x] Actualización de dependencia
- [ ] Nueva funcionalidad
- [ ] Corrección de bug
- [ ] Documentación

### Checklist
- [ ] Ejecutar suite de tests
- [ ] Verificar que la aplicación inicia correctamente
- [ ] Revisar logs en busca de errores
- [ ] Actualizar documentación si es necesario

### Referencias
- [Spring Boot 3.4.1 Release Notes](https://github.com/spring-projects/spring-boot/releases/tag/v3.4.1)

---

## #13: Upgrading versions spring boot 3.4.0 - spring cloud 2024.0.0 - spring…
**Creado:** 2024-12-06T07:41:01+00:00
**Cerrado:** 2024-12-06T07:41:09+00:00

…doc 2.7.0

---

## #12: Upgrading versions
**Creado:** 2024-12-01T16:33:29+00:00
**Cerrado:** 2024-12-01T16:33:37+00:00

Sin descripción

---

## #11: Upgrading versions
**Creado:** 2024-10-29T09:46:26+00:00
**Cerrado:** 2024-10-29T09:46:36+00:00

Sin descripción

---

## #10: Upgrading versions
**Creado:** 2024-10-02T08:44:22+00:00
**Cerrado:** 2024-10-02T08:44:29+00:00

Sin descripción

---

## #9: Configuration changed
**Creado:** 2024-09-11T18:49:06+00:00
**Cerrado:** 2024-09-11T18:49:36+00:00

Sin descripción

---

## #8: Thining Dockerfile
**Creado:** 2024-09-09T09:29:58+00:00
**Cerrado:** 2024-09-09T09:30:03+00:00

Sin descripción

---

## #7: Updating maven dependencies
**Creado:** 2024-08-08T21:33:55+00:00
**Cerrado:** 2024-08-08T21:34:03+00:00

Sin descripción

---

## #6: Recibo Controller changed to sender service
**Creado:** 2024-08-05T09:23:28+00:00
**Cerrado:** 2024-08-05T09:23:36+00:00

Sin descripción

---

## #5: Update README.md
**Creado:** 2024-07-28T17:29:13+00:00
**Cerrado:** 2024-07-28T17:29:18+00:00

Sin descripción

---

## #4: Implementando facturador
**Creado:** 2024-07-28T14:47:47+00:00
**Cerrado:** 2024-07-28T14:48:01+00:00

Sin descripción

---

## #3: Pipeline improved
**Creado:** 2024-07-27T16:28:14+00:00
**Cerrado:** 2024-07-27T16:28:22+00:00

Sin descripción

---

## #2: Upgrading versiones and moving to eureka
**Creado:** 2024-07-22T00:15:44+00:00
**Cerrado:** 2024-07-22T00:15:52+00:00

Sin descripción

---

## #1: Upgrade versions
**Creado:** 2024-07-06T08:55:07+00:00
**Cerrado:** 2024-07-06T08:55:15+00:00

Sin descripción

---

