<p align="center"><img src="icono.png" width="96" alt="Icono de WinGram"></p>

# Manual de WinGram para Linux

Versión 2.13.1.

<p>WinGram copia, descarga y sube archivos de canales y grupos de Telegram desde un ordenador con Linux. Es un programa no oficial que usa la API de Telegram; no tiene relación con Telegram.</p>

### Contenido

<ul>
<li><a href="#s1">1. Cómo obtener el api_id y el api_hash</a></li>
<li><a href="#s2">2. Instalar y abrir el programa</a><ul><li><a href="#s2b">La primera vez: permitir que se abra</a></li><li><a href="#s2c">Si avisa de que falta WebKitGTK</a></li><li><a href="#s2a">Actualizar el programa</a></li></ul></li>
<li><a href="#s3">3. Cuentas</a></li>
<li><a href="#s4">4. Configuración: carpetas</a></li>
<li><a href="#s5">5. Copiar</a><ul><li><a href="#s5a">Reglas: copiar de un canal a otro</a></li><li><a href="#s5w">Copiar sin descargar ni subir</a></li><li><a href="#s5u">Copiar un tema a otro grupo</a></li><li><a href="#s5b">Buscar un canal en las listas</a></li><li><a href="#s5c">Enlaces en base64</a></li><li><a href="#s5n">Cambiar el nombre de un canal, un grupo o un tema</a></li><li><a href="#s5j">Copiar un grupo con todos sus temas</a></li><li><a href="#s5k">Agrupar reglas sueltas</a></li><li><a href="#s5v">Exportar e importar reglas</a></li><li><a href="#s5d">Solo descargar</a></li><li><a href="#s5e">Solo subir: una carpeta del ordenador a un canal</a></li><li><a href="#s5t">Un tema por cada subcarpeta</a></li><li><a href="#s5f">Descripción para cada subcarpeta</a></li><li><a href="#s5g">Emojis de Telegram</a></li><li><a href="#s5i">Editar una carpeta, dejarla vigilada o quitarla</a></li><li><a href="#s5h">Archivos grandes</a></li></ul></li>
<li><a href="#s6">6. Consultar: nombres e ID, Registro y Log</a></li>
<li><a href="#s7">7. Estado y la cola</a></li>
<li><a href="#s8">8. Dónde se guardan los datos</a></li>
<li><a href="#s9">9. Problemas frecuentes</a></li></ul>

> [!NOTE]
> <p><b>Úsalo con permiso.</b> Copia, guarda o publica solo lo que tengas derecho a usar: lo tuyo, o lo que su autor te deje. Respeta los derechos de autor, las <b>condiciones de Telegram</b> y las normas de cada canal, también si no permite guardar o reenviar. Lo que hagas con el programa es responsabilidad tuya.</p>

### Cómo está organizada la página

<p>El menú de la izquierda lleva a todas las pantallas. Abajo se ve siempre si está trabajando. Si la ventana es estrecha, el menú pasa arriba. Los colores claros u oscuros son los que tengas elegidos en el escritorio.</p>

<ul><li><b>Estado</b>: iniciar, detener y ver el avance.</li><li><b>Copiar</b>: Reglas, Solo descargar y Solo subir.</li><li><b>Consultar</b>: Nombres e ID, Registro y Log.</li><li><b>Ajustes</b>: Cuentas y Configuración.</li></ul>

<a id="s1"></a>

## 1. Cómo obtener el api_id y el api_hash

<p>Telegram pide estos dos datos a cualquier programa que no sea su aplicación oficial. Son gratuitos, se sacan una sola vez y cada persona debe usar <b>los suyos</b>.</p>

<ol><li>Ten Telegram abierto en el móvil o en el ordenador: el código llega <b>por Telegram, no por SMS</b>.</li><li>Entra en <b>https://my.telegram.org</b> con el navegador.</li><li>Elige tu país, escribe tu número y pulsa <b>Next</b>.</li><li>Abre en Telegram el mensaje del chat «Telegram», copia el código y escríbelo en la web.</li><li>Pulsa <b>API development tools</b>.</li><li>Rellena el formulario (solo la primera vez):<ul><li><b>App title</b>: un nombre cualquiera, por ejemplo <code>Mis copias</code>.</li><li><b>Short name</b>: letras y números sin espacios, de 5 a 32, por ejemplo <code>miscopias</code>.</li><li><b>Platform</b>: <b>Desktop</b>. El resto puede quedar vacío.</li></ul></li><li>Pulsa <b>Create application</b>.</li><li>Copia <b>App api_id</b> (un número) y <b>App api_hash</b> (letras y números).</li></ol>

> [!NOTE]
> <p>El <code>api_hash</code> es como una contraseña: no lo publiques ni lo compartas. Si la web responde <b>ERROR</b> al crear la aplicación, prueba más tarde, sin VPN o desde otro navegador.</p>

<a id="s2"></a>

## 2. Instalar y abrir el programa

<p>Hace falta un ordenador de <b>64 bits (x86-64)</b>, como casi todos los PC, con un Linux con escritorio. Está probado en <b>Ubuntu 22.04, 24.04 y 26.04, Debian 13 y Fedora 45</b>, y debería funcionar en otros de esos años, como Linux Mint u openSUSE. No sirve para Raspberry Pi ni para Alpine.</p>

<p>WinGram viene en un solo archivo, <code>WinGram-Linux.AppImage</code>, que no se instala: se guarda donde quieras y se abre.</p>

<ol><li>Crea una carpeta tuya para él, por ejemplo <code>Aplicaciones</code> dentro de tu carpeta personal, y mueve allí el archivo.</li><li>Da permiso para ejecutarlo, como se explica debajo. Solo hace falta la primera vez.</li><li>Ábrelo con doble clic. Desde entonces aparece también en el <b>menú de aplicaciones</b>, como <b>WinGram</b>.</li></ol>

<p>Si más adelante lo cambias de carpeta, ábrelo una vez desde el sitio nuevo y el menú se corrige solo.</p>

<a id="s2b"></a>

### La primera vez: permitir que se abra

<p>Linux no ejecuta un archivo descargado hasta que se lo permites. Hazlo solo si viene de alguien de confianza:</p>

