# 3. Empaquetado y plataformas digitales

## 3.1 Android: APK y AAB

- **APK (Android Package Kit):** paquete instalable en Android. Es útil para pruebas, instalaciones controladas y ciertos flujos empresariales.
- **AAB (Android App Bundle):** formato de publicación que Google Play procesa para generar APK optimizados para cada configuración de dispositivo. No se instala directamente como un APK convencional.

Propuesta:
- LogiRuta Cliente: AAB para Google Play.
- LogiRuta Conductor: paquete compatible con el flujo privado de Managed Google Play; AAB como formato de publicación y APK para pruebas controladas cuando corresponda.

Herramientas: Android Studio, Android SDK, Gradle y Play App Signing.

A fecha de elaboración de esta propuesta, Google Play exige que las aplicaciones nuevas y sus actualizaciones para móviles tengan como objetivo Android 16 (API 36) o superior desde el 31 de agosto de 2026. Google contempla una excepción para aplicaciones permanentemente privadas, restringidas a una organización y destinadas únicamente a distribución interna. Antes de publicar, se debe volver a comprobar el requisito vigente en Play Console.

## 3.2 iOS: IPA y App Store Connect

El archivo IPA es el paquete de aplicación iOS firmado. Xcode se utiliza para compilar, archivar y firmar la aplicación. Para distribuirla en la App Store, el flujo de envío se administra mediante App Store Connect.

Propuesta:
- LogiRuta Cliente: distribución pública mediante Apple App Store.
- LogiRuta Conductor: aplicación privada personalizada disponible para las organizaciones especificadas mediante Apple Business Manager.

La distribución privada de Apple requiere seleccionar la modalidad correspondiente al crear la ficha y asociar las organizaciones destinatarias. La administración de dispositivos (MDM) puede facilitar instalación, asignación y actualización.

## 3.3 Comparación resumida

| Aspecto | Google Play | Apple |
|---|---|---|
| Plataforma | Android | iOS/iPadOS |
| Paquete | AAB para publicación | IPA firmado |
| Distribución pública | Google Play Store | App Store |
| Distribución privada | Managed Google Play | Apps privadas personalizadas mediante Apple Business Manager |
| Pruebas | Tracks internos, cerrados y abiertos | TestFlight |
| Herramientas | Android Studio, Gradle, Play Console | Xcode, App Store Connect |

## 3.4 Costos de cuentas

- Google Play Console: cuota de registro de 25 USD, pago único, de acuerdo con la información de registro de Google.
- Apple Developer Program: 99 USD anuales. El importe puede mostrarse en moneda local y variar según la región.
- Apple Developer Enterprise Program: 299 USD anuales, con criterios de elegibilidad específicos. No se propone como primera opción porque Apple ofrece distribución privada personalizada para organizaciones.

Los importes deben confirmarse durante el registro, porque los impuestos, moneda y condiciones regionales pueden cambiar.

## 3.5 Justificación

La combinación de Google Play y App Store cubre los dos ecosistemas móviles solicitados. Los mecanismos de publicación privada permiten restringir Conductor sin impedir que Cliente llegue al público general.
