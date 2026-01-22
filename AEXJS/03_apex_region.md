# apex.region - Oracle APEX 20.2 JavaScript API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

La API `apex.region` proporciona funciones para acceder y manipular regiones de página, permitiendo control sobre reportes, gráficos y otros componentes de región.

---

## Métodos Principales

### getRegion()
Obtiene una instancia de región para manipularla.

**Sintaxis:**
```javascript
apex.region(regionStaticId);
```

**Parámetros:**
- `regionStaticId` (String): ID estático de la región

**Ejemplo:**
```javascript
var employeeRegion = apex.region('employees');
```

### refresh()
Actualiza el contenido de una región.

**Sintaxis:**
```javascript
apex.region(regionStaticId).refresh();
```

**Ejemplo:**
```javascript
apex.region('employees').refresh();
```

### getActions()
Obtiene las acciones disponibles de una región (para gráficos).

**Sintaxis:**
```javascript
apex.region(regionStaticId).getActions();
```

### getSelection()
Obtiene los registros seleccionados en una región.

**Sintaxis:**
```javascript
apex.region(regionStaticId).getSelection();
```

**Ejemplo:**
```javascript
var selectedRows = apex.region('employees').getSelection();
console.log('Selected: ' + selectedRows);
```

---

## Ejemplos Prácticos

### Ejemplo 1: Actualizar región
```javascript
function refreshEmployeeList() {
    apex.region('employees_ir').refresh();
}
```

### Ejemplo 2: Actualizar región después de cambio
```javascript
function onDepartmentChange() {
    var deptId = apex.item('P10_DEPARTMENT_ID').getValue();
    
    // Actualizar región con nuevo filtro
    apex.region('employees_ir').refresh();
}
```

### Ejemplo 3: Trabajar con selecciones
```javascript
function deleteSelectedEmployees() {
    var selected = apex.region('employees_ir').getSelection();
    
    if (selected.length === 0) {
        alert('Please select at least one employee');
        return;
    }
    
    console.log('Selected employees: ' + selected);
    // Enviar a servidor para eliminar
}
```

### Ejemplo 4: Control de gráficos
```javascript
function updateChart() {
    var chartRegion = apex.region('sales_chart');
    
    if (chartRegion) {
        chartRegion.refresh();
    }
}
```

---

## Tipos de Regiones Soportadas

1. **Interactive Report** - Reporte interactivo
2. **Classic Report** - Reporte clásico
3. **Chart** - Gráfico
4. **Form** - Formulario
5. **HTML** - HTML
6. **Plug-in** - Componentes personalizados

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **JavaScript**: ES5+

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aexjs/apex_region.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20