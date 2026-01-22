# apex.event - Oracle APEX 20.2 JavaScript API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

La API `apex.event` proporciona funciones para manejar eventos personalizados en APEX, permitiendo comunicación entre componentes de manera desacoplada.

---

## Métodos Principales

### trigger()
Dispara un evento personalizado.

**Sintaxis:**
```javascript
apex.event.trigger(selector, eventName, data);
```

**Parámetros:**
- `selector` (String o jQuery): Selector del elemento
- `eventName` (String): Nombre del evento
- `data` (Object): Datos adicionales

**Ejemplo:**
```javascript
// Disparar evento personalizado
apex.event.trigger('#myElement', 'custom-event', {value: 100});
```

### on()
Escucha un evento personalizado.

**Sintaxis:**
```javascript
apex.event.on(selector, eventName, function(event, data) {});
```

**Parámetros:**
- `selector` (String o jQuery): Selector del elemento
- `eventName` (String): Nombre del evento
- `function`: Manejador de evento

**Ejemplo:**
```javascript
apex.event.on('#myElement', 'custom-event', function(event, data) {
    console.log('Event fired with data: ' + data.value);
});
```

### off()
Deja de escuchar un evento personalizado.

**Sintaxis:**
```javascript
apex.event.off(selector, eventName);
```

---

## Eventos Predefinidos de APEX

### apexrefresh
Se dispara cuando se actualiza una región.

```javascript
apex.event.on('#myRegion', 'apexrefresh', function() {
    console.log('Region refreshed');
});
```

### apexchange
Se dispara cuando cambia un item.

```javascript
apex.event.on('input[name="P10_EMPLOYEE_ID"]', 'apexchange', function() {
    console.log('Value changed');
});
```

### apexafterclosedialog
Se dispara al cerrar un diálogo.

```javascript
apex.event.on(document, 'apexafterclosedialog', function() {
    console.log('Dialog closed');
});
```

---

## Ejemplos Prácticos

### Ejemplo 1: Evento personalizado simple
```javascript
// Disparar evento
function employeeSaved() {
    apex.event.trigger(document, 'employee-saved', {
        employeeId: 101,
        name: 'John Doe'
    });
}

// Escuchar evento
apex.event.on(document, 'employee-saved', function(event, data) {
    console.log('Employee saved: ' + data.employeeId);
    apex.region('employees_ir').refresh();
});
```

### Ejemplo 2: Comunicación entre componentes
```javascript
// Componente 1: Envía evento
function notifyDepartmentChange(deptId) {
    apex.event.trigger(document, 'department-changed', {
        departmentId: deptId
    });
}

// Componente 2: Escucha evento
apex.event.on(document, 'department-changed', function(event, data) {
    apex.item('P10_DEPARTMENT_ID').setValue(data.departmentId);
    apex.region('employees_ir').refresh();
});
```

### Ejemplo 3: Reaccionar a cambios de región
```javascript
apex.event.on('#employees_ir', 'apexrefresh', function() {
    console.log('Employee list refreshed');
    // Actualizar contador
    updateEmployeeCount();
});
```

### Ejemplo 4: Eventos encadenados
```javascript
function processMultipleSteps() {
    // Paso 1
    validateData(function() {
        apex.event.trigger(document, 'validation-complete');
    });
}

apex.event.on(document, 'validation-complete', function() {
    console.log('Validation complete, proceeding to save');
    saveData();
});
```

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **JavaScript**: ES5+

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aexjs/apex_event.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20