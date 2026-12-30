# EditOne

**Un editor de texto gratuito para Windows, macOS y Linux, ligero y rápido, con edición de archivos en servidores remotos e IA.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · Español · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md)

> Este documento es una traducción. Si hay alguna diferencia, prevalece la [versión en coreano](README.ko.md).

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2012%2B%20%7C%20Linux%20x64-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/editone?lang=es)

![Captura de pantalla de EditOne](images/editone-en.png)

## Descripción general

EditOne es un editor de texto ligero que se abre al instante. Mantén abiertos en pestañas código fuente, archivos de configuración, registros y notas, y usa en una sola ventana funciones de edición como resaltado de sintaxis, plegado de código, varios cursores, selección en columna, vista dividida y comparación, junto con herramientas como buscar en carpeta, macros, fragmentos de código y conversión de codificación.

Explora las carpetas de tu PC en el panel izquierdo y abre archivos desde ahí, o ábrelos directamente desde el menú contextual del Explorador o mediante las asociaciones de archivos.

Además, abre archivos de servidores SSH, SFTP, FTP y FTPS como si fueran archivos de tu PC y los guarda directamente con Ctrl+S, y puedes conversar con un agente de IA y encargarle que modifique tus archivos.

## Funciones

- **Resaltado de sintaxis** — C/C++, C#, Java, JavaScript, TypeScript, Go, Rust, Python, PHP, HTML, XML, CSS, JSON, SQL, Shell, Batch, PowerShell, Markdown, INI, TOML, YAML, Makefile, Diff, Lua, Perl, Ruby, Pascal, Visual Basic. Se elige automáticamente según la extensión.
- **Ayudas de edición** — plegado de código, guías de sangría, resaltado de la misma palabra, sangría automática, activar y desactivar comentarios.
- **Varios cursores y selección en columna** — Ctrl+clic para escribir en varios sitios a la vez, y Alt+arrastrar para seleccionar un rectángulo.
- **Vista dividida** — divide en izquierda/derecha o arriba/abajo para ver dos archivos a la vez.
- **Comparar** — compara lo que estás editando, en paralelo, con el archivo guardado.
- **Buscar/reemplazar en carpeta** — expresiones regulares, tipos de archivo, subcarpetas, respetar `.gitignore`.
- **Herramientas de líneas · Convertir** — ordenar, quitar líneas duplicadas, mayúsculas y minúsculas, camelCase · snake_case, escape de Base64, URL, HTML y JSON, tiempo Unix, hashes MD5 · SHA.
- **Macros · Historial del portapapeles · Fragmentos de código** — graba pulsaciones de teclas y repítelas, elige y pega algo que copiaste antes, e inserta textos frecuentes con una abreviatura.
- **Vista previa de Markdown · Dar formato al documento · Comprobar sintaxis** — formato de JSON · XML, comprobación de sintaxis de JSON · XML · PHP · JavaScript · CSS · HTML · Python.
- **Codificaciones** — 21 codificaciones, entre ellas UTF-8, UTF-16, CP949, Shift_JIS, GB18030 y Big5. También permite convertir de una vez todos los archivos de una carpeta.
- **Recuperación de lo no guardado** — las pestañas que cerraste sin guardar vuelven tal cual la próxima vez que inicias EditOne.
- **Edición en servidores remotos** — abre y guarda directamente archivos en servidores SSH, SFTP, FTP y FTPS. Antes de guardar comprueba si el archivo cambió en el servidor, y cada vez que guardas hace una copia de seguridad del contenido anterior.
- **Agentes de IA** — encarga cambios en tus archivos conversando, sigue su trabajo, revisa lo que se cambió y deshazlo todo de una vez.
- **9 temas, 22 idiomas** — Claro · Oscuro y además Lavanda · Menta · Sepia · Rosa · Medianoche · Bosque.

## Descarga / Instalación

