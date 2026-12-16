# ENGLISH MASTER AI — Android MVP 1.0

Primera versión de prueba: simulador guiado de llegada a Estados Unidos y entrevista básica de inmigración.

## Funciones incluidas
- Interfaz en español para nivel A0.
- Lección de frases esenciales con lectura en voz inglesa mediante Speech Synthesis del dispositivo.
- Simulación guiada con oficial de inmigración: pasaporte, motivo del viaje, duración y alojamiento.
- Entrada por teclado y reconocimiento de voz del navegador/WebView cuando el dispositivo lo soporte.
- Corrección básica por respuestas esperadas, evaluación y guardado local del avance.
- Aplicación Android nativa contenedora WebView.

## Compilar APK
Requisitos: Android Studio/Android SDK, JDK 17 y Gradle 8.x compatible.

Desde esta carpeta ejecutar:

```bash
gradle assembleDebug
```

El APK de depuración se genera en:
`app/build/outputs/apk/debug/app-debug.apk`

También se incluye el workflow `.github/workflows/build-apk.yml`: sube el proyecto a un repositorio GitHub y ejecuta la acción **Build Android APK**; el APK aparecerá como artefacto descargable de la ejecución.

## Instalar
Copia `app-debug.apk` al teléfono Android, ábrelo y autoriza la instalación desde esa fuente. Al iniciar, concede permiso de micrófono para practicar voz.

## Limitaciones de esta versión
Esta es una MVP local: no incluye todavía profesor conversacional generativo, cuentas, sincronización Supabase ni evaluación fonética avanzada. El reconocimiento de voz depende de las capacidades del WebView/dispositivo y puede necesitar internet. No introduzcas datos personales reales en las prácticas.
