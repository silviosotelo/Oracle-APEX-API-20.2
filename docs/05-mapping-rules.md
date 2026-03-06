# Reglas de mapeo Oracle Forms 6i → Oracle APEX 20.2

## Módulos Forms → Aplicaciones y Páginas APEX

- Un módulo `.fmb` puede convertirse en:
  - Una aplicación APEX independiente; o
  - Un subconjunto lógico de páginas dentro de una aplicación mayor.
- Formularios de entrada principales con menús complejos se suelen mapear a:
  - Home/dashboard pages + listas de navegación APEX.
- Ventanas modales/mensajes de Forms → páginas modales APEX (Modal Dialog) cuando la semántica es realmente modal.

## Bloques → Regiones APEX

- Data blocks basados en tabla/vista → Classic Report + Form o Interactive Report.
- Maestro-detalle → patrón Master-Detail en APEX.
- Control blocks → regiones estáticas, items globales o páginas de parámetros.

## Items Forms → Page Items APEX

- Texto → Text Field, respetando longitud.
- Número → Number Field, máscaras y validaciones.
- Fecha → Date Picker.
- Checkbox/Radio/List → items equivalentes con Shared LOVs.
- Display items → Display Only con PL/SQL.
- Hidden items → Hidden / Application items.

## Record Groups / LOVs → Shared LOVs

- Record Groups con SELECT → Shared LOV dinámica.
- Record Groups estáticos → Shared LOV estática.
- Reutilización de un mismo Record Group → una LOV compartida.

## Triggers → Procesos, Validaciones y Dynamic Actions

- PRE/POST-QUERY → ajustes en SQL/Procesos.
- PRE/POST-INSERT/UPDATE/DELETE → lógica en paquetes PL/SQL llamada desde procesos.
- WHEN-VALIDATE-ITEM/RECORD → validaciones APEX o funciones en paquetes.
- WHEN-BUTTON-PRESSED → Dynamic Action Click + PL/SQL/AJAX.
- KEY-COMMIT/EXIT → botones SAVE/CANCEL estándar.
- ON-ERROR/ON-MESSAGE → manejo con `apex.message` y `apex_debug`.

## Program Units → Packages PL/SQL

- Toda lógica de negocio a paquetes BD.
- APEX solo llama procedimientos/funciones empaquetadas.
- Utilidades transversales en paquetes dedicados.

## Esquemas de autorización y seguridad

- Seguridad en menús/roles → Authorization Schemes.
- Seguridad por datos → Views/políticas PL/SQL.
- Centralizar permisos en `pkg_security.has_permission`.
