# 7. Gestión de cuentas y validación

## 7.1 Administración de cuentas

Las cuentas deben registrarse a nombre de la organización, no depender de una cuenta personal del desarrollador. Se recomienda habilitar autenticación multifactor y asignar permisos según responsabilidades.

| Rol | Responsabilidad |
|---|---|
| Titular de la cuenta | Propiedad, acuerdos y recuperación |
| Administrador técnico | Usuarios, permisos y configuración |
| Desarrollador Android | Compilación y mantenimiento Android |
| Desarrollador iOS | Compilación y mantenimiento iOS |
| Responsable de calidad | Pruebas y aprobación técnica |
| Responsable de publicación | Metadatos y liberación |

Se deben evitar cuentas compartidas. También conviene revisar periódicamente los accesos y retirar permisos cuando una persona deja el proyecto.

## 7.2 Pruebas funcionales

**Conductor:** autenticación, asignación de rutas, cambio de estados, captura de evidencias, ubicación autorizada, continuidad ante pérdida de conexión y restricción de acceso.

**Cliente:** autenticación, consulta de paquetes, notificaciones, programación de entregas, actualización de información, funcionamiento sin permiso de ubicación y cierre de sesión.

## 7.3 Compatibilidad y rendimiento

Se deben probar distintas versiones de Android e iOS, tamaños de pantalla, conectividad variable, consumo de batería, memoria, estabilidad, tiempo de inicio y actualización desde versiones anteriores.

## 7.4 Seguridad

Verificar HTTPS/TLS, almacenamiento de credenciales, control de acceso por usuario, protección de fotografías, manejo de sesiones, firma de paquetes y ausencia de secretos en el código o en el repositorio.

## 7.5 Publicación

Antes de publicar se deben revisar los identificadores de aplicación, firma, versión, capturas, descripción, clasificación por edades, política de privacidad, declaraciones de datos y permisos. La revisión de las tiendas puede tardar más de lo esperado; no se debe prometer una fecha de publicación hasta recibir aprobación.

## 7.6 Checklist de salida

| Área | Punto de control | Estado |
|---|---|---|
| Funcional | Flujos principales probados | Pendiente de ejecutar |
| Compatibilidad | Dispositivos y versiones soportadas | Pendiente de ejecutar |
| Rendimiento | Memoria, batería y estabilidad | Pendiente de ejecutar |
| Seguridad | Sesiones, API y almacenamiento | Pendiente de ejecutar |
| Privacidad | Permisos y aviso de privacidad | Pendiente de revisar |
| Empaquetado | AAB/IPA firmado correctamente | Pendiente de generar |
| Tienda | Ficha y declaraciones completas | Pendiente de preparar |
| Aprobación | Responsable autoriza liberación | Pendiente de autorizar |

El estado se mantiene como pendiente porque esta carpeta documenta una propuesta y no una implementación ejecutada.

## 7.7 Criterio de liberación

La publicación se autoriza cuando los resultados estén documentados, no existan defectos críticos abiertos, las políticas aplicables estén revisadas y el responsable de la organización apruebe el lanzamiento.

![Checklist de validación](../diagramas/figura_5_checklist_validacion.png)

**Figura 5. Checklist de validación.** Resume las áreas que deben revisarse antes de autorizar la producción.
