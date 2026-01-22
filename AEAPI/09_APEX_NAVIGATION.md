# APEX_NAVIGATION - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_NAVIGATION proporciona procedimientos para navegar entre páginas, establecer valores de página y controlar el flujo de la aplicación.

---

## Procedimientos Principales

### GO_TO_PAGE
Navega a una página específica.

**Sintaxis:**
```plsql
PROCEDURE GO_TO_PAGE(
    p_page IN NUMBER
);
```

**Parámetros:**
- `p_page`: Número de página APEX

**Ejemplo:**
```plsql
BEGIN
    -- Navegar a página 10
    apex_navigation.go_to_page(10);
END;
```

### GOTO_PAGE_WITH_VALUES
Navega a una página y establece valores de items.

**Sintaxis:**
```plsql
PROCEDURE GOTO_PAGE_WITH_VALUES(
    p_page     IN NUMBER,
    p_names    IN VARCHAR2 DEFAULT NULL,
    p_values   IN VARCHAR2 DEFAULT NULL
);
```

**Parámetros:**
- `p_page`: Número de página
- `p_names`: Nombres de items (separados por `:`)
- `p_values`: Valores (separados por `:`)

**Ejemplo:**
```plsql
BEGIN
    apex_navigation.goto_page_with_values(
        p_page => 10,
        p_names => 'P10_EMPLOYEE_ID:P10_DEPARTMENT_ID',
        p_values => '101:50'
    );
END;
```

### RESET_PAGINATION
Reinicia la paginación de un reporte.

**Sintaxis:**
```plsql
PROCEDURE RESET_PAGINATION(
    p_region_id IN NUMBER DEFAULT NULL
);
```

### SET_RETURN_PAGE
Establece la página de retorno después de una operación.

**Sintaxis:**
```plsql
PROCEDURE SET_RETURN_PAGE(
    p_flow_step_id IN NUMBER DEFAULT NULL
);
```

---

## Ejemplos Prácticos

### Ejemplo 1: Navegación simple después de inserción
```plsql
CREATE OR REPLACE PROCEDURE insert_employee (
    p_first_name VARCHAR2,
    p_last_name VARCHAR2,
    p_dept_id NUMBER
) IS
    v_emp_id NUMBER;
BEGIN
    INSERT INTO employees (first_name, last_name, department_id)
    VALUES (p_first_name, p_last_name, p_dept_id)
    RETURNING employee_id INTO v_emp_id;
    
    COMMIT;
    
    -- Navegar a página de detalle
    apex_navigation.goto_page_with_values(
        p_page => 20,
        p_names => 'P20_EMPLOYEE_ID',
        p_values => v_emp_id
    );
END;
```

### Ejemplo 2: Navegación condicional
```plsql
CREATE OR REPLACE PROCEDURE process_employee (p_emp_id NUMBER) IS
    v_department_id NUMBER;
BEGIN
    SELECT department_id INTO v_department_id
    FROM employees
    WHERE employee_id = p_emp_id;
    
    IF v_department_id = 10 THEN
        -- Navegar a página HR
        apex_navigation.goto_page_with_values(
            p_page => 30,
            p_names => 'P30_EMPLOYEE_ID',
            p_values => p_emp_id
        );
    ELSIF v_department_id = 20 THEN
        -- Navegar a página IT
        apex_navigation.goto_page_with_values(
            p_page => 31,
            p_names => 'P31_EMPLOYEE_ID',
            p_values => p_emp_id
        );
    END IF;
END;
```

### Ejemplo 3: Navegación con múltiples parámetros
```plsql
CREATE OR REPLACE PROCEDURE search_employees (
    p_first_name VARCHAR2,
    p_last_name VARCHAR2,
    p_dept_id NUMBER
) IS
BEGIN
    -- Navegar a página de búsqueda con filtros
    apex_navigation.goto_page_with_values(
        p_page => 25,
        p_names => 'P25_FIRST_NAME:P25_LAST_NAME:P25_DEPARTMENT_ID',
        p_values => p_first_name || ':' || p_last_name || ':' || p_dept_id
    );
END;
```

---

## Uso en Dynamic Actions

**Ejemplo: Navegar desde JavaScript**
```javascript
apex.navigation.goToPage(10);
```

---

## Consideraciones

1. **Commit**: Haz COMMIT antes de navegar si necesitas persistir datos.

2. **Validación**: Valida datos antes de navegar a la siguiente página.

3. **Sesión**: Asegúrate que la sesión sea válida.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_NAVIGATION.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20