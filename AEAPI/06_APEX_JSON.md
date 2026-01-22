# APEX_JSON - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_JSON proporciona funciones para convertir datos SQL en formato JSON y viceversa, facilitando la integración con servicios web y aplicaciones cliente basadas en JavaScript.

---

## Funciones Principales

### CONVERT
Convierte datos SQL a formato JSON.

**Sintaxis:**
```plsql
FUNCTION CONVERT(
    p_query IN CLOB,
    p_null_handling IN VARCHAR2 DEFAULT 'IGNORE'
) RETURN CLOB;
```

**Parámetros:**
- `p_query`: Consulta SQL SELECT
- `p_null_handling`: Cómo manejar NULLs ('IGNORE' o 'CONVERT_TO_EMPTY')

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_json CLOB;
    BEGIN
        v_json := apex_json.convert(
            p_query => 'SELECT employee_id, first_name, last_name, salary FROM employees'
        );
        
        -- Resultado:
        -- {
        --   "items": [
        --     { "EMPLOYEE_ID": 1, "FIRST_NAME": "John", "LAST_NAME": "Doe", "SALARY": 50000 },
        --     { "EMPLOYEE_ID": 2, "FIRST_NAME": "Jane", "LAST_NAME": "Smith", "SALARY": 55000 }
        --   ]
        -- }
    END;
END;
```

### STRINGIFY
Convierte valores a representación JSON válida.

**Sintaxis:**
```plsql
FUNCTION STRINGIFY(
    p_value IN VARCHAR2
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_json VARCHAR2(100);
    BEGIN
        v_json := apex_json.stringify('Hello "World"');
        -- Resultado: "Hello \"World\""
    END;
END;
```

### PARSE
Analiza una cadena JSON.

**Sintaxis:**
```plsql
PROCEDURE PARSE(
    p_string IN CLOB,
    p_callback IN VARCHAR2 DEFAULT NULL
);
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_json_str CLOB := '{"name": "John", "age": 30}';
    BEGIN
        apex_json.parse(p_string => v_json_str);
    END;
END;
```

---

## Ejemplos Prácticos

### Ejemplo 1: Exportar datos a JSON
```plsql
CREATE OR REPLACE FUNCTION get_employees_json 
RETURN CLOB IS
    v_json CLOB;
BEGIN
    v_json := apex_json.convert(
        p_query => q'[
            SELECT 
                employee_id,
                first_name,
                last_name,
                department_id,
                salary
            FROM employees
            ORDER BY last_name
        ]'
    );
    
    RETURN v_json;
END;
```

### Ejemplo 2: JSON con filtros dinámicos
```plsql
CREATE OR REPLACE FUNCTION get_dept_employees_json (p_dept_id NUMBER)
RETURN CLOB IS
    v_json CLOB;
BEGIN
    v_json := apex_json.convert(
        p_query => 'SELECT * FROM employees WHERE department_id = ' || p_dept_id
    );
    
    RETURN v_json;
END;
```

### Ejemplo 3: Manejo de NULLs en JSON
```plsql
CREATE OR REPLACE FUNCTION get_employees_json_safe
RETURN CLOB IS
    v_json CLOB;
BEGIN
    v_json := apex_json.convert(
        p_query => 'SELECT employee_id, first_name, middle_name FROM employees',
        p_null_handling => 'CONVERT_TO_EMPTY'
    );
    
    RETURN v_json;
END;
```

---

## Integración con REST Services

**Ejemplo: Exponiendo datos como REST Service**
```plsql
CREATE OR REPLACE PROCEDURE get_employees_rest IS
BEGIN
    HTP.PRINT(apex_json.convert(
        p_query => 'SELECT * FROM employees ORDER BY employee_id'
    ));
END;
```

---

## Consideraciones de Performance

1. **Tamaño de resultado**: JSON puede ser grande. Considera usar paginación.

2. **Formato**: JSON es más verboso que otros formatos. Usa compresión si es necesario.

3. **Seguridad**: Escapa valores especiales con `apex_json.stringify()`.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_JSON.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20