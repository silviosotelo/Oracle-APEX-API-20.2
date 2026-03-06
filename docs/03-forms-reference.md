# Referencia rápida: Oracle Forms 6i (para migración)

## Estructura típica de un módulo Forms

Un módulo Forms 6i contiene al menos:

- Módulo (.fmb): definición general, ventanas, canvases, menús, parámetros.
- Bloques:
  - Data Blocks: basados en tablas/vistas o consultas.
  - Control Blocks: sin base de datos, usados para UI y parámetros.
- Items: campos de diferentes tipos (texto, número, fecha, checkbox, lista, etc.).
- Triggers: a nivel de módulo, bloque e item (por evento).
- Program Units: procedimientos y funciones PL/SQL.
- Record Groups y LOVs: listas y consultas reutilizables para selección de valores.

En migración, la extracción vía Forms2XML debe incluir todos estos elementos para que el asistente pueda analizarlos.

## Tipos de triggers relevantes para el mapeo

Ejemplos de categorías de triggers Forms que impactan en la migración:

- **Triggers de navegación y foco**
  - WHEN-NEW-FORM-INSTANCE
  - WHEN-NEW-BLOCK-INSTANCE
  - WHEN-NEW-RECORD-INSTANCE
  - WHEN-NEW-ITEM-INSTANCE

- **Triggers de consulta y procesamiento de datos**
  - PRE-QUERY
  - POST-QUERY
  - PRE-INSERT / POST-INSERT
  - PRE-UPDATE / POST-UPDATE
  - PRE-DELETE / POST-DELETE
  - ON-CLEAR-DETAILS (maestro-detalle)

- **Triggers de validación**
  - WHEN-VALIDATE-ITEM
  - WHEN-VALIDATE-RECORD

- **Triggers de teclas y comandos**
  - KEY-COMMIT
  - KEY-EXIT
  - Otros KEY-* customizados.

- **Triggers de mensajes y errores**
  - ON-ERROR
  - ON-MESSAGE

En muchos casos, las aplicaciones estándar definen triggers con convenciones específicas, pero para migración a APEX se debe concentrar en la semántica del trigger, no en la implementación exacta.

## Buenas prácticas de interpretación del XML

- Tratar el XML como un modelo de metadatos (no copiar 1:1 la experiencia Forms).
- Identificar bloques “puros de UI” vs. data blocks con DML real.
- Separar triggers de validación, navegación y lógica de negocio para mapearlos a componentes APEX adecuados.
- Extraer consultas de Record Groups para crear Shared LOVs dinámicas en APEX.
