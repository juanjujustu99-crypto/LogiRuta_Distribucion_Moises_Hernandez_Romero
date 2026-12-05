# 5. Herramientas y proceso de despliegue (CI/CD)

## 5.1 Herramientas

- **Git:** control de versiones local.
- **GitHub:** repositorio remoto, revisión de cambios y colaboración.
- **GitHub Actions:** automatización de compilaciones, pruebas y tareas de CI/CD.
- **Android Studio y Gradle:** compilación, pruebas y generación de paquetes Android.
- **Xcode:** compilación, archivo y firma de las versiones iOS. La automatización iOS requiere un entorno macOS, ya sea un runner hospedado compatible o un equipo Mac administrado.
- **Fastlane:** automatización de tareas de firma y distribución a las plataformas, de acuerdo con las credenciales configuradas.
- **Firebase App Distribution y TestFlight:** entrega de versiones de prueba a los grupos autorizados.

## 5.2 Secuencia propuesta

1. El desarrollador crea una rama y registra los cambios con Git.
2. Abre una solicitud de cambios (pull request).
3. GitHub Actions ejecuta análisis, compilación y pruebas automatizadas.
4. Si una prueba falla, el flujo se detiene y se corrige el cambio.
5. Si la compilación es satisfactoria, se generan los paquetes de prueba.
6. Las versiones se distribuyen mediante Firebase App Distribution o TestFlight.
7. El equipo de calidad realiza pruebas manuales y registra resultados.
8. Un responsable autorizado aprueba la versión.
9. Fastlane o las herramientas oficiales facilitan la carga a Play Console o App Store Connect.
10. Se realiza una liberación controlada y se monitorean errores y comentarios.

## 5.3 Seguridad del pipeline

- Guardar tokens, contraseñas y claves de firma como secretos protegidos.
- No subir certificados privados ni archivos de credenciales al repositorio.
- Proteger la rama principal.
- Requerir revisión de cambios antes de integrar.
- Aplicar permisos mínimos a las cuentas de automatización.
- Etiquetar versiones y conservar los registros de compilación.
- Separar los entornos de prueba y producción.

## 5.4 Diagrama

![Flujo CI/CD](../diagramas/figura_3_flujo_cicd.png)

**Figura 3. Flujo automatizado propuesto.** El pipeline incluye revisión, compilación, pruebas, firma, distribución beta y autorización antes de producción.

**Alcance:** el diagrama describe el flujo recomendado; este repositorio no ejecuta un pipeline de compilación porque no contiene los proyectos fuente de las aplicaciones móviles.
