# THPS4 — Port no oficial para Android

[English](README.md) · [Bahasa Indonesia](README.id.md) · **Español** · [Português](README.pt.md)

> [!IMPORTANT]
> **Este proyecto se ha mudado.** El desarrollo y las nuevas versiones ahora
> están en [THPS4-Port-Android](https://github.com/UnknuwProjects/THPS4-Port-Android).
> Este repositorio está archivado: las versiones de abajo se pueden seguir
> descargando, incluida la 1.1.0, pero no se publicará nada nuevo aquí.

Un port no oficial de **Tony Hawk's Pro Skater 4** (Xbox) para Android,
recompilado de forma estática para correr de forma nativa en teléfonos ARM64.

> **Este repositorio es solo el canal público de versiones.** El desarrollo se
> hace en un repositorio privado; lo que vive aquí es este README y las
> versiones estables: sin código fuente y **sin datos del juego**.

## El juego no está incluido

Este port no contiene ningún archivo del juego. Para jugar, aportas **tus
propios datos originales del juego o tu archivo ISO** y los colocas en la
carpeta `THPS4` del almacenamiento compartido de tu teléfono:

```
/storage/emulated/0/THPS4/
```

El launcher revisa la carpeta por ti y te muestra lo que encontró.

## ¿Tu copia es oficial?

Esta página es el único lugar donde se publica este port. Todas las builds
oficiales se firman con el mismo certificado, huella SHA-256:

```
12474f52e9b6a461bceb2af6882a0543d8dc6e49fc8fcb06ac25de83489885bb
```

Desde la 1.0.4, el propio juego lo comprueba al arrancar y se detiene si una
copia fue refirmada. Las copias de otros sitios pueden llevar código extra
añadido en su interior: no son nuestras, y lo que haga una copia así no forma
parte de este proyecto.

## Características

- El juego completo: Carrera, Free Skate, Create-A-Skater, Park Editor, 2 jugadores a pantalla partida
- Inglés / **traducción completa al indonesio**, cambiable en el launcher y dentro del juego
- Ajustes del Port dentro del menú Options del propio juego (gráficos, idioma, créditos)
- Opciones gráficas: escala de renderizado, límite de FPS, VSync, antialiasing, filtros de pantalla, ultrawide, bloom, niebla
- Medidor de rendimiento en pantalla: FPS, nombre de la GPU, carga y temperatura de la GPU, CPU, RAM, batería
- Soporte de mods: paquetes de mods (texturas, tablas, sonidos, modelos, niveles), skaters personalizados, paquetes de texturas
- Tu propia música: el sistema de banda sonora personalizada del juego (WMA) y un reproductor My Music (MP3/OGG/FLAC/…)
- Multijugador System Link por LAN, controles de mando / teclado / ratón / táctiles
- Un launcher previo al juego: estado de la carpeta del juego, gestor de mods, gestor de música, búsqueda de actualizaciones

## Requisitos

- Android 10 o superior (API 29+), dispositivo ARM64
- Tu propia copia del juego (ver arriba)

## Instalación

1. Descarga el APK más reciente desde [Releases](../../releases).
2. Instálalo (todas las builds se firman con la misma clave, así que las actualizaciones se instalan sobre la versión anterior).
3. Coloca tus datos del juego o tu ISO en la carpeta `THPS4`.
4. Abre **THPS4** y pulsa **Launch Game**.

El launcher también consulta este repositorio en busca de actualizaciones y
puede descargar la siguiente versión por ti.

## Jugar en línea

**La misma Wi-Fi**: System Link (hasta 8 jugadores) y 2P Online (2 jugadores)
funcionan en tu red local sin configurar nada: un teléfono hace de host y el
otro se une con el código de host de la página Multiplayer del panel.

**Redes distintas**: los teléfonos tras el NAT de la operadora no pueden
alcanzarse directamente. Hay dos formas de resolverlo:

- **App de VPN (funciona hoy):** instala Tailscale (gratis para uso personal)
  en ambos teléfonos e inicia sesión con la misma cuenta en los dos. Cada
  teléfono recibe una dirección `100.x.x.x`: usa la del host como destino en
  el panel, igual que una dirección LAN. System Link por la VPN admite hasta
  8 jugadores, igual que en una LAN.
- **Salas en línea (llegan en la 1.0.4):** el panel gana Multiplayer Port:
  salas públicas en un servidor comunitario. Crea una sala o únete a una de
  la lista; sin apps extra y sin códigos que intercambiar. Una sala admite
  2 jugadores (es el modo local de 2 jugadores del juego, jugado por
  internet), y muchas salas pueden funcionar al mismo tiempo. La misma lista
  también lleva salas link: sesiones de System Link por internet para hasta
  8 jugadores, marcadas como LINK en la lista.

Uses la ruta que uses, ambos teléfonos deben correr la **misma versión con
los mismos mods** y elegir el **mismo nivel**: 2P Online solo intercambia
las entradas del mando y cada teléfono ejecuta su propia copia del juego,
así que unos datos distintos no pueden mantenerse en sincronía. Las salas
de la lista se marcan cuando su conjunto de mods difiere del tuyo, y el
panel puede descargar los paquetes del host por ti: tras un reinicio, tu
conjunto coincide con el de la sala.

## Usar mods

El port tiene un cargador de mods, y la página **Mods** del launcher lo gestiona: los packs se pueden activar o desactivar, ordenar por prioridad, importar desde un `.zip` y eliminar desde ahí. Todo lo siguiente también se puede hacer a mano con un explorador de archivos.

### Mods de archivos

Crea una carpeta llamada `Mods` en la misma carpeta que el juego (normalmente `THPS4/` en el almacenamiento del teléfono). Dentro, reproduce la estructura del propio juego: cada archivo va dentro de una carpeta `data`, en la misma ruta que tiene dentro del juego:

```
THPS4/
  Mods/
    data/
      textures/...        <- las rutas reales del juego
```

Un mod también puede ir en su propia subcarpeta: eso es un pack. Una subcarpeta cuenta como pack cuando contiene una carpeta `data`, una carpeta `Textures`, un `skater.ini` o un `mod.ini` (ver más abajo). Los packs se cargan por orden de nombre, y cuando dos mods reemplazan el mismo archivo, gana el que esté más arriba en la lista del launcher. Texturas, tablas, sonidos, modelos y niveles se pueden reemplazar así, en el formato propio del juego. Límites: 96 MB por archivo, 384 MB en total, los archivos vacíos se saltan, y `data/pre/qb.prx` nunca se toma de Mods: ese archivo pertenece al propio port. Los cambios se aplican en el siguiente inicio, y todo lo que el cargador toma (y lo que salta) queda registrado en `thps4.log`.

### Descripciones de pack (mod.ini)

Un pack puede describirse a sí mismo con un `mod.ini` en su raíz:

```ini
Name = My Deck Pack
Version = 1.0
Author = Someone
Description = Six new decks for the skateshop.
Image = cover.png
Url = https://example.com/mypack
```

Todas las líneas son opcionales. `Image` nombra una imagen del pack, y un archivo llamado `cover`, `preview`, `logo` o `icon` (.png/.jpg/.webp) también se encuentra por sí solo: el launcher lo muestra en la tarjeta del pack.

### Packs de texturas

Las texturas también se pueden cambiar como PNG normales. En el panel del juego (página About), activa **Dump textures as PNG** y juega: cada textura que muestra el juego se guarda en `THPS4/Textures/Dump/`, con un nombre tomado del hash de su imagen — `3f9a….png`, por ejemplo. Edita las que quieras (cualquier tamaño vale; se escalan al tamaño real de la textura y los mipmaps se regeneran), ponlas en `Mods/Textures/` con los mismos nombres de archivo y reinicia con los mods activados. Tu versión aparecerá donde sea que se use esa textura: ropa de los personajes, tablas, arte de los niveles, menús. El hash cubre solo la imagen, así que la misma imagen usada en varios sitios se reemplaza en todos a la vez. La carpeta `Textures` de un pack participa en el mismo orden de prioridad que sus archivos, por encima de la carpeta suelta `Mods/Textures/`.

Dos excepciones: los cubemaps y las texturas 3D no se cambian así, y en las pocas GPU con soporte nativo de texturas BC/DXT una textura comprimida conserva su original (el registro lo dice); en Mali y en la mayoría de GPU de teléfono todo está cubierto. Conviene desactivar el volcado cuando ya tengas las texturas que necesitas: volcar cuesta un poco de velocidad.

### Packs de personajes

Una carpeta de pack con un `skater.ini` añade un skater nuevo a la pantalla de selección: un clon de un profesional existente (mismo modelo y trucos, así que siempre se ve bien) con tu nombre, tu stance y tus estadísticas:

```ini
display_name = Raka Pradana
clone = mullen
stance = regular
speed = 8
rail_balance = 7
```

Todo menos el nombre es opcional, y se pueden instalar hasta 8 packs. Un pack también puede traer sus propios archivos `data/`, como un aspecto retexturizado para el clon.

### Música personalizada

Pon las canciones en la carpeta `Music` dentro de `THPS4/`. Las canciones sueltas forman una banda sonora; cada subcarpeta es una banda sonora propia, con el nombre de la carpeta. Para la fuente de banda sonora del propio juego, las canciones deben ser archivos **WMA**, y aparecen en el juego en **Sound Options → Soundtrack**. La fuente **My Music** del launcher reproduce la misma carpeta directamente: MP3, M4A/AAC, OGG, Opus, FLAC y WAV, sin conversión. Límites de la fuente WMA: 64 MB por canción, 500 canciones por álbum, 100 álbumes. (Las canciones del propio juego están empaquetadas dentro de `data/streams/wma/music_wma.wad`, así que no son archivos sueltos que la carpeta Mods pueda reemplazar.)

## Versiones

Las versiones de aquí usan versionado semántico estable: `MAJOR.MINOR.PATCH`
(primera versión pública: **1.0.0**). Las notas de cada versión enumeran los
cambios. Las builds de desarrollo (la rama `beta`) se prueban en privado y
no se publican aquí; una build se publica cuando se considera estable.

## Informes de errores

¿Encontraste un error? Infórmalo en la
[página de Issues](https://github.com/UnknuwProjects/THPS4-Android-Releases/issues)
con el modelo de tu teléfono, tu versión de Android y lo que pasó. Si
puedes, adjunta el archivo `thps4.log` de la carpeta `THPS4/logs` de tu
almacenamiento: ese registro hace que la mayoría de los errores se puedan
corregir.

## Créditos y apoyo

Port de **UNKNUW** — [github.com/UnknuwProjects](https://github.com/UnknuwProjects)

Apoya el proyecto:
[Sociabuzz](https://sociabuzz.com/unknuw/tribe) ·
[Saweria](https://saweria.co/Unknuw)

*Proyecto de fans no oficial. Sin afiliación con Activision ni Neversoft.
Tony Hawk's Pro Skater 4 es una marca de sus respectivos propietarios.*
