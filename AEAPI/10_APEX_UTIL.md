# APEX_UTIL - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_UTIL proporciona utilidades diversas para operaciones comunes en APEX: conversiones, manejo de URLs, preparación de reportes, y más.

---

## Funciones Principales

### PREPARE_URL
Genera una URL APEX formateada correctamente.

**Sintaxis:**
```plsql
FUNCTION PREPARE_URL(
    p_url IN VARCHAR2
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_url VARCHAR2(1000);
    BEGIN
        v_url := apex_util.prepare_url('f?p=&APP_ID.:10:&SESSION.');
        -- Sustituye variables como &APP_ID. y &SESSION.
    END;
END;
```

### REDIRECT_URL
Redirige a una URL especificada.

**Sintaxis:**
```plsql
PROCEDURE REDIRECT_URL(
    p_url IN VARCHAR2
);
```

**Ejemplo:**
```plsql
BEGIN
    apex_util.redirect_url('f?p=&APP_ID.:1:&SESSION.');
END;
```

### GOTO_URL
Redirige a una URL con manejo de sesión.

**Sintaxis:**
```plsql
PROCEDURE GOTO_URL(
    p_url IN VARCHAR2
);
```

### SET_SESSION_STATE
Establece el valor de un item de la sesión.

**Sintaxis:**
```plsql
PROCEDURE SET_SESSION_STATE(
    p_item_name IN VARCHAR2,
    p_value     IN VARCHAR2
);
```

**Ejemplo:**
```plsql
BEGIN
    apex_util.set_session_state('P1_EMPLOYEE_ID', '101');
END;
```

### GET_SESSION_STATE
Obtiene el valor de un item de la sesión.

**Sintaxis:**
```plsql
FUNCTION GET_SESSION_STATE(
    p_item_name IN VARCHAR2
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_emp_id VARCHAR2(10);
    BEGIN
        v_emp_id := apex_util.get_session_state('P1_EMPLOYEE_ID');
    END;
END;
```

### COUNT_SESSION_STATE
Cuenta el número de items en la sesión.

**Sintaxis:**
```plsql
FUNCTION COUNT_SESSION_STATE RETURN NUMBER;
```

### CLEAR_SESSION_STATE
Limpia todos los items de la sesión.

**Sintaxis:**
```plsql
PROCEDURE CLEAR_SESSION_STATE;
```

### IR_LABEL_LONG
Obtiene la etiqueta larga de una columna de Interactive Report.

**Sintaxis:**
```plsql
FUNCTION IR_LABEL_LONG(
    p_application_id IN NUMBER,
    p_report_id      IN VARCHAR2,
    p_column_alias   IN VARCHAR2
) RETURN VARCHAR2;
```

### EXPORT_QUERY_TO_CSV
Exporta resultados de una consulta a CSV.

**Sintaxis:**
```plsql
PROCEDURE EXPORT_QUERY_TO_CSV(
    p_query IN VARCHAR2
);
```

**Ejemplo:**
```plsql
BEGIN
    apex_util.export_query_to_csv(
        p_query => 'SELECT * FROM employees'
    );
END;
```

---

## Ejemplos Prácticos

### Ejemplo 1: Manejo de sesión
```plsql
CREATE OR REPLACE PROCEDURE manage_session IS
    v_emp_id VARCHAR2(10);
BEGIN
    -- Establecer valor
    apex_util.set_session_state('P1_EMPLOYEE_ID', '101');
    apex_util.set_session_state('P1_DEPARTMENT_ID', '50');
    
    -- Obtener valor
    v_emp_id := apex_util.get_session_state('P1_EMPLOYEE_ID');
    apex_debug.message('Current employee: %s', v_emp_id);
END;
```

### Ejemplo 2: Redireccionamiento condicional
```plsql
CREATE OR REPLACE PROCEDURE conditional_redirect IS
    v_user_role VARCHAR2(50);
BEGIN
    v_user_role := apex_util.get_session_state('P1_USER_ROLE');
    
    IF v_user_role = 'ADMIN' THEN
        apex_util.redirect_url('f?p=&APP_ID.:100:&SESSION.');
    ELSIF v_user_role = 'MANAGER' THEN
        apex_util.redirect_url('f?p=&APP_ID.:200:&SESSION.');
    ELSE
        apex_util.redirect_url('f?p=&APP_ID.:1:&SESSION.');
    END IF;
END;
```

### Ejemplo 3: Exportar datos a CSV
```plsql
CREATE OR REPLACE PROCEDURE export_employees IS
BEGIN
    apex_util.export_query_to_csv(
        p_query => q'[
            SELECT 
                employee_id,
                first_name,
                last_name,
                department_id,
                salary
            FROM employees
            WHERE status = 'ACTIVE'
            ORDER BY last_name
        ]'
    );
END;
```

---

## Variables de Utilidad

### APEX_UTIL.G_PRINT_SUCCESS_MESSAGE
Mensaje de éxito mostrado en la página.

### APEX_UTIL.G_PRINT_ERROR_MESSAGE
Mensaje de error mostrado en la página.

---

## Consideraciones

1. **Performance**: `get_session_state` es rápido pero evita usarlo excesivamente.

2. **Validación**: Siempre valida valores antes de usar `set_session_state`.

3. **Limpieza**: Usa `clear_session_state` solo si necesitas limpiar completamente.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_UTIL.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20