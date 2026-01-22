# apex.message - Oracle APEX 20.2 JavaScript API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

La API `apex.message` proporciona funciones para mostrar mensajes al usuario, incluyendo mensajes de éxito, error, advertencia e información.

---

## Métodos Principales

### showPageSuccess()
Muestra un mensaje de éxito en la página.

**Sintaxis:**
```javascript
apex.message.showPageSuccess(message);
```

**Parámetros:**
- `message` (String): Mensaje a mostrar

**Ejemplo:**
```javascript
apex.message.showPageSuccess('Employee saved successfully');
```

### showPageError()
Muestra un mensaje de error en la página.

**Sintaxis:**
```javascript
apex.message.showPageError(message);
```

**Ejemplo:**
```javascript
apex.message.showPageError('Error: Invalid employee code');
```

### showPageWarning()
Muestra un mensaje de advertencia.

**Sintaxis:**
```javascript
apex.message.showPageWarning(message);
```

**Ejemplo:**
```javascript
apex.message.showPageWarning('This operation cannot be undone');
```

### showPageInfo()
Muestra un mensaje informativo.

**Sintaxis:**
```javascript
apex.message.showPageInfo(message);
```

**Example:**
```javascript
apex.message.showPageInfo('Processing in background...');
```

### alert()
Muestra un diálogo de alerta.

**Sintaxis:**
```javascript
apex.message.alert(message, options);
```

**Parámetros:**
- `message` (String): Mensaje
- `options` (Object): Opciones (title, icon, etc.)

**Ejemplo:**
```javascript
apex.message.alert('Processing completed', {
    title: 'Information',
    icon: 'INFORMATION'
});
```

### confirm()
Muestra diálogo de confirmación.

**Sintaxis:**
```javascript
apex.message.confirm(message, options);
```

**Ejemplo:**
```javascript
apex.message.confirm('Delete this employee?', {
    title: 'Confirm Delete',
    icon: 'WARNING',
    okLabel: 'Yes',
    cancelLabel: 'No',
    callback: function(ok) {
        if (ok) {
            deleteEmployee();
        }
    }
});
```

---

## Ejemplos Prácticos

### Ejemplo 1: Validación con mensaje de error
```javascript
function validateForm() {
    var empId = apex.item('P10_EMPLOYEE_ID').getValue();
    
    if (!empId) {
        apex.message.showPageError('Employee ID is required');
        return false;
    }
    
    return true;
}
```

### Ejemplo 2: Confirmación antes de eliminar
```javascript
function deleteEmployee() {
    var empId = apex.item('P10_EMPLOYEE_ID').getValue();
    
    apex.message.confirm('Are you sure you want to delete this employee?', {
        title: 'Delete Confirmation',
        icon: 'WARNING',
        okLabel: 'Delete',
        cancelLabel: 'Cancel',
        callback: function(ok) {
            if (ok) {
                // Proceder con eliminación
                apex.server.process('DELETE_EMPLOYEE', {
                    pageItems: 'P10_EMPLOYEE_ID',
                    success: function() {
                        apex.message.showPageSuccess('Employee deleted');
                    }
                });
            }
        }
    });
}
```

### Ejemplo 3: Mensajes en secuencia
```javascript
function processEmployees() {
    apex.message.showPageInfo('Processing started...');
    
    apex.server.process('PROCESS_BULK', {
        pageItems: 'P10_DEPARTMENT_ID',
        success: function(count) {
            apex.message.showPageSuccess(count + ' employees processed');
        },
        error: function() {
            apex.message.showPageError('Processing failed');
        }
    });
}
```

### Ejemplo 4: Mensaje de alerta con opciones
```javascript
function showInfo() {
    apex.message.alert('Employee information updated', {
        title: 'Update Successful',
        icon: 'SUCCESS',
        width: 400
    });
}
```

---

## Tipos de Mensajes

| Método | Tipo | Icono |
|--------|------|-------|
| `showPageSuccess` | Éxito | ✓ Verde |
| `showPageError` | Error | ✗ Rojo |
| `showPageWarning` | Advertencia | ⚠ Amarillo |
| `showPageInfo` | Información | ℹ Azul |

---

## Iconos Disponibles

```javascript
'SUCCESS'       // Marca de éxito
'ERROR'         // X de error
'WARNING'       // Triángulo de advertencia
'INFORMATION'   // i de información
'QUESTION'      // ? de pregunta
```

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **JavaScript**: ES5+

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aexjs/apex_message.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20