| Paquete | Enlace |
|---|---|
| Instalador para Windows | [Descargar](https://down.kilho.net/editone?lang=es) |
| Portátil para Windows (ZIP) | [Descargar](https://down.kilho.net/editone?lang=es&nosetup) |
| macOS (dmg) | [Descargar](https://down.kilho.net/editone?lang=es&mac) |
| Linux (AppImage, x86_64) | [Descargar](https://down.kilho.net/editone?lang=es&linux) |

Para la versión portátil, descomprime el ZIP donde quieras y ejecuta `EditOne.exe`. La configuración y la lista de servidores se guardan junto al ejecutable, así que viajan contigo en una memoria USB. El menú contextual del Explorador y las asociaciones de archivos se usan en la versión instalada.

En macOS, abre el dmg y arrastra EditOne a la carpeta Aplicaciones. Las pantallas y los menús de este documento se basan en la versión para Windows.

En Linux, da permiso de ejecución al AppImage descargado y ábrelo. No hay nada que instalar.

## Uso

### Primeros pasos

1. Inicia EditOne.
2. Arrastra un archivo a la ventana, usa **Archivo > Abrir** (Ctrl+O) o haz doble clic en un archivo de una carpeta en el panel izquierdo. Para empezar algo nuevo, pulsa Ctrl+N o pega el texto copiado directamente en la pantalla vacía.
3. Edita y pulsa **Guardar** (Ctrl+S).

### La ventana

| Zona | Qué hace |
|---|---|
| **Menú** | Archivo · Edición · Buscar · Ver · Documento · Herramientas. Está dentro de la barra de título |
| **Panel izquierdo** | Elige una unidad, carpeta o servidor en el cuadro combinado superior y abre archivos desde el árbol de carpetas y la lista de archivos. El cuadro combinado inferior filtra por tipo de archivo |
| **Pestañas** | Una por cada archivo abierto. Arrastra para cambiar el orden, haz clic con el botón central para cerrar y clic derecho para cerrar las demás pestañas y más |
| **Editor** | Números de línea · margen de plegado · texto |
| **IA** | Pulsa el icono de un agente arriba a la derecha para abrir una pestaña de chat |
| **Barra de estado** | Ruta · línea y columna · sintaxis · codificación · finales de línea. Haz clic en la línea/columna para ir a una línea |

El panel izquierdo se muestra u oculta con **Ver > Explorador** (Ctrl+Shift+E), y arrastrando sus bordes puedes cambiar su ancho y la altura del árbol. Con el ratón sobre el cuadro combinado de arriba, gira la rueda para pasar por las unidades, carpetas y servidores.

### Cómo…

**Editar directamente desde el Explorador**
En la versión instalada, al hacer clic derecho en un archivo aparece **Editar con EditOne**, y en una carpeta, **Abrir en EditOne**. Si abres una carpeta, el panel izquierdo la muestra. Si no ves estas entradas, activa **Usar menú contextual** en **Configuración > General**. En Windows 11 aparecen en el menú principal.

**Abrir los archivos de texto en EditOne con doble clic**
Marca las extensiones en **Configuración > Asociaciones** (txt · log · md · ini · json · xml · yaml · html · css · php · py · c · cpp · java · go · rs · sh y más). Si otro programa ya usa una extensión, se muestra **[No aplicado]**; haz clic para abrir el selector de aplicaciones predeterminadas de Windows y cambiar a EditOne.

**Cambiar varios sitios a la vez**
- Con **Ctrl+clic** colocas varios cursores, y lo que escribas entra en todos ellos.
- Selecciona una palabra y cada vez que pulses **Ctrl+Shift+D** se selecciona una coincidencia más; **Alt+F3** selecciona todas las coincidencias del documento.
- Con **Alt+arrastrar**, o activando **Edición > Modo de selección en columna** (Alt+C) y arrastrando, seleccionas un rectángulo. Sirve para eliminar o copiar una sola columna de un texto alineado como una tabla.

**Mover, duplicar y ordenar líneas**
**Alt+flecha arriba/abajo** mueve líneas, **Ctrl+D** duplica y **Ctrl+Shift+L** elimina la línea. **Edición > Herramientas de líneas** incluye Ordenar líneas · Ordenar líneas de forma descendente · Quitar líneas duplicadas · Quitar espacios finales · Añadir prefijo/sufijo a las líneas. Es útil para poner comillas o comas en cada línea al crear una lista.

**Convertir texto · codificar · hash**
Selecciona texto y elige en **Edición > Convertir**: MAYÚSCULAS (Ctrl+Shift+U) · minúsculas (Ctrl+U) · camelCase · snake_case · kebab-case, escape y quitar escape de Base64 · URL · HTML · Unicode · JSON, conversión entre tiempo Unix y fecha, hashes MD5 · SHA-1 · SHA-256 · SHA-512.

**Buscar y reemplazar en todo un proyecto**
En **Buscar > Buscar/reemplazar en carpeta** (Ctrl+Shift+F), escribe el texto, la carpeta y los tipos de archivo (como `*.php;*.js`). Puedes elegir Coincidir mayúsculas y minúsculas · Palabra completa · Expresión regular · Incluir subcarpetas · Respetar .gitignore. Haz clic en una línea de resultados para ir a ese punto. **[Reemplazar todo]** muestra primero cuántos cambios se harán y pregunta. Los archivos abiertos en pestañas se cambian dentro de la pestaña y no se guardan, así que puedes revisarlos antes de guardar. También puedes empezar directamente haciendo clic derecho en una carpeta del panel izquierdo > **Buscar en esta carpeta**.

**Buscar en todas las pestañas abiertas**
Activa **[Todas las pestañas]** en la barra de búsqueda (Ctrl+F) para buscar y reemplazar en todas las pestañas abiertas.

**Ver dos archivos en paralelo**
**Ver > Dividir izquierda/derecha** (Ctrl+\\) o **Dividir arriba/abajo**. Cada panel tiene su propia fila de pestañas, y **F6** pasa al otro panel. **Mover pestaña al otro panel** envía la pestaña actual al otro lado.

**Ver qué has cambiado**
**Herramientas > Comparar con archivo guardado** muestra en paralelo el contenido actual y el archivo guardado, con las líneas distintas marcadas. **F8 / Shift+F8** van a la diferencia siguiente / anterior.

**Plegar código largo**
Al pasar el ratón por el margen de plegado, a la derecha de los números de línea, aparecen las marcas de plegado. Haz clic en una para plegar ese bloque; **Ctrl+Shift+[** pliega todo y **Ctrl+Shift+]** lo despliega todo. **Ctrl+/** activa o desactiva el comentario en las líneas seleccionadas.

**Repetir la misma tarea muchas veces**
Pulsa **Herramientas > Macro > Grabar macro** (Ctrl+Shift+R), haz la tarea una vez con el teclado y vuelve a pulsarlo para terminar la grabación. **Ejecutar macro** (Ctrl+Shift+P) la repite, y **Ejecutar macro varias veces** la ejecuta de una vez el número de veces que indiques.

**Volver a pegar algo que copiaste antes**
**Edición > Pegar desde el historial del portapapeles** (Ctrl+Alt+V) muestra la lista de lo que copiaste recientemente. Elige con el número o con un clic para pegarlo.

**Insertar textos frecuentes rápidamente (fragmentos de código)**
En **Herramientas > Editar fragmentos de código**, escribe una abreviatura y el texto que debe insertar. En el editor, escribe la abreviatura y pulsa **Tab**, o elige de la lista con **Ctrl+J**. Puedes tener fragmentos distintos para cada sintaxis.

**Escribir un README viendo el resultado**
En un archivo Markdown, activa **Ver > Vista previa de Markdown** (Ctrl+Shift+V) para ver al lado una vista previa que cambia a medida que escribes.

**Hacer legible un JSON de una sola línea**
**Herramientas > Dar formato al documento** (Alt+Shift+F) aplica sangría y ordena JSON · XML. **Herramientas > Comprobar sintaxis** busca errores de sintaxis en JSON · XML · PHP · JavaScript · CSS · HTML · Python e indica la línea y la columna.

**Cuando el texto se ve con caracteres extraños**
En **Documento > Reabrir con codificación**, elige CP949 · Shift_JIS · GB18030 · Big5 · Windows-1252 u otra para volver a leer el archivo con esa codificación. La codificación y los finales de línea (CRLF · LF) con los que se guarda se cambian en **Documento > Codificación al guardar** y **Finales de línea**. La barra de estado muestra los valores actuales.

**Convertir de una vez la codificación de los archivos de una carpeta**
En **Herramientas > Convertir codificación en carpeta**, elige la carpeta, los tipos de archivo, la codificación de destino y los finales de línea, y pulsa **[Vista previa]** para ver qué archivos se convertirán y cuáles ya coinciden. Lo más seguro es dejar activado **Conservar los originales como .bak** y pulsar **[Aplicar]**.

**Si cerraste una pestaña por error**
**Archivo > Volver a abrir pestaña cerrada** (Ctrl+Shift+T). Las pestañas que dejaste sin guardar al cerrar EditOne vuelven con su contenido la próxima vez que lo inicias. Si no quieres que se vuelvan a abrir las pestañas anteriores al iniciar, desactiva **Continuar la última sesión al iniciar** en **Configuración > General**.

**Abrir un archivo de registro muy grande**
Con archivos de más de 50 MB puedes elegir entre **Leer el principio** y **Leer todo**. Si lees solo el principio, se abre rápido y se muestra en una pestaña de solo lectura.

**Abrir otra ventana**
Si vuelves a ejecutar EditOne sin ningún archivo, se abre una ventana nueva. Los archivos abiertos desde el Explorador entran como pestaña en la ventana que ya está abierta.

**Editar directamente archivos de un servidor**
1. En **Archivo > Servidores**, pulsa **[Añadir]**, introduce el nombre, el protocolo (SSH · SFTP · FTP · FTPS), el host, el puerto, el usuario, la autenticación (contraseña · clave privada · interactivo por teclado) y la carpeta inicial, y pulsa **[Aceptar]**. Si dejas el nombre vacío, se usará el host como nombre; si dejas la contraseña vacía, se te pedirá al conectar. Si tienes muchos servidores, puedes organizarlos en grupos.
2. Elige ese servidor en el cuadro combinado superior del panel izquierdo; EditOne se conecta al momento y muestra el árbol de carpetas.
3. Haz doble clic en un archivo para abrirlo, edítalo y pulsa **Ctrl+S** para guardarlo directamente en el servidor. No hace falta descargarlo ni subirlo por separado.

Si conoces la ruta, introduce `servidor:ruta` (p. ej. `web:/var/www/index.php`) en **Archivo > Apertura rápida remota** (Ctrl+Shift+O) para abrirlo directamente.

**Cuando otra persona cambió el mismo archivo en el servidor**
Antes de guardar, EditOne comprueba si el archivo del servidor cambió después de abrirlo. Si cambió, puedes elegir entre **[Sobrescribir]** y **[Comparar con servidor]**, así nunca sobrescribes sin saberlo los cambios de otra persona. Si al volver de otra ventana el archivo del servidor ha cambiado, aparece **[Recargar]** en la barra de avisos.

**Guardar archivos del servidor con tranquilidad**
Cada vez que guardas, el contenido anterior del servidor se copia en tu PC (los 5 más recientes de cada archivo). Si se corta la conexión, tus cambios siguen en la pestaña, y aunque cierres y vuelvas a abrir EditOne, lo que no guardaste vuelve.

**Editar archivos de la cuenta del servidor web**
Si escribes un nombre de cuenta (p. ej. `www`) en **Editar como otro usuario (sudo)** de la lista de servidores, los archivos se abren y guardan con los permisos de esa cuenta. El propietario y los permisos del archivo se mantienen tal cual.

**Pasar archivos entre el servidor y tu PC**
Arrastra carpetas o archivos del servidor desde el panel izquierdo al Explorador de Windows para descargarlos, y suelta archivos o carpetas del Explorador en una carpeta del servidor para subirlos. Si ya existe el mismo nombre, se te pregunta **[Sobrescribir]** u **[Omitir]**. Con clic derecho en un archivo del servidor también puedes crear un archivo nuevo · una carpeta nueva, cambiar el nombre o eliminar.

**Encargar a la IA que modifique tus archivos**
1. En **Configuración > Extensiones**, pulsa **[Usar]** en el agente de IA que quieras usar y se instalará.
2. Con un archivo abierto, pulsa el icono del agente arriba a la derecha para abrir una pestaña de chat. La primera vez, inicia sesión con tu cuenta de ese servicio.
3. Pide algo como «comenta esta función» y la IA leerá y modificará el archivo. Sabe qué archivo tienes abierto y qué texto has seleccionado, así que basta con decir «este archivo» o «la parte seleccionada». Los archivos abiertos desde un servidor funcionan igual.
4. Debajo de la respuesta aparece la lista de archivos modificados. Al hacer clic en la línea de un archivo, el editor muestra en verde las líneas añadidas y en rojo las eliminadas (haz clic otra vez en la misma línea para quitar las marcas), y **[Revertir]** deshace de una vez todo lo que cambió ese chat.

Con **[+]** puedes adjuntar archivos o imágenes, y desde los chats recientes de la parte superior puedes abrir un chat anterior y continuarlo. Un mensaje que envíes mientras el agente trabaja se envía cuando termine la respuesta actual.

**Ver qué está haciendo la IA**
Los comandos que ejecuta el agente y sus resultados, los cambios que hace (líneas añadidas en verde, eliminadas en rojo) y las imágenes aparecen en el chat junto con las respuestas, en el orden en que ocurren. Del contenido largo solo se ven unas líneas; haz clic en **… n líneas más** para abrirlo entero. Al volver a abrir un chat anterior, también aparece el trabajo realizado. El uso del contexto (%) indica cuánto ha crecido el chat; pasa el ratón por encima para ver la cantidad exacta.

**Imprimir**
**Archivo > Imprimir** (Ctrl+P). También puedes imprimir solo la selección.

**Modo oscuro e idioma**
Por defecto sigue la configuración de Windows. En **Configuración > General** puedes elegir el tema (Sistema · Claro · Oscuro · Lavanda · Menta · Sepia · Rosa · Medianoche · Bosque) y el idioma. El idioma **Sistema** sigue el formato regional de Windows.

**Usarlo en macOS**
En los atajos, pulsa `⌘` en lugar de Ctrl y `⌥` en lugar de Alt: guardar es `⌘S`, y buscar y reemplazar en una carpeta es `⇧⌘F`. La edición de archivos en servidores y los agentes de IA funcionan igual.

**Usarlo en Linux**
Los atajos son los mismos que en Windows. Abre un único archivo AppImage y edita los archivos de servidores SSH · SFTP · FTP · FTPS como si fueran locales.

### Atajos de teclado

| Tecla | Acción | Tecla | Acción |
|---|---|---|---|
| Ctrl+N / Ctrl+O | Nuevo / Abrir | Ctrl+Shift+O | Apertura rápida remota |
| Ctrl+S / Ctrl+Shift+S | Guardar / Guardar como | Ctrl+W | Cerrar |
| Ctrl+Shift+T | Volver a abrir pestaña cerrada | Ctrl+Tab | Pestaña siguiente |
| Ctrl+F / Ctrl+H | Buscar / Reemplazar | Ctrl+Shift+F | Buscar/reemplazar en carpeta |
| F3 / Shift+F3 | Buscar siguiente / anterior | Ctrl+G | Ir a la línea |
| Ctrl+D | Duplicar selección | Ctrl+Shift+L | Eliminar línea |
| Alt+flecha arriba/abajo | Mover línea | Alt+C | Modo de selección en columna |
| Ctrl+Shift+D | Añadir siguiente coincidencia | Alt+F3 | Seleccionar todas las coincidencias |
| Ctrl+/ | Alternar comentario | Alt+Shift+F | Dar formato al documento |
| Ctrl+Shift+[ / ] | Plegar todo / Desplegar todo | Ctrl+\\ | Dividir izquierda/derecha |
| Ctrl+Alt+V | Historial del portapapeles | Ctrl+J | Insertar fragmento de código |
| Ctrl+Shift+R / P | Grabar / Ejecutar macro | Ctrl+Shift+V | Vista previa de Markdown |
| Ctrl+Shift+E | Panel del explorador | Ctrl++ / Ctrl+- / Ctrl+0 | Acercar / Alejar / Restablecer zoom |

## Configuración

Los ajustes se cambian en **Configuración** (**Herramientas > Configuración**) y se aplican al instante. **[Restablecer]** devuelve los valores predeterminados.

| Categoría | Elemento | Predeterminado |
|---|---|---|
| General | Tema (Sistema · Claro · Oscuro · Lavanda · Menta · Sepia · Rosa · Medianoche · Bosque) | Sistema |
| General | Idioma (Sistema + 22 idiomas) | Sistema |
| General | Fuente · Tamaño de fuente | Consolas · 10 |
| General | Ancho de tabulación · Insertar caracteres de tabulación | 4 · Activado |
| General | Sangría automática | Activado |
| General | Continuar la última sesión al iniciar | Activado |
| General | Usar menú contextual | Activado por el instalador |
| Extensiones | Usar · quitar agentes de IA | Ninguno |
| Asociaciones | Extensiones que se abren en EditOne con doble clic | Ninguna |

Números de línea · Mostrar espacios en blanco · Ajuste de línea · Guías de sangría · Resaltar la misma palabra · Plegado de código se activan y desactivan en el menú **Ver**. El tamaño de la ventana, el ancho del panel izquierdo y la vista dividida se restauran la próxima vez que inicias EditOne. **Acerca de** muestra la versión y las licencias de código abierto.

## Requisitos

- Windows 10 o Windows 11, **64 bits**
- macOS 12 o posterior (Apple silicon · Intel)
- Linux de **64 bits** (x86_64): Ubuntu 22.04, Debian 12 o posterior
- No se necesita ningún runtime ni componente adicional.
- Los agentes de IA se descargan la primera vez que los usas y necesitan conexión a Internet y una cuenta de ese servicio.

## Actualizaciones

EditOne **no** se actualiza solo. Al iniciarse comprueba si hay una versión nueva y solo te avisa; las versiones nuevas se publican manualmente tras una verificación interna y se anuncian en la [página de EditOne](https://kilho.net/editone). Consulta el [aviso sobre la política de actualizaciones](https://en.kilho.net/archives/notice/2940).

## Licencia

EditOne es **Freeware**. Úsalo donde quieras — en casa, en el trabajo, en escuelas y en organismos públicos — sin restricciones y gratis, y redistribúyelo libremente sin modificar. Las licencias de los componentes de código abierto que utiliza se pueden ver en **Configuración > Acerca de**.

## Enlaces

- Sitio web: <https://kilho.net/editone>
- Foro: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
