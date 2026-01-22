# APEX_MAIL - Oracle APEX 20.2 API Reference
## Documentación Oficial para Oracle Application Express 20.2.0.00.20

---

## Descripción General

El paquete APEX_MAIL proporciona procedimientos para enviar correos electrónicos desde aplicaciones APEX, con soporte para HTML, adjuntos y múltiples destinatarios.

---

## Procedimientos Principales

### SEND
Envía un correo electrónico.

**Sintaxis:**
```plsql
PROCEDURE SEND(
    p_to       IN VARCHAR2,
    p_from     IN VARCHAR2 DEFAULT NULL,
    p_subject  IN VARCHAR2 DEFAULT NULL,
    p_body     IN VARCHAR2 DEFAULT NULL,
    p_body_html IN VARCHAR2 DEFAULT NULL
);
```

**Parámetros:**
- `p_to`: Dirección(es) de correo destino (separadas por `;`)
- `p_from`: Dirección remitente (si no especifica, usa default)
- `p_subject`: Asunto del correo
- `p_body`: Cuerpo en texto plano
- `p_body_html`: Cuerpo en HTML

**Ejemplo:**
```plsql
BEGIN
    apex_mail.send(
        p_to => 'user@example.com',
        p_from => 'admin@company.com',
        p_subject => 'Welcome to APEX',
        p_body => 'Hello User,\n\nWelcome to our application.',
        p_body_html => '<h1>Welcome</h1><p>Hello User,</p>'
    );
END;
```

### PUSH_QUEUE
Envía correos en cola (bulk).

**Sintaxis:**
```plsql
PROCEDURE PUSH_QUEUE;
```

**Ejemplo:**
```plsql
BEGIN
    -- Enviar múltiples correos
    FOR rec IN (SELECT email FROM users) LOOP
        apex_mail.send(
            p_to => rec.email,
            p_subject => 'Important Update',
            p_body => 'This is important information...'
        );
    END LOOP;
    
    -- Procesar la cola de correos
    apex_mail.push_queue;
END;
```

---

## Variables Globales

### G_XSMTP_HOSTNAME
Nombre del servidor SMTP.

**Ejemplo:**
```plsql
BEGIN
    apex_mail.g_xsmtp_hostname := 'smtp.gmail.com';
END;
```

### G_XSMTP_PORTNO
Puerto del servidor SMTP (por defecto 25).

**Ejemplo:**
```plsql
BEGIN
    apex_mail.g_xsmtp_portno := 587;
END;
```

---

## Ejemplos Prácticos

### Ejemplo 1: Enviar correo simple
```plsql
CREATE OR REPLACE PROCEDURE send_welcome_email (p_user_email VARCHAR2, p_username VARCHAR2) IS
BEGIN
    apex_mail.send(
        p_to => p_user_email,
        p_from => 'noreply@company.com',
        p_subject => 'Welcome ' || p_username,
        p_body_html => '<h2>Welcome!</h2>' ||
                      '<p>Hello ' || apex_escape.html(p_username) || '</p>' ||
                      '<p>Your account has been created successfully.</p>'
    );
    
    apex_mail.push_queue;
END;
```

### Ejemplo 2: Notificación de cambios
```plsql
CREATE OR REPLACE PROCEDURE notify_record_update (p_record_id NUMBER, p_changed_by VARCHAR2) IS
    v_record_name VARCHAR2(100);
BEGIN
    -- Obtener detalles del registro
    SELECT name INTO v_record_name
    FROM records
    WHERE record_id = p_record_id;
    
    -- Enviar notificación
    apex_mail.send(
        p_to => 'manager@company.com',
        p_subject => 'Record Updated: ' || v_record_name,
        p_body_html => '<h3>Record Updated</h3>' ||
                      '<p>Record: ' || apex_escape.html(v_record_name) || '</p>' ||
                      '<p>Updated by: ' || apex_escape.html(p_changed_by) || '</p>' ||
                      '<p>Date: ' || TO_CHAR(SYSDATE, 'DD/MM/YYYY HH24:MI:SS') || '</p>'
    );
    
    apex_mail.push_queue;
END;
```

### Ejemplo 3: Reporte por correo
```plsql
CREATE OR REPLACE PROCEDURE send_daily_report IS
    v_report_html VARCHAR2(4000);
BEGIN
    -- Construir reporte HTML
    v_report_html := '<h2>Daily Report - ' || TO_CHAR(SYSDATE, 'DD/MM/YYYY') || '</h2>';
    
    v_report_html := v_report_html || '<h3>Active Users</h3>';
    v_report_html := v_report_html || '<table border="1"><tr><th>User</th><th>Last Login</th></tr>';
    
    FOR rec IN (SELECT username, last_login FROM users WHERE status = 'ACTIVE') LOOP
        v_report_html := v_report_html || '<tr><td>' || rec.username || '</td>' ||
                        '<td>' || TO_CHAR(rec.last_login, 'DD/MM/YYYY HH24:MI:SS') || '</td></tr>';
    END LOOP;
    
    v_report_html := v_report_html || '</table>';
    
    -- Enviar reporte
    apex_mail.send(
        p_to => 'admin@company.com',
        p_subject => 'Daily Report - ' || TO_CHAR(SYSDATE, 'DD/MM/YYYY'),
        p_body_html => v_report_html
    );
    
    apex_mail.push_queue;
END;
```

### Ejemplo 4: Notificación de errores
```plsql
CREATE OR REPLACE PROCEDURE notify_error (p_error_msg VARCHAR2, p_procedure_name VARCHAR2) IS
BEGIN
    apex_mail.send(
        p_to => 'errors@company.com',
        p_subject => 'ERROR in ' || p_procedure_name,
        p_body_html => '<h2 style="color:red;">Application Error</h2>' ||
                      '<p><strong>Procedure:</strong> ' || apex_escape.html(p_procedure_name) || '</p>' ||
                      '<p><strong>Error:</strong> ' || apex_escape.html(p_error_msg) || '</p>' ||
                      '<p><strong>Time:</strong> ' || TO_CHAR(SYSDATE, 'DD/MM/YYYY HH24:MI:SS') || '</p>' ||
                      '<p><strong>User:</strong> ' || apex_escape.html(apex_application.g_user) || '</p>'
    );
    
    apex_mail.push_queue;
END;
```

---

## Configuración del Servidor SMTP

**Requerimientos:**
- Servidor SMTP accesible
- Puerto 25, 587 o 465
- Autenticación (opcional)

**En el servidor Oracle:**
```sql
-- Verificar configuración SMTP
SELECT * FROM dba_scheduler_jobs 
WHERE job_name LIKE '%MAIL%';
```

---

## Consideraciones de Performance

1. **Cola de correos**: Usa `push_queue` después de enviar múltiples correos.

2. **Asyncrónico**: El envío es generalmente asincrónico.

3. **Límites**: Verifica límites de tu proveedor SMTP.

---

## Consideraciones de Seguridad

1. **Escape de HTML**: Siempre escapa valores del usuario.

2. **Direcciones de correo**: Valida formato de email.

3. **Contenido**: No incluyas datos sensibles sin encriptación.

---

## Notas de Versión

- **APEX 20.2**: Todas las funciones disponibles
- **Oracle 12c**: Requiere Oracle 12c R1.2 o superior

---

**Fuente:** https://docs.oracle.com/en/database/oracle/application-express/20.2/aeapi/APEX_MAIL.html

**Última actualización:** 2026-01-22
**Versión:** APEX 20.2.0.00.20