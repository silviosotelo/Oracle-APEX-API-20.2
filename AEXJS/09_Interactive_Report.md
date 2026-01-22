# Interactive Report - Oracle APEX 20.2 JavaScript API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

Interactive Report es un componente clásico para mostrar datos tabulares con capacidades de sorting, filtering, agregación y guardado de vistas personalizadas. Proporciona métodos para acceso y manipulación desde JavaScript.

---

## Acceso a Interactive Report

### Obtener instancia
```javascript
var report = apex.region('region_static_id');
```

---

## Métodos Principales

### applyFilter()
Aplica un filtro al reporte.

**Sintaxis:**
```javascript
report.applyFilter(columnName, operator, value);
```

**Parámetros:**
- `columnName` (String): Nombre de columna
- `operator` (String): Operador (=, <, >, <=, >=, <>, IN, LIKE)
- `value` (String): Valor del filtro

**Ejemplo:**
```javascript
apex.region('employees').applyFilter('DEPARTMENT_ID', '=', '10');
```

### clearFilter()
Limpia todos los filtros.

**Sintaxis:**
```javascript
apex.region('region_id').clearFilter();
```

**Ejemplo:**
```javascript
function clearAllFilters() {
    apex.region('employees').clearFilter();
}
```

### getSelectedRecords()
Obtiene registros seleccionados.

**Sintaxis:**
```javascript
var selected = apex.region('region_id').getSelectedRecords();
```

**Ejemplo:**
```javascript
function getSelectedEmployees() {
    var selected = apex.region('employees').getSelectedRecords();
    return selected;
}
```

### refresh()
Actualiza el reporte.

**Sintaxis:**
```javascript
apex.region('region_id').refresh();
```

---

## Filtros Predefinidos

### Filtro igual
```javascript
apex.region('employees').applyFilter('EMPLOYEE_ID', '=', '101');
```

### Filtro rango
```javascript
apex.region('employees').applyFilter('SALARY', '>=', '50000');
apex.region('employees').applyFilter('SALARY', '<=', '100000');
```

### Filtro LIKE
```javascript
apex.region('employees').applyFilter('FIRST_NAME', 'LIKE', '%John%');
```

### Filtro IN
```javascript
apex.region('employees').applyFilter('DEPARTMENT_ID', 'IN', '10,20,30');
```

---

## Ejemplos Prácticos

### Ejemplo 1: Filtrar por departamento
```javascript
function filterByDepartment() {
    var deptId = apex.item('P10_DEPARTMENT_ID').getValue();
    
    if (!deptId) {
        apex.region('employees').clearFilter();
    } else {
        apex.region('employees').applyFilter('DEPARTMENT_ID', '=', deptId);
    }
}
```

### Ejemplo 2: Búsqueda dinámica
```javascript
function searchEmployees() {
    var searchTerm = apex.item('P10_SEARCH').getValue();
    
    if (!searchTerm) {
        apex.region('employees').clearFilter();
        return;
    }
    
    apex.region('employees').applyFilter('FIRST_NAME', 'LIKE', '%' + searchTerm + '%');
}
```

### Ejemplo 3: Filtros múltiples
```javascript
function applyMultipleFilters() {
    var region = apex.region('employees');
    
    region.clearFilter();
    
    var dept = apex.item('P10_DEPARTMENT_ID').getValue();
    if (dept) {
        region.applyFilter('DEPARTMENT_ID', '=', dept);
    }
    
    var salary = apex.item('P10_MIN_SALARY').getValue();
    if (salary) {
        region.applyFilter('SALARY', '>=', salary);
    }
}
```

### Ejemplo 4: Procesar selecciones
```javascript
function processSelectedRows() {
    var selected = apex.region('employees').getSelectedRecords();
    
    if (selected.length === 0) {
        apex.message.showPageWarning('No rows selected');
        return;
    }
    
    apex.server.process('PROCESS_ROWS', {
        pageItems: 'P10_SELECTED_ROWS',
        success: function() {
            apex.message.showPageSuccess('Processed ' + selected.length + ' rows');
            apex.region('employees').refresh();
        }
    });
}
```

### Ejemplo 5: Filtrar por rango de fechas
```javascript
function filterByDateRange() {
    var fromDate = apex.item('P10_FROM_DATE').getValue();
    var toDate = apex.item('P10_TO_DATE').getValue();
    var region = apex.region('employees');
    
    region.clearFilter();
    
    if (fromDate) {
        region.applyFilter('HIRE_DATE', '>=', fromDate);
    }
    
    if (toDate) {
        region.applyFilter('HIRE_DATE', '<=', toDate);
    }
}
```

---

## Diferencias: Interactive Report vs Interactive Grid

| Aspecto | Interactive Report | Interactive Grid |
|--------|-------------------|-----------------|
| Edición en línea | No | Sí |
| Validación | Limitada | Completa |
| Vistas guardadas | Sí | Sí |
| Performance | Bueno | Muy bueno |
| Estado: | Legacy (pero funcional) | Moderno (recomendado) |

---

## Notas de Versión

- **APEX 20.2**: Ambas disponibles
- **Recomendación**: Usar Interactive Grid para nuevas aplicaciones

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aexjs/Interactive_Report.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20