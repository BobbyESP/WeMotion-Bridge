# WeMotion Bridge

[Español](#español)

A small Windows program that brings the rumble of your games to the phone you play with. It turns each
phone running [WeMotion](https://wemotion.bobbyesp.eu) into a PS4 gamepad that emulators can see, up to
four at once.

**It is optional.** WeMotion works without it. Use it if you want rumble, or if your program does not
support DSU motion controllers.

### [Download the latest version](https://github.com/BobbyESP/WeMotion-Bridge/releases/latest)

This repository only holds the downloads. The source code is not here.

## Set it up

1. Download `WeMotion-Bridge-…-windows-x64.zip` and extract it.
2. Open `wemotion-bridge.exe`. The program is not signed, so Windows may show "Windows protected your PC".
   To go on, choose **More info** and then **Run anyway**.
3. If it says that a driver is missing, choose **Install ViGEmBus**. Windows asks for administrator
   permission.
4. Open WeMotion on the phone and start the server, on the same network as the PC. It appears by itself.

Closing the window leaves the bridge in the notification area, next to the clock. Choose **Quit** there to
close it.

## In the emulator

- **Dolphin:** copy the files of the `dolphin` folder to
  `%APPDATA%\Dolphin Emulator\Config\Profiles\Wiimote`, and load one as the profile of the emulated Wii
  Remote. For more phones, choose `SDL/1/PS4 Controller` and so on as the device.
- **Ryujinx:** choose `PS4 Controller (0)` as the input device, and turn on **Rumble**.

With several phones, open the emulator before they connect. If not, it can number them in another order.

## Español

Un programa pequeño para Windows que lleva la vibración de tus juegos al teléfono con el que juegas.
Convierte cada teléfono con [WeMotion](https://wemotion.bobbyesp.eu) en un mando de PS4 que los emuladores
reconocen, hasta cuatro a la vez.

**Es opcional.** WeMotion funciona sin él. Úsalo si quieres vibración, o si tu programa no admite mandos
de movimiento DSU.

### [Descargar la última versión](https://github.com/BobbyESP/WeMotion-Bridge/releases/latest)

Este repositorio solo tiene las descargas. El código fuente no está aquí.

### Cómo se instala

1. Descarga `WeMotion-Bridge-…-windows-x64.zip` y extráelo.
2. Abre `wemotion-bridge.exe`. El programa no está firmado, así que puede salir «Windows protegió su PC».
   Para seguir, elige **Más información** y luego **Ejecutar de todas formas**.
3. Si dice que falta un controlador, elige **Instalar ViGEmBus**. Windows pide permiso de administrador.
4. Abre WeMotion en el teléfono e inicia el servidor, en la misma red que el PC. Aparece solo.

Al cerrar la ventana, el bridge sigue en el área de notificación, junto al reloj. Para cerrarlo del todo,
elige **Salir** ahí.

### En el emulador

- **Dolphin:** copia los archivos de la carpeta `dolphin` en
  `%APPDATA%\Dolphin Emulator\Config\Profiles\Wiimote` y carga uno como perfil del mando de Wii emulado.
  Para más teléfonos, elige `SDL/1/PS4 Controller` y los siguientes como dispositivo.
- **Ryujinx:** elige `PS4 Controller (0)` como dispositivo de entrada y activa la vibración (**Rumble**).

Con varios teléfonos, abre el emulador antes de que se conecten. Si no, puede numerarlos en otro orden.