<table><tr><th>Escritorio</th><th>Qué hacer</th></tr><tr><td>Ubuntu, Fedora (GNOME)</td><td>Clic derecho en el archivo, <b>Propiedades</b>, y activa <b>Ejecutable como un programa</b>.</td></tr><tr><td>Linux Mint (Cinnamon), MATE</td><td>Clic derecho, <b>Propiedades</b>, <b>Permisos</b>, y marca <b>Permitir ejecutar el archivo como un programa</b>.</td></tr><tr><td>KDE Plasma</td><td>Clic derecho, <b>Propiedades</b>, <b>Permisos</b>, y marca <b>Es ejecutable</b>.</td></tr><tr><td>Cualquiera, en el Terminal</td><td><code>chmod +x ~/Aplicaciones/WinGram-Linux.AppImage</code></td></tr></table>

<a id="s2c"></a>

### Si avisa de que falta WebKitGTK

<p>La ventana usa <b>WebKitGTK</b>, que muchos escritorios ya traen. Si falta, WinGram lo dice al abrirse y da la orden para instalarlo. Cópiala en el Terminal, cierra WinGram y vuelve a abrirlo:</p>

<table><tr><th>Sistema</th><th>Orden</th></tr><tr><td>Ubuntu, Linux Mint, Debian</td><td><code>sudo apt install libwebkit2gtk-4.1-0</code></td></tr><tr><td>Fedora</td><td><code>sudo dnf install webkit2gtk4.1</code></td></tr><tr><td>openSUSE</td><td><code>sudo zypper install libwebkit2gtk-4_1-0</code></td></tr><tr><td>Arch, Manjaro</td><td><code>sudo pacman -S webkit2gtk-4.1</code></td></tr></table>

<p>Mientras tanto funciona igual: se abre en una ventana de Chrome o Chromium sin pestañas, si lo tienes, o en tu navegador. Si no se abre nada, escribe en el navegador <code>http://127.0.0.1:8745</code>.</p>

### Usarlo

<ul><li>Se abre en su propia ventana. Si tu escritorio tiene bandeja, pone también un icono junto al reloj. En Ubuntu viene activada; en Fedora y Debian con GNOME hace falta la extensión <b>AppIndicator</b>.</li><li>Al cerrar la ventana, o con <b>Minimizar</b>, el programa <b>sigue trabajando</b>. Para volver, <b>ábrelo otra vez</b> desde el menú de aplicaciones, o pulsa el icono de la bandeja. No se abre dos veces: sale la misma ventana.</li><li>Para apagarlo del todo: <b>Cerrar programa</b>, en la ventana o en el icono de la bandeja, o Ctrl+Q. También está al hacer clic derecho en WinGram en el menú de aplicaciones. Lo que estaba haciendo se reanuda al volver a abrirlo.</li><li>Ctrl+F busca en la pantalla que estés viendo; Ctrl y + o − cambian el tamaño de la letra, y Ctrl+0 lo deja como estaba.</li></ul>

<p>La primera vez se pide una contraseña para la página (mínimo 8 caracteres).</p>

<a id="s2a"></a>

### Actualizar el programa

<p>WinGram mira al abrirse y cada hora si hay una versión nueva. Cuando la hay, avisa: pulsa <b>Actualizar ahora</b>. La descarga, se cierra y se vuelve a abrir solo. También puedes mirarlo en <b>Configuración, Buscar actualizaciones</b>. Las cuentas, las reglas y el registro se conservan.</p>

<p>Si la actualización falla, hazlo a mano: pulsa <b>Cerrar programa</b>, pon el <code>WinGram-Linux.AppImage</code> nuevo en lugar del anterior, dale permiso para ejecutarlo y ábrelo.</p>

### Quitar el programa

<p>Pulsa <b>Cerrar programa</b> y borra el archivo: desaparece también del menú de aplicaciones. Los datos se quedan hasta que borres su carpeta, que está en el apartado 8.</p>

<a id="s3"></a>

## 3. Cuentas

<ol><li>En <b>Cuentas</b>, abre <b>Añadir cuenta</b> y rellena nombre, teléfono con prefijo (+34…), <code>api_id</code> y <code>api_hash</code>.</li><li>Elige el uso: <b>Descarga y sube</b>, <b>Solo descarga</b> o <b>Solo sube</b>.</li><li>Pulsa <b>Iniciar sesión</b>, escribe el código que llega por Telegram y, si la tienes, la contraseña de dos pasos.</li></ol>

<p align="center"><img src="manual-linux/cuentas.png" width="414" alt="Cuentas"><br><em>Cuentas</em></p>

<p>Con varias cuentas el trabajo se reparte, también la primera lectura de un canal largo, que es lo que más hace esperar Telegram. Cada una tiene que estar en los canales de los que descarga y poder publicar en los canales a los que sube. Si alguna cuenta de subida que está en el destino es Premium, solo suben las Premium.</p>

> [!NOTE]
> <p><b>Si también usas WinGram en Windows o en un Mac</b>, inicia sesión de nuevo en Linux. No copies las sesiones de un equipo a otro: Telegram puede cerrarlas si se usan en los dos a la vez.</p>

### Editar una cuenta

<p><b>Editar datos</b> cambia nombre, teléfono, <code>api_id</code> o <code>api_hash</code>. Dejar el <code>api_hash</code> vacío conserva el actual. Si cambias algo más que el nombre, hay que iniciar sesión otra vez. No se puede editar con una tarea en marcha.</p>

<p align="center"><img src="manual-linux/editarcuenta.png" width="432" alt="Editar datos"><br><em>Editar datos</em></p>

<a id="s4"></a>

## 4. Configuración: carpetas

<p>En <b>Configuración</b>, escribe o pega la ruta en <b>Carpeta de descargas</b> y pulsa <b>Guardar</b>. También puedes buscarla en la lista y pulsar <b>Guardar descargas aquí</b>. Dentro se crean:</p>

<ul><li><code>WinGram</code>: archivos de paso al copiar un canal; se borran al subirlos.</li><li><code>Descargas</code>: lo de «Solo descargar», que se queda ahí.</li></ul>

<p><b>Importar registro de aquí</b> es opcional: sirve para no repetir lo que ya subiste con otra instalación.</p>

<p align="center"><img src="manual-linux/ajustes.png" width="540" alt="Configuración"><br><em>Configuración</em></p>

### Carpeta de los datos

