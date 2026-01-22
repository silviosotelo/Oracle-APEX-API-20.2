# apex.navigation - Oracle APEX 20.2 JavaScript API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

La API `apex.navigation` proporciona funciones JavaScript para navegar entre páginas, redirigir a URLs y controlar el flujo de la aplicación desde el lado del cliente.

---

## Métodos Principales

### goToPage()
Navega a una página específica dentro de la aplicación APEX.

**Sintaxis:**
```javascript
apex.navigation.goToPage(pageNumber, [options]);
```

**Parámetros:**
- `pageNumber` (Number): Número de página
- `options` (Object, opcional): Opciones adicionales

**Ejemplo:**
```javascript
// Navegar a página 10
apex.navigation.goToPage(10);

// Navegar con opciones
apex.navigation.goToPage(5, {
    set: 'P5_EMPLOYEE_ID,101'
});
```

### redirect()
Redirige a una URL externa o interna.

**Sintaxis:**
```javascript
apex.navigation.redirect(url);
```

**Parámetros:**
- `url` (String): URL destino

**Ejemplo:**
```javascript
// Redirigir a URL externa
apex.navigation.redirect('https://www.example.com');

// Redirigir a página APEX
apex.navigation.redirect('f?p=' + apex.env.APP_ID + ':10:' + apex.env.SESSION_ID);
```

### openInNewWindow()
Abre una URL en una nueva ventana.

**Sintaxis:**
```javascript
apex.navigation.openInNewWindow(url, windowName, windowFeatures);
```

**Parámetros:**
- `url` (String): URL a abrir
- `windowName` (String): Nombre de la ventana
- `windowFeatures` (String): Características de la ventana

**Ejemplo:**
```javascript
apex.navigation.openInNewWindow(
    'https://www.example.com',
    'externalWindow',
    'width=800,height=600'
);
```

---

## Ejemplos Prácticos

### Ejemplo 1: Navegación simple
```javascript
function goToEmployeeDetail(employeeId) {
    apex.navigation.goToPage(20, {
        set: 'P20_EMPLOYEE_ID,' + employeeId
    });
}
```

### Ejemplo 2: Navegación condicional
```javascript
function processEmployee() {
    var departmentId = apex.item('P10_DEPARTMENT_ID').getValue();
    
    if (departmentId == '10') {
        apex.navigation.goToPage(30);
    } else if (departmentId == '20') {
        apex.navigation.goToPage(31);
    } else {
        apex.navigation.goToPage(1);
    }
}
```

### Ejemplo 3: Redireccionamiento externo
```javascript
function openDocumentation() {
    apex.navigation.openInNewWindow(
        'https://docs.company.com',
        'documentation',
        'width=1024,height=768,scrollbars=yes'
    );
}
```

### Ejemplo 4: Navegación con múltiples parámetros
```javascript
function searchEmployees() {
    var firstName = apex.item('P10_FIRST_NAME').getValue();
    var lastName = apex.item('P10_LAST_NAME').getValue();
    var deptId = apex.item('P10_DEPARTMENT_ID').getValue();
    
    apex.navigation.goToPage(25, {
        set: 'P25_FIRST_NAME,' + firstName + 
             ',P25_LAST_NAME,' + lastName +
             ',P25_DEPARTMENT_ID,' + deptId
    });
}
```

---

## Variables de Contexto

```javascript
// ID de la aplicación actual
console.log(apex.env.APP_ID);

// ID de la sesión actual
console.log(apex.env.SESSION_ID);

// Página actual
console.log(apex.env.PAGE_ID);
```

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **JavaScript**: ES5+

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aexjs/apex_navigation.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20