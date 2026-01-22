# Interactive Grid - Oracle APEX 20.2 JavaScript API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

Interactive Grid es un componente moderno y flexible para mostrar datos tabulares con capacidades de edición en línea, sorting, filtering y exportación. Proporciona una interfaz JavaScript para control dinámico.

---

## Acceso a Interactive Grid

### Obtener instancia
```javascript
var grid = apex.region('region_static_id').widget().interactiveGrid('getViews', 'grid');
```

---

## Métodos Principales

### getViews()
Obtiene las vistas disponibles (grid, chart, etc.).

**Ejemplo:**
```javascript
var views = apex.region('employees').widget().interactiveGrid('getViews');
```

### getActiveView()
Obtiene la vista activa.

**Ejemplo:**
```javascript
var activeView = apex.region('employees').widget().interactiveGrid('getActiveView');
```

### refresh()
Actualiza el grid.

**Ejemplo:**
```javascript
apex.region('employees').widget().interactiveGrid('refresh');
```

### getSelectedRecords()
Obtiene registros seleccionados.

**Sintaxis:**
```javascript
var selected = grid.model.getSelectedRecords();
```

**Ejemplo:**
```javascript
function deleteSelectedRows() {
    var grid = apex.region('employees').widget().interactiveGrid('getViews', 'grid');
    var selected = grid.model.getSelectedRecords();
    
    if (selected.length === 0) {
        alert('No rows selected');
        return;
    }
    
    console.log('Selected: ' + selected.length + ' rows');
}
```

### getValue()
Obtiene valor de celda.

**Sintaxis:**
```javascript
var value = grid.model.getValue(recordId, columnName);
```

---

## Filtros en Interactive Grid

### Aplicar filtro programáticamente
```javascript
var filterSpec = {
    columnId: 'EMPLOYEE_ID',
    operator: '=',
    value: 101
};

grid.model.setFilter([filterSpec]);
```

### Limpiar filtros
```javascript
grid.model.setFilter([]);
```

---

## Ejemplos Prácticos

### Ejemplo 1: Seleccionar registros y procesar
```javascript
function processSelectedEmployees() {
    var grid = apex.region('employees').widget().interactiveGrid('getViews', 'grid');
    var selected = grid.model.getSelectedRecords();
    
    if (selected.length === 0) {
        apex.message.showPageWarning('No employees selected');
        return;
    }
    
    var ids = [];
    selected.forEach(function(rec) {
        ids.push(grid.model.getValue(rec, 'EMPLOYEE_ID'));
    });
    
    apex.server.process('PROCESS_EMPLOYEES', {
        pageItems: 'P10_EMPLOYEE_IDS',
        success: function() {
            apex.message.showPageSuccess('Processed ' + ids.length + ' employees');
            apex.region('employees').widget().interactiveGrid('refresh');
        }
    });
}
```

### Ejemplo 2: Filtrar por departamento
```javascript
function filterByDepartment(deptId) {
    var grid = apex.region('employees').widget().interactiveGrid('getViews', 'grid');
    
    var filterSpec = {
        columnId: 'DEPARTMENT_ID',
        operator: '=',
        value: deptId
    };
    
    grid.model.setFilter([filterSpec]);
}
```

### Ejemplo 3: Reaccionar a cambios
```javascript
apex.event.on('.ig-grid', 'igselectionchange', function(event) {
    var grid = apex.region('employees').widget().interactiveGrid('getViews', 'grid');
    var selected = grid.model.getSelectedRecords();
    console.log('Selected rows: ' + selected.length);
});
```

---

## Columnas en Interactive Grid

| Tipo | Descripción |
|------|-------------|
| Text | Texto simple |
| Number | Número |
| Date | Fecha |
| Checkbox | Casilla de verificación |
| Link | Hipervínculo |
| Select List | Dropdown |
| Color Picker | Selector de color |

---

## Consideraciones

1. **Edición en línea**: IG soporta edición directa de filas.

2. **Validación**: Se valida en cliente y servidor.

3. **Performance**: Optimizado para grandes volúmenes.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Recomendado**: Para nuevas aplicaciones

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aexjs/Interactive_Grid.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20