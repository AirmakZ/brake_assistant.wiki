[English](Installation) | **Español**

# Instalación

## Requisitos

- Windows 10 u 11, de 64 bits.
- iRacing.
- Una cuenta de [Garage 61](https://garage61.net) (gratuita) para descargar
  vueltas de referencia. El programa no trae ninguna vuelta de referencia.
- Auriculares o altavoces con cable. Los Bluetooth y otros inalámbricos
  añaden demasiado retraso para que el aviso de frenada llegue a tiempo.

## Instalar

1. Descargar `BrakeAssistant-Setup-<versión>.exe` de la
   [página de versiones](https://github.com/AirmakZ/brake_assistant/releases).
2. Ejecutar el instalador. No está firmado digitalmente, así que Windows
   puede mostrar **«Windows protegió su PC»** con **«Editor desconocido»**.
   Pulsar **Más información** y después **Ejecutar de todas formas**.
3. Aceptar la licencia y seguir los pasos.

El programa se instala solo para el usuario de Windows actual y no necesita
permisos de administrador. Se instala en
`%LOCALAPPDATA%\Programs\Brake Assistant`.

Al terminar la instalación, el programa abre la
[ventana de bienvenida](Primer-arranque).

## Dónde se guardan los datos

Los ajustes, las vueltas de referencia, las sesiones grabadas y los
registros se guardan aparte del programa, en:

```
%APPDATA%\Brake Assistant
```

Las actualizaciones sustituyen la carpeta del programa, pero nunca tocan
esta. Su contenido está en [Carpeta de datos](Carpeta-de-datos).

## Actualizar

Cuando hay una versión nueva, el programa la ofrece al arrancar y puede
descargarla e instalarla. Ver [Actualizaciones](Actualizaciones).

## Desinstalar

Brake Assistant se desinstala desde **Configuración de Windows >
Aplicaciones > Aplicaciones instaladas**. El desinstalador pregunta si se
borra también la carpeta de datos. Conviene responder **No** si se va a
volver a instalar el programa: los ajustes, las vueltas de referencia y las
sesiones seguirán ahí.
