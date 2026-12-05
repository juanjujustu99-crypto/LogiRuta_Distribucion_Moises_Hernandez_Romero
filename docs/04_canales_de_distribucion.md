# 4. Canales de distribución

## 4.1 LogiRuta Conductor: canal privado

**Android:** Managed Google Play, con la aplicación configurada como privada y restringida a la organización.

**iOS:** aplicación privada personalizada distribuida a las organizaciones designadas en Apple Business Manager. Puede complementarse con una solución MDM para asignar la app a dispositivos o usuarios autorizados.

**Canales de prueba:** Firebase App Distribution, dispositivos de prueba y TestFlight para las versiones iOS correspondientes.

Los enlaces directos de instalación no deben sustituir el control de identidad y autorización de la organización.

## 4.2 LogiRuta Cliente: canal público

- Google Play Store para Android.
- Apple App Store para iOS.
- Firebase App Distribution para pruebas previas en Android y iOS.
- TestFlight para pruebas beta de iOS.
- Sitio web corporativo con enlaces a las fichas oficiales una vez publicadas.

## 4.3 Estrategia

La estrategia es dual:
- **Privada y administrada** para los repartidores, debido a que Conductor maneja información operativa.
- **Pública** para clientes, debido a que requiere disponibilidad amplia y descubrimiento mediante las tiendas oficiales.

Las versiones beta deben utilizar datos ficticios o un entorno de pruebas, salvo que exista autorización y protección suficiente para utilizar datos reales.

## 4.4 Diagrama

![Canales de distribución](../diagramas/figura_2_canales_distribucion.png)

**Figura 2. Canales propuestos.** La imagen diferencia los mecanismos privados de Conductor y los públicos de Cliente, además de los canales de prueba.
