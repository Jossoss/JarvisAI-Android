# JarvisAI-Android

Proyecto inicial de Android para generar un APK mediante GitHub Actions.

## Qué incluye esta primera versión
- Interfaz sencilla de Jarvis.
- Reconocimiento de voz del teléfono (normalmente requiere internet y los servicios de Google).
- Respuestas de demostración y voz mediante el motor TTS instalado en Android.
- Flujo de GitHub Actions para compilar y publicar el APK como Artifact.

## Limitaciones
Esta es una base instalable, no el asistente de IA completo. Todavía no está conectado a un modelo de IA ni incluye la voz clonada de Jarvis. La voz depende del motor de texto a voz configurado en el teléfono.

## Compilar
Sube el proyecto a GitHub. La compilación se inicia al hacer push a `main` o manualmente desde Actions. Descarga `Jarvis-debug-apk` en la ejecución terminada.
