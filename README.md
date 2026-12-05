# LogiRuta | Plataformas y canales de distribución

**Actividad:** AVS.04.02.01 – Plataformas y canales de distribución  
**Asignatura:** Desarrollo de Aplicaciones Móviles  
**Estudiante:** Moisés Hernández Romero  
**Caso práctico:** LogiRuta Conductor y LogiRuta Cliente  
**Fecha:** 4 de diciembre de 2026

## Descripción
Este repositorio reúne la propuesta técnica para distribuir dos aplicaciones móviles de una empresa mexicana de logística de última milla:
- **LogiRuta Conductor:** aplicación privada para repartidores autorizados.
- **LogiRuta Cliente:** aplicación pública para usuarios que consultan y administran sus entregas.

La propuesta separa los canales de distribución según el público objetivo, considera los formatos de empaquetado de Android y iOS, describe un flujo CI/CD y establece medidas de privacidad, seguridad y validación.

## Decisión principal

| Aplicación | Android | iOS | Distribución |
|---|---|---|---|
| LogiRuta Conductor | Managed Google Play (privada) | App privada personalizada mediante Apple Business Manager | Empresarial/restringida |
| LogiRuta Cliente | Google Play Store | Apple App Store | Pública |

## Diagramas
- [Arquitectura general](diagramas/figura_1_arquitectura_general.svg)
- [Canales de distribución](diagramas/figura_2_canales_distribucion.svg)
- [Flujo de despliegue CI/CD](diagramas/figura_3_flujo_cicd.svg)
- [Privacidad y ubicación](diagramas/figura_4_privacidad_ubicacion.svg)
- [Checklist de validación](diagramas/figura_5_checklist_validacion.svg)

## Estructura
- `docs/`: análisis técnico y procedimiento propuesto.
- `diagramas/`: figuras conceptuales de la arquitectura, distribución, CI/CD, privacidad y validación.
- `evidencias/`: espacio para evidencias reales de pruebas o publicación futura.
- `referencias/`: fuentes oficiales consultadas.

## Alcance y estado
**Este repositorio contiene documentación y diagramas de diseño. No contiene aplicaciones móviles funcionales ni evidencia de que se hayan publicado en Google Play o App Store.** Las herramientas y procedimientos descritos representan una solución propuesta para el caso práctico; su implementación y pruebas deberán realizarse antes de un lanzamiento real.

## Autor
Moisés Hernández Romero
