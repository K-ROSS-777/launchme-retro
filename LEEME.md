LaunchME Retro v1.0.0
=====================

*English: see README.txt (README.md).*

LaunchME Retro es un lanzador de juegos retro gratuito para Windows. Muestra tus juegos de Super Nintendo y Nintendo
64 como una biblioteca que recorres con un control, y los juega con RetroArch con buenos ajustes ya elegidos: pantalla
panorámica donde funciona, marcos para los juegos 4:3, estados guardados, tiempo de juego y un menú en el botón Guía.

LaunchME es gratuito y nunca se venderá.

Sitio web, con capturas y un video de 30 segundos: https://launchme-retro.vercel.app/es/

> LaunchME es un organizador y lanzador independiente de bibliotecas de juegos. Este software no incluye juegos
> comerciales, ROM con derechos de autor ni archivos BIOS propietarios de consolas.

Incluye cuatro juegos homebrew gratuitos de SNES, para que tengas algo que jugar desde el principio: Castle
Platformer, Pipes, Bat Cave y Pink Wall. Los hicieron sus autores y se comparten con sus propias licencias (ver abajo).


Lo que necesitas
----------------

- Windows 10 u 11 de 64 bits.
- Un control. Los controles tipo Xbox (XInput) funcionan mejor.
- Una tarjeta gráfica con OpenGL 3.3 y Direct3D 11 (casi cualquier PC de los últimos diez años).
- Alrededor de 1 GB de espacio libre.


Cómo empezar
------------

1. Descomprime `LaunchME-Retro-1.0.0.zip` donde quieras: el escritorio, una carpeta de juegos o una memoria USB.
2. Abre la carpeta `LaunchME Retro` y ejecuta `LaunchME Retro.exe`.

No hay instalador. LaunchME Retro funciona desde su carpeta, escribe solo dentro de ella y no usa internet. Para
quitarlo, borra la carpeta.

**"Windows protegió su PC"**: LaunchME Retro no está firmado (un certificado de firma cuesta dinero cada año), así que
Windows SmartScreen puede avisarte la primera vez. Haz clic en **Más información** y luego en **Ejecutar de todas
formas**. Hazlo solo con una copia descargada de la página oficial: https://github.com/K-ROSS-777/launchme-retro/releases


Cómo se usa
-----------

- **A** juega el juego elegido, **Y** lo marca como favorito, **LB / RB** cambian entre Todos, SNES, N64 y Favoritos.
- **View** (el botón pequeño a la izquierda del botón Guía) abre Ajustes: idioma, imagen, rendimiento, controles,
  jugadores, estadísticas y copias de seguridad de partidas.
- Durante un juego, pulsa el botón **Guía** (el botón Xbox) para abrir el menú de LaunchME: guardar o cargar un
  estado, cambiar el aspecto o volver a la biblioteca.
- El idioma sigue al de Windows (inglés o español). Cámbialo en Ajustes → Idioma.


Agrega tus propios juegos
-------------------------

Pon los archivos de juego que hiciste tú mismo de cartuchos que tienes en la carpeta `Games`:

- Super Nintendo: `Games\SNES` (`.sfc`, `.smc`, `.swc`, `.fig`, `.bs`, o un `.zip` que contenga uno)
- Nintendo 64: `Games\N64` (`.z64`, `.n64`, `.v64`, o un `.zip` que contenga uno)

LaunchME Retro encuentra los juegos nuevos solo (Ajustes → Revisar la carpeta Games sola), o usa Ajustes → Volver a
escanear la biblioteca.
Los juegos que agregues muestran su título hasta que tengan portada. LaunchME no ofrece, enlaza ni descarga juegos.


Licencias
---------

Puedes usar LaunchME Retro gratis y compartirlo como el zip sin modificar. No se puede vender, ni repartir junto con
juegos que no tengas derecho a compartir.

Incluye RetroArch y sus núcleos bsnes-hd, Mupen64Plus-Next y Snes9x (GPL y la licencia de Snes9x), Electron y otros
componentes, y los cuatro juegos homebrew. `THIRD-PARTY-NOTICES.txt` (en inglés) lista cada componente, su licencia y
dónde obtener su código fuente; los textos de las licencias están en la carpeta `licenses` y junto a cada juego.

Nintendo, Super Nintendo, SNES, Nintendo 64 y N64 son marcas de Nintendo. LaunchME no está hecho, respaldado ni
patrocinado por Nintendo.