<p><b>Mover datos</b> (con la ruta escrita) o <b>Guardar datos aquí</b> (desde la lista) mueve las cuentas, las sesiones, la contraseña y el registro a una subcarpeta <code>WinGram-Linux-datos</code> de la carpeta elegida. Si allí ya hay datos de WinGram para Linux, se usan esos. Se puede volver a la predeterminada. No la pongas en una carpeta compartida ni sincronizada en la nube. No se puede mover con una tarea en marcha.</p>

<a id="s5"></a>

## 5. Copiar

<p>Antes de crear reglas, pulsa <b>Leer mis canales</b> (con al menos una sesión iniciada). <b>Actualizar lista de canales</b> funciona también con una tarea en marcha; cuando termine, pulsa <b>Ver el resultado</b>.</p>

<p>Con la lista se descargan también las <b>imágenes</b> de los canales, los grupos y los temas. Un tema sin icono propio lleva la imagen de su grupo, y lo que no tiene imagen sale con su inicial. Si cambian, vuelve a actualizar la lista.</p>

<a id="s5a"></a>

### Reglas: copiar de un canal a otro

<p>En <b>Descargar de</b> marca uno o varios orígenes, elige <b>Subir a</b> y <b>Qué descargar</b>, y pulsa <b>Añadir regla</b>. Se crea una regla por cada origen, todas con el mismo destino y las mismas opciones. Cada origen admite una sola regla de copia. En el destino no quedan mezclados por fecha: las reglas se recorren una tras otra.</p>

<table><tr><th>Qué descargar</th><th>Qué hace</th></tr><tr><td>Todo el canal</td><td>Desde que se creó. En canales grandes tarda mucho.</td></tr><tr><td>Desde una fecha</td><td>Solo lo publicado a partir de ese día. El campo de la fecha aparece al elegir esta opción.</td></tr><tr><td>Tiempo real</td><td>Solo lo que se publique desde que creas la regla. Se revisa cada minuto.</td></tr></table>

<table><tr><th>Opción</th><th>Qué hace</th></tr><tr><td>No copiar las fotos</td><td>Copia los archivos y se salta las fotos.</td></tr><tr><td>Quitar los enlaces del texto</td><td>Quita los enlaces que se leen a simple vista. Los que estaban en base64 se conservan si activas la opción siguiente.</td></tr><tr><td>Mostrar legibles los enlaces escritos en base64</td><td>Cambia los textos en base64, como <code>aHR0cHM6Ly9…</code>, por el enlace normal.</td></tr><tr><td>Copiar también los mensajes de solo texto</td><td>Copia los mensajes que no llevan foto ni archivo. En un grupo, eso incluye las conversaciones.</td></tr><tr><td>Copiar dentro de Telegram, sin descargar ni subir</td><td>El archivo pasa de un sitio a otro sin llegar a tu PC. Se explica más adelante.</td></tr></table>

> [!NOTE]
> <p>Se copian <b>fotos y documentos</b> (comprimidos, PDF…) y, si activas su opción, <b>mensajes de solo texto</b>. Los vídeos, audios, stickers y animaciones que Telegram muestra como tales <b>no se copian</b>, ni tampoco su texto.</p>

<p>Se conservan el texto y su formato; lo que no quepa junto al archivo va en un mensaje detrás. <b>Quitar</b> elimina la regla sin borrar archivos. Si creas una regla con una sincronización en marcha, queda <b>En cola</b> (ver el apartado 7).</p>

<p>Los mensajes de solo texto con un enlace, por ejemplo de YouTube, llegan con su <b>vista previa</b>: el título y la imagen, si Telegram los tiene. Los publicados antes de la versión 2.10 se quedan como están.</p>

<p align="center"><img src="manual-linux/reglas.png" width="560" alt="Reglas"><br><em>Reglas</em></p>

<a id="s5w"></a>

### Copiar sin descargar ni subir

<p>Con <b>Copiar dentro de Telegram, sin descargar ni subir</b>, el archivo pasa de un canal a otro, o a un tema de un grupo, sin llegar a tu PC. No gasta tu conexión ni tu disco, y tarda lo mismo sea cual sea su tamaño. Es lo mejor para mover lo de un canal tuyo. Viene activada en las reglas nuevas y, al actualizar, también en las que ya tenías. Se quita en <b>Editar</b>. Con ella, el programa siempre intenta primero la copia dentro de Telegram.</p>

<ul><li>Necesita <b>una cuenta que suba</b> («Descarga y sube» o «Solo sube») y que esté en los dos sitios y pueda publicar en el destino.</li><li>No aparece «Reenviado de», y las demás opciones de la regla se siguen aplicando.</li><li>Si el canal de origen no permite copiar su contenido, o ninguna cuenta está en los dos sitios, <b>se descarga y se sube como siempre</b>. El Log lo dice.</li><li>Lo ya copiado no se repite.</li></ul>

> [!NOTE]
> <p>Si hay miles de mensajes, Telegram puede pedir pausas entre ellos. El programa espera y sigue solo.</p>

<a id="s5u"></a>

### Copiar un tema a otro grupo

<p>Si marcas un <b>tema</b> y en <b>Subir a</b> eliges un <b>grupo con temas</b>, el programa busca en ese grupo el tema que se llama igual. Si no está, lo crea con el mismo nombre, color e icono. Puedes marcar varios temas a la vez: cada uno va al suyo.</p>

<p align="center"><img src="manual-linux/temaform.png" width="558" alt="Copiar tres temas a otro grupo"><br><em>Copiar tres temas a otro grupo</em></p>

<table><tr><th>Qué marcas</th><th>Qué eliges en «Subir a»</th><th>Dónde se publica</th></tr><tr><td>Un tema</td><td>El grupo entero</td><td>En el tema que se llama igual; si no está, se crea.</td></tr><tr><td>Un tema</td><td>Un tema del grupo, también «General»</td><td>En el tema que has elegido.</td></tr><tr><td>Un canal o un grupo entero</td><td>El grupo entero</td><td>En «General». Para separar sus temas, usa <a href="#s5j">Copiar un grupo con todos sus temas</a>.</td></tr></table>

<p>La cuenta que sube necesita permiso para crear temas. Si no se puede crear, la regla lo dice y <b>no copia nada</b> hasta tener su tema: se vuelve a probar sola cada media hora, o al momento con <b>Reintentar</b>.</p>

