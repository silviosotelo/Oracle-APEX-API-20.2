# APEX_ITEM - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_ITEM proporciona funciones para generar elementos HTML dinámicos (text, checkbox, select, date picker, etc.) que se procesarán automáticamente en los arrays globales g_f01 a g_f50 de APEX_APPLICATION.

---

## Funciones de Generación de Elementos

### TEXT
Genera un campo de texto HTML.

**Sintaxis:**
```plsql
FUNCTION TEXT(
    p_item_id      IN NUMBER,
    p_value        IN VARCHAR2 DEFAULT NULL,
    p_size         IN NUMBER DEFAULT 30,
    p_maxlength    IN NUMBER DEFAULT 255,
    p_attributes   IN VARCHAR2 DEFAULT NULL,
    p_item_id_attribute IN VARCHAR2 DEFAULT NULL
) RETURN VARCHAR2;
```

**Parámetros:**
- `p_item_id`: Identificador del elemento (1-50, corresponde a g_fXX)
- `p_value`: Valor inicial del elemento
- `p_size`: Ancho del campo en caracteres
- `p_maxlength`: Longitud máxima de entrada
- `p_attributes`: Atributos HTML adicionales

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_html VARCHAR2(1000);
    BEGIN
        v_html := apex_item.text(
            p_item_id => 1,
            p_value => 'John Doe',
            p_size => 30,
            p_maxlength => 100,
            p_attributes => 'class="form-control"'
        );
    END;
