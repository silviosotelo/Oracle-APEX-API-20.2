# apex.item - Oracle APEX 20.2 JavaScript API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

La API `apex.item` proporciona funciones para acceder y manipular items de página (campos de formulario) desde JavaScript, permitiendo validaciones y cambios de valores en tiempo real.

---

## Métodos Principales

### getValue()
Obtiene el valor actual de un item.

**Sintaxis:**
```javascript
apex.item(itemName).getValue();
```

**Parámetros:**
- `itemName` (String): Nombre del item (ej: P10_EMPLOYEE_ID)

**Ejemplo:**
```javascript
// Obtener valor
var employeeId = apex.item('P10_EMPLOYEE_ID').getValue();
console.log('Employee ID: ' + employeeId);
```

### setValue()
Establece el valor de un item.

**Sintaxis:**
```javascript
apex.item(itemName).setValue(value, [suppressChangeEvent]);
```

**Parámetros:**
- `itemName` (String): Nombre del item
- `value` (String): Nuevo valor
- `suppressChangeEvent` (Boolean, opcional): Si es true, no dispara eventos

**Ejemplo:**
```javascript
// Establecer valor
apex.item('P10_FIRST_NAME').setValue('John');

// Sin disparar eventos
apex.item('P10_FIRST_NAME').setValue('Jane', true);
```

### show()
Muestra un item ocultado.

**Sintaxis:**
```javascript
apex.item(itemName).show();
```

**Ejemplo:**
```javascript
apex.item('P10_SALARY').show();
```

### hide()
Oculta un item.

**Sintaxis:**
```javascript
apex.item(itemName).hide();
```

**Ejemplo:**
```javascript
apex.item('P10_SALARY').hide();
```

### disable()
Desactiva un item.

**Sintaxis:**
```javascript
apex.item(itemName).disable();
```

### enable()
Activa un item desactivado.

**Sintaxis:**
```javascript
apex.item(itemName).enable();
```

### isVisible()
Verifica si un item es visible.

**Sintaxis:**
```javascript
apex.item(itemName).isVisible();
```

### isDisabled()
Verifica si un item está desactivado.

**Sintaxis:**
```javascript
apex.item(itemName).isDisabled();
```

---

## Ejemplos Prácticos

### Ejemplo 1: Validación de entrada
```javascript
function validateEmployeeName() {
    var firstName = apex.item('P10_FIRST_NAME').getValue();
    
    if (!firstName || firstName.trim() === '') {
        alert('First name is required');
        return false;
    }
    
    return true;
}
```

### Ejemplo 2: Mostrar/ocultar campos condicionales
```javascript
function showHideFields() {
    var departmentId = apex.item('P10_DEPARTMENT_ID').getValue();
    
    if (departmentId == '10') {
        // HR Department - mostrar campo especial
        apex.item('P10_HR_CODE').show();
    } else {
        apex.item('P10_HR_CODE').hide();
    }
}
```

### Ejemplo 3: Cálculo dinámico
```javascript
function calculateSalary() {
    var baseSalary = parseFloat(apex.item('P10_BASE_SALARY').getValue());
    var bonus = parseFloat(apex.item('P10_BONUS').getValue());
    var total = baseSalary + bonus;
    
    apex.item('P10_TOTAL_SALARY').setValue(total.toFixed(2));
}
```

### Ejemplo 4: Habilitar/deshabilitar campos
```javascript
function enableDisableFields() {
    var isManager = apex.item('P10_IS_MANAGER').getValue();
    
    if (isManager == 'Y') {
        apex.item('P10_TEAM_SIZE').enable();
    } else {
        apex.item('P10_TEAM_SIZE').disable();
        apex.item('P10_TEAM_SIZE').setValue('');
    }
}
```

### Ejemplo 5: Validar múltiples campos
```javascript
function validateForm() {
    var errors = [];
    
    if (!apex.item('P10_EMPLOYEE_ID').getValue()) {
        errors.push('Employee ID is required');
    }
    
    if (!apex.item('P10_FIRST_NAME').getValue()) {
        errors.push('First name is required');
    }
    
    if (!apex.item('P10_LAST_NAME').getValue()) {
        errors.push('Last name is required');
    }
    
    if (errors.length > 0) {
        alert(errors.join('\n'));
        return false;
    }
    
    return true;
}
```

---

## Convenciones de Nombres de Items

```
P[PAGE_NUMBER]_[ITEM_NAME]

Ejemplos:
P10_EMPLOYEE_ID      // Page 10, Employee ID
P20_DEPARTMENT_NAME  // Page 20, Department Name
P1_SEARCH_TERM       // Page 1, Search Term
```

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **JavaScript**: ES5+

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aexjs/apex_item.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20