> [!NOTE]
> <p>Las reglas hechas con una versión anterior, que copiaban un tema a «General», también pasan a su tema. Solo afecta a lo que se copie desde entonces: lo que ya está en «General» se queda ahí y no se repite.</p>

<a id="s5b"></a>

### Buscar un canal en las listas

<p>Escribe parte del nombre en <b>Buscar origen</b> o en <b>Buscar destino</b>. No importan las tildes, las mayúsculas ni el orden de las palabras. Los buscadores están también en Solo descargar y Solo subir.</p>

<ul><li><b>Origen</b>: la lista se reduce a lo que coincide. Lo que ya habías marcado no se oculta.</li><li><b>Destino, si solo coincide un canal</b>: queda puesto en «Subir a». Sustituye al que hubiera, así que comprueba el nombre antes de añadir.</li><li><b>Destino, si coinciden varios</b>: se abre la lista para que hagas clic en el que quieras.</li></ul>

<p align="center"><img src="manual-linux/buscar.png" width="594" alt="Buscar origen y destino"><br><em>Buscar origen y destino</em></p>

<a id="s5c"></a>

### Enlaces en base64

<p>Algunos canales publican los enlaces en base64, un bloque de letras y números que no se puede pulsar. Con <b>Mostrar legibles los enlaces escritos en base64</b>, en la copia aparece el enlace normal:</p>

<table><tr><th>En el origen</th><th>En la copia</th></tr><tr><td><code>aHR0cHM6Ly9leGFtcGxlLm9yZy9hcmNoaXZv</code></td><td><code>https://example.org/archivo</code></td></tr></table>

<p>Funciona con enlaces <code>http</code> y <code>https</code> de cualquier sitio, también si hay varios en el mismo bloque. El resto del texto no se toca. No reconoce bloques cortados en varias líneas.</p>

### Editar una regla

<p>Con <b>Editar</b> cambias qué se descarga, la fecha y las opciones; pulsa <b>Guardar cambios</b> al terminar. En las reglas nuevas, las opciones de base64 y de solo texto vienen activadas.</p>

<p align="center"><img src="manual-linux/editarregla.png" width="648" alt="Editar una regla"><br><em>Editar una regla</em></p>

<p>Al activar <b>Copiar también los mensajes de solo texto</b> en una regla que ya existía, el programa vuelve a leer el canal una vez y publica los mensajes que se había saltado, dentro de lo que abarque la regla. Salen al final del canal de destino, no junto a su foto. Los archivos ya copiados no se repiten.</p>

> [!NOTE]
> <p>Lo que ya está publicado en la copia no cambia: las opciones solo afectan a lo que se copie a partir de entonces.</p>

<a id="s5n"></a>

### Cambiar el nombre de un canal, un grupo o un tema

<p>Al final de <b>Editar</b> están los nombres del destino. Escribe otro y pulsa <b>Cambiar nombre</b>: se cambia en Telegram, para todos.</p>

<p align="center"><img src="manual-linux/nombre.png" width="594" alt="Cambiar el nombre del tema o del grupo"><br><em>Cambiar el nombre del tema o del grupo</em></p>

<table><tr><th>Qué quieres cambiar</th><th>Dónde está</th></tr><tr><td>El canal o grupo de una regla suelta</td><td>En <b>Editar</b>, en esa regla.</td></tr><tr><td>Un tema suelto</td><td>En <b>Editar</b>, en la regla que copia a ese tema. Si está en un grupo de reglas, abre antes su lista.</td></tr><tr><td>Un grupo copiado con todos sus temas</td><td>En <b>Editar todos los temas a la vez</b>.</td></tr></table>

<p><b>Las reglas siguen funcionando</b>, también si cambias el nombre en Telegram o si lo cambia el dueño del canal original: el programa los reconoce por su número, no por su nombre. Para ver aquí un nombre cambiado en Telegram, pulsa <b>Actualizar lista de canales</b>.</p>

> [!NOTE]
> <p>Para cambiar un canal o un grupo hace falta la cuenta que lo creó, o una administradora que pueda cambiar su información. Para un tema, la que lo creó o una que pueda gestionar los temas.</p>

<a id="s5j"></a>

### Copiar un grupo con todos sus temas

<p>En <b>Reglas</b>, activa <b>Copiar un grupo con todos sus temas</b>. El programa crea en el destino un tema por cada tema del original, con el mismo nombre, y añade una regla para cada uno: lo que se publique en «Fotos» va a «Fotos».</p>

<ol><li>Marca el grupo original. Solo salen los grupos con los temas activados.</li><li>En <b>Subir a</b>, deja <b>Crear un grupo espejo nuevo</b> o elige un grupo tuyo que ya tenga los temas activados.</li><li>Elige <b>Qué descargar</b> y las opciones, que valen para todos los temas, y pulsa <b>Copiar el grupo</b>.</li><li>Si la sincronización está detenida, ve a <b>Estado</b> y pulsa <b>Iniciar</b>.</li></ol>

<p align="center"><img src="manual-linux/grupoform.png" width="540" alt="Copiar un grupo entero"><br><em>Copiar un grupo entero</em></p>

<p><b>El grupo espejo</b> es un grupo privado de Telegram que se llama como el original, con «(espejo)» detrás; puedes cambiarle el nombre en Telegram. Lo crea una de tus cuentas que suben, Premium si la hay. Las demás cuentas con la sesión iniciada en el programa entran solas y quedan como administradoras. Nadie más puede verlo si no lo invitas.</p>

<p><b>Si eliges un grupo tuyo</b>, la cuenta que sube necesita permiso para crear temas. Si ya hay un tema que se llama igual, se usa ese en vez de crear otro.</p>

<p align="center"><img src="manual-linux/grupo.png" width="594" alt="El grupo, con una regla por tema"><br><em>El grupo, con una regla por tema</em></p>

<ul><li><b>Temas nuevos:</b> con la sincronización en marcha se buscan cada media hora y se añaden solos. Para hacerlo en el momento, pulsa <b>Buscar temas nuevos</b>.</li><li><b>Cuentas nuevas:</b> si más adelante añades otra cuenta al programa, también entra en el grupo espejo como administradora.</li><li><b>Un tema que no quieres:</b> abre la lista de temas y pulsa <b>Quitar</b>. No se vuelve a añadir.</li><li><b>Cambiar las opciones:</b> con <b>Editar todos los temas a la vez</b>, o en un solo tema con su <b>Editar</b>.</li><li><b>Quitar todo</b> deja de copiar el grupo. En Telegram no se borra nada.</li></ul>

