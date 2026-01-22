# APEX_COLLECTION - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_COLLECTION proporciona procedimientos y funciones para crear, manipular y consultar colecciones. Las colecciones son estructuras temporales de datos basadas en tablas que existen durante la sesión de usuario y se utilizan para procesar datos antes de insertarlos en la base de datos.

---

## Procedimientos Principales

### CREATE_COLLECTION_FROM_QUERY
Crea una colección a partir de los resultados de una consulta SQL.

**Sintaxis:**
```plsql
APEX_COLLECTION.CREATE_COLLECTION_FROM_QUERY(
    p_collection_name IN VARCHAR2,
    p_query            IN CLOB,
    p_generate_html    IN BOOLEAN DEFAULT FALSE
);
```

**Parámetros:**
- `p_collection_name`: Nombre único de la colección (máx 255 caracteres)
- `p_query`: Consulta SQL SELECT
- `p_generate_html`: Si TRUE, genera HTML para el contenido

**Ejemplo:**
```plsql
BEGIN
    apex_collection.create_collection_from_query(
        p_collection_name => 'EMPLOYEES',
        p_query => 'SELECT employee_id, first_name, last_name, salary FROM employees'
    );
END;
```

### CREATE_COLLECTION_FROM_QUERY_B
Versión más eficiente que crea colección sin verificar existencia previa.

**Sintaxis:**
```plsql
APEX_COLLECTION.CREATE_COLLECTION_FROM_QUERY_B(
    p_collection_name IN VARCHAR2,
    p_query            IN CLOB
);
```

**Ejemplo:**
```plsql
BEGIN
    apex_collection.create_collection_from_query_b(
        p_collection_name => 'EMPLOYEES',
        p_query => 'SELECT * FROM employees WHERE department_id = :P1_DEPT'
    );
EXCEPTION
    WHEN OTHERS THEN
        apex_debug.error('Error: %s', SQLERRM);
END;
```

### ADD_MEMBER
Añade un nuevo miembro (fila) a una colección existente.

**Sintaxis:**
```plsql
APEX_COLLECTION.ADD_MEMBER(
    p_collection_name IN VARCHAR2,
    p_c001            IN VARCHAR2 DEFAULT NULL,
    p_c002            IN VARCHAR2 DEFAULT NULL,
    -- ... p_c001 a p_c050 disponibles
    p_c050            IN VARCHAR2 DEFAULT NULL
);
```

**Ejemplo:**
```plsql
BEGIN
    apex_collection.add_member(
        p_collection_name => 'EMPLOYEES',
        p_c001 => 1001,              -- employee_id
        p_c002 => 'John',            -- first_name
        p_c003 => 'Doe',             -- last_name
        p_c004 => 'HR',              -- department
        p_c005 => '50000'            -- salary
    );
END;
```

### UPDATE_MEMBER
Actualiza un miembro específico de la colección.

**Sintaxis:**
```plsql
APEX_COLLECTION.UPDATE_MEMBER(
    p_collection_name IN VARCHAR2,
    p_seq             IN NUMBER,
    p_c001            IN VARCHAR2 DEFAULT NULL,
    -- ... p_c001 a p_c050
    p_c050            IN VARCHAR2 DEFAULT NULL
);
```

**Ejemplo:**
```plsql
BEGIN
    apex_collection.update_member(
        p_collection_name => 'EMPLOYEES',
        p_seq => 5,                  -- Número de secuencia (fila)
        p_c005 => '55000'            -- Nuevo salario
    );
END;
```

### DELETE_MEMBER
Elimina un miembro de la colección.

**Sintaxis:**
```plsql
APEX_COLLECTION.DELETE_MEMBER(
    p_collection_name IN VARCHAR2,
    p_seq             IN NUMBER
);
```

**Ejemplo:**
```plsql
BEGIN
    apex_collection.delete_member(
        p_collection_name => 'EMPLOYEES',
        p_seq => 3
    );
END;
```

### DELETE_COLLECTION
Elimina todos los miembros de una colección.

**Sintaxis:**
```plsql
APEX_COLLECTION.DELETE_COLLECTION(
    p_collection_name IN VARCHAR2
);
```

**Ejemplo:**
```plsql
BEGIN
    apex_collection.delete_collection('EMPLOYEES');
END;
```

### TRUNCATE_COLLECTION
Limpia una colección pero mantiene su estructura.

**Sintaxis:**
```plsql
APEX_COLLECTION.TRUNCATE_COLLECTION(
    p_collection_name IN VARCHAR2
);
```

---

## Funciones de Consulta

### COLLECTION_EXISTS
Verifica si una colección existe en la sesión actual.

**Sintaxis:**
```plsql
FUNCTION COLLECTION_EXISTS(
    p_collection_name IN VARCHAR2
) RETURN BOOLEAN;
```

**Ejemplo:**
```plsql
BEGIN
    IF apex_collection.collection_exists('EMPLOYEES') THEN
        apex_debug.message('Colección EMPLOYEES existe');
    ELSE
        apex_collection.create_collection_from_query(
            p_collection_name => 'EMPLOYEES',
            p_query => 'SELECT * FROM employees'
        );
    END IF;
END;
```