END;
```

### HIDDEN
Genera un campo oculto HTML.

**Sintaxis:**
```plsql
FUNCTION HIDDEN(
    p_item_id      IN NUMBER,
    p_value        IN VARCHAR2 DEFAULT NULL,
    p_attributes   IN VARCHAR2 DEFAULT NULL
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    -- Generar campo oculto para ID de registro
    SELECT apex_item.hidden(1, employee_id)
    FROM employees;
END;
```

### CHECKBOX
Genera un checkbox HTML.

**Sintaxis:**
```plsql
FUNCTION CHECKBOX(
    p_item_id      IN NUMBER,
    p_value        IN VARCHAR2 DEFAULT NULL,
    p_checked_values IN VARCHAR2 DEFAULT NULL,
    p_attributes   IN VARCHAR2 DEFAULT NULL
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    SELECT 
        apex_item.hidden(1, employee_id),
        apex_item.text(2, first_name),
        apex_item.checkbox(3, employee_id, NULL)  -- Checkbox no marcado
    FROM employees;
END;
```

### SELECT
Genera un select list (dropdown) HTML.

**Sintaxis:**
```plsql
FUNCTION SELECT(
    p_item_id          IN NUMBER,
    p_value            IN VARCHAR2 DEFAULT NULL,
    p_lov_query        IN CLOB DEFAULT NULL,
    p_attributes       IN VARCHAR2 DEFAULT NULL,
    p_show_extra       IN VARCHAR2 DEFAULT 'Y'
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    SELECT 
        apex_item.hidden(1, employee_id),
        apex_item.text(2, first_name),
        apex_item.select(
            p_item_id => 3,
            p_value => department_id,
            p_lov_query => 'SELECT department_name, department_id FROM departments'
        )
    FROM employees;
END;
```

### DATE_POPUP
Genera un selector de fecha con popup.

**Sintaxis:**
```plsql
FUNCTION DATE_POPUP(
    p_item_id      IN NUMBER,
    p_value        IN VARCHAR2 DEFAULT NULL,
    p_format       IN VARCHAR2 DEFAULT 'MM/DD/YYYY',
    p_attributes   IN VARCHAR2 DEFAULT NULL
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    SELECT 
        apex_item.hidden(1, employee_id),
        apex_item.text(2, first_name),
        apex_item.date_popup(
            p_item_id => 4,
            p_value => hire_date,
            p_format => 'DD/MM/YYYY'
        )
    FROM employees;
END;
```

### TEXTAREA
Genera un área de texto HTML.

**Sintaxis:**
```plsql
FUNCTION TEXTAREA(
    p_item_id      IN NUMBER,
    p_value        IN VARCHAR2 DEFAULT NULL,
    p_rows         IN NUMBER DEFAULT 5,
    p_cols         IN NUMBER DEFAULT 30,
    p_attributes   IN VARCHAR2 DEFAULT NULL
) RETURN VARCHAR2;
```

### RADIOGROUP
Genera un grupo de radio buttons.

**Sintaxis:**
```plsql
FUNCTION RADIOGROUP(
    p_item_id      IN NUMBER,
    p_value        IN VARCHAR2 DEFAULT NULL,
    p_lov_query    IN CLOB DEFAULT NULL,
    p_attributes   IN VARCHAR2 DEFAULT NULL
) RETURN VARCHAR2;
```

---

## Ejemplos Prácticos

### Ejemplo 1: Formulario dinámico de empleados
```plsql
CREATE OR REPLACE PROCEDURE display_employees_form IS
BEGIN
    -- Consulta que genera elementos dinámicos
    FOR rec IN (
        SELECT 
            APEX_ITEM.HIDDEN(1, employee_id) AS id_field,
            APEX_ITEM.TEXT(2, first_name, 30, 100, 'class="form-control"') AS fname,
            APEX_ITEM.TEXT(3, last_name, 30, 100, 'class="form-control"') AS lname,
            APEX_ITEM.SELECT(
                p_item_id => 4,
                p_value => department_id,
                p_lov_query => 'SELECT department_name, department_id FROM departments ORDER BY department_name'
            ) AS department,
            APEX_ITEM.DATE_POPUP(
                p_item_id => 5,
                p_value => hire_date,
                p_format => 'DD/MM/YYYY'
            ) AS hire_date,
            APEX_ITEM.CHECKBOX(6, employee_id, CASE WHEN status = 'A' THEN employee_id END) AS active
        FROM employees
        ORDER BY last_name
    ) LOOP
        -- Mostrar fila del formulario
        NULL;
    END LOOP;
END;
```

### Ejemplo 2: Procesar datos de apex_item
```plsql
CREATE OR REPLACE PROCEDURE process_employees_form IS
BEGIN
    -- Validar que hay datos
    IF apex_application.g_f01.COUNT = 0 THEN
        apex_application.g_print_success_message := 'No records to process';
        RETURN;
    END IF;
    
    -- Procesar cada fila
    FOR i IN 1..apex_application.g_f01.COUNT LOOP
        UPDATE employees
        SET 
            first_name = apex_application.g_f02(i),
            last_name = apex_application.g_f03(i),
            department_id = TO_NUMBER(apex_application.g_f04(i)),
            hire_date = TO_DATE(apex_application.g_f05(i), 'DD/MM/YYYY'),
            status = CASE WHEN apex_application.g_f06(i) IS NOT NULL THEN 'A' ELSE 'I' END
        WHERE employee_id = TO_NUMBER(apex_application.g_f01(i));
    END LOOP;
    
    COMMIT;
    apex_application.g_print_success_message := apex_application.g_f01.COUNT || ' records updated';
    
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        apex_application.g_error_message := 'Error: ' || SQLERRM;
END;
```

### Ejemplo 3: Formulario con validación
```plsql
CREATE OR REPLACE PROCEDURE validate_employees_form IS
    v_error_msg VARCHAR2(4000);
BEGIN
    apex_debug.enter('validate_employees_form');
    
    IF apex_application.g_f01.COUNT = 0 THEN
        RAISE_APPLICATION_ERROR(-20001, 'No data to process');
    END IF;
    
    -- Validar cada fila
    FOR i IN 1..apex_application.g_f01.COUNT LOOP
        -- Validar nombre
        IF apex_application.g_f02(i) IS NULL THEN
            v_error_msg := 'Row ' || i || ': First name is required';
            RAISE_APPLICATION_ERROR(-20001, v_error_msg);
        END IF;
        
        -- Validar apellido
        IF apex_application.g_f03(i) IS NULL THEN
            v_error_msg := 'Row ' || i || ': Last name is required';
            RAISE_APPLICATION_ERROR(-20001, v_error_msg);
        END IF;
        
        -- Validar departamento
        IF apex_application.g_f04(i) IS NULL THEN
            v_error_msg := 'Row ' || i || ': Department is required';
            RAISE_APPLICATION_ERROR(-20001, v_error_msg);
        END IF;
    END LOOP;
    
    apex_debug.message('Validation passed for %s records', apex_application.g_f01.COUNT);
    apex_debug.exit('validate_employees_form');
    
EXCEPTION
    WHEN OTHERS THEN
        apex_debug.error('Validation error: %s', SQLERRM);
        RAISE;
END;
```

---

## Correlación de Funciones y Arrays

| Función | Array | Notas |
|---------|-------|-------|
| `HIDDEN(1, ...)` | g_f01 | Campos ocultos |
| `TEXT(2, ...)` | g_f02 | Campos de texto |
| `SELECT(3, ...)` | g_f03 | Selects/Dropdowns |
| `CHECKBOX(4, ...)` | g_f04 | Checkboxes |
| `DATE_POPUP(5, ...)` | g_f05 | Selectores de fecha |
| `TEXTAREA(6, ...)` | g_f06 | Áreas de texto |
| ... | ... | |
| `FUNCTION(50, ...)` | g_f50 | Hasta 50 elementos |

---

## Consideraciones de Performance

1. **Generación HTML**: Las funciones generan HTML eficientemente.

2. **Procesamiento**: Los arrays g_fXX se procesan automáticamente.

3. **Validación**: Valida datos en el lado del servidor después del procesamiento.

4. **Seguridad**: Escapa valores antes de usar en HTML.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior
- **Recomendación**: Usar en reportes con formularios dinámicos

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_ITEM.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20