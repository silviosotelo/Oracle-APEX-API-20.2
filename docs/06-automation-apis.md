# Automatización y generación programática en APEX 20.2

## Contexto

Para acelerar la migración se pueden generar scripts PL/SQL que creen páginas, regiones e items basados en un blueprint derivado del XML de Forms. Esto implica el uso de APIs internas de APEX, no oficialmente soportadas y sujetas a cambios.

## APIs típicas

- `wwv_flow_api.create_page`
- `wwv_flow_api.create_page_plug`
- `wwv_flow_api.create_page_item`
- `wwv_flow_api.create_page_button`
- `wwv_flow_imp_page.create_page`
- `wwv_flow_imp_page.create_page_plug`
- `wwv_flow_imp_page.create_region_column`

## Problema de IDs de plantillas

- Las APIs requieren IDs internos de plantillas.
- Los IDs cambian entre instancias/workspaces.
- Se deben resolver por nombre de plantilla vía vistas de APEX y parametrizar por ambiente.

## Uso recomendado

- Generar scripts solo bajo petición explícita.
- Incluir comentarios de advertencia:
  - `-- INTERNAL / UNSUPPORTED API - VERIFICATION REQUIRED IN TARGET APEX 20.2 ENVIRONMENT`
- Ejecutar siempre primero en un workspace de pruebas.

## Alternativas más soportadas

- Uso de export/import de aplicaciones APEX como artefactos estándar.
- Uso de APEX_EXPORT/APEX_APPLICATION_INSTALL para clonar/instalar apps con cambios mínimos.
