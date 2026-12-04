# Trabajo Final IF-1116 — 2026-II

## OpenTelemetry Kotlin

Corrección de los límites de atributos de SpanAdapter.

## Integrantes

- Connie Durán — @ConnieDR8
- Kiara De La Vega — @KrisD08

## Proyecto elegido

OpenTelemetry Kotlin es una implementación de OpenTelemetry
basada en Kotlin Multiplatform, orientada a la observabilidad
de aplicaciones.

## Contribución

Se corrigieron dos problemas en SpanAdapter:

- Actualización de atributos existentes cuando se alcanza
  el límite de cantidad.
- Truncado de valores de texto según el límite de longitud
  configurado.

Se incorporaron dos pruebas automatizadas de regresión.

## Enlaces de la contribución

- [Repositorio oficial](https://github.com/open-telemetry/opentelemetry-kotlin)
- [Issue #1308](https://github.com/open-telemetry/opentelemetry-kotlin/issues/1308)
- [Fork](https://github.com/KrisD08/opentelemetry-kotlin)
- [Pull Request #1331](https://github.com/open-telemetry/opentelemetry-kotlin/pull/1331)
- [Cambios implementados](https://github.com/open-telemetry/opentelemetry-kotlin/pull/1331/files)

## Estado del Pull Request

- Estado: Merged
- Fecha de integración: 27/10/2026
- Checks aprobados: 9
- Cobertura del parche: 80 %
- Merge commit: 7b77f3a

## Entregables

- [Informe técnico (Word)](./Informe_Tecnico_OpenTelemetry_Kotlin_Issue_1308.docx)
- [Presentación (PDF)](./OpenTelemetry-Kotlin-Issue-1308-Resolucion.pdf)
- [Presentación (PowerPoint)](./OpenTelemetry-Kotlin-Issue-1308-Resolucion.pptx)


## Universidad

Universidad Ricardo Palma
Escuela de Ingeniería Informática
Semestre 2026-II
