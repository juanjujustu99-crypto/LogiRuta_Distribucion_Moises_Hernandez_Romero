# 6. Privacidad, permisos y seguridad

## 6.1 Principio de minimización

Cada aplicación debe solicitar únicamente los permisos necesarios para las funciones que ofrece. La explicación del permiso debe ser clara, visible y presentada antes de la solicitud del sistema cuando la política aplicable así lo requiera.

## 6.2 Ubicación en LogiRuta Conductor

La ubicación es una necesidad operativa de Conductor durante una ruta activa. La aplicación debe:
- Explicar al repartidor qué dato se obtiene y con qué finalidad.
- Solicitar el nivel de autorización necesario en Android y iOS.
- Limitar la recopilación al contexto operativo autorizado.
- Indicar cuándo el seguimiento está activo.
- Detener la recopilación cuando concluya la actividad que la justifica, según las reglas laborales y operativas de la empresa.
- Transmitir los datos mediante HTTPS/TLS.
- Restringir su consulta al personal y servicios autorizados.
- Definir una política de retención y eliminación.

El permiso de ubicación en segundo plano no debe solicitarse por conveniencia; debe estar técnicamente justificado y cumplir la política de cada tienda y sistema operativo.

## 6.3 Ubicación en LogiRuta Cliente

Para consultar la ubicación del paquete, el cliente recibe información del servidor, que a su vez obtiene la ubicación operativa del repartidor. Por lo tanto, el cliente no necesita mantener activa la ubicación en segundo plano del teléfono del usuario.

Si se ofrece autocompletado de dirección, se recomienda solicitar ubicación mientras la aplicación está en uso y permitir que el usuario escriba la dirección manualmente.

## 6.4 Protección de datos

La propuesta considera:
- Política de privacidad accesible.
- Aviso de privacidad que identifique finalidades y responsables.
- Acceso basado en roles.
- Protección de credenciales y sesiones.
- Cifrado de comunicaciones.
- Almacenamiento seguro de fotografías y evidencias.
- Procedimiento para atender derechos ARCO conforme a la legislación mexicana aplicable.
- Retención limitada y eliminación segura de datos cuando corresponda.

La empresa deberá verificar el texto legal vigente y obtener asesoría especializada antes de operar con datos reales.

## 6.5 Diagrama

![Flujo de privacidad y ubicación](../diagramas/figura_4_privacidad_ubicacion.png)

**Figura 4. Flujo de ubicación.** La ubicación operativa se origina en el dispositivo del conductor y se entrega al cliente mediante servicios centrales con autorización.
