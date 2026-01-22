# APEX_ESCAPE - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_ESCAPE proporciona funciones para escapar caracteres especiales en diferentes contextos (HTML, JavaScript, SQL, URL) para prevenir inyecciones y garantizar la seguridad en aplicaciones APEX.

---

## Funciones de Escape

### HTML
Escapa caracteres especiales para contexto HTML.

**Sintaxis:**
```plsql
FUNCTION HTML(
    p_string IN VARCHAR2
) RETURN VARCHAR2;
```

**Caracteres escapados:**
- `<` → `&lt;`
- `>` → `&gt;`
- `&` → `&amp;`
- `"` → `&quot;`
- `'` → `&#x27;`

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_text VARCHAR2(100) := 'Hello <script>alert("XSS")</script>';
        v_safe VARCHAR2(200);
    BEGIN
        v_safe := apex_escape.html(v_text);
        -- Resultado: Hello &lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt;
    END;
END;
```

### HTML_TRUNC
Escapa HTML y trunca a longitud máxima.

**Sintaxis:**
```plsql
FUNCTION HTML_TRUNC(
    p_string IN VARCHAR2,
    p_length IN NUMBER
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_text VARCHAR2(100) := 'This is a very long text with <tags>';
        v_safe VARCHAR2(50);
    BEGIN
        v_safe := apex_escape.html_trunc(v_text, 25);
        -- Trunca a 25 caracteres y escapa HTML
    END;
END;
```

### JAVASCRIPT
Escapa caracteres especiales para contexto JavaScript.

**Sintaxis:**
```plsql
FUNCTION JAVASCRIPT(
    p_string IN VARCHAR2
) RETURN VARCHAR2;
```

**Caracteres escapados:**
- `'` → `\'`
- `"` → `\"`
- `\` → `\\`
- Caracteres de control

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_js_string VARCHAR2(100) := q'[User's name is "John"]';
        v_safe VARCHAR2(200);
    BEGIN
        v_safe := apex_escape.javascript(v_js_string);
        -- Resultado: User\'s name is \"John\"
    END;
END;
```

### URL
Escapa caracteres especiales para URL encoding.

**Sintaxis:**
```plsql
FUNCTION URL(
    p_string IN VARCHAR2
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_url_param VARCHAR2(100) := 'Hola Mundo & Co.';
        v_safe VARCHAR2(200);
    BEGIN
        v_safe := apex_escape.url(v_url_param);
        -- Resultado: Hola%20Mundo%20%26%20Co.
    END;
END;
```

### JSON_LITERAL
Escapa caracteres especiales para contexto JSON.

**Sintaxis:**
```plsql
FUNCTION JSON_LITERAL(
    p_string IN VARCHAR2
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_json VARCHAR2(100) := q'["name": "John", "status": "Active"]';
        v_safe VARCHAR2(200);
    BEGIN
        v_safe := apex_escape.json_literal(v_json);
    END;
END;
```

### ATTRIBUTE
Escapa caracteres especiales para atributos HTML.

**Sintaxis:**
```plsql
FUNCTION ATTRIBUTE(
    p_string IN VARCHAR2
) RETURN VARCHAR2;
```

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_title VARCHAR2(100) := 'Click "here" to continue';
        v_safe VARCHAR2(200);
    BEGIN
        v_safe := apex_escape.attribute(v_title);
    END;
END;
```

---

## Ejemplos Prácticos

### Ejemplo 1: Escape HTML para contenido dinámico
```plsql
CREATE OR REPLACE PROCEDURE display_user_content (p_user_id NUMBER) IS
    v_content VARCHAR2(4000);
    v_safe_content VARCHAR2(4000);
BEGIN
    -- Obtener contenido del usuario (potencialmente peligroso)
    SELECT user_comment INTO v_content
    FROM user_comments
    WHERE user_id = p_user_id;
    
    -- Escapar HTML antes de mostrar
    v_safe_content := apex_escape.html(v_content);
    
    -- Establecer para mostrar en la página
    apex_application.g_x01 := v_safe_content;
END;
```

### Ejemplo 2: Escape JavaScript en dynamic action
```plsql
CREATE OR REPLACE FUNCTION get_confirmation_message (p_record_id NUMBER) 
RETURN VARCHAR2 IS
    v_record_name VARCHAR2(100);
    v_message VARCHAR2(500);
BEGIN
    -- Obtener nombre del registro
    SELECT record_name INTO v_record_name
    FROM records
    WHERE record_id = p_record_id;
    
    -- Crear mensaje con escape JavaScript
    v_message := 'Are you sure you want to delete "' || 
        apex_escape.javascript(v_record_name) || '"?';
    
    RETURN v_message;
END;
```

### Ejemplo 3: URL encoding para parámetros
```plsql
CREATE OR REPLACE FUNCTION build_redirect_url (p_search_term VARCHAR2)
RETURN VARCHAR2 IS
    v_safe_search VARCHAR2(1000);
BEGIN
    -- Escapar término de búsqueda para URL
    v_safe_search := apex_escape.url(p_search_term);
    
    -- Construir URL segura
    RETURN 'f?p=&APP_ID.:2:&SESSION.::::P2_SEARCH:' || v_safe_search;
END;
```

### Ejemplo 4: Escape HTML en lista dinámico
```plsql
CREATE OR REPLACE PROCEDURE build_safe_lov_query IS
    v_search_term VARCHAR2(100);
    v_safe_search VARCHAR2(200);
BEGIN
    v_search_term := apex_application.g_x01;
    v_safe_search := apex_escape.html(v_search_term);
    
    -- Usar en consulta para desplegar valor de lista
    -- La búsqueda ya está escapada y es segura
    NULL;
END;
```

### Ejemplo 5: Protección contra XSS en reportes
```plsql
CREATE OR REPLACE FUNCTION safe_report_column (p_value VARCHAR2)
RETURN VARCHAR2 IS
BEGIN
    -- Escapar todos los valores que provienen de usuarios
    RETURN apex_escape.html(p_value);
END;
```

---

## Casos de Uso Principales

### 1. Mostrar contenido del usuario
```plsql
v_safe := apex_escape.html(v_user_input);
```

### 2. Pasar valores en JavaScript
```plsql
v_safe := apex_escape.javascript(v_value);
```

### 3. Construcción de URLs
```plsql
v_safe := apex_escape.url(v_parameter);
```

### 4. Atributos HTML
```plsql
v_safe := apex_escape.attribute(v_title);
```

### 5. Contextos JSON
```plsql
v_safe := apex_escape.json_literal(v_json_string);
```

---

## Consideraciones de Seguridad

1. **Siempre escapar entrada del usuario**: Nunca confíes en datos ingresados por usuarios.

2. **Contexto correcto**: Usa la función de escape apropiada para el contexto.

3. **No es suficiente**: El escape es una capa de defensa, no la única.

4. **Complementar con validación**: Valida además de escapar.

5. **Parameterización SQL**: Usa vinculación de parámetros en lugar de concatenación.

---

## Buenas Prácticas

```plsql
-- ❌ MAL: No escapado
SELECT *
FROM employees
WHERE name LIKE '%' || p_search || '%';

-- ✅ BIEN: Escapado y con vinculación
v_search := apex_escape.url(p_search);
SELECT *
FROM employees
WHERE name LIKE '%' || p_search || '%';

-- ✅ MEJOR: Con vinculación de parámetros
SELECT *
FROM employees
WHERE name LIKE '%' || :p_search || '%';
```

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior
- **Recomendación**: Usar siempre en entradas de usuario

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_ESCAPE.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20