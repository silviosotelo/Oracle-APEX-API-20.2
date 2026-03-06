# Oracle Forms 6i → Oracle APEX 20.2 Migration Assistant

Este proyecto define un asistente de IA (Claude) especializado en migrar Oracle Forms 6i a Oracle APEX 20.2 utilizando archivos XML (Forms2XML) como fuente principal de metadatos. El asistente genera:

- Análisis de formularios existentes.
- Blueprints de migración (especificaciones JSON/YAML).
- Patrones de diseño APEX 20.2 (páginas, regiones, items, procesos, DA, callbacks AJAX).
- Código PL/SQL y scripts de generación automática (cuando se solicite).

Se limita estrictamente a APEX 20.2 y Oracle Database 12c R1.2, evitando características posteriores.

Archivos:

- `01-system-prompt.json`: definición completa del system prompt.
- `02-migration-overview.md`: visión general y estrategia de migración.
- `03-forms-reference.md`: notas sobre estructura de Forms 6i y triggers.
- `04-apex-20.2-reference.md`: APIs y conceptos relevantes en APEX 20.2.
- `05-mapping-rules.md`: mapeo detallado Forms → APEX.
- `06-automation-apis.md`: uso controlado de wwv_flow_api / wwv_flow_imp_page.
- `07-usage-guide-claude.md`: cómo usar este asistente en el día a día.
