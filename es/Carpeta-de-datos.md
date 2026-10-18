[English](Data-Folder) | **Español**

# Carpeta de datos

Todo lo que escribe el programa se guarda en una carpeta, aparte del propio
programa:

```
%APPDATA%\Brake Assistant
```

Se abre con **Abrir carpeta** en
[Acerca de](Acerca-de-e-informar-de-un-problema).

## Contenido

| Elemento | Contenido |
|---|---|
| `user_settings.toml` | Los [ajustes](Ajustes). |
| `reference_laps\` | Copias de las vueltas de referencia cargadas. |
| `zone_recordings\` | Las sesiones guardadas: la telemetría de cada frenada. La usan [Sesiones anteriores](Sesiones-anteriores) y [Progreso](Progreso). |
| `session_info\` | La información de la sesión que manda iRacing, cuando **Guardar datos de sesión de iRacing** está activado. |
| `logs\` | El registro diario del programa. |
| `debug_logs\` | Registros completos guardados con **Guardar en disco** en el [registro de la sesión](Modo-debug#registro-de-la-sesión). |
| `voices\` | Las [voces propias](Voces#añadir-una-voz-propia). |
| `zone_settings.json` | Lo elegido en cada zona de frenada, por coche y circuito. |
| `zone_names.json`, `track_turns.json` | Los nombres de las zonas y las curvas de cada circuito. |
| `turn_guide_declined.json` | Los circuitos en los que se rechazaron los nombres de la guía de curvas. |
| `last_references.json` | La última vuelta de referencia usada con cada coche y circuito. |
| `analysis_thresholds.json` | Los perfiles de [umbrales de color](Umbrales-de-color). |

La sesión de Garage 61 no se guarda en esta carpeta, sino en el
Administrador de credenciales de Windows (como `BrakeAssistant/Garage61`).
Al pasar a otro ordenador hay que volver a conectar la cuenta.

## Hacer una copia de seguridad

Para hacer una copia, basta con copiar la carpeta entera. Para recuperarla,
cerrar el programa y volver a copiar la carpeta en el mismo sitio.

## Pasar a otro ordenador

Instalar el programa en el ordenador nuevo, arrancarlo una vez y cerrarlo.
Después, sustituir su carpeta de datos por una copia de la antigua.

## Desinstalar

Al desinstalar el programa, el desinstalador pregunta si se borra también
esta carpeta. Conviene responder **No** si se va a volver a instalar el
programa.
