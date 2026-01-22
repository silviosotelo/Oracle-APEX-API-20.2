# APEX 20.2 Complete Documentation Index
## Oracle Application Express 20.2.0.00.20 - Complete API Reference

---

## 📚 Overview

Esta es una documentación completa y centralizada de todas las APIs de Oracle Application Express (APEX) versión 20.2. Contiene referencias exhaustivas de:

- **PL/SQL APIs (AEAPI)** - 12+ paquetes de servidor
- **JavaScript APIs (AEXJS)** - 10+ módulos de cliente
- **Ejemplos prácticos** - Casos de uso reales
- **Mejores prácticas** - Patrones recomendados

---

## 📋 Estructura de la Documentación

```
docs/APEX_20.2_Complete/
├── README_INDEX.md (este archivo)
├── SEARCH_INDEX.md (búsqueda rápida)
├── INTEGRATION_GUIDE.md (guía de uso)
├── AEAPI/ (APIs PL/SQL del servidor)
│   ├── 01_APEX_APPLICATION.md
│   ├── 02_APEX_COLLECTION.md
│   ├── 03_APEX_DEBUG.md
│   ├── 04_APEX_ESCAPE.md
│   ├── 05_APEX_ITEM.md
│   ├── 06_APEX_JSON.md
│   ├── 07_APEX_MAIL.md
│   ├── 08_APEX_MESSAGE.md
│   ├── 09_APEX_NAVIGATION.md
│   ├── 10_APEX_UTIL.md
│   ├── 11_APEX_THEME.md
│   ├── 12_APEX_WEB_SERVICE.md
│   └── ...más
└── AEXJS/ (APIs JavaScript del cliente)
    ├── 01_apex_navigation.md
    ├── 02_apex_item.md
    ├── 03_apex_region.md
    ├── 04_apex_server.md
    ├── 05_apex_message.md
    ├── 06_apex_event.md
    ├── 07_apex_util.md
    ├── 08_Interactive_Grid.md
    ├── 09_Interactive_Report.md
    └── ...más
```

---

## 🎯 Quick Navigation

### PL/SQL APIs (Servidor)

| # | Módulo | Descripción | Casos de Uso |
|---|--------|-------------|-------------|
| 1 | [APEX_APPLICATION](AEAPI/01_APEX_APPLICATION.md) | Variables globales y contexto | Acceder user, page, session |
| 2 | [APEX_COLLECTION](AEAPI/02_APEX_COLLECTION.md) | Colecciones temporales | Procesamiento dinámico de datos |
| 3 | [APEX_DEBUG](AEAPI/03_APEX_DEBUG.md) | Debugging y logging | Depuración y troubleshooting |
| 4 | [APEX_ESCAPE](AEAPI/04_APEX_ESCAPE.md) | Seguridad y escape | Prevención de XSS/injection |
| 5 | [APEX_ITEM](AEAPI/05_APEX_ITEM.md) | Elementos HTML dinámicos | Reportes con formularios |
| 6 | [APEX_JSON](AEAPI/06_APEX_JSON.md) | Conversión a/desde JSON | APIs REST y AJAX |
| 7 | [APEX_MAIL](AEAPI/07_APEX_MAIL.md) | Envío de correos | Notificaciones por email |
| 8 | [APEX_MESSAGE](AEAPI/08_APEX_MESSAGE.md) | Mensajes predefinidos | Mensajes multiidioma |
| 9 | [APEX_NAVIGATION](AEAPI/09_APEX_NAVIGATION.md) | Control de navegación | Flujos entre páginas |
| 10 | [APEX_UTIL](AEAPI/10_APEX_UTIL.md) | Utilidades diversas | Manejo de sesión, URL, CSV |
| 11 | [APEX_THEME](AEAPI/11_APEX_THEME.md) | Información del tema | Personalización dinámica |
| 12 | [APEX_WEB_SERVICE](AEAPI/12_APEX_WEB_SERVICE.md) | Consumir APIs externas | Integración REST |

### JavaScript APIs (Cliente)

| # | Módulo | Descripción | Casos de Uso |
|---|--------|-------------|-------------|
| 1 | [apex.navigation](AEXJS/01_apex_navigation.md) | Navegación entre páginas | Flujos de usuario |
| 2 | [apex.item](AEXJS/02_apex_item.md) | Acceso a items de página | Validación, cambios dinámicos |
| 3 | [apex.region](AEXJS/03_apex_region.md) | Control de regiones | Actualizar reportes, gráficos |
| 4 | [apex.server](AEXJS/04_apex_server.md) | Llamadas AJAX | Comunicación asincrónica |
| 5 | [apex.message](AEXJS/05_apex_message.md) | Mensajes al usuario | Alertas, confirmaciones |
| 6 | [apex.event](AEXJS/06_apex_event.md) | Eventos personalizados | Comunicación entre componentes |
| 7 | [apex.util](AEXJS/07_apex_util.md) | Utilidades JavaScript | Formato, validación |
| 8 | [Interactive Grid](AEXJS/08_Interactive_Grid.md) | Grid moderno editable | CRUD en línea |
| 9 | [Interactive Report](AEXJS/09_Interactive_Report.md) | Reporte interactivo | Filtrado, búsqueda |

---

## 🚀 Guías por Caso de Uso

### Trabajo con Formularios

```
Lectura de valores:         apex.item().getValue()
Establecer valores:         apex.item().setValue()
Validación:                 En APEX_ESCAPE + JS
Procesar dinámicamente:     APEX_ITEM + apex.item
```

**Leer más:** [Guía de Formularios](INTEGRATION_GUIDE.md#formularios)

### Gestión de Datos

```
Colecciones:                APEX_COLLECTION (servidor)
JSON:                       APEX_JSON (servidor)
REST:                       APEX_WEB_SERVICE (servidor)
CRUD en línea:              Interactive Grid (cliente)
```

**Leer más:** [Guía de Gestión de Datos](INTEGRATION_GUIDE.md#datos)

### Comunicación Cliente-Servidor

```
Asincrónica:                apex.server.process()
Síncrona:                   PL/SQL directamente
Variables globales:         APEX_APPLICATION (servidor)
Eventos:                    apex.event (cliente)
```

**Leer más:** [Guía de AJAX](INTEGRATION_GUIDE.md#ajax)

### Seguridad

```
Escape HTML:                APEX_ESCAPE.HTML()
Escape JavaScript:          APEX_ESCAPE.JAVASCRIPT()
Escape SQL:                 Bind variables
Escape URL:                 APEX_ESCAPE.URL()
```

**Leer más:** [Guía de Seguridad](INTEGRATION_GUIDE.md#seguridad)

### Debugging

```
Logging en servidor:        APEX_DEBUG.MESSAGE()
Logging en cliente:         console.log()
Activar debug:              apex_application.g_debug
Ver logs:                   Debug en App Builder
```

**Leer más:** [Guía de Debugging](INTEGRATION_GUIDE.md#debugging)

---

## 📖 Archivos Especiales

| Archivo | Propósito |
|---------|-----------|
| [SEARCH_INDEX.md](SEARCH_INDEX.md) | Búsqueda rápida por palabra clave |
| [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Guía de integración y mejores prácticas |
| README_INDEX.md | Este archivo |

---

## 🔍 Búsqueda Rápida

**¿Quiero...?**

- Enviar un correo: [APEX_MAIL](AEAPI/07_APEX_MAIL.md)
- Validar entrada: [APEX_ESCAPE](AEAPI/04_APEX_ESCAPE.md)
- Procesar dinámicamente: [APEX_COLLECTION](AEAPI/02_APEX_COLLECTION.md)
- Navegar entre páginas: [apex.navigation](AEXJS/01_apex_navigation.md)
- Llamada AJAX: [apex.server](AEXJS/04_apex_server.md)
- Mostrar mensaje: [apex.message](AEXJS/05_apex_message.md)
- Editar datos en línea: [Interactive Grid](AEXJS/08_Interactive_Grid.md)
- Filtrar reporte: [Interactive Report](AEXJS/09_Interactive_Report.md)
- Debug: [APEX_DEBUG](AEAPI/03_APEX_DEBUG.md)
- Consumir API: [APEX_WEB_SERVICE](AEAPI/12_APEX_WEB_SERVICE.md)

---

## 📞 Versión y Soporte

- **Versión APEX:** 20.2.0.00.20
- **Base de datos:** Oracle 12c R1.2 o superior
- **Navegadores:** Todos los modernos (IE11+)
- **Última actualización:** 2026-01-22

---

## 📝 Notas

1. Todos los ejemplos incluyen tanto sintaxis como casos de uso prácticos
2. Las mejores prácticas están integradas en cada sección
3. Compatibilidad con APEX 21+ documentada donde sea relevante
4. Énfasis en seguridad y performance

---

**Disclaimer:** Esta documentación se proporciona como referencia educativa. Consulta la documentación oficial de Oracle para soporte técnico.

**Fuente oficial:** https://docs.oracle.com/en/database/oracle/application-express/20.2/

---

**Última actualización:** 2026-01-22 03:43 AM UTC  
**Mantenedor:** APEX Documentation Project