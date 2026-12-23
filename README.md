# Battery Checker

Aplicación para Android que vigila el nivel de batería **mientras el dispositivo se está cargando** y dispara una alarma sonora cuando alcanza el porcentaje de carga configurado, para avisarte que es momento de retirar el cargador.

## ¿Qué hace?

- Te permite elegir el porcentaje de batería al que quieres ser avisado (entre **80 % y 100 %**).
- Consulta el nivel de batería y el estado de carga del dispositivo.
- Cuando el teléfono está conectado al cargador y llega al porcentaje elegido:
  - reproduce una **alarma sonora** (`car-alarm.mp3`),
  - muestra un aviso / notificación: **«Bateria cargada Retirar cargador»**.
- Funciona en segundo plano y puede iniciarse automáticamente al encender el teléfono, así que no hace falta tener la pantalla de la app abierta.

## Cómo usarlo

1. Descarga [`batterychecker.apk`](batterychecker.apk) e instálalo en tu dispositivo Android (puede ser necesario activar *Instalar aplicaciones desconocidas*).
2. Abre **Battery Checker**.
3. Introduce el nivel de batería objetivo (entre 80 y 100).
4. Conecta el cargador: cuando la batería alcance ese porcentaje sonará la alarma y recibirás el aviso para desenchufar.
5. Si Android solicita permisos (notificaciones, alarmas exactas, servicio en primer plano, audio/vibración), concédelos para que el aviso funcione en segundo plano.

## Información técnica

| Campo | Valor |
| --- | --- |
| Paquete | `appinventor.ai_carlosenred.batterychecker` |
| Nombre en la app | `batterychecker` / `Battery Checker` |
| Versión | 2.0 (`versionCode` 2) |
| Android mínimo | API 14 (Android 4.0) |
| SDK objetivo | API 35 |
| Desarrollo | MIT App Inventor (extensión TaifunBattery y servicio en segundo plano Itoo) |
| Tamaño del APK | ~4,0 MB |

Permisos declarados en el manifiesto: `READ_MEDIA_AUDIO`, `SCHEDULE_EXACT_ALARM`, `INTERNET`, `FOREGROUND_SERVICE`, `VIBRATE`, `WAKE_LOCK`, `SYSTEM_ALERT_WINDOW`, `READ_EXTERNAL_STORAGE`, `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`.

## Contenido del repositorio

- `batterychecker.apk` — aplicación compilada, lista para instalar.
- `README.md` — esta documentación.
- `LICENSE` — licencia MIT.

> Nota: por ahora se publica el APK compilado; el proyecto fuente de App Inventor (`.aia`) no está incluido. La licencia MIT se aplica a los archivos de este repositorio.

## Licencia

[MIT](LICENSE) — Copyright (c) 2026 Carlos (carlosenred).