> [!NOTE]
> <p>Lo que ya se hubiera copiado de ese grupo con otra regla no se repite. Si un tema ya tenía su propia regla, se queda como está. Con muchos temas, Telegram puede ir despacio al crearlos; si se corta, sigue por donde iba.</p>

<a id="s5k"></a>

### Agrupar reglas sueltas

<p>Si ya tenías varias reglas sueltas, por ejemplo de los temas de un mismo grupo, puedes juntarlas en una sola línea. Solo cambia cómo se ven: cada una sigue copiando del mismo sitio y al mismo sitio que antes.</p>

<ol><li>En <b>Reglas</b>, pulsa <b>Agrupar reglas</b>. Sale cuando hay al menos dos reglas sueltas.</li><li>Marca las que quieras juntar. Si varias son del mismo grupo, hay un botón que las marca todas.</li><li>Pulsa <b>Agrupar</b>.</li></ol>

<p align="center"><img src="manual-linux/agrupadas.png" width="594" alt="Tres reglas agrupadas"><br><em>Tres reglas agrupadas</em></p>

<ul><li><b>Añadir otra regla:</b> pulsa de nuevo <b>Agrupar reglas</b>, márcala y elige el grupo en <b>Meterlas en</b>.</li><li><b>Cambiar las opciones:</b> usa <b>Editar todas las reglas a la vez</b>, o abre la lista y edita solo una.</li><li><b>Deshacer el grupo:</b> <b>Desagrupar</b> deja las reglas sueltas otra vez. <b>Quitar todo</b>, en cambio, borra las reglas; lo ya copiado no se borra.</li></ul>

> [!NOTE]
> <p>En un grupo hecho así no se crean temas ni se buscan temas nuevos. Para eso está <b>Copiar un grupo con todos sus temas</b>.</p>

<a id="s5v"></a>

### Exportar e importar reglas

<p>Al final de <b>Reglas</b> puedes guardar tus reglas en un archivo, para pasarlas a otro equipo o tener una copia.</p>

<p align="center"><img src="manual-linux/portable.png" width="594" alt="Exportar e importar"><br><em>Exportar e importar</em></p>

<ol><li>En el equipo que tiene las reglas, pulsa <b>Exportar reglas</b>. Elige dónde guardar el archivo <code>reglas-wingram-…json</code>.</li><li>En el otro equipo, añade tus cuentas, inicia sesión y pulsa <b>Leer mis canales</b>.</li><li>En <b>Importar reglas</b>, elige el archivo y pulsa <b>Importar</b>.</li></ol>

<ul><li><b>Entran todas en tiempo real:</b> copian solo lo que se publique desde ese momento, aunque en el otro equipo copiaran todo el canal. Lo puedes cambiar en <b>Editar</b>.</li><li><b>Se conservan</b> el destino, las opciones, los grupos de reglas y los grupos copiados con todos sus temas.</li><li><b>Lo que ya tenías no cambia:</b> si hay una regla con el mismo origen, se queda como está.</li><li><b>Si tus cuentas no están en algún canal</b>, el programa dice en cuáles.</li></ul>

<p>Para que el otro equipo tampoco repita lo ya copiado, pasa también el <a href="#s6r">Registro</a>.</p>

> [!NOTE]
> <p>El archivo lleva los nombres y los números de tus canales, pero no tus cuentas, tus sesiones ni tu contraseña. Las carpetas de <b>Solo subir</b> no se incluyen. No dejes las mismas reglas en marcha en dos equipos a la vez: cada uno copiaría lo mismo y saldría repetido.</p>

<a id="s5d"></a>

### Solo descargar

<p>Se pueden marcar varios orígenes a la vez. Guarda los archivos en <code>Descargas/nombre del conjunto</code> y no sube nada. Vigila el espacio del disco.</p>

<p align="center"><img src="manual-linux/descargar.png" width="504" alt="Solo descargar"><br><em>Solo descargar</em></p>

### Guardar los textos

<p>Con <b>Guardar el texto de las publicaciones en archivos .txt</b>, cada texto se guarda en su propio archivo:</p>

<table><tr><th>Publicación</th><th>Dónde queda su texto</th></tr><tr><td>Solo texto</td><td><code>Descargas/Textos/nombre del canal</code>, con la fecha y el principio del mensaje como nombre</td></tr><tr><td>Archivo o foto con texto</td><td>Junto al archivo, con el mismo nombre acabado en <code>.txt</code></td></tr></table>

<ul><li>Si un enlace está escondido detrás de una palabra, la dirección se escribe a continuación, entre paréntesis.</li><li>En las descargas nuevas viene activado. En las que ya tenías, actívalo con <b>Editar</b>: se guardan también los textos anteriores, sin volver a bajar los archivos.</li><li>No se guarda el texto de los vídeos ni de los audios, que el programa no descarga.</li></ul>

<a id="s5e"></a>

### Solo subir: una carpeta del ordenador a un canal

<ol><li>Entra en la carpeta que quieres subir.</li><li>Busca y elige el canal de destino.</li><li>Activa las opciones que quieras y pulsa <b>Añadir carpeta</b>.</li></ol>

<ul><li><b>Crear un tema por cada subcarpeta</b>: cada una se publica en su propio tema del grupo. Se explica más adelante.</li><li><b>Imágenes como foto</b>: se ven en grande, pero Telegram las comprime. Vale para JPG y PNG de hasta 10 MB; el resto va como archivo.</li><li><b>Poner descripción</b>: publica cada subcarpeta con su título y tu texto. Se explica más adelante.</li><li><b>Borrar del disco</b>: borra cada archivo tras subirlo. No pasa por la papelera ni tiene vuelta atrás.</li></ul>

<p>Lo ya subido no se repite. Lo que copies después se sube en la siguiente revisión, cuando lleve al menos un minuto sin cambios.</p>

<p align="center"><img src="manual-linux/subir.png" width="648" alt="Solo subir"><br><em>Solo subir</em></p>

<a id="s5t"></a>

### Un tema por cada subcarpeta

<p>Sirve para tener un grupo ordenado: la subcarpeta <code>Fotos del verano</code> se publica en el tema <b>FOTOS DEL VERANO</b>. Elige como destino un grupo con los temas activados y marca <b>Crear un tema por cada subcarpeta, con su nombre en mayúsculas</b>.</p>

