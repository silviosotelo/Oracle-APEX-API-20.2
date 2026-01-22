# apex.server - Oracle APEX 20.2 JavaScript API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

La API `apex.server` proporciona funciones para realizar llamadas AJAX (asincrónicas) al servidor, permitiendo comunicación entre JavaScript y procedimientos PL/SQL sin recargar la página.

---

## Métodos Principales

### process()
Ejecuta un proceso en el servidor de manera asincrónica.

**Sintaxis:**
```javascript
apex.server.process(
    processName,
    {
        pageItems: itemNames,
        success: callbackFunction,
        error: errorFunction,
        dataType: dataType
    }
);
```

**Parámetros:**
- `processName` (String): Nombre del proceso AJAX
- `pageItems` (String): Items a enviar (separados por coma)
- `success` (Function): Función de éxito (recibe data)
- `error` (Function): Función de error
- `dataType` (String): Tipo de dato ('text', 'json', 'html')

**Ejemplo:**
```javascript
apex.server.process('PROCESS_EMPLOYEE', {
    pageItems: 'P10_EMPLOYEE_ID,P10_FIRST_NAME',
    success: function(data) {
        alert('Process completed: ' + data);
    },
    error: function(xhr, status, err) {
        alert('Error: ' + err);
    }
});
```

### call()
Llama a un proceso y retorna datos.

**Sintaxis:**
```javascript
apex.server.process(
    processName,
    {
        pageItems: itemNames,
        success: function(data) {}
    }
);
```

---

## Ejemplos Prácticos

### Ejemplo 1: Llamada simple al servidor
```javascript
function saveEmployee() {
    apex.server.process('SAVE_EMPLOYEE', {
        pageItems: 'P10_EMPLOYEE_ID,P10_FIRST_NAME,P10_LAST_NAME,P10_SALARY',
        success: function(data) {
            apex.message.showPageSuccess('Employee saved successfully');
        },
        error: function(xhr) {
            apex.message.showPageError('Error saving employee');
        }
    });
}
```

### Ejemplo 2: Procesamiento con resultado
```javascript
function validateEmployeeCode(empCode) {
    apex.server.process('VALIDATE_CODE', {
        pageItems: 'P10_EMPLOYEE_CODE',
        success: function(data) {
            if (data === 'VALID') {
                console.log('Code is valid');
            } else {
                alert('Code is invalid');
            }
        }
    });
}
```

### Ejemplo 3: Operación con manejo de errores
```javascript
function updateSalary(empId, newSalary) {
    apex.server.process('UPDATE_SALARY', {
        pageItems: 'P10_EMPLOYEE_ID',
        success: function(data) {
            console.log('Updated: ' + data);
            // Actualizar tabla
            apex.region('employees_ir').refresh();
        },
        error: function(xhr, status, err) {
            if (xhr.status === 404) {
                alert('Employee not found');
            } else {
                alert('Error: ' + err);
            }
        },
        dataType: 'json'
    });
}
```

### Ejemplo 4: Procesamiento en lote
```javascript
function processMultipleEmployees() {
    var selected = apex.region('employees_ir').getSelection();
    
    if (selected.length === 0) {
        alert('No employees selected');
        return;
    }
    
    apex.server.process('BATCH_PROCESS', {
        pageItems: 'P10_SELECTED_IDS',
        success: function(data) {
            apex.message.showPageSuccess(data + ' employees processed');
            apex.region('employees_ir').refresh();
        },
        error: function(xhr) {
            apex.message.showPageError('Batch processing failed');
        }
    });
}
```

---

## Procesos AJAX en APEX

**Para crear un proceso AJAX:**

1. Ir a Page Designer
2. Seleccionar página
3. Ir a Processing → Processes
4. Crear nuevo proceso con tipo "Execute PL/SQL Code"
5. Configurar como "AJAX" si es necesario

**Ejemplo de procedimiento PL/SQL para AJAX:**
```plsql
CREATE OR REPLACE PROCEDURE save_employee_ajax
AS
BEGIN
    UPDATE employees
    SET 
        first_name = apex_application.g_x01,
        last_name = apex_application.g_x02,
        salary = TO_NUMBER(apex_application.g_x03)
    WHERE employee_id = apex_application.g_x04;
    
    HTP.PRINT('Employee saved successfully');
    COMMIT;
    
EXCEPTION
    WHEN OTHERS THEN
        HTP.PRINT('Error: ' || SQLERRM);
        ROLLBACK;
END;
```

---

## Variables de Contexto para AJAX

```javascript
// Variables disponibles en contexto AJAX
apex.env.APP_ID          // ID de aplicación
apex.env.SESSION_ID      // ID de sesión
apex.env.PAGE_ID         // ID de página actual
apex.env.REQUEST         // Request actual
```

---

## Consideraciones de Performance

1. **Asincrónico**: Las llamadas son no-bloqueantes.

2. **Callbacks**: Implementa siempre success y error.

3. **Validación**: Valida en cliente y servidor.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **JavaScript**: ES5+

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aexjs/apex_server.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20