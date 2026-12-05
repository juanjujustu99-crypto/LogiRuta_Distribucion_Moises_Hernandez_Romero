# 1. Caso práctico y objetivos

## 1.1 Contexto

LogiRuta es una empresa mexicana de logística de última milla que necesita distribuir dos aplicaciones móviles con públicos y requisitos distintos.

**LogiRuta Conductor** está destinada exclusivamente a repartidores empleados o autorizados. Permite consultar rutas, registrar evidencias de entrega, actualizar estados y compartir ubicación durante la operación.

**LogiRuta Cliente** está dirigida al público general. Permite consultar el estado de los paquetes, recibir notificaciones y programar entregas. Debe estar disponible para Android y iOS.

## 1.2 Problema

Una única estrategia de distribución no sería adecuada para ambas aplicaciones. La aplicación de conductores contiene funciones e información operativa que deben limitarse a personal autorizado. La aplicación para clientes, en cambio, requiere acceso público y una instalación sencilla desde las tiendas oficiales.

## 1.3 Objetivo general

Diseñar una estrategia técnica de empaquetado, distribución y despliegue para LogiRuta Conductor y LogiRuta Cliente, seleccionando plataformas, canales y herramientas según el público, la seguridad y los requisitos de cada sistema operativo.

## 1.4 Objetivos específicos

- Identificar los formatos apropiados para Android y iOS.
- Seleccionar plataformas de publicación públicas y privadas.
- Describir herramientas de compilación, firma, pruebas y despliegue.
- Establecer controles para datos personales y permisos de ubicación.
- Proponer una administración de cuentas basada en roles.
- Definir validaciones previas a producción.

## 1.5 Criterio de solución

La solución separa la distribución empresarial de Conductor de la distribución pública de Cliente. Ambas aplicaciones pueden consumir servicios centrales de LogiRuta, pero deben aplicar autenticación y autorización para que cada usuario consulte únicamente la información permitida.