<table><tr><th>Caso</th><th>Qué pasa</th></tr>
<tr><td>La casilla está apagada</td><td>El destino no es un grupo con temas, o has elegido uno de sus temas. Elige el grupo entero. Si acabas de activar los temas en Telegram, pulsa <b>Actualizar lista de canales</b>.</td></tr>
<tr><td>Ya hay un tema con ese nombre</td><td>Se usa ese, sin repetirlo. No importan las mayúsculas.</td></tr>
<tr><td>Cambias el nombre del tema en Telegram</td><td>Se sigue usando el mismo tema.</td></tr>
<tr><td>Borras el tema en Telegram</td><td>Se crea otra vez cuando haya algo nuevo que subir.</td></tr>
<tr><td>Subcarpetas dentro de otra</td><td>Van al tema de la subcarpeta principal.</td></tr>
<tr><td>Archivos sueltos en la carpeta</td><td>Van a <b>General</b>.</td></tr>
<tr><td>Subcarpetas vacías o ya subidas</td><td>No se crea su tema: se crea al subir el primer archivo.</td></tr></table>

> [!NOTE]
> <p>La cuenta que sube necesita <b>permiso para crear temas</b> en el grupo. Si no lo tiene, no se sube nada fuera de su sitio: el motivo sale en <b>Estado</b> y se reintenta en la siguiente revisión.</p>

<p>Se puede combinar con la descripción: en cada tema sale primero la imagen con el título y tu texto, y después los archivos.</p>

<a id="s5f"></a>

### Descripción para cada subcarpeta

<p>Sirve para publicar, por ejemplo, un álbum por subcarpeta. Elige la carpeta que las contiene, activa <b>Poner descripción a la imagen de cada subcarpeta</b> y escribe el texto. Con cada subcarpeta, en orden, el programa:</p>

<ol><li>Publica su imagen, con el <b>nombre de la subcarpeta en mayúsculas y negrita</b>, y tu texto debajo.</li><li>Sube el resto de sus archivos.</li><li>Si está activada la opción de borrar, borra la subcarpeta y pasa a la siguiente.</li></ol>

<p align="center"><img src="manual-linux/descripcion.png" width="342" alt="Escribir la descripción"><br><em>Escribir la descripción</em></p>

> [!NOTE]
> <p>Al marcar la descripción, <b>la opción de borrar se activa sola</b>. Desactívala si quieres conservar los archivos: el borrado no pasa por la papelera. Una subcarpeta solo se borra cuando se ha subido entera; si algo falla, se reintenta en otra revisión.</p>

<table><tr><th>Caso</th><th>Qué pasa</th></tr><tr><td>Hay varias imágenes</td><td>La descripción va en la primera que esté directamente en la subcarpeta.</td></tr><tr><td>No hay ninguna imagen</td><td>La descripción va en el primer archivo.</td></tr><tr><td>Archivos sueltos fuera de las subcarpetas</td><td>Se suben al final, sin descripción.</td></tr><tr><td>El texto es muy largo</td><td>Junto a la imagen caben 1024 caracteres (4096 con Premium). El resto va en un mensaje detrás.</td></tr><tr><td>Archivos ocultos o vacíos</td><td>No se suben ni se borran, y la subcarpeta se queda.</td></tr></table>

<p>Para poner un <b>enlace</b>, escribe el texto y detrás la dirección entre paréntesis, en la misma línea: <code>Más información (https://…)</code>. En el canal solo se ve «Más información», que abre la página.</p>

<p>El texto es <b>el mismo para todas las subcarpetas</b>. Para cambiarlo, pulsa <b>Editar</b> en la carpeta.</p>

<a id="s5g"></a>

### Emojis de Telegram

<p>En la descripción se pueden poner emojis de los paquetes de Telegram. El programa trae cuatro, que hay que leer una vez:</p>

<ol><li>En <b>Solo subir</b>, baja hasta <b>Emojis de Telegram</b>, ábrelo con el botón <b>+</b> si está plegado y pulsa <b>Leer emojis</b>. La primera vez puede tardar unos minutos. Hazlo antes de escribir la descripción.</li><li>Cuando termine, elige la carpeta y activa la opción de la descripción.</li><li>Debajo del texto, abre un paquete y pulsa un emoji: se pone donde tengas el cursor.</li></ol>

<p>Si <b>pegas</b> un texto que ya lleva emojis, los que estén en algún paquete se cambian solos por los del paquete. Cuando varios sustituyen al mismo emoji se pone el primero: <b>haz clic en él</b>, dentro del texto, para elegir otro o dejar el emoji normal.</p>

<p>Para añadir otro paquete, pega su enlace (<code>https://t.me/addemoji/…</code>) y pulsa <b>Añadir</b>. Valen varios enlaces a la vez. <b>Quitar</b> lo saca de la lista.</p>

<p align="center"><img src="manual-linux/emojis.png" width="450" alt="Paquetes de emojis"><br><em>Paquetes de emojis</em></p>

> [!NOTE]
> <p>Telegram solo deja enviar estos emojis a las <b>cuentas Premium</b>. Si ninguna cuenta de subida lo es, el editor avisa y enseña los emojis normales, que son los que saldrán. Los del paquete quedan guardados y se usan cuando haya una cuenta Premium. En el programa los animados se ven como imagen fija.</p>

<a id="s5i"></a>

### Editar una carpeta, dejarla vigilada o quitarla

<p>Cada carpeta de <b>Solo subir</b> es una regla que se queda en la lista. Mientras esté ahí y la sincronización esté en marcha, el programa la revisa cada pocos minutos y sube lo nuevo.</p>

<p><b>Cuando termina de subir todo lo que había</b>, sale una <b>ventana en el centro</b> de la página, estés en la pantalla que estés, que pregunta qué hacer con la regla:</p>

<p align="center"><img src="manual-linux/pregunta.png" width="666" alt="La pregunta al terminar"><br><em>La pregunta al terminar</em></p>

<table><tr><th>Botón</th><th>Qué pasa</th></tr>
<tr><td>Dejarla y subir lo nuevo</td><td>La carpeta sigue vigilada: pega dentro una subcarpeta y se subirá sola, con la misma descripción y las mismas opciones. Queda marcada como <b>Sube lo nuevo solo</b> y no se vuelve a preguntar.</td></tr>
<tr><td>Quitar la regla</td><td>Deja de vigilarse. No se borra nada del disco ni del canal.</td></tr>
<tr><td>Decidir más tarde</td><td>Sigue vigilada, igual que si la dejas. La pregunta queda en <b>Estado</b> y en <b>Solo subir</b>, y la ventana vuelve a salir la próxima vez que abras WinGram.</td></tr></table>

> [!NOTE]
> <p>Si la regla borra al subir, <b>también se borrará del disco lo que pegues más adelante</b>, cuando se haya subido entero. Pega copias o desactiva esa opción en <b>Editar</b>.</p>

<p><b>Editar</b>, en la lista de Solo subir, cambia el texto y los emojis de la descripción, si se crea un tema por subcarpeta, si las imágenes van como foto y si se borra del disco. Pulsa <b>Guardar cambios</b> al terminar.</p>

<p align="center"><img src="manual-linux/editarcarpeta.png" width="468" alt="Editar una carpeta"><br><em>Editar una carpeta</em></p>

<ul><li>Se puede editar o quitar <b>en cualquier momento</b>, también mientras sube. Termina el archivo que está subiendo y sigue con las opciones nuevas, o se detiene si la has quitado.</li>
<li>Los cambios valen para lo que se suba desde entonces. Lo ya publicado no cambia.</li>
<li>Si activas los temas después, lo que ya estaba subido se queda donde está; solo lo nuevo va a su tema.</li><li>Si activas o quitas la descripción, lo que quede en las subcarpetas se sube otra vez.</li>
<li>Para cambiar la carpeta o el canal de destino, quita la regla y añade otra.</li></ul>

<a id="s5h"></a>

### Archivos grandes

<p>Telegram limita el tamaño de cada archivo según la cuenta que lo sube. Lo que pasa del máximo se sube partido en trozos de 2000 MB o menos (<code>.001</code>, <code>.002</code>…). Vale para Reglas y para Solo subir.</p>

<table><tr><th>Cuentas de subida en el destino</th><th>Se sube entero hasta</th></tr><tr><td>Ninguna Premium</td><td>2000 MB</td></tr><tr><td>Al menos una Premium</td><td>4000 MB</td></tr></table>

<p>Para unir los trozos, descárgalos todos en la misma carpeta y abre el <code>.001</code> con <b>PeaZip</b> (en Windows, con 7-Zip). En el Terminal también vale <code>cat archivo.zip.0* &gt; archivo.zip</code>. Si la subida se corta, continúa por el trozo que faltaba.</p>

<a id="s6"></a>

## 6. Consultar

### Nombres e ID

<p>Lista los canales, grupos y temas de cada cuenta con su identificador.</p>

<p align="center"><img src="manual-linux/idsc.png" width="540" alt="Nombres e ID"><br><em>Nombres e ID</em></p>

<a id="s6r"></a>

### Registro

<p>Muestra cuánto se ha leído y subido de cada canal. Sirve para no volver a leer los canales ni repetir lo ya subido.</p>

<ul><li><b>Exportar registro</b> guarda los dos archivos, <code>processed_messages.db</code> y <code>cache_mensajes.db</code>, en un zip.</li><li><b>Cargar un registro exportado</b> lee ese zip y añade los dos a la vez. Se suman a lo que ya hay, sin borrar nada.</li><li><b>Cargar los archivos sueltos</b> sirve si los tienes sin comprimir, por ejemplo de otra instalación.</li></ul>

<p>Para <b>eliminar</b> lo registrado, marca los canales en la lista, elige qué eliminar y pulsa <b>Eliminar seleccionados</b>:</p>

<table><tr><th>Qué eliminar</th><th>Qué pasa después</th></tr><tr><td>Solo lo leído</td><td>El canal se vuelve a leer entero. Lo ya copiado no se repite. Sirve si falta algo que sí está en el canal.</td></tr><tr><td>Lo leído y lo copiado</td><td>Se empieza de cero. Si el canal tiene una regla, <b>lo que ya copiaste se vuelve a publicar</b> en el destino, y lo de «Solo descargar» se vuelve a bajar.</td></tr></table>

<p>No se borra nada de Telegram ni del disco. No se puede deshacer, así que exporta antes el registro si tienes dudas: al cargarlo vuelve todo menos lo de «Solo descargar».</p>

<p>Si otro canal con regla tiene un archivo que se llama igual que uno de los eliminados, también puede copiarse: hasta ahora se saltaba por el nombre.</p>

<p>Para exportar, cargar o eliminar, detén antes la tarea en <b>Estado</b>.</p>

> [!NOTE]
> <p>El zip lleva los nombres de los archivos y los textos de los mensajes leídos, y las rutas de las carpetas de «Solo subir», pero no tus cuentas. Lo de «Solo descargar» no se da por hecho en el otro equipo, porque allí no están esos archivos. Lo de «Solo subir» solo se reconoce si la carpeta está en la misma ruta.</p>

<p align="center"><img src="manual-linux/registro.png" width="450" alt="Registro"><br><em>Registro</em></p>

### Log

<p>Historial de lo que hace el programa, con lo más reciente arriba. Se puede descargar o borrar.</p>

<p align="center"><img src="manual-linux/logc.png" width="540" alt="Log"><br><em>Log</em></p>

<a id="s7"></a>

## 7. Estado y la cola

<p>En <b>Estado</b> se pulsa <b>Iniciar</b> para sincronizar y <b>Detener</b> para parar. <b>Comprobar pendientes</b> cuenta lo que falta sin descargar ni subir. Mientras sincroniza, el ordenador no se suspende por estar sin usar (cerrar la tapa de un portátil sí lo suspende), y si cierras el programa continúa al volver a abrirlo.</p>

<p>Con la sincronización detenida el cielo es de noche; en marcha es de día, y el avión avanza con el total de lo que se está copiando. Debajo está la velocidad total, con una gráfica de los últimos tres minutos mientras tengas abierta la pantalla. Las subidas van en verde y las bajadas en azul. En <b>Rutas</b> se ve cada regla, con su origen y su destino, y lo último que ha hecho.</p>

<p align="center"><img src="manual-linux/estado.png" width="558" alt="Estado con una sincronización en marcha"><br><em>Estado con una sincronización en marcha</em></p>

### La cola: añadir reglas con el programa trabajando

<p>Las reglas se procesan una detrás de otra. Puedes añadir reglas y carpetas en cualquier momento, sin detener nada:</p>

<ol><li>La regla nueva aparece marcada como <b>En cola</b>.</li><li>El programa termina la que está haciendo y las que ya tenía pendientes en esa pasada.</li><li>Al acabar, empieza solo con las que estaban en cola. No hay que pulsar nada.</li></ol>

> [!NOTE]
> <p>Ejemplo: mientras copia el canal A añades el canal B. B espera <b>En cola</b> y empieza cuando A termina. Las reglas se pueden quitar <b>en cualquier momento</b>, sin detener lo demás. Si aún no le ha tocado el turno, no se copia nada de ella; si se está copiando, termina lo que tenga en curso y lo deja.</p>

<a id="s8"></a>

## 8. Dónde se guardan los datos

<p>Todo queda en tu ordenador, normalmente en <code>.local/share/wingram</code>, dentro de tu carpeta personal. Está oculta: para verla, abre tu carpeta personal en el administrador de archivos y pulsa <b>Ctrl+H</b>. La carpeta exacta se ve en <b>Configuración</b>, donde también se puede cambiar. El programa no contiene datos.</p>

<table><tr><th>Archivo</th><th>Contenido</th></tr><tr><td><code>password</code></td><td>Contraseña de la página, cifrada: no se puede leer.</td></tr><tr><td><code>accounts.json</code></td><td>Nombre, teléfono, api_id y api_hash de cada cuenta, sin cifrar.</td></tr><tr><td><code>session-N.json</code></td><td>Sesión iniciada de cada cuenta. <b>Quien la tenga puede usar tu Telegram.</b></td></tr><tr><td><code>settings.json</code></td><td>Carpeta elegida y reglas.</td></tr><tr><td><code>chats.json</code></td><td>Lista de canales y grupos leídos.</td></tr><tr><td><code>emojis.json</code></td><td>Paquetes de emojis leídos.</td></tr><tr><td><code>avatars.json</code></td><td>Imágenes de los canales, grupos y temas.</td></tr><tr><td><code>*.db</code></td><td>Registro de lo leído, descargado y subido.</td></tr><tr><td><code>panel.log</code></td><td>El Log.</td></tr></table>

> [!NOTE]
> <p><b>Nunca envíes esta carpeta a nadie.</b> Para pasar el programa basta con el archivo <code>WinGram-Linux.AppImage</code>.</p>

<p>Para empezar de cero: cierra el programa y borra la carpeta. Se pierden cuentas, reglas y el registro de lo subido; los archivos descargados no se tocan. Cierra además la sesión desde Telegram: <b>Ajustes, Dispositivos</b>.</p>

<a id="s9"></a>

## 9. Problemas frecuentes

<table><tr><th>Qué ves</th><th>Qué significa</th></tr><tr><td>FLOOD_WAIT (26)</td><td>Telegram pide esperar esos segundos. El programa sigue solo. Si sale mucho al leer un canal largo, añade otra cuenta de descarga que esté en él: se reparten la lectura.</td></tr><tr><td>-503: Timeout</td><td>Fallo del servidor de Telegram. Se reintenta solo.</td></tr><tr><td>«hay una tarea en marcha»</td><td>Ese cambio pide pulsar antes <b>Detener</b> en Estado.</td></tr><tr><td>He olvidado la contraseña</td><td>Cierra el programa, borra el archivo <code>password</code> y ábrelo: pedirá una nueva.</td></tr><tr><td>Un canal no sale en la lista, o sale repetido</td><td>La cuenta tiene que estar dentro. Pulsa <b>Actualizar lista de canales</b>.</td></tr><tr><td>Solo se copian las imágenes, no los textos</td><td>En <b>Editar</b>, activa <b>Copiar también los mensajes de solo texto</b>.</td></tr><tr><td>Los enlaces siguen en base64</td><td>En <b>Editar</b>, activa <b>Mostrar legibles los enlaces escritos en base64</b>. Vale para lo que se copie desde entonces.</td></tr><tr><td>Una carpeta recién copiada no se sube</td><td>Espera a que lleve un minuto sin cambios. Se sube en la siguiente revisión, cada pocos minutos.</td></tr><tr><td>«sin subir por estar vacíos (0 bytes)»</td><td>Telegram no admite archivos vacíos. El Log dice cuáles son. No se borran del disco.</td></tr><tr><td>En el canal salen emojis normales y no los del paquete</td><td>La cuenta que sube no es Premium.</td></tr><tr><td>Un archivo aparece en trozos .001, .002…</td><td>Pasaba del máximo de Telegram. Ver <b>Archivos grandes</b>, en el apartado 5.</td></tr><tr><td>He cerrado la ventana y no sé volver</td><td>WinGram sigue trabajando. Ábrelo otra vez desde el menú de aplicaciones y sale la misma ventana.</td></tr><tr><td>Hago doble clic y no pasa nada, o se abre como si fuera un documento</td><td>Falta el permiso para ejecutarlo. Ver <b>La primera vez</b>, en el apartado 2.</td></tr><tr><td>En el Terminal sale un error de «FUSE»</td><td>Instala el paquete <code>fuse3</code>. Si no puedes, ábrelo con <code>APPIMAGE_EXTRACT_AND_RUN=1 ./WinGram-Linux.AppImage</code></td></tr><tr><td>La ventana sale en blanco</td><td>Clic derecho en WinGram en el menú de aplicaciones y <b>Abrir en el navegador</b>, o abre <code>http://127.0.0.1:8745</code>.</td></tr><tr><td>Un disco no sale en la lista de carpetas</td><td>Ábrelo antes en el administrador de archivos, para que se monte, y vuelve a entrar en Configuración.</td></tr><tr><td>«Ese disco está en modo de solo lectura»</td><td>Suele pasar con un disco de Windows que no se apagó del todo. Arranca Windows, apágalo con <b>Apagar</b> mientras pulsas Mayús, y vuelve a probar.</td></tr><tr><td>«Tu usuario no tiene permiso en esa carpeta»</td><td>Elige otra carpeta, o cambia los permisos en sus <b>Propiedades</b>.</td></tr><tr><td>He cambiado el programa y sigue igual</td><td>La versión anterior sigue abierta. Pulsa <b>Cerrar programa</b> y vuelve a abrirlo.</td></tr></table>
