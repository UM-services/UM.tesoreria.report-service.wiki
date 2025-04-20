# Issues Activos - Servicio de Reportes

## #24: Migración de DTOs de Kotlin a Java
**Creado:** 2025-04-20T23:22:58+00:00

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

