<p align="center">
  <img src="icono.png" width="112" alt="Icono de WinGram">
</p>

<h1 align="center">WinGram</h1>

<p align="center">
  Copia archivos entre canales desde tu PC con Windows o Linux, o tu Mac, y sube tus carpetas.<br>
  <strong>Windows 10 y 11</strong> de 64 bits · <strong>Mac</strong> con chip M1 o posterior · <strong>Linux</strong> de 64 bits · en español
</p>

<p align="center">
  <a href="../../releases/latest"><strong>Descargar la última versión</strong></a> · <a href="MANUAL.md"><strong>Manual para Windows</strong></a> · <a href="MANUAL-MAC.md"><strong>Manual para Mac</strong></a> · <a href="MANUAL-LINUX.md"><strong>Manual para Linux</strong></a>
</p>

<p align="center">
  <img src="estado.png" width="820" alt="Pantalla Estado: avance, velocidad y archivos en curso">
  <br><em>Pantalla «Estado» (datos de ejemplo)</em>
</p>

## Qué hace

- **Copia entre canales, grupos y temas** usando una o varias cuentas.
- **Copia un grupo con todos sus temas**, con una regla por tema. Puede crear el grupo espejo por ti.
- **Agrupa reglas sueltas** en una sola línea, para tener la lista ordenada.
- **Cada tema, a su sitio**: al copiar un tema a otro grupo, va al que se llama igual o se crea.
- **Copia dentro de Telegram**, sin descargar ni subir, cuando el canal lo permite.
- **Exporta e importa** tus reglas y el registro de lo ya copiado, para pasarlos a otro equipo.
- **Cambia el nombre** de tus canales, grupos y temas sin que las reglas dejen de funcionar.
- **Solo descargar** a tu equipo, con los textos en archivos `.txt`, o **solo subir** una carpeta, con un tema por subcarpeta si el grupo los admite.
- **Todo el canal, desde una fecha o en tiempo real**, y las reglas se ponen en cola.
- **Descripción para cada subcarpeta**, con emojis y enlaces, junto a su imagen.
- **Estado en directo:** avance, velocidad y registro de lo copiado, para no repetirlo.
- **Trabaja en segundo plano:** al minimizarlo queda un icono junto al reloj (en Linux, si el escritorio tiene bandeja) o en la barra de menús del Mac.
- **Avisa cuando hay versión nueva**, también por Telegram si quieres, y se actualiza con un botón.

## Instalación en Windows

1. Descarga `WinGram.exe` de [Releases](../../releases/latest) y ponlo en una carpeta tuya, por ejemplo `C:\WinGram`. No uses «Archivos de programa»: ahí no podría actualizarse.
2. Ábrelo. No está firmado, así que Windows puede mostrar «Windows protegió su PC»: pulsa **Más información → Ejecutar de todas formas**.
3. Pon una contraseña y añade tu cuenta con tu propio `api_id` y `api_hash`, que se obtienen en [my.telegram.org](https://my.telegram.org/apps).

## Instalación en Mac

Hace falta un Mac con chip M1 o posterior y macOS 13 o posterior. No funciona en los Mac con procesador Intel.

1. Descarga `WinGram-Mac.dmg` de [Releases](../../releases/latest), ábrelo y arrastra **WinGram para Mac** a **Aplicaciones**.
2. Ábrelo desde Aplicaciones. No está firmado con un certificado de Apple, así que macOS lo bloquea la primera vez: ve a **Ajustes del Sistema → Privacidad y seguridad** y pulsa **Abrir igualmente**.
3. Pon una contraseña y añade tu cuenta con tu propio `api_id` y `api_hash`, igual que en Windows.

## Instalación en Linux

Hace falta un ordenador de 64 bits (x86-64) con escritorio. Probado en Ubuntu 22.04, 24.04 y 26.04, Debian 13 y Fedora 45; debería funcionar en otros parecidos, como Linux Mint. No funciona en Raspberry Pi.

1. Descarga `WinGram-Linux.AppImage` de [Releases](../../releases/latest) y ponlo en una carpeta tuya, por ejemplo `Aplicaciones`.
2. Dale permiso: clic derecho, **Propiedades**, y activa que se pueda ejecutar como un programa. También vale `chmod +x WinGram-Linux.AppImage` en el Terminal.
3. Ábrelo con doble clic. Desde entonces sale también en el menú de aplicaciones. Si falta WebKitGTK, que dibuja la ventana, el programa te dice cómo instalarlo.
4. Pon una contraseña y añade tu cuenta con tu propio `api_id` y `api_hash`, igual que en Windows.

Los manuales [para Windows](MANUAL.md), [para Mac](MANUAL-MAC.md) y [para Linux](MANUAL-LINUX.md) lo explican todo paso a paso.

## Tus datos

Las cuentas, las sesiones y el registro se guardan solo en tu equipo. WinGram se conecta a Telegram para trabajar y a GitHub para buscar versiones nuevas.

## Responsabilidad del usuario

**Lo que se haga con WinGram es responsabilidad exclusiva de quien lo usa.** Cada persona emplea sus propias cuentas y decide qué descarga, copia, guarda o comparte, y debe tener derecho a hacerlo: respeta los derechos de autor, las normas de cada canal, las condiciones de Telegram y las leyes de tu país.

El programa se ofrece **tal cual, sin garantías**. El autor no responde de pérdidas de datos, bloqueos de cuentas ni de ningún otro daño derivado de su uso.

---

<sub>Aplicación <strong>no oficial</strong> que usa la API de Telegram. No está relacionada con Telegram, Microsoft ni Apple, ni respaldada por ellas.</sub>