### GET_MEMBER_COUNT
Retorna el número total de miembros en una colección.

**Sintaxis:**
```plsql
FUNCTION GET_MEMBER_COUNT(
    p_collection_name IN VARCHAR2
) RETURN NUMBER;
```

**Ejemplo:**
```plsql
DECLARE
    v_count NUMBER;
BEGIN
    v_count := apex_collection.get_member_count('EMPLOYEES');
    apex_debug.message('Total members: %s', v_count);
END;
```

### GET_FIRST_SEQ
Obtiene el número de secuencia del primer miembro.

**Sintaxis:**
```plsql
FUNCTION GET_FIRST_SEQ(
    p_collection_name IN VARCHAR2
) RETURN NUMBER;
```

### GET_NEXT_SEQ
Obtiene el número de secuencia del siguiente miembro.

**Sintaxis:**
```plsql
FUNCTION GET_NEXT_SEQ(
    p_collection_name IN VARCHAR2,
    p_seq             IN NUMBER
) RETURN NUMBER;
```

---

## Vistas de Colecciones

### APEX_COLLECTIONS
Vista que contiene todos los miembros de las colecciones actuales.

**Columnas principales:**
- `COLLECTION_NAME`: Nombre de la colección
- `SEQ`: Número de secuencia del miembro
- `C001 a C050`: Datos de 50 columnas disponibles
- `COLLECTION_TIMESTAMP`: Marca de tiempo de creación

**Ejemplo:**
```plsql
SELECT collection_name, seq, c001, c002, c003
FROM apex_collections
WHERE collection_name = 'EMPLOYEES'
ORDER BY seq;
```

---

## Ejemplos Prácticos

### Ejemplo 1: Crear colección desde consulta
```plsql
CREATE OR REPLACE PROCEDURE load_employees_collection IS
BEGIN
    -- Eliminar colección anterior si existe
    IF apex_collection.collection_exists('ACTIVE_EMPLOYEES') THEN
        apex_collection.delete_collection('ACTIVE_EMPLOYEES');
    END IF;
    
    -- Crear nueva colección
    apex_collection.create_collection_from_query(
        p_collection_name => 'ACTIVE_EMPLOYEES',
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
    
    apex_debug.message('Loaded %s employees', 
        apex_collection.get_member_count('ACTIVE_EMPLOYEES'));
END;
```

### Ejemplo 2: Procesar y actualizar colección
```plsql
CREATE OR REPLACE PROCEDURE process_salary_increases IS
    v_count NUMBER;
BEGIN
    v_count := apex_collection.get_member_count('EMPLOYEES');
    
    FOR i IN 1..v_count LOOP
        -- Obtener salario actual
        SELECT col005 INTO v_new_salary FROM apex_collections
        WHERE collection_name = 'EMPLOYEES' AND seq = i;
        
        -- Aumentar 10%
        v_new_salary := v_new_salary * 1.10;
        
        -- Actualizar miembro
        apex_collection.update_member(
            p_collection_name => 'EMPLOYEES',
            p_seq => i,
            p_c005 => v_new_salary
        );
    END LOOP;
    
    COMMIT;
END;
```

### Ejemplo 3: Bulk insert desde colección a tabla
```plsql
CREATE OR REPLACE PROCEDURE bulk_insert_from_collection IS
BEGIN
    INSERT INTO employees_temp (employee_id, first_name, last_name, department_id, salary)
    SELECT 
        col001,
        col002,
        col003,
        col004,
        col005
    FROM apex_collections
    WHERE collection_name = 'EMPLOYEES';
    
    COMMIT;
    apex_application.g_print_success_message := SQL%ROWCOUNT || ' records inserted';
    
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        apex_application.g_error_message := 'Error: ' || SQLERRM;
END;
```

### Ejemplo 4: Validar datos en colección
```plsql
CREATE OR REPLACE PROCEDURE validate_collection_data IS
    v_seq NUMBER;
    v_salary NUMBER;
BEGIN
    v_seq := apex_collection.get_first_seq('EMPLOYEES');
    
    WHILE v_seq IS NOT NULL LOOP
        SELECT col005 INTO v_salary FROM apex_collections
        WHERE collection_name = 'EMPLOYEES' AND seq = v_seq;
        
        -- Validar que salario es válido
        IF v_salary IS NULL OR v_salary < 0 THEN
            apex_debug.error('Invalid salary in row %s', v_seq);
        END IF;
        
        v_seq := apex_collection.get_next_seq('EMPLOYEES', v_seq);
    END LOOP;
END;
```

---

## Notas de Performance

1. **Uso de memoria**: Las colecciones se almacenan en memoria de sesión. Úsalas para datos temporales.

2. **Límite de columnas**: Máximo 50 columnas (C001 a C050) por miembro.

3. **Limpieza**: Elimina colecciones cuando no las necesites para liberar memoria.

4. **Índices**: Las colecciones no tienen índices. Para datos grandes, usa tablas temporales.

5. **Sesión**: Las colecciones se eliminan automáticamente al finalizar la sesión.

---

## Consideraciones de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior
- **Compatibilidad**: Compatible con APEX_ITEM para procesamiento dinámico

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_COLLECTION.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20