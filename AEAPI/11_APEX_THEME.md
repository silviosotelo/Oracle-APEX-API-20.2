# APEX_THEME - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_THEME proporciona funciones para acceder a propiedades del tema (theme) de la aplicación APEX, permitiendo integración de estilos y personalizaciones dinámicas.

---

## Funciones Principales

### GET_THEME_ID
Obtiene el ID del tema actual.

**Sintaxis:**
```plsql
FUNCTION GET_THEME_ID RETURN NUMBER;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_theme_id NUMBER;
    BEGIN
        v_theme_id := apex_theme.get_theme_id;
        apex_debug.message('Theme ID: %s', v_theme_id);
    END;
END;
```

### GET_THEME_NAME
Obtiene el nombre del tema actual.

**Sintaxis:**
```plsql
FUNCTION GET_THEME_NAME RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_theme_name VARCHAR2(100);
    BEGIN
        v_theme_name := apex_theme.get_theme_name;
        apex_debug.message('Theme: %s', v_theme_name);
    END;
END;
```

### GET_TEMPLATE
Obtiene una plantilla de tema específica.

**Sintaxis:**
```plsql
FUNCTION GET_TEMPLATE(
    p_template_type IN VARCHAR2
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_header VARCHAR2(4000);
    BEGIN
        v_header := apex_theme.get_template('HEADER');
    END;
END;
```

---

## Ejemplos Prácticos

### Ejemplo 1: Detectar tema actual
```plsql
CREATE OR REPLACE PROCEDURE display_theme_info IS
    v_theme_id NUMBER;
    v_theme_name VARCHAR2(100);
BEGIN
    v_theme_id := apex_theme.get_theme_id;
    v_theme_name := apex_theme.get_theme_name;
    
    apex_debug.message('Current Theme - ID: %s, Name: %s', v_theme_id, v_theme_name);
END;
```

### Ejemplo 2: Aplicar estilos basados en tema
```plsql
CREATE OR REPLACE PROCEDURE style_by_theme IS
    v_css_class VARCHAR2(100);
    v_theme_name VARCHAR2(100);
BEGIN
    v_theme_name := apex_theme.get_theme_name;
    
    IF v_theme_name = 'Universal Theme' THEN
        v_css_class := 'ut-custom-class';
    ELSIF v_theme_name = 'Theme 42' THEN
        v_css_class := 'theme42-custom-class';
    ELSE
        v_css_class := 'default-class';
    END IF;
    
    apex_application.g_x01 := v_css_class;
END;
```

---

## Temas Disponibles en APEX 20.2

1. **Universal Theme** - Tema moderno y responsive (recomendado)
2. **Theme 42** - Tema legacy
3. **Theme 25** - Tema antiguo

---

## Consideraciones

1. **Caching**: La información de tema se cachea.

2. **Performance**: `get_theme_name` y `get_theme_id` son operaciones rápidas.

3. **Personalización**: Usa para aplicar CSS condicional.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_THEME.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20