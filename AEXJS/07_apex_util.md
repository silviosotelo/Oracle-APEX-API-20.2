# apex.util - Oracle APEX 20.2 JavaScript API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

La API `apex.util` proporciona funciones utilitarias diversas para tareas comunes en JavaScript, incluyendo formato de números, fechas y validaciones.

---

## Métodos Principales

### escapeHtml()
Escapa caracteres especiales HTML.

**Sintaxis:**
```javascript
apex.util.escapeHtml(htmlString);
```

**Ejemplo:**
```javascript
var unsafe = '<script>alert("XSS")</script>';
var safe = apex.util.escapeHtml(unsafe);
// Resultado: &lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt;
```

### sprintf()
Formatea cadenas de texto con placeholders.

**Sintaxis:**
```javascript
apex.util.sprintf(format, value1, value2, ...);
```

**Ejemplo:**
```javascript
var msg = apex.util.sprintf('Employee %s has salary %d', 'John', 50000);
// Resultado: "Employee John has salary 50000"
```

### parseNumber()
Convierte string a número.

**Sintaxis:**
```javascript
apex.util.parseNumber(numberString);
```

**Ejemplo:**
```javascript
var num = apex.util.parseNumber('1,234.56');
// Resultado: 1234.56
```

### formatNumber()
Formatea número a string.

**Sintaxis:**
```javascript
apex.util.formatNumber(number, decimalPlaces);
```

**Ejemplo:**
```javascript
var formatted = apex.util.formatNumber(1234.56, 2);
// Resultado: "1,234.56"
```

### getHash()
Obtiene el valor del hash de la URL.

**Sintaxis:**
```javascript
apex.util.getHash();
```

### setHash()
Establece el hash de la URL.

**Sintaxis:**
```javascript
apex.util.setHash(hashValue);
```

---

## Ejemplos Prácticos

### Ejemplo 1: Escape HTML seguro
```javascript
function displayUserComment(comment) {
    var safe = apex.util.escapeHtml(comment);
    $('#comments').html('<p>' + safe + '</p>');
}
```

### Ejemplo 2: Formato de números
```javascript
function displaySalary(salary) {
    var formatted = apex.util.formatNumber(salary, 2);
    apex.item('P10_SALARY_DISPLAY').setValue('$' + formatted);
}
```

### Ejemplo 3: Validación de entrada numérica
```javascript
function validateSalary() {
    var salaryStr = apex.item('P10_SALARY').getValue();
    var salary = apex.util.parseNumber(salaryStr);
    
    if (salary > 1000000) {
        apex.message.showPageWarning('Unusually high salary');
    }
}
```

### Ejemplo 4: Formato de mensaje dinámico
```javascript
function createCustomMessage(empName, deptName) {
    var msg = apex.util.sprintf(
        'Employee %s from %s department',
        empName,
        deptName
    );
    return msg;
}
```

---

## Utilidades de Validación

### Validar email
```javascript
function validateEmail(email) {
    var pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return pattern.test(email);
}
```

### Validar número
```javascript
function isNumber(value) {
    var num = apex.util.parseNumber(value);
    return !isNaN(num);
}
```

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **JavaScript**: ES5+

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aexjs/apex_util.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20