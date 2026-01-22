# APEX_DEBUG - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_DEBUG proporciona procedimientos para registrar mensajes de depuración en la sesión de APEX. Estos mensajes aparecen en la vista "Debug" cuando el modo debug está activado, facilitando el diagnóstico y troubleshooting de aplicaciones.

---

## Procedimientos de Logging

### MESSAGE
Registra un mensaje informativo en el log de debug.

**Sintaxis:**
```plsql
APEX_DEBUG.MESSAGE(
    p_message IN VARCHAR2,
    p0-p9     IN VARCHAR2 DEFAULT NULL
);
```

**Parámetros:**
- `p_message`: Mensaje con placeholders %s (hasta 10 parámetros)
- `p0-p9`: Valores para sustituir los placeholders

**Ejemplo:**
```plsql
BEGIN
    apex_debug.message('User: %s, Page: %s, Action: %s', 
        apex_application.g_user,
        apex_application.g_current_page_id,
        'INSERT_RECORD');
END;
```

### ERROR
Registra un mensaje de error en el log de debug.

**Sintaxis:**
```plsql
APEX_DEBUG.ERROR(
    p_message IN VARCHAR2,
    p0-p9     IN VARCHAR2 DEFAULT NULL
);
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_id NUMBER;
    BEGIN
        v_id := TO_NUMBER('invalid');
    EXCEPTION
        WHEN OTHERS THEN
            apex_debug.error('Error converting value: %s', SQLERRM);
    END;
END;
```

### WARN
Registra un mensaje de advertencia en el log de debug.

**Sintaxis:**
```plsql
APEX_DEBUG.WARN(
    p_message IN VARCHAR2,
    p0-p9     IN VARCHAR2 DEFAULT NULL
);
```

**Ejemplo:**
```plsql
BEGIN
    IF v_salary > 1000000 THEN
        apex_debug.warn('High salary detected: %s', v_salary);
    END IF;
END;
```

### INFO
Registra un mensaje informativo con nivel INFO.

**Sintaxis:**
```plsql
APEX_DEBUG.INFO(
    p_message IN VARCHAR2,
    p0-p9     IN VARCHAR2 DEFAULT NULL
);
```

### LOG
Registra un mensaje con nivel personalizado.

**Sintaxis:**
```plsql
APEX_DEBUG.LOG(
    p_message IN VARCHAR2,
    p0-p9     IN VARCHAR2 DEFAULT NULL
);
```

---

## Funciones de Control

### SHOW_TIMING
Controla si mostrar información de timing.

**Sintaxis:**
```plsql
APEX_DEBUG.SHOW_TIMING(
    p_show IN BOOLEAN DEFAULT TRUE
);
```

**Ejemplo:**
```plsql
BEGIN
    apex_debug.show_timing(TRUE);
    -- Operaciones a cronometrar
    DBMS_LOCK.SLEEP(2);
END;
```

### ENTER
Marca el inicio de una sección de código.

**Sintaxis:**
```plsql
APEX_DEBUG.ENTER(
    p_routine_name IN VARCHAR2
);
```

**Ejemplo:**
```plsql
CREATE OR REPLACE PROCEDURE process_employees IS
BEGIN
    apex_debug.enter('process_employees');
    
    -- Lógica del procedimiento
    NULL;
    
    apex_debug.message('Processing complete');
END;
```

### EXIT
Marca la salida de una sección de código.

**Sintaxis:**
```plsql
APEX_DEBUG.EXIT(
    p_routine_name IN VARCHAR2
);
```

---

## Ejemplos Prácticos

### Ejemplo 1: Debugging de procedimiento completo
```plsql
CREATE OR REPLACE PROCEDURE update_employee (p_emp_id NUMBER, p_salary NUMBER) IS
BEGIN
    apex_debug.enter('update_employee');
    apex_debug.message('Input: emp_id=%s, salary=%s', p_emp_id, p_salary);
    
    -- Validar entrada
    IF p_emp_id IS NULL THEN
        apex_debug.error('Employee ID is NULL');
        RETURN;
    END IF;
    
    IF p_salary < 0 THEN
        apex_debug.warn('Negative salary: %s', p_salary);
        RETURN;
    END IF;
    
    -- Actualizar
    UPDATE employees
    SET salary = p_salary
    WHERE employee_id = p_emp_id;
    
    apex_debug.message('Updated %s rows', SQL%ROWCOUNT);
    apex_debug.exit('update_employee');
    
EXCEPTION
    WHEN OTHERS THEN
        apex_debug.error('Exception: %s', SQLERRM);
        ROLLBACK;
END;
```

### Ejemplo 2: Debugging de performance
```plsql
CREATE OR REPLACE PROCEDURE analyze_performance IS
    v_start_time TIMESTAMP;
    v_end_time TIMESTAMP;
BEGIN
    apex_debug.enter('analyze_performance');
    apex_debug.show_timing(TRUE);
    
    v_start_time := SYSTIMESTAMP;
    
    -- Operación 1
    apex_debug.message('Starting operation 1');
    DBMS_LOCK.SLEEP(1);
    
    -- Operación 2
    apex_debug.message('Starting operation 2');
    DBMS_LOCK.SLEEP(2);
    
    v_end_time := SYSTIMESTAMP;
    apex_debug.message('Total time: %s seconds', 
        EXTRACT(SECOND FROM (v_end_time - v_start_time)));
    
    apex_debug.exit('analyze_performance');
END;
```

### Ejemplo 3: Debugging condicional
```plsql
CREATE OR REPLACE PROCEDURE conditional_debug (p_debug BOOLEAN := FALSE) IS
BEGIN
    IF p_debug THEN
        apex_debug.message('Debug mode: ON');
        apex_debug.message('User: %s', apex_application.g_user);
        apex_debug.message('App: %s', apex_application.g_app_id);
    END IF;
    
    -- Lógica normal
    NULL;
END;
```

### Ejemplo 4: Debugging de colecciones
```plsql
CREATE OR REPLACE PROCEDURE debug_collection (p_coll_name VARCHAR2) IS
    v_count NUMBER;
BEGIN
    apex_debug.enter('debug_collection');
    
    IF NOT apex_collection.collection_exists(p_coll_name) THEN
        apex_debug.warn('Collection does not exist: %s', p_coll_name);
        RETURN;
    END IF;
    
    v_count := apex_collection.get_member_count(p_coll_name);
    apex_debug.message('Collection: %s, Members: %s', p_coll_name, v_count);
    
    FOR rec IN (
        SELECT seq, c001, c002, c003
        FROM apex_collections
        WHERE collection_name = p_coll_name
    ) LOOP
        apex_debug.message('Seq=%s: %s, %s, %s', 
            rec.seq, rec.c001, rec.c002, rec.c003);
    END LOOP;
    
    apex_debug.exit('debug_collection');
END;
```

---

## Niveles de Debug

**En orden de severidad:**

1. **INFO** - Información general
2. **MESSAGE** - Mensajes estándar
3. **WARN** - Advertencias
4. **ERROR** - Errores

---

## Activar Debug en APEX

**Opción 1: Desde la URL**
```
f?p=APP_ID:PAGE_ID:SESSION:::DEBUG
```

**Opción 2: En el código**
```plsql
apex_application.g_debug := TRUE;
```

**Opción 3: En la aplicación (Admin)**
- Ir a App Builder
- Seleccionar aplicación
- Shared Components > Application Settings
- Debug: ON

---

## Consideraciones de Performance

1. **Impacto mínimo**: Los mensajes de debug no afectan significativamente el performance.

2. **Producción**: Desactiva debug en producción para evitar sobrecarga de logs.

3. **Limpieza automática**: Los logs de debug se limpian automáticamente.

4. **Tamaño máximo**: Cada mensaje tiene un límite de caracteres.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior
- **Recomendación**: Usar siempre en desarrollo, desactivar en producción

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_DEBUG.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20