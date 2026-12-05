# LogiRuta | Plataformas y canales de distribución

**Actividad:** AVS.04.02.01 – Plataformas y canales de distribución  
**Asignatura:** Desarrollo de Aplicaciones Móviles  
**Estudiante:** Moisés Hernández Romero  
**Caso práctico:** LogiRuta Conductor y LogiRuta Cliente  
**Fecha del documento:** 4 de diciembre de 2026

## Descripción

Este repositorio reúne la propuesta técnica para distribuir dos aplicaciones móviles de una empresa mexicana de logística de última milla:

- **LogiRuta Conductor:** aplicación privada para repartidores autorizados.
- **LogiRuta Cliente:** aplicación pública para usuarios que consultan y administran sus entregas.

La propuesta separa los canales de distribución según el público objetivo, considera los formatos de empaquetado de Android y iOS, describe un flujo de despliegue CI/CD y establece medidas de privacidad, seguridad y validación.

## Alcance y estado

**Este repositorio contiene documentación y diagramas de diseño. No contiene aplicaciones móviles funcionales, APK/AAB/IPA de producción ni evidencia de publicación en Google Play o App Store.** Las herramientas y procedimientos descritos representan la solución propuesta para el caso práctico. Su implementación y sus pruebas deberán realizarse antes de un lanzamiento real.

## Decisión principal

| Aplicación | Android | iOS | Tipo de distribución |
|---|---|---|---|
| LogiRuta Conductor | Managed Google Play (privada) | App privada personalizada mediante Apple Business Manager | Empresarial/restringida |
| LogiRuta Cliente | Google Play Store | Apple App Store | Pública |

Para Android se propone Android App Bundle (AAB) como paquete de publicación y APK para determinadas pruebas controladas. Para iOS se propone generar un archivo firmado mediante Xcode y realizar el envío a través de App Store Connect.

## Diagramas

1. [Arquitectura general](diagramas/figura_1_arquitectura_general.png)
2. [Canales de distribución](diagramas/figura_2_canales_distribucion.png)
3. [Flujo CI/CD](diagramas/figura_3_flujo_cicd.png)
4. [Privacidad y ubicación](diagramas/figura_4_privacidad_ubicacion.png)
5. [Checklist de validación](diagramas/figura_5_checklist_validacion.png)

## Estructura del repositorio

```text
LogiRuta_Distribucion_Moises_Hernandez_Romero/
├── README.md
├── .gitignore
├── docs/
│   ├── 01_caso_y_objetivos.md
│   ├── 02_arquitectura.md
│   ├── 03_empaquetado_y_plataformas.md
│   ├── 04_canales_de_distribucion.md
│   ├── 05_despliegue_cicd.md
│   ├── 06_privacidad_y_seguridad.md
│   └── 07_gestion_y_validacion.md
├── diagramas/
│   └── cinco diagramas PNG
├── evidencias/
│   └── README.md
└── referencias/
    └── referencias_apa.md
```

## Cómo consultar

Comienza por este README y continúa con los documentos de `docs/` en orden numérico. Los diagramas incluidos en `diagramas/` complementan las explicaciones. Las fuentes oficiales utilizadas se encuentran en `referencias/referencias_apa.md`.

## Autor

Moisés Hernández Romero
