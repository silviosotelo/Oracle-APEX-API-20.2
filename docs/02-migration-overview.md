# Visión general: Migración Oracle Forms 6i a Oracle APEX 20.2

## Objetivo

Definir una metodología repetible para migrar aplicaciones Oracle Forms 6i a Oracle APEX 20.2 usando el XML exportado (Forms2XML) como fuente única de verdad, aplicando buenas prácticas de arquitectura, seguridad y rendimiento.

## Fuentes de referencia

- Guía de solución oficial de Oracle para mover aplicaciones a APEX (incluye Forms como origen).
- Buenas prácticas y ejemplos de migración de Forms a APEX (artículos especializados y AI assistants de terceros).
- Documentación y ejemplos de wwv_flow_api / wwv_flow_imp_page para creación programática de páginas e items.

## Enfoque por fases

1. **Inventario y análisis**
   - Extraer XML de cada módulo Forms 6i (Forms2XML).
   - Identificar formularios, bloques, triggers, LOVs, relaciones maestro-detalle y complejidad de lógica PL/SQL.
   - Detectar áreas críticas: alta densidad de triggers, programación de navegación compleja, dependencias con librerías de Forms.

2. **Definición de target en APEX**
   - Decidir si cada módulo Forms será una aplicación APEX independiente o un conjunto de páginas de una app mayor.
   - Diseñar la navegación: home, dashboards, listas de navegación, breadcrumbs y páginas modales.
   - Definir esquemas de autenticación y autorización.

3. **Diseño de mapeo Forms → APEX**
   - Aplicar reglas de mapeo para bloques, items, LOVs, triggers y program units a:
     - Páginas, regiones, items, validaciones, procesos, DA, esquemas de autorización, Shared Components.
   - Refactorizar la lógica de negocio a paquetes PL/SQL en BD.

4. **Implementación o generación automática**
   - Implementación manual guiada por los blueprints generados por el asistente.
   - O bien generación programática (PL/SQL) de páginas, regiones e items usando wwv_flow_api / wwv_flow_imp_page, con plantilla parametrizable y advertencias de API interna.

5. **Pruebas, hardening y puesta en producción**
   - Testing funcional con usuarios clave.
   - Performance tuning (SQL, LOTES/TYPES, colecciones APEX).
   - Revisión de seguridad (autorizaciones, CSP, validaciones, credenciales web).

El asistente de IA se configura para trabajar dentro de este flujo, generando artefactos (blueprints, scripts, patrones) alineados a APEX 20.2 y Oracle 12c.
