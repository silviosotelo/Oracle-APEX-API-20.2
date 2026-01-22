# APEX 20.2 - Integration Guide
## Guía de Integración, Mejores Prácticas y Patrones

---

## 📖 Table of Contents

1. [Introducción](#introducción)
2. [Patrones Arquitectónicos](#patrones-arquitectónicos)
3. [Trabajar con Formularios](#trabajar-con-formularios)
4. [Gestión de Datos](#gestión-de-datos)
5. [Comunicación Cliente-Servidor](#comunicación-cliente-servidor)
6. [Seguridad](#seguridad)
7. [Performance](#performance)
8. [Debugging](#debugging)
9. [Ejemplos Completos](#ejemplos-completos)

---

## Introducción

Esta guía proporciona patrones probados y mejores prácticas para desarrolladores APEX. Combina conocimiento de las APIs PL/SQL y JavaScript.

### Requisitos Previos

- APEX 20.2.0.00.20 o superior
- Oracle Database 12c R1.2 o superior
- Conocimiento básico de PL/SQL y JavaScript

---

## Patrones Arquitectónicos

### Arquitectura Cliente-Servidor en APEX

```
┌─────────────────┐
│   NAVEGADOR     │
│  (JavaScript)   │
│  - apex.item    │
│  - apex.server  │
│  - apex.message │
└────────┬────────┘
         │ AJAX / HTTP
         ↓
┌─────────────────────────────┐
│    SERVIDOR APEX            │
│  (PL/SQL)                   │
│  - Procesos                 │
│  - APEX_COLLECTION          │
│  - APEX_ESCAPE              │
└────────┬────────────────────┘
         │ SQL
         ↓
┌─────────────────┐
│  ORACLE DB      │
│  - Tablas       │
│  - Vistas       │
│  - Paquetes     │
└─────────────────┘
```

### Flujo Típico de Una Aplicación

```
1. Usuario accede página
   ↓
2. APEX carga items (APEX_APPLICATION)
   ↓
3. JavaScript ejecuta Dynamic Actions
   ↓
4. Usuario ingresa datos (apex.item.getValue())
   ↓
5. Validación cliente (JavaScript)
   ↓
6. Llamada AJAX al servidor (apex.server.process())
   ↓
7. Validación servidor (APEX_ESCAPE, APEX_COLLECTION)
   ↓
8. Procesar datos (PL/SQL)
   ↓
9. Retornar respuesta
   ↓
10. Mostrar mensaje (apex.message.showPageSuccess())
   ↓
11. Actualizar región (apex.region.refresh())
```

---

## Trabajar con Formularios

### Lectura de Valores

```javascript
// Obtener valor de un item
var firstName = apex.item('P10_FIRST_NAME').getValue();

// Obtener múltiples valores
var empData = {
    id: apex.item('P10_EMPLOYEE_ID').getValue(),
    firstName: apex.item('P10_FIRST_NAME').getValue(),
    lastName: apex.item('P10_LAST_NAME').getValue(),
    salary: apex.item('P10_SALARY').getValue()
};

// Validar que no sea vacío
if (!firstName || firstName.trim() === '') {
    apex.message.showPageError('First name is required');
    return false;
}

return true;
```

### Establecer Valores

```javascript
// Establecer valor simple
apex.item('P10_EMPLOYEE_ID').setValue('101');

// Establecer sin disparar evento
apex.item('P10_EMPLOYEE_ID').setValue('101', true);

// Establecer múltiples valores
function setEmployeeData(emp) {
    apex.item('P10_FIRST_NAME').setValue(emp.firstName);
    apex.item('P10_LAST_NAME').setValue(emp.lastName);
    apex.item('P10_SALARY').setValue(emp.salary);
}
```

### Validación Integrada

```plsql
-- En servidor (PL/SQL)
CREATE OR REPLACE PROCEDURE validate_employee (
    p_emp_id NUMBER,
    p_first_name VARCHAR2,
    p_last_name VARCHAR2
) IS
BEGIN
    -- Validación de campos requeridos
    IF p_first_name IS NULL THEN
        RAISE_APPLICATION_ERROR(-20001, 'First name is required');
    END IF;
    
    IF p_last_name IS NULL THEN
        RAISE_APPLICATION_ERROR(-20001, 'Last name is required');
    END IF;
    
    -- Validación de negocio
    IF p_emp_id IS NOT NULL THEN
        FOR rec IN (SELECT 1 FROM employees WHERE employee_id = p_emp_id) LOOP
            RAISE_APPLICATION_ERROR(-20002, 'Employee ID already exists');
        END LOOP;
    END IF;
END;
```

```javascript
// En cliente (JavaScript)
function validateEmployeeForm() {
    var empId = apex.item('P10_EMPLOYEE_ID').getValue();
    var firstName = apex.item('P10_FIRST_NAME').getValue();
    var lastName = apex.item('P10_LAST_NAME').getValue();
    
    // Validación cliente
    if (!firstName) {
        apex.message.showPageError('First name required');
        return false;
    }
    
    if (!lastName) {
        apex.message.showPageError('Last name required');
        return false;
    }
    
    return true;
}
```

---

## Gestión de Datos

### Procesar Datos Dinámicos

**Estructura en servidor (PL/SQL):**

```plsql
CREATE OR REPLACE PROCEDURE process_employee_bulk IS
    v_count NUMBER := 0;
BEGIN
    -- Procesar arrays g_f01, g_f02, etc.
    IF apex_application.g_f01.COUNT = 0 THEN
        apex_application.g_print_success_message := 'No data to process';
        RETURN;
    END IF;
    
    FOR i IN 1..apex_application.g_f01.COUNT LOOP
        UPDATE employees
        SET 
            first_name = apex_application.g_f02(i),
            last_name = apex_application.g_f03(i),
            salary = TO_NUMBER(apex_application.g_f04(i))
        WHERE employee_id = TO_NUMBER(apex_application.g_f01(i));
        
        v_count := v_count + SQL%ROWCOUNT;
    END LOOP;
    
    COMMIT;
    apex_application.g_print_success_message := 'Updated ' || v_count || ' records';
    
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        apex_debug.error('Error: %s', SQLERRM);
        RAISE;
END;
```

### Usar Colecciones para Transformación

```plsql
CREATE OR REPLACE PROCEDURE import_employees (p_file_data CLOB) IS
BEGIN
    -- 1. Crear colección vacía
    IF apex_collection.collection_exists('IMPORT_TEMP') THEN
        apex_collection.delete_collection('IMPORT_TEMP');
    END IF;
    
    -- 2. Crear colección desde datos
    apex_collection.create_collection_from_query_b(
        p_collection_name => 'IMPORT_TEMP',
        p_query => 'SELECT * FROM imported_data'
    );
    
    -- 3. Procesar colección
    FOR i IN 1..apex_collection.get_member_count('IMPORT_TEMP') LOOP
        INSERT INTO employees (first_name, last_name)
        SELECT c001, c002
        FROM apex_collections
        WHERE collection_name = 'IMPORT_TEMP'
        AND seq = i;
    END LOOP;
    
    COMMIT;
END;
```

---

## Comunicación Cliente-Servidor

### Patrón AJAX Básico

```javascript
// Cliente
function saveEmployee() {
    apex.server.process('SAVE_EMPLOYEE', {
        pageItems: 'P10_EMPLOYEE_ID,P10_FIRST_NAME,P10_LAST_NAME',
        success: function(data) {
            apex.message.showPageSuccess('Employee saved');
            apex.region('employees').refresh();
        },
        error: function(xhr, status, err) {
            apex.message.showPageError('Error: ' + err);
        }
    });
}
```

```plsql
-- Servidor
CREATE OR REPLACE PROCEDURE save_employee_ajax IS
    v_emp_id NUMBER := TO_NUMBER(apex_application.g_x01);
    v_first_name VARCHAR2(100) := apex_application.g_x02;
    v_last_name VARCHAR2(100) := apex_application.g_x03;
BEGIN
    -- Validar
    IF v_first_name IS NULL THEN
        HTP.PRINT('ERROR:First name required');
        RETURN;
    END IF;
    
    -- Procesar
    IF v_emp_id IS NULL THEN
        INSERT INTO employees (first_name, last_name)
        VALUES (v_first_name, v_last_name);
    ELSE
        UPDATE employees
        SET first_name = v_first_name, last_name = v_last_name
        WHERE employee_id = v_emp_id;
    END IF;
    
    COMMIT;
    HTP.PRINT('SUCCESS');
    
EXCEPTION
    WHEN OTHERS THEN
        HTP.PRINT('ERROR:' || SQLERRM);
        ROLLBACK;
END;
```

---

## Seguridad

### Prevención de XSS

```javascript
// MAL - sin escape
var userComment = apex.item('P10_COMMENT').getValue();
$('#output').html('<p>' + userComment + '</p>');  // VULNERABLE

// BIEN - con escape
var userComment = apex.item('P10_COMMENT').getValue();
var safeComment = apex.util.escapeHtml(userComment);
$('#output').html('<p>' + safeComment + '</p>');  // SEGURO
```

```plsql
-- PL/SQL
DECLARE
    v_comment VARCHAR2(1000) := apex_application.g_x01;
    v_safe_comment VARCHAR2(2000);
BEGIN
    v_safe_comment := apex_escape.html(v_comment);
    INSERT INTO comments (text) VALUES (v_safe_comment);
END;
```

### Prevención de SQL Injection

```plsql
-- MAL - concatenación (VULNERABLE)
DECLARE
    v_emp_id VARCHAR2(10) := apex_application.g_x01;
    v_query VARCHAR2(1000);
BEGIN
    v_query := 'SELECT * FROM employees WHERE id = ' || v_emp_id;
    -- VULNERABLE a SQL injection
END;

-- BIEN - bind variables (SEGURO)
DECLARE
    v_emp_id NUMBER := TO_NUMBER(apex_application.g_x01);
BEGIN
    SELECT * INTO v_emp FROM employees WHERE id = v_emp_id;
    -- SEGURO - tipado correctamente
END;
```

---

## Performance

### Caché de Datos

```javascript
// Cachear datos en cliente
var employeeCache = {};

function getEmployeeFromCache(empId) {
    if (!employeeCache[empId]) {
        // Obtener del servidor
        apex.server.process('GET_EMPLOYEE_DATA', {
            pageItems: 'P10_EMPLOYEE_ID',
            success: function(data) {
                employeeCache[empId] = JSON.parse(data);
            }
        });
    }
    return employeeCache[empId];
}
```

### Lazy Loading

```javascript
// Cargar datos solo cuando sea necesario
function lazyLoadRegion() {
    if (!apex.region('expensive_data').isLoaded()) {
        apex.region('expensive_data').refresh();
    }
}
```

---

## Debugging

### Logging en Servidor

```plsql
CREATE OR REPLACE PROCEDURE debug_example IS
BEGIN
    apex_debug.enter('debug_example');
    apex_debug.message('User: %s', apex_application.g_user);
    apex_debug.message('App: %s, Page: %s', 
        apex_application.g_app_id,
        apex_application.g_current_page_id);
    
    -- Lógica
    NULL;
    
    apex_debug.exit('debug_example');
    
EXCEPTION
    WHEN OTHERS THEN
        apex_debug.error('Exception: %s', SQLERRM);
        RAISE;
END;
```

### Logging en Cliente

```javascript
// Activar debug
if (apex.env.DEBUG) {
    console.log('Debug mode ON');
}

// Loguear eventos
apex.event.on(document, 'apexrefresh', function() {
    console.log('Region refreshed at: ' + new Date());
});
```

---

## Ejemplos Completos

### Ejemplo 1: CRUD Completo

```plsql
-- Servidor
CREATE OR REPLACE PROCEDURE crud_employee (p_action VARCHAR2) IS
BEGIN
    CASE p_action
        WHEN 'INSERT' THEN
            INSERT INTO employees (first_name, last_name, salary)
            VALUES (apex_application.g_x01, apex_application.g_x02, 
                    TO_NUMBER(apex_application.g_x03));
        
        WHEN 'UPDATE' THEN
            UPDATE employees
            SET first_name = apex_application.g_x01,
                last_name = apex_application.g_x02,
                salary = TO_NUMBER(apex_application.g_x03)
            WHERE employee_id = TO_NUMBER(apex_application.g_x04);
        
        WHEN 'DELETE' THEN
            DELETE FROM employees
            WHERE employee_id = TO_NUMBER(apex_application.g_x01);
    END CASE;
    
    COMMIT;
    HTP.PRINT('SUCCESS');
    
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        HTP.PRINT('ERROR:' || SQLERRM);
END;
```

```javascript
// Cliente
function crudEmployee(action) {
    var empId = apex.item('P10_EMPLOYEE_ID').getValue();
    var firstName = apex.item('P10_FIRST_NAME').getValue();
    var lastName = apex.item('P10_LAST_NAME').getValue();
    var salary = apex.item('P10_SALARY').getValue();
    
    apex.server.process('CRUD_EMPLOYEE', {
        pageItems: 'P10_EMPLOYEE_ID,P10_FIRST_NAME,P10_LAST_NAME,P10_SALARY',
        success: function(data) {
            apex.message.showPageSuccess('Operation completed');
            apex.region('employees').refresh();
        },
        error: function() {
            apex.message.showPageError('Operation failed');
        }
    });
}
```

---

## 📚 Referencias Adicionales

- [README INDEX](README_INDEX.md)
- [SEARCH INDEX](SEARCH_INDEX.md)
- [Documentación oficial de Oracle APEX](https://docs.oracle.com/en/database/oracle/application-express/20.2/)

---

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20