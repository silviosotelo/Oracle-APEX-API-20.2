# APEX_WEB_SERVICE - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_WEB_SERVICE proporciona procedimientos y funciones para consumir servicios web REST, integrando aplicaciones APEX con APIs externas.

---

## Procedimientos Principales

### MAKE_REQUEST
Realiza una solicitud HTTP a un servicio web.

**Sintaxis:**
```plsql
FUNCTION MAKE_REQUEST(
    p_url             IN VARCHAR2,
    p_http_method     IN VARCHAR2 DEFAULT 'GET',
    p_body            IN VARCHAR2 DEFAULT NULL,
    p_username        IN VARCHAR2 DEFAULT NULL,
    p_password        IN VARCHAR2 DEFAULT NULL
) RETURN CLOB;
```

**Parámetros:**
- `p_url`: URL del servicio web
- `p_http_method`: Método HTTP (GET, POST, PUT, DELETE)
- `p_body`: Cuerpo de la solicitud (para POST/PUT)
- `p_username`: Usuario para autenticación (opcional)
- `p_password`: Contraseña (opcional)

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_response CLOB;
    BEGIN
        v_response := apex_web_service.make_request(
            p_url => 'https://api.example.com/employees/101',
            p_http_method => 'GET'
        );
        
        apex_debug.message('Response: %s', v_response);
    END;
END;
```

### MAKE_REQUEST_WITH_WALLET
Realiza solicitud HTTP con certificados SSL.

**Sintaxis:**
```plsql
FUNCTION MAKE_REQUEST_WITH_WALLET(
    p_url             IN VARCHAR2,
    p_wallet_path     IN VARCHAR2,
    p_wallet_pwd      IN VARCHAR2,
    p_http_method     IN VARCHAR2 DEFAULT 'GET',
    p_body            IN VARCHAR2 DEFAULT NULL
) RETURN CLOB;
```

### SET_REQUEST_HEADERS
Establece headers personalizados para solicitudes.

**Sintaxis:**
```plsql
PROCEDURE SET_REQUEST_HEADERS(
    p_name  IN VARCHAR2,
    p_value IN VARCHAR2
);
```

---

## Ejemplos Prácticos

### Ejemplo 1: Consumir API REST
```plsql
CREATE OR REPLACE FUNCTION get_external_employee (p_emp_id NUMBER)
RETURN CLOB IS
    v_response CLOB;
    v_url VARCHAR2(500);
BEGIN
    v_url := 'https://api.company.com/employees/' || p_emp_id;
    
    v_response := apex_web_service.make_request(
        p_url => v_url,
        p_http_method => 'GET'
    );
    
    apex_debug.message('External employee data: %s', v_response);
    RETURN v_response;
END;
```

### Ejemplo 2: POST request con cuerpo JSON
```plsql
CREATE OR REPLACE PROCEDURE sync_employee_to_external (
    p_emp_id NUMBER,
    p_first_name VARCHAR2,
    p_last_name VARCHAR2
) IS
    v_response CLOB;
    v_body VARCHAR2(1000);
BEGIN
    v_body := '{"employee_id": ' || p_emp_id || 
              ', "first_name": "' || p_first_name || 
              '", "last_name": "' || p_last_name || '"}';
    
    v_response := apex_web_service.make_request(
        p_url => 'https://api.company.com/employees',
        p_http_method => 'POST',
        p_body => v_body
    );
    
    apex_debug.message('Response: %s', v_response);
END;
```

### Ejemplo 3: API con autenticación
```plsql
CREATE OR REPLACE FUNCTION call_secure_api (
    p_username VARCHAR2,
    p_password VARCHAR2
) RETURN CLOB IS
    v_response CLOB;
BEGIN
    v_response := apex_web_service.make_request(
        p_url => 'https://secure-api.company.com/data',
        p_http_method => 'GET',
        p_username => p_username,
        p_password => p_password
    );
    
    RETURN v_response;
END;
```

### Ejemplo 4: Headers personalizados
```plsql
CREATE OR REPLACE PROCEDURE call_api_with_token (p_token VARCHAR2) IS
    v_response CLOB;
BEGIN
    apex_web_service.set_request_headers(
        p_name => 'Authorization',
        p_value => 'Bearer ' || p_token
    );
    
    apex_web_service.set_request_headers(
        p_name => 'Content-Type',
        p_value => 'application/json'
    );
    
    v_response := apex_web_service.make_request(
        p_url => 'https://api.company.com/secure-data',
        p_http_method => 'GET'
    );
    
    apex_debug.message('Response: %s', v_response);
END;
```

---

## Métodos HTTP Soportados

- **GET** - Obtener datos
- **POST** - Crear datos
- **PUT** - Actualizar datos
- **DELETE** - Eliminar datos
- **PATCH** - Actualización parcial

---

## Consideraciones de Seguridad

1. **HTTPS**: Siempre usa HTTPS para datos sensibles.

2. **Autenticación**: Usa tokens Bearer o Basic Auth.

3. **Validación**: Valida y escapa respuestas.

4. **Errores**: Maneja excepciones en solicitudes.

---

## Manejo de Errores

```plsql
BEGIN
    v_response := apex_web_service.make_request(
        p_url => 'https://api.example.com/data',
        p_http_method => 'GET'
    );
EXCEPTION
    WHEN OTHERS THEN
        apex_debug.error('Web service error: %s', SQLERRM);
        RAISE;
END;
```

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior
- **Requisitos**: Conectividad de red saliente permitida

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_WEB_SERVICE.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20