# APEX_MESSAGE - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_MESSAGE proporciona funciones para recuperar y gestionar mensajes predefinidos de la aplicación APEX. Los mensajes están centralizados y pueden ser traducidos a diferentes idiomas.

---

## Funciones Principales

### GET_MESSAGE
Recupera un mensaje predefinido de la aplicación.

**Sintaxis:**
```plsql
FUNCTION GET_MESSAGE(
    p_name IN VARCHAR2,
    p_0    IN VARCHAR2 DEFAULT NULL,
    p_1    IN VARCHAR2 DEFAULT NULL,
    p_2    IN VARCHAR2 DEFAULT NULL,
    p_3    IN VARCHAR2 DEFAULT NULL,
    p_4    IN VARCHAR2 DEFAULT NULL,
    p_5    IN VARCHAR2 DEFAULT NULL,
    p_6    IN VARCHAR2 DEFAULT NULL,
    p_7    IN VARCHAR2 DEFAULT NULL,
    p_8    IN VARCHAR2 DEFAULT NULL,
    p_9    IN VARCHAR2 DEFAULT NULL
) RETURN VARCHAR2;
```

**Parámetros:**
- `p_name`: Nombre del mensaje (definido en Mensaje Compartido)
- `p_0` a `p_9`: Parámetros para sustituir en el mensaje (hasta 10)

**Ejemplo:**
```plsql
BEGIN
    DECLARE
        v_msg VARCHAR2(100);
    BEGIN
        -- Mensaje: "Hello {0}, welcome to {1}"
        v_msg := apex_message.get_message(
            p_name => 'WELCOME_MESSAGE',
            p_0 => 'John',
            p_1 => 'APEX Application'
        );
        -- Resultado: "Hello John, welcome to APEX Application"
    END;
END;
```

---

## Ejemplos Prácticos

### Ejemplo 1: Usar mensajes predefinidos
```plsql
CREATE OR REPLACE PROCEDURE display_messages IS
    v_success_msg VARCHAR2(100);
    v_error_msg VARCHAR2(100);
BEGIN
    -- Obtener mensajes predefinidos
    v_success_msg := apex_message.get_message('SUCCESS_MESSAGE');
    v_error_msg := apex_message.get_message('ERROR_OCCURRED');
    
    apex_debug.message(v_success_msg);
    apex_debug.error(v_error_msg);
END;
```

### Ejemplo 2: Mensajes parametrizados
```plsql
CREATE OR REPLACE PROCEDURE confirm_deletion (p_record_name VARCHAR2) IS
    v_confirmation_msg VARCHAR2(500);
BEGIN
    -- Mensaje: "Are you sure you want to delete {0}?"
    v_confirmation_msg := apex_message.get_message(
        p_name => 'CONFIRM_DELETE',
        p_0 => apex_escape.javascript(p_record_name)
    );
    
    apex_application.g_x01 := v_confirmation_msg;
END;
```

### Ejemplo 3: Mensajes de validación
```plsql
CREATE OR REPLACE PROCEDURE validate_input (p_field_value VARCHAR2) IS
    v_error_msg VARCHAR2(300);
BEGIN
    IF p_field_value IS NULL THEN
        -- Mensaje: "{0} is required"
        v_error_msg := apex_message.get_message(
            p_name => 'REQUIRED_FIELD',
            p_0 => 'Employee Name'
        );
        RAISE_APPLICATION_ERROR(-20001, v_error_msg);
    END IF;
END;
```

---

## Definición de Mensajes en APEX

**Para crear mensajes predefinidos:**
1. Ir a App Builder
2. Seleccionar aplicación
3. Shared Components > Text Messages
4. Click "Create"
5. Ingresar nombre y texto (usar {0}, {1}, etc. para parámetros)

---

## Consideraciones

1. **Centralización**: Todos los mensajes en un lugar.

2. **Traducción**: Fácil de traducir a otros idiomas.

3. **Mantenimiento**: Cambiar mensaje en un lugar afecta toda la aplicación.

4. **Performance**: Los mensajes se cachean.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_MESSAGE.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20