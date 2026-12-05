# 2. Arquitectura general propuesta

## 2.1 Componentes

La solución considera cuatro bloques:

1. **LogiRuta Conductor:** obtiene rutas y envía estados, evidencias y ubicación autorizada durante una ruta activa.
2. **LogiRuta Cliente:** consulta el estado de un paquete y solicita las operaciones disponibles para el cliente.
3. **Servicios centrales/API:** autentican usuarios, validan permisos, reciben actualizaciones y entregan información.
4. **Persistencia y notificaciones:** almacenan datos y evidencias con controles de acceso y envían avisos de cambios relevantes.

## 2.2 Flujo de información

1. El conductor inicia sesión y consulta su ruta asignada.
2. Al iniciar la operación, la app solicita los permisos necesarios y explica su finalidad.
3. La aplicación transmite la ubicación y los cambios de estado al servidor mediante una conexión cifrada.
4. El servidor valida la identidad, la asignación de ruta y los permisos del usuario.
5. El cliente consulta el paquete mediante autenticación o un mecanismo seguro de identificación.
6. La API devuelve únicamente los datos que el cliente está autorizado a consultar.
7. El servidor puede enviar una notificación cuando cambia el estado de una entrega.

## 2.3 Separación de responsabilidades

La ubicación operativa se obtiene del dispositivo del repartidor. La aplicación del cliente no necesita rastrear continuamente la ubicación del propio cliente para mostrar el movimiento del paquete. Si se incorpora una función opcional para completar automáticamente una dirección, debe solicitar el permiso mínimo necesario y ofrecer captura manual como alternativa.

## 2.4 Diagrama

![Arquitectura general de LogiRuta](../diagramas/figura_1_arquitectura_general.png)

**Figura 1. Arquitectura general propuesta.** La figura muestra la relación entre las aplicaciones, los servicios centrales, la persistencia y las notificaciones.
