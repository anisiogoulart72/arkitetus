# ARKITETUS — Manual

Usted dibuja la planta con el ratón; los cortes, las fachadas, el 3D, las cantidades y los planos salen del mismo dibujo.

> Esta es la traducción al español del manual. El propio programa se puede poner en español en el
> menú **◐** de arriba (**Idioma**).

## Primeros pasos

Abrir el programa, conocer la pantalla y hacer el primer proyecto de principio a fin.

### Abrir el programa

ARKITETUS se usa de dos maneras, con la misma cuenta y los mismos archivos de proyecto:

- **En el navegador, sin instalar nada:** abra **www.arkitetus.com.br/app** en Edge, Chrome, Firefox o Safari (vea *En el sitio*).
- **Instalado en la computadora** (Windows, Mac y Linux): descargue el instalador en **www.arkitetus.com.br**, instálelo y ábralo
  desde el ícono de ARKITETUS (en el Escritorio, en el menú Inicio o en Aplicaciones). Vea *Instalar en la computadora*.

La primera vez, el programa pide su cuenta (el registro es gratuito: vea *La cuenta*). Después, el **doble clic en un proyecto `.ark`**
también abre ARKITETUS con él (vea *El archivo del proyecto (.ark) y el doble clic*).

> **El dibujo guardado solo es de cada navegador.** Chrome no ve lo que quedó guardado en Edge,
> y viceversa. ¿Cambió de navegador? Abra su **archivo `.ark`** (Abrir): es el mismo para todos.

### La cuenta (registro gratuito)

En el sitio y en la versión instalada, ARKITETUS pide una cuenta. Es gratuita y sirve solo para el acceso: los proyectos
siguen en su computadora.

**Crear la cuenta**
1. En la pantalla de entrada, haga clic en **Crear cuenta**.
2. Escriba el **Nombre**, el **Correo electrónico** y la **Contraseña** (al menos 8 caracteres), repita la contraseña y marque **Leí y acepto los términos de uso**.
3. Haga clic en **Crear cuenta**. Llega un correo de confirmación: haga clic en su enlace.
4. Vuelva al programa, escriba la contraseña y haga clic en **Entrar**.

**Entrar y la licencia sin internet**
- Después de entrar, el programa guarda una **licencia**: por hasta 7 días abre directo, aun sin internet (la fecha está
  en **Ayuda ▸ Mi cuenta…**). Con internet, la licencia se renueva sola.
- ¿Pasó el plazo sin internet? La pantalla de entrada vuelve: conecte internet y entre de nuevo.

**Una cuenta, un lugar a la vez**
- La cuenta solo puede estar en uso **en un lugar a la vez**: una computadora con el programa instalado o un navegador.
- Al entrar en otro lugar con la cuenta abierta, el programa avisa **"Su cuenta está abierta en otro lugar"** y muestra
  dónde. Haga clic en **Usar aquí (cierra en el otro lugar)** para continuar.
- El lugar cerrado recibe el aviso **"Su cuenta fue abierta en otro lugar"** en pocos minutos. Antes de entrar de nuevo,
  haga clic en **Guardar el proyecto antes de salir**: el dibujo sigue abierto hasta guardarlo.
- Al salir por **Ayuda ▸ Mi cuenta… ▸ Salir de la cuenta**, la cuenta queda libre al instante para el otro lugar.
- La licencia guardada en una computadora no vale si se copia a otra.

**Olvidé la contraseña:** escriba el correo en la pantalla de entrada y haga clic en **Olvidé la contraseña**. Llega un correo
con el enlace para crear una contraseña nueva.

**Mi cuenta:** en **Ayuda ▸ Mi cuenta…** están el nombre, el correo y hasta cuándo vale la licencia. **Cerrar sesión** borra lo
que quedó guardado en esta computadora (úselo en una computadora prestada).

### En el sitio (www.arkitetus.com.br)

**El aviso "Su navegador necesita una actualización"** aparece cuando la versión del navegador es demasiado antigua para ARKITETUS. Actualice Edge, Chrome, Firefox o Safari y abra la página de nuevo, o haga clic en **Instalar ARKITETUS**: el programa instalado no depende del navegador. **Continuar de todos modos** cierra el aviso, pero algunas partes pueden no funcionar.

ARKITETUS también abre directo en el navegador, desde el sitio, sin instalar nada. Es el mismo programa, con estas
diferencias, porque en el sitio no hay un programa corriendo en su computadora detrás de la página:

1. **Carpeta de texturas y carpeta TEMPLATES:** no existen. Para una imagen, use **Del ordenador…** (Opciones ▸ Acabados y
   Tramas de imagen…); para un template, **Nuevo ▸ Elegir un archivo de template…** (**Guardar como ▸ Template** descarga el archivo).
2. **Conjunto Publicador:** los archivos van siempre a la **carpeta de descargas** del navegador (la Ruta vale en la versión instalada).
3. **Copia de seguridad en la carpeta temporal:** no existe; sigue la copia guardada en el navegador, que ofrece recuperar el proyecto.
4. **Render con IA:** funciona, con su cuenta de fal.ai. La clave queda guardada solo en su navegador (vea *Render con IA: su cuenta de fal.ai*).

El DWG, el DXF, el PDF, el IFC y todo lo demás funcionan igual.

### Instalar en la computadora (Windows, Mac y Linux)

ARKITETUS también se instala, en una ventana propia, sin el navegador. Es el mismo programa del sitio, con la cuenta, y con lo
que el sitio no tiene: las carpetas de texturas y de templates (en **Documentos\ARKITETUS**), la Ruta del Conjunto Publicador,
la copia de seguridad en la carpeta temporal y el Render con IA con su propia clave.

**Windows (10 y 11, 64 bits)**
1. Descargue `ARKITETUS-Setup-….exe` en www.arkitetus.com.br (o en los Releases de GitHub).
2. Haga doble clic. Si Windows muestra **"Windows protegió su PC"**, haga clic en **Más información ▸ Ejecutar de todas formas**
   (el instalador aún no tiene firma digital).
3. Acepte los términos, elija la carpeta (o deje la sugerida) y haga clic en **Instalar**. El acceso directo queda en el Escritorio y en el menú Inicio.

**Mac (macOS 11 o más nuevo, Apple M1 a M4 o Intel)**
1. Descargue `ARKITETUS-…-mac.dmg` y haga doble clic.
2. Arrastre el icono de ARKITETUS a la carpeta **Aplicaciones**.
3. Abra ARKITETUS. La primera vez, el Mac avisa que no puede verificar al desarrollador: haga clic en **OK**, abra **Ajustes del
   Sistema ▸ Privacidad y Seguridad** y haga clic en **Abrir igualmente** (ARKITETUS aún no tiene la firma paga de Apple).
4. Si el Mac dice que el archivo "está dañado", en la Terminal: `xattr -cr /Applications/ARKITETUS.app`, y ábralo de nuevo.

**Linux (64 bits)**
- **.deb** (Ubuntu, Mint, Debian; el más fácil): descargue `arkitetus_…_amd64.deb`, haga doble clic y luego **Instalar**
  (o, en la Terminal, `sudo apt install ./arkitetus_*_amd64.deb`). 
  1. Ubuntu muestra un cuadro amarillo, **"Potencialmente inseguro: este paquete es de terceros"**. Es su aviso normal para todo
     programa que no viene de la tienda: descargado de www.arkitetus.com.br, puede continuar.
  2. Para abrirlo: en la barra de iconos de la izquierda, haga clic en el último, abajo (**Mostrar aplicaciones**), escriba **arkitetus**
     y haga clic en el icono azul con la A.
  3. **No lo busque en el Centro de aplicaciones**: es la tienda y no muestra lo instalado por fuera. En la Terminal, el comando
     `arkitetus` también abre el programa.
- **AppImage** (cualquier distribución, sin instalar): descargue `ARKITETUS-….AppImage`, clic derecho ▸ Propiedades, active
  **Permitir ejecutar como programa** y haga doble clic (en la Terminal: `chmod +x ARKITETUS-*.AppImage`). Si no abre en
  Ubuntu 22.04 o más nuevo, falta FUSE: `sudo apt install libfuse2t64` (24.04) o `sudo apt install libfuse2` (22.04, Mint 21).
- **Qué archivo usar:** el `.deb` en Ubuntu, Debian y Linux Mint; el **AppImage** en Fedora, openSUSE, Arch y las demás
  distribuciones (no instalan el `.deb`).
- **Si el icono aparece en la barra y la ventana no abre:** ARKITETUS usa el modo de pantalla X11. En los sistemas con Wayland
  (Ubuntu, Debian y Fedora más nuevos), los programas X11 corren por **XWayland**, que ya viene instalado en esos sistemas. En una
  instalación mínima, armada a mano, puede faltar: instale el paquete `xwayland` (`sudo apt install xwayland` en Ubuntu y Debian,
  `sudo dnf install xorg-x11-server-Xwayland` en Fedora), cierre la sesión del equipo y entre de nuevo.

El paso a paso de cada sistema está en **www.arkitetus.com.br/instalar.html**.

La primera vez, entre con su cuenta (vea *La cuenta*). Cerrar la ventana con cambios sin guardar pregunta antes.

### El archivo del proyecto (.ark) y el doble clic

El proyecto de ARKITETUS es un archivo **`.ark`** (la copia de seguridad, a su lado, es el `.arkbak`; la plantilla, el `.arkt`).
Los proyectos antiguos, en `.json`, siguen abriendo: Guardar como ya sugiere el nombre con `.ark`.

**Con el programa instalado (Windows, Mac y Linux .deb):** **haga doble clic en el archivo `.ark`**. ARKITETUS abre con el proyecto,
y **Guardar** graba en el mismo archivo, con la copia `.arkbak` en la misma carpeta. Con el programa ya abierto, el proyecto va a la
misma ventana; si el proyecto abierto tiene cambios sin guardar, el programa pregunta antes. Si el doble clic todavía abre otro
programa (un `.ark` de antes de la instalación), clic derecho en el archivo ▸ **Abrir con** ▸ **ARKITETUS** y marque **Usar siempre**.

**Solo en el navegador (Edge o Chrome):** un sitio no puede ser llamado por el doble clic en un archivo de la computadora. Para eso,
instale ARKITETUS desde el navegador como aplicación (no es el instalador):
1. Abra www.arkitetus.com.br/app en **Edge** o **Chrome**.
2. Haga clic en el ícono **Instalar** de la barra de direcciones (el monitor con la flecha) y en **Instalar**. ARKITETUS gana un ícono
   y una ventana propia, con la misma cuenta.
3. Desde entonces, el **doble clic en el `.ark`** abre el proyecto en ella (la 1ª vez, Windows puede preguntar con qué programa
   abrir: elija ARKITETUS). Si la cuenta ya está iniciada, el proyecto abre directo; si no, aparece antes la pantalla de entrada.

En Firefox y Safari no hay aplicación: use **Archivo ▸ Abrir** o **arrastre el `.ark` a la ventana** (vale en todos los navegadores).

### En Mac

En Mac, use ARKITETUS **instalado** (el `.dmg`, vea *Instalar en la computadora*) o **en el navegador**
(www.arkitetus.com.br/app, en Safari, Chrome, Edge o Firefox).

**Teclas en Mac.** Todo atajo con **Ctrl** también funciona con **Cmd (⌘)**: Cmd+Z deshace,
Cmd+Shift+Z o Cmd+Y rehace, Cmd+C y Cmd+V copian entre vistas, Cmd+A selecciona todo del tipo,
Cmd+S guarda. Para **fijar el grip** en la dirección del muro o **copiar una línea guía** mientras
arrastra, use **Cmd**. La tecla **delete** del teclado del Mac borra la selección.

**El botón derecho en Mac.** **Ctrl+clic** hace de botón derecho, como en cualquier programa de Mac:
termina el muro, termina la cota por puntos, vuelve un paso. (No agrega antes un punto de más — el
navegador del Mac manda los dos eventos juntos y el programa descarta el clic izquierdo.) Con un grip
caliente, Ctrl+clic sigue soltando el grip fijado.

**Zoom en el trackpad.** Deslizar dos dedos arriba y abajo acerca y aleja, al mismo ritmo que la rueda
del ratón; **pellizcar** también hace zoom. El desplazamiento se hace con el botón central o con la
**barra espaciadora** pulsada.

**Guardar en Safari y Firefox.** Estos dos navegadores no dejan que una página escriba sobre un archivo
del disco. En ellos, **Guardar descarga una copia** del proyecto en la carpeta Descargas (una nueva cada
vez: `projeto.ark`, `projeto (1).ark`...) y el programa lo avisa en pantalla. Para guardar
siempre en el mismo archivo, use **Chrome** o **Edge** — también existen para Mac.

### Versión nueva del programa

Cuando ARKITETUS se actualiza con su pestaña abierta, **se recarga solo** y pasa a usar la versión
nueva — no hace falta limpiar la caché del navegador ni cerrar nada. Si hay un dibujo **sin guardar**,
no recarga encima de él: aparece el aviso *"Salió una versión nueva de ARKITETUS — guarde el proyecto y
recargue (Ctrl+R)"*, y usted elige el momento.

Solo ARKITETUS se ve afectado: la caché de los otros sitios que usa queda intacta.

### Su primer proyecto en 10 minutos

Un recorrido de principio a fin — del primer muro al PDF del plano. Cada paso dice la **tecla** y qué
hacer; los detalles de cada comando están en los capítulos siguientes.

> [!CONSEJO]
> En cualquier comando, la **franja de arriba del dibujo** dice el próximo paso, y **Esc** sale del comando.
> ¿Se equivocó? [[Ctrl+Z]] deshace.

1. **Empiece un proyecto.** Haga clic en **Nuevo** en la barra de arriba. La unidad de trabajo (cm, m o mm)
   está al lado de los botones de deshacer.
2. **Dibuje los muros** — tecla [[P]]. Haga clic en la primera esquina, lleve el mouse en la dirección del
   muro y **escriba la medida** (por ejemplo `400`) y [[Enter]]. Siga de esquina en esquina; un clic en el
   primer punto cierra el contorno. Con el **Ortogonal** encendido ([[F8]]) los muros salen rectos.
3. **Ponga puertas y ventanas** — tecla [[E]]. Elija el tipo en el panel de la derecha y haga clic sobre el
   muro. La medida azul hasta la esquina se puede escribir ([[Tab]] sobre ella).
4. **Cierre con la losa** — tecla [[J]]. Lleve el mouse adentro de la casa y apriete [[espacio]]: la losa
   toma el contorno de los muros.
5. **Ponga nombre a los ambientes** — tecla [[Z]]. Haga clic dentro de cada ambiente: aparece la zona con el
   nombre y el área. Seleccione la zona y escriba el nombre en el panel ("Sala", "Cocina").
6. **Acote** — tecla [[D]]. Haga clic en un muro y después donde va la línea de cota.
7. **Corte la casa** — tecla [[C]]. Dos clics atravesando la planta y un tercero para el lado al que mira el
   corte. El corte aparece como una pestaña arriba, al lado de las fachadas.
8. **Véala en 3D** — pestaña **3D**. Arrastre para orbitar, la rueda acerca.
9. **Arme el plano** — pestaña **+ Plano**. Elija el formato, inserte las vistas (planta, corte, fachadas)
   y la carátula; después **PDF** en el panel del plano.
10. **Guarde** — [[Ctrl+S]]. El proyecto es un archivo `.ark` que usted guarda donde quiera.

> [!EJEMPLO]
> Una sala de 4 × 5 m: [[P]], clic en la esquina, mouse a la derecha, `400` [[Enter]], mouse hacia arriba,
> `500` [[Enter]], mouse a la izquierda, `400` [[Enter]] y clic en el primer punto. Después [[Z]] y un clic
> adentro: **20,00 m²** menos los muros.

### El proyecto de ejemplo

Una casa completa para conocer el programa: plantas, cortes, fachadas, un detalle, 3D, perspectivas, cantidades y seis planos listos.

1. **Archivo ▸ Abrir proyecto de ejemplo**. En el primer uso, la invitación en la pantalla hace lo mismo.
2. En el **Navegador**, a la derecha, haga doble clic en los pisos, los cortes y los planos del *Libro de Diseños*.
3. Haga clic en **3D** para ver la casa terminada y en **Documentación ▸ Cantidades…** para ver las cantidades.

Se abre como una copia: cambie lo que quiera. **Guardar** pregunta dónde, y el ejemplo sigue igual. Los nombres y los números de registro
de los planos son inventados. El archivo (`PROJETO_EXEMPLO.ark`) también se descarga en www.arkitetus.com.br, para abrirlo con **Archivo ▸ Abrir…** o con el doble clic.

### La pantalla

![La pantalla de ARKITETUS: las herramientas a la izquierda, las vistas arriba, el dibujo en el medio y el panel de propiedades a la derecha.](manual/tela.jpg?v=6da8abb4)

![La planta en el estilo Presentación: los pisos por ambiente, las sombras y los muebles en color.](manual/planta-apresentacao.jpg?v=736e72d8)

- **Arriba, los menús** — como en Archicad: **Archivo**, **Edición**, **Vista**, **Modelado**, **Documentación**,
  **Opciones**, **Ventanas** y **Ayuda** (vea *Los menús*, justo abajo). Debajo, la **barra superior** (los iconos de
  Nuevo, Abrir, Guardar y Guardar como, deshacer, la unidad, la planta, las capas, el ortogonal, el polar, las guías y
  los menús Osnap, ▦ y ◐) y la **barra de edición**: Mover, Copiar, Rotar, Simetría, Empalme, Recortar, Extender,
  Dividir, Desfase y Estirar, cada una con su icono y su tecla.
- **A la izquierda, la caja de herramientas**, en cuatro grupos: **Modelado** (muro, abertura, losa,
  tejado, pilar, viga, escalera, rampa, barandilla, zona), **Punto de Vista** (corte, alzado, detalle, perspectiva),
  **Dibujo 2D** (línea, polilínea, rectángulo, círculo, elipse, arco, trama, imagen, bloque) y **Documentación** (cota,
  nivel, texto, rótulo, medir). **Haga clic en el título** de un
  grupo para cerrarlo o abrirlo (la flechita ▾ gira); el programa lo recuerda. La **flechita ‹** arriba **recoge** la
  caja: quedan solo los **iconos** (pase el ratón para ver el nombre y la tecla) y el dibujo gana espacio; **›** la
  abre de nuevo.
- **Justo debajo de la barra de edición, el Cuadro de Información** — como en Archicad: los ajustes principales de lo
  seleccionado (o de la herramienta activa) en una sola fila, y el botón **⚙ Configuración…**. Vea *El Cuadro de
  Información y la Configuración*.
- **A la derecha, arriba, el Navegador** — como en Archicad: el **Mapa del Proyecto** (plantas, cortes, alzados,
  detalles, hojas de trabajo, 3D, SKETCH, listas) y el **Libro de Diseños** (las láminas). Vea *El Navegador*, justo
  abajo.
- **A la derecha, el panel**, que cambia con lo que usted hace:
  - **Seleccionado** — aparece cuando hay algo seleccionado: sus propiedades (espesor y trama del muro,
    tipo de abertura, estilo de cota, patrón de la trama...). Cámbielo y se aplica en el acto. Con algo
    seleccionado y ningún comando activo, el panel muestra **solo** la selección: las opciones de la
    herramienta se apartan y vuelven cuando se limpia la selección.
  - **Herramienta** — los ajustes de la herramienta activa, que valen para el **próximo** objeto:
    espesor y trama de los muros nuevos, abertura a insertar, tipo de línea, estilo de cota, trama a
    aplicar.
  - **Proyecto** (clic para abrir) — el Manual, la Información del Proyecto, los Acabados y las
    Cantidades. (La **altura del piso** está en la ventana **Pisos**, y la **escala** en la **barra de
    abajo**.) Solo aparece con **nada seleccionado**: seleccionó un elemento, el
    panel queda solo con él.
- **Arriba**: archivo, deshacer, unidad, el **piso** en el que dibuja y el botón **Pisos**, **Capas**
  y la combinación de capas, ortogonal, polar, guías, el menú **Osnap**, el menú **▦ (Cuadrícula)** y el
  menú **◐ (Idioma y tema)**.
- **No hay botón Seleccionar**, como en AutoCAD y Archicad: sin comando activo (pulse **Esc**), hacer
  clic en un elemento ya lo selecciona.

Los dos menús de la pantalla guardan elecciones **de su computadora** (valen para cualquier proyecto).

**El menú ◐ (Idioma y tema):**
- **Idioma**: *Português*, *English* o *Español*. Toda la interfaz cambia en el acto, sin recargar —
  botones, paneles, avisos, la barra de instrucciones y los nombres de
  las vistas. Lo que **usted** escribió (nombres de pisos, zonas, textos, acabados) queda como está. La
  primera vez, el programa abre en el idioma del navegador. El manual también existe en los tres
  idiomas: `README.md` (portugués), `README.en.md` (inglés) y `README.es.md` (español) — y el botón
  **Manual**, en el panel Proyecto, abre el del idioma elegido.
- **Tema** — vale para los **botones, paneles, pie y menús**: *Igual que el sistema* (el estándar: sigue a
  Windows o al Mac), *Claro* u *Oscuro*. El área de dibujo no cambia con el tema.
- **Fondo del área de dibujo** — el color de la **planta, los cortes y las vistas**, separado del tema: los
  cuadraditos (blanco, gris claro, grafito, azul oscuro como el de AutoCAD, negro) o **cualquier color** en el
  último, el selector de color. El trazo, la grilla y la cruz del cursor se ajustan solos: claros sobre el
  fondo oscuro, oscuros sobre el claro. En el fondo oscuro, **todo color oscuro de los elementos** (el negro, los
  grises oscuros, las tramas, las líneas de los cortes y las fachadas, los colores muy cerrados) sale **claro**, con el
  mismo tono, como el color 7 de AutoCAD; los colores claros y los fuertes (el rojo de las cotas), las imágenes y las
  texturas quedan como son. El plano sigue siendo papel blanco, y el PDF, el SVG y el DXF no cambian.

**El menú ▦ (Cuadrícula):**
- **Líneas de cuadrícula (1 m)**: enciende y apaga la cuadrícula del fondo.
- **Marca del origen (0,0)**: las dos flechas cortas en el 0,0 del proyecto, **X** en rojo e **Y** en
  verde, para orientarse. Aparece en la pantalla de la planta y de la **hoja de trabajo** (en el mismo punto: la hoja usa las coordenadas de la planta); no va al plano, al SVG ni al PDF.
- **Cámaras en la planta** (menú **Vista**, desde 04/12/2026): activa y desactiva el dibujo de las perspectivas guardadas en la planta (el
  abanico morado, la línea hasta el objetivo y el nombre), que ensucian el dibujo. Un clic para ocultar (se va el ✓) y otro para mostrar.
  Las cámaras siguen en el proyecto, el Navegador y el 3D; la que se está dibujando con la herramienta Perspectiva siempre aparece. Queda
  guardado en este ordenador, como la rejilla, y nunca va al plano, al SVG ni al PDF.

En los campos del panel, **Enter** o **Tab** confirma el valor.

### Los menús (como en Archicad)

La franja de arriba tiene los menús de Archicad. No traen comandos nuevos: cada elemento llama al **mismo comando**
del botón o de la tecla — y la tecla aparece junto al nombre, para que la vaya memorizando.

**Paso a paso:**
1. Haga clic en **Modelado**: la lista se abre debajo, con las herramientas y las teclas (Muro **P**, Abertura **E**...).
2. Con la lista abierta, **pase el ratón** sobre **Documentación**, **Vista**...: la lista cambia, sin volver a hacer clic.
3. Un elemento con **▸** abre un **submenú** al lado (por ejemplo *Documentación ▸ Dibujo 2D ▸ Círculo*).
4. Haga clic en el elemento: el comando empieza y el menú se cierra. **Esc** o un clic fuera lo cierran sin hacer nada.
5. El **✓** a la izquierda muestra lo que está activo (la herramienta, el ortogonal, la rejilla, la vista abierta, la unidad).

| Menú | Qué tiene |
|---|---|
| **Archivo** | Nuevo, Abrir, Guardar (Ctrl+S), Guardar como (Ctrl+Shift+S); **Importar…** (DXF, DWG, PDF, SketchUp, OBJ, STL, GLB: el archivo pregunta el destino); **Bibliotecas y Objetos ▸** Gestor de Biblioteca, Mostrar en el Gestor de Biblioteca, Guardar Selección como ▸ Objeto, Puerta, Ventana, Importar Bloques desde DXF/DWG; **Exportar ▸** la vista en SVG y el modelo 3D en OBJ, STL o GLB; Información del Proyecto, Unidades, Copia de seguridad ▸, **Salir** |
| **Edición** | Deshacer, Rehacer, Copiar y Pegar (Ctrl+C / Ctrl+V), Seleccionar todos del tipo (Ctrl+A), Buscar y Seleccionar (Ctrl+F) y las herramientas de edición: Mover, Copiar, Rotar, Simetría, Empalme, Recortar, Extender, Dividir, Desfase, Estirar |
| **Vista** | **Encuadrar** (pone el dibujo entero en la pantalla — en la planta, el corte, la lámina, el 3D y el SKETCH; en el 3D y el SKETCH también la tecla **F**); **Zoom ▸** Ampliar, Reducir, Zoom por Ventana, Ajustar a la Ventana, Zoom Anterior, Zoom Siguiente; Planta baja, 3D, SKETCH; Líneas de rejilla, Marca del origen, Cámaras en la planta; Ortogonal (F8), Polar (F10), Ángulo polar ▸, Guías, Osnap ▸; Rastreo y Referencia, Anulación Gráfica |
| **Modelado** | Muro, Abertura, Losa, Tejado, Pilar, Viga, Escalera, Rampa, Barandilla, Zona; Editor de Puertas y Ventanas; Conectar ▸ Recortar Elementos con la Cubierta; Plantas; el SKETCH |
| **Documentación** | Corte, Detalle, Perspectiva; Cota, Cota de nivel, Texto, Rótulo, Trama, Imagen, Medir; **Visualización del Modelo ▸** (Opciones de Visualización del Modelo…, las combinaciones); **Dibujo 2D ▸** (Línea, Polilínea, Rectángulo, Círculo, Elipse, Arco, Bloque); Cantidades; Nueva lámina, Nueva hoja de trabajo |
| **Opciones** | Capas, Combinación de capas ▸, Anulación Gráfica, **Acabados y Tramas de imagen…**, Compuestos…; Unidades del proyecto, Unidad de trabajo ▸; Idioma ▸, Tema ▸ |
| **Ventanas** | mostrar u ocultar: el **Navegador**, la caja de herramientas recogida, la **barra de edición** y el **panel derecho** (el dibujo gana el ancho; el programa lo recuerda) |
| **Ayuda** | el Manual y Acerca de |

El botón **Ajustar** está en la barra de abajo, con los otros controles de zoom (vea *Zoom: ver el dibujo entero o solo una parte*).

### El Navegador (Mapa del Proyecto y Libro de Diseños)

Arriba de la columna derecha, sobre el panel, está el **Navegador**, como la paleta de Archicad. Muestra el proyecto
entero en árbol, y desde ahí se abre cualquier vista. Los botones del título cambian lo que muestra (el Mapa de Vistas y los Conjuntos de Publicación están justo abajo):

- **Mapa del Proyecto** (el icono de la casa): **Plantas** (de arriba abajo, numeradas como en Archicad — *0* es la
  planta baja, *1* la de arriba, *-1* el sótano), **Cortes**, **Alzados**, **Hojas de trabajo**, **Detalles**, **3D**
  (la vista 3D genérica y las **perspectivas** guardadas), el **SKETCH** y las **Listas** (las Cantidades).
- **Libro de Diseños** (el icono del libro): cada **lámina** y, dentro de ella, las **vistas** colocadas.

**Paso a paso:**
1. **Haga clic** en un elemento para seleccionarlo (queda azul).
2. **Doble clic** (o **Enter**) lo **abre**: la planta abre su vista; el corte, el alzado,
   el detalle y la hoja abren la vista; la perspectiva lleva el 3D a su cámara; la lámina abre la hoja; una vista de
   una lámina abre la lámina con esa vista ya **seleccionada**.
3. La **flechita ▾** junto a una carpeta la cierra y la abre (las **flechas ← →** del teclado también). El programa
   recuerda qué carpetas cerró.
4. Las **flechas ↑ ↓** del teclado recorren la lista.
5. El elemento **abierto** aparece en **negrita azul** — siempre sabe dónde está.
6. **Crear:** el **＋** al lado de **Hojas de trabajo** (en el Mapa del Proyecto) crea una hoja de trabajo; el **＋**
   al lado del nombre del proyecto, en el Libro de Diseños, crea una lámina (el **＋ Lámina** debajo del Libro hace lo
   mismo). Las láminas solo se crean en el Libro de Diseños. No hay botón Abrir: todo se abre con **doble clic** en el
   nombre.
7. **Clic derecho** (como en Archicad): cada elemento tiene su menú. En un **piso**, **Renombrar** cambia el nombre allí mismo, en el árbol (escriba y **Enter**; **Esc** cancela), sin abrir las Opciones de Plantas, que siguen con el nombre también.
   - En **Plantas** (la carpeta de los pisos): **Definiciones de Pisos…** (la ventana de los pisos; vea *Pisos*).
   - En un **piso**, **corte**, **alzado**, **hoja de trabajo**, **detalle** o en el **3D**: **Abrir**, **Guardar Vista
     Actual…** (vea *El Mapa de Vistas*), **Poner en la lámina abierta**; en el piso, **Definiciones de Pisos…**; en el
     corte y el alzado, **Definiciones del Corte…** / **de la Fachada…** (el marcador seleccionado en la planta y la
     ventana Definiciones).
   - En el **nombre del proyecto**: **Información del Proyecto…** y **Definiciones de Pisos…**.
   - En el Libro de Diseños: **Abrir**, **Definiciones de Lámina…**, **Renombrar**, **Borrar**; en los Conjuntos de
     Publicación, las **Propiedades de Publicación**.
8. **Buscar:** el campo **Buscar en el Mapa de Proyecto** (en cada pestaña, su nombre) muestra solo los elementos que
   tienen el texto escrito, en cualquier parte del nombre, sin distinguir acentos ni mayúsculas, con las carpetas de
   arriba abiertas. **Esc** lo limpia.
9. **Documento nuevo** (al abrir el programa o en **Nuevo ▸ Proyecto en blanco**): el Navegador abre en el **Mapa del Proyecto**,
   con la carpeta de los pisos abierta y la **0. Planta baja** activa (en negrita azul: es el piso abierto en la planta).
10. **Propiedades** (debajo del árbol): el punto de vista seleccionado muestra la **ID** y el **nombre**, con **Guardar
   Vista Actual…** y sus **Definiciones**; la carpeta de los pisos, cuántos hay y **Definiciones de Pisos…**.

**Tamaño:** arrastre el **borde de abajo** del Navegador para hacerlo más alto o más bajo, y el **borde izquierdo**
para hacerlo más ancho o más estrecho (el panel de abajo acompaña); la **flechita ▾** del título
lo **recoge** (queda solo la franja del título, y el panel gana la altura). Para quitarlo de la pantalla, **Ventanas ▸
Navegador**. El programa recuerda todo esto.

Las **pestañas** sobre el dibujo muestran solo la **Planta**, el **3D**, el **SKETCH** y la **vista abierta** (el
corte, la fachada, la lámina, la hoja...): lo demás se abre desde el Navegador, con doble clic.

### El Mapa de Vistas y los Conjuntos de Publicación (como en Archicad)

![El Mapa de Vistas del proyecto de ejemplo: plantas, cortes, fachada, detalle y las perspectivas, cada uno con su escala y sus capas.](manual/mapa-de-vistas.jpg?v=527ceaec)

Además del **Mapa del Proyecto** y del **Libro de Diseños**, el Navegador tiene dos botones más en el título.

**Mapa de Vistas** (el icono del ojo) — las **vistas guardadas**, como en Archicad. La **vista** es un punto de vista
del Mapa del Proyecto (la planta de un piso, un corte, un alzado, un detalle, una hoja de trabajo o la **cámara** del 3D)
guardado con las **Definiciones de Vista**: la **ID** y el **nombre**, la **combinación de capas**, la **escala**, la
**sobrescritura gráfica** y el **zoom**. Así se tienen, por ejemplo, *0. PLANTA BAJA* a 1:100 para la municipalidad y
*75 PLANTA BAJA* a 1:75 con otras capas, cada una lista para la lámina. En el Navegador, las vistas tienen el **icono
azul**; los puntos de vista del Mapa del Proyecto, el negro. La vista puesta en la lámina desde una vista guardada tiene la **Escala Original**, como en Archicad: si cambia la escala, la combinación de capas o la sobreescritura en las **Definiciones de Vista**, cambia también el dibujo en las láminas (y, si la vista editada es la abierta, el **OK** ya vale en la ventana, sin cambiar el zoom), salvo que usted haya elegido otra escala en la lámina; si el proyecto cambia, la lámina se actualiza **al instante**: el corte y la fachada cambiados aparecen con el dibujo anterior mientras el nuevo se calcula por detrás, y el nuevo entra solo poco después (en general, en menos de 1 a 2 segundos); solo la vista nunca dibujada antes (recién puesta en la lámina, o al abrir el proyecto) aparece un instante como "Calculando…". El PDF, el DXF, el SVG y la impresión siempre esperan el dibujo completo y actualizado.

**El nombre de la vista en la lámina acompaña a la vista guardada** (el *Nombre del Dibujo: Por Vista* de Archicad): si
renombra la vista en el **Mapa de Vistas** (por ejemplo, de "FUNDACIÓN" a "PLANTA FUNDACIÓN"), el nombre cambia también en
*Vistas en esta hoja*, en el Libro de Diseños y en el título de la vista en todas las láminas. Si **escribe otro nombre**
para ella en la lista de la lámina, ese nombre queda (el *Personalizado* de Archicad); **borrando** lo que escribió, vuelve
a acompañar a la vista guardada. Los proyectos anteriores, en los que el nombre quedó copiado en la lámina, pasan a
mostrar el nombre de la vista guardada (la vista duplicada en la lámina, con " (2)", conserva el suyo).

**El orden de las vistas** (08/12/2026): arrastre una vista guardada con el ratón por encima o por debajo de otra. Una línea azul
muestra dónde entra (mitad de arriba de la fila: antes; mitad de abajo: después); soltada sobre una vista de otra carpeta, entra en
esa carpeta, en ese lugar. Soltada en el nombre de una carpeta, entra en la carpeta, como antes. **Ctrl+Z** deshace.

**Paso a paso — guardar una vista (como en Archicad):**
1. En el **Mapa del Proyecto**, haga **clic derecho** en el punto de vista (ej.: *0. Planta baja*) y elija **Guardar
   Vista Actual…**. No hace falta abrir el piso antes. (Con la vista abierta, el **＋ Guardar vista** del Mapa de Vistas,
   el botón **Guardar Vista Actual…** de Propiedades y **Documentación ▸ Guardar Vista Actual…** hacen lo mismo.)
2. Se abre la ventana **Guardar Vista** (las Definiciones de Vista), con las definiciones de la pantalla:
   - **Identificación**: **ID** y **Nombre** — **Por Mapa de Proyecto** (siguen al punto de vista: *0.* y *Planta baja*),
     **Personal** (escríbalo) o, en la ID, **Ninguno**. La **Fuente** muestra de dónde sale la vista.
   - **General**: **Combinación de Capas** (las capas que muestra la vista), **Escala**, **Sobrescritura Gráfica** y **Opciones Visualiz. Modelo** (la combinación de Opciones de Visualización del Modelo de la vista).
   - **Documentos 2D/3D**: **Ampliación** — **Área ampliada** (el zoom de la pantalla, si el punto de vista está
     abierto) o **Centrar en la pantalla** — e **Ignorar el zoom al abrir esta vista**. En la planta, el botón
     **Configuración del Plano de Corte de Planta…** (vea *Plano de Corte de Planta*, abajo): la vista guarda su plano de corte.
   - **Solo 3D** (en la vista del 3D): la cámara y los Cortes 3D guardados.
   - **Obtener Definiciones de la Ventana Actual** vuelve a tomar las de la pantalla (con el punto de vista abierto).
3. **Crear**: la vista entra en el **Mapa de Vistas** (el icono del ojo), con el icono azul.

**Paso a paso — usar y cambiar la vista:**
1. **Doble clic** abre la vista **con sus definiciones**: el piso (o el corte, la cámara del 3D), las capas, la escala,
   la sobrescritura y el zoom.
2. **Clic** en la vista: abajo, **Propiedades** muestra la **ID**, el **nombre** (los dos se escriben ahí mismo; al
   escribir pasan a ser personales), las **capas**, la **escala** y la **sobrescritura**, y el botón **Definiciones…**.
3. **Definiciones…** (o el **⚙** de abajo, o clic derecho ▸ **Definiciones de Vista…**) abre la misma ventana; **OK**
   guarda, **Cancelar** desiste. **Ctrl+Z** deshace.
4. **Carpetas**: **＋ Carpeta** (o clic derecho ▸ **Nueva Carpeta**) crea una carpeta; **arrastre** las vistas adentro (y
   afuera, sobre el nombre del proyecto). Borrar la carpeta no borra las vistas: vuelven a la raíz.
5. **Poner en la lámina** (como en Archicad): abra la lámina (Libro de Diseños, doble clic), vuelva al Mapa de Vistas y
   **arrastre la vista a la hoja**: entra **donde se soltó el ratón**, con el nombre, la escala, las capas y la
   sobrescritura de la vista. El botón **Poner en la lámina** (y clic derecho ▸ **Poner en la lámina abierta**) la pone
   en un lugar libre. También se puede arrastrar un punto de vista del **Mapa del Proyecto** directo a la hoja (con la
   escala y las capas de la pantalla).
6. **Renombrar** (**F2**) y **Borrar** (**✕** o **Supr**), desde abajo o con el clic derecho.

**Plano de Corte de Planta** (01/12/2026, como en Archicad) — la planta es el edificio **cortado por un plano
horizontal**: lo que él atraviesa sale cortado. Su altura, medida desde el piso de cada nivel, es de **1,20 m** de fábrica
y vale en todos los pisos. Decide: el **muro de un piso de abajo** que sube más allá del plano de corte del piso de arriba
(el vinculado a Original + 2, el de altura propia alta) aparece cortado en la planta de arriba; la **puerta y la ventana**
muestran la parte que el plano atraviesa (la hoja, el montante); el **modelo IFC** de fuera, en la planta, va del piso al
plano de corte.

**El muro y el plano de corte** (01/12/2026, como en Archicad): solo el muro que el plano **atraviesa** sale **cortado**,
con la trama de corte (Trama — planta y corte) y la línea gruesa. El que queda **todo por debajo** (un murete de 1,00 m
con el corte a 1,20 m) sale **en vista**: solo su contorno, en **línea fina**, sin la trama de corte; el compuesto, sin
las capas. El que queda **todo por encima** (la base levantada más allá del corte) sale **discontinuo**. En el encuentro,
el cortado se queda con la esquina y el que está en vista se apoya en él. Baje el plano de corte (p. ej. 0,80 m) y el
murete sale cortado.

**Paso a paso — la trama del muro sin corte:**
1. Seleccione el muro y abra **Definiciones…**.
2. En la sección **Trama — planta, sin corte**, elija **Trama propia** (de fábrica: **Ninguna (solo el contorno)**).
3. Elija el patrón y el color, como en la trama de corte, y haga clic en **OK**. Solo aparece cuando el muro está por
   debajo del plano de corte; cortado, vale la Trama — planta y corte.

**Paso a paso — cambiar el plano de corte:**
1. **Documentación ▸ Plano de Corte de Planta…** abre la ventana **Configuración del Plano de Corte de Planta**. El dibujo
   de la izquierda muestra el plano (en azul) y los límites.
2. **Altura del Plano de Corte relativa al Piso Actual**: escriba en la unidad del proyecto (p. ej. *150* cm).
3. **Rango Relativo de la Planta**: **Mostrar hasta** — **Piso actual** o **Piso(s) arriba** (con el número de pisos) — y
   **Mostrar por debajo de** — **Piso actual** o **Piso(s) abajo** —, cada uno con su **Desfase**. De fábrica: hasta 1 piso
   arriba, por debajo del piso actual. Si la altura del corte cae fuera del rango (un piso bajo, como la Fundación), el
   plano va a su límite, como en Archicad; la última línea de la ventana muestra la cota del corte en el piso activo.
4. **Límite de Visualización Absoluto**: **Mostrar por debajo de** — **Cota Cero** o un piso — y el **Desfase**.
5. **OK** guarda en el proyecto (**Ctrl+Z** deshace); **Cancelar** desiste.

**La vista guardada** tiene su propio plano de corte: al guardar la planta (Guardar Vista Actual…) va el de la pantalla;
en las **Definiciones de Vista**, el botón **Configuración del Plano de Corte de Planta…** cambia solo el de la vista.
**Abrir la vista** pone su plano de corte en la pantalla, y **en la lámina** la vista sale con el suyo.

En Archicad, el Rango Relativo y el Límite Absoluto valen para el elemento con **Mostrar Proyección** limitada (en sus
definiciones); ARKITETUS aún no tiene esa opción en los elementos: los valores se guardan, y solo el rango ya actúa,
llevando el plano de corte dentro de él. La escalera mantiene la línea de quiebre a 1,50 m (NBR 6492).

La vista 3D se guarda (la cámara) y se abre, pero todavía no entra en la lámina. Las Definiciones de Vista de Archicad
tienen además el Conjunto de Plumas, las Opciones de Vista del Modelo, la Visualización de Estructura, el Filtro de
Renovación y las Opciones de Diseño: ARKITETUS no tiene esos recursos, y no aparecen.

**Conjuntos de Publicación** (el icono de la impresora) — cada conjunto es una lista de láminas y un **formato**.
**Publicar** genera todos los archivos de una vez, sin abrir lámina por lámina.

**Paso a paso — publicar el juego de láminas:**
1. En el Navegador, haga clic en la **impresora** (Conjunto Publicador) y luego en **＋ Conjunto**. El conjunto nace con la carpeta **PDF**,
   con **todas** las láminas marcadas **☑**. (O use **Archivo ▸ Publicar…**.)
2. Para tener las mismas láminas en otro formato, haga **clic derecho** en el conjunto y elija **Nueva Carpeta**. Después de PDF viene **DWG**, ya en DWG; escriba otro nombre si quiere y pulse **Enter**.
3. Haga clic en la marca **☑** de una lámina para sacarla de esa carpeta (**☐**); haga clic de nuevo para ponerla.
4. El **formato** es de cada carpeta: seleccione la carpeta y elíjalo en la lista de abajo (la carpeta llamada PDF, DWG, DXF o SVG cambia de nombre junto; el nombre que usted dio se queda): **PDF (un archivo)**, **PDF (uno por lámina)**,
   **DXF**, **DWG** o **SVG** (un archivo por lámina).
5. Seleccione el conjunto (o cualquier carpeta o lámina de él) y haga clic en **Publicar**: sale el conjunto entero de una vez, todas las carpetas. Sin Ruta, los archivos van a la **carpeta de descargas**, con el nombre de la carpeta delante (ej.: *PDF - 01 Plantas.pdf*). Publicar espera las imágenes del proyecto (el logotipo del maestro, las tramas de imagen de las fachadas) y las vistas que todavía se rehacen: el archivo sale siempre completo, aun publicado justo después de abrir o cambiar el proyecto.

**Publicar en una carpeta del ordenador** (como en Archicad):

1. Haga **clic derecho** en el conjunto y elija **Propiedades de Publicación** (o seleccione el conjunto y haga clic en **⚙**, abajo).
2. Elija cómo guardar: **Crear una estructura de carpetas real** (cada carpeta del conjunto se vuelve una carpeta en el disco, con las láminas dentro), **Crear una estructura de archivos plana** (todo directamente en la Ruta) o **Crear un archivo único (PDF)** (todas las láminas en un solo PDF, con el nombre del conjunto).
3. En **Ruta**, haga clic en **Examinar…** y elija la carpeta, o escriba la ruta completa (ej.: `D:\ENTREGAS`). Abajo, la ventana muestra las carpetas que se van a crear.
4. Haga clic en **OK** y luego en **Publicar**. El aviso indica cuántos archivos se guardaron y dónde.

Ejemplo de Archicad: el conjunto **1 - Diseños**, con las carpetas **PDF** y **DWG** y las mismas láminas en las dos, Ruta `D:\ENTREGAS` y estructura de carpetas real. Un clic en **Publicar** guarda `D:\ENTREGAS\PDF\00 MUNICIPIO.pdf`, `D:\ENTREGAS\DWG\00 MUNICIPIO.dwg` y las demás. Cada archivo tiene el ID y el nombre de la lámina; publicar de nuevo reemplaza el archivo del mismo nombre.

El clic derecho en una carpeta tiene **Renombrar Carpeta…** y **Borrar**. El conjunto de un proyecto antiguo aparece como una sola carpeta con su nombre y sale con los mismos nombres de antes.

> [!NOTA]
> Solo el propio programa guarda en la carpeta: otro sitio abierto en el navegador no puede. La ventana de carpetas es la del sistema (en Linux, la de zenity). Diferencias con Archicad: el formato es de la carpeta, no de cada lámina; no hay carpetas dentro de carpetas; y solo existe el método **Guardar archivos** (Archicad también publica en BIMcloud e imprime).

Se pueden tener varios conjuntos (ej.: *Municipio* en un PDF único y *Obra* en DWG). Doble clic en una lámina del conjunto la abre.

### El Cuadro de Información y la Configuración (como en Archicad)

El **Cuadro de Información** es la franja justo debajo de la barra de edición. Muestra, en una sola fila, los ajustes
**principales** de lo que está en foco, y usted los cambia allí mismo, sin ir al panel:

- **Con algo seleccionado:** el icono y el nombre (ej.: *Muro*, *Muros (3)*) y sus campos — en el muro, espesor,
  línea de referencia, altura y base; en la carpintería, tipo, ancho, alto y antepecho; en la losa, espesor y
  posición; en el pilar y la viga, la sección; y la **capa**.
- **Sin selección:** los ajustes de la **herramienta activa** — lo que vale para el **próximo** elemento (el espesor de
  los muros nuevos, la carpintería a insertar, el espesor de la losa, la pendiente del techo...).

Los campos del Cuadro de Información son **los mismos** del panel de la derecha: cambia uno y cambia el otro, con las
mismas reglas y el mismo **Deshacer** (Ctrl+Z).

**Paso a paso — cambiar desde el Cuadro de Información:**
1. Seleccione el muro (o elija la herramienta).
2. En el Cuadro, escriba el valor (ej.: espesor **20**) y pulse **Enter** — o elija en la lista.
3. Listo: el muro cambia. **Esc** en el campo descarta lo escrito.

**Lo seleccionado ya no ocupa el panel derecho:** con algo seleccionado, todos sus ajustes están en el Cuadro de
Información y en **⚙ Configuración…** (la ventana trae los mismos campos que este manual llama "panel derecho").
**La excepción son los comandos que usan el dibujo** — mientras la ventana Configuración está abierta, el dibujo queda
bloqueado, así que quedan en el **panel derecho, debajo del Navegador**, en cuanto selecciona el elemento: **Perforar
con un dibujo 2D de esta vista…** y **Quitar la última perforación** (muro, en el corte o el alzado), las
**Perforaciones** de la losa y la cubierta, **Editar un peldaño** (escalera), **Lados con alero / Faldones y
hastiales** (tejado) y **Pasar a otras ventanas/puertas** (la jeringa, ya con la abertura). La ventana Configuración lo
avisa abajo cuando el elemento tiene alguno.

**La Configuración (la ventana completa):** el botón **⚙ Configuración…**, justo después de los campos del Cuadro, abre la
ventana **Configuración del Muro Seleccionado** (o *del Pilar Seleccionado*, *de la Selección — Muros (3)*...), con
**todos** los ajustes del panel en una ventana más grande. Mientras está abierta, el dibujo de atrás queda quieto.

1. Cambie lo que quiera dentro de la ventana.
2. **OK** (o **Enter** en un campo) guarda todo.
3. **Cancelar** (o **Esc**, o la **✕**) **deshace todo** lo cambiado en la ventana — el elemento vuelve a como era y
   sigue seleccionado.

**Las secciones de la ventana (como en Archicad):** cuando la configuración no cabe en la ventana, cada grupo se
vuelve una **franja gris con la flechita ▾** — la del elemento (ej.: *Muro*) primero y abierta; *Trama — planta y
corte*, *Mostrar en los niveles* y las otras, cerradas; la *Capa* y el *ID* en **Clasificación y capa**, al final.
**Haga clic en la franja** para abrir o cerrar la sección; el programa recuerda cuáles dejó abiertas. Con varias
secciones abiertas, la **barra de desplazamiento** de la ventana baja hasta el final — **OK** y **Cancelar** quedan
siempre a la vista. Cuando todo cabe, la ventana lo muestra todo de una vez, sin franjas.

**La Configuración Predeterminada de la herramienta:** haga **doble clic en el icono** de la herramienta en la caja de
la izquierda (ej.: **Losa**). Se abre la ventana **Configuración Predeterminada de la Losa**, con los ajustes de los
**próximos** elementos. Solo tiene **OK**: estos ajustes no tocan el dibujo. Los mismos dos comandos están en el menú
**Edición** (*Configuración de lo seleccionado…* y *Configuración predeterminada de la herramienta…*).

Para quitar el Cuadro de Información de la pantalla: **Ventanas ▸ Cuadro de Información**. El programa lo recuerda.

### Atajos de teclado

| | |
|---|---|
| **P** | Muro — clic para empezar, clic para encadenar, **Esc** o doble clic termina |
| **E** | Abertura (puerta/ventana) — elija el tipo en el panel derecho y haga clic en un muro. La puerta batiente y la corredera de 1 hoja piden un segundo clic, para el lado de apertura |
| **C** | Corte — dos clics definen la línea; después elija **hacia dónde mira**. (Con un contorno en curso, C cierra el contorno — vea abajo) |
| **J** | Losa — haga clic en las esquinas, o use el contorno de los muros; piso o techo |
| **K** | Tejado — perímetro, lados con alero (botón derecho), alero, número de aguas, pendiente; en Definiciones, el Ángulo de Arista (vertical o perpendicular) |
| **⇧I** | Pilar — clic donde va; la sección y la altura están en el panel |
| **⇧V** | Viga — dos extremos; la sección, la altura y el tipo de línea en planta están en el panel |
| **M** | Mover — haga clic en los objetos, el **botón derecho** termina la selección, después el punto base y el destino |
| **Shift** sostenido (moviendo, copiando, tirando de un grip, dibujando) | **Alinear**: traba la dirección en que va el mouse; el mouse en un punto de otro elemento alinea con él |
| **F** | Fillet — haga clic en los dos muros, en la parte que debe quedar: se alargan o recortan hasta formar la esquina |
| **T** | Trim — haga clic en el trozo del muro **o de la línea** que debe salir: corta hasta lo que lo cruza |
| **X** | Extend — haga clic cerca del extremo que debe crecer: va hasta lo que está enfrente |
| **V** | Copiar — selección, punto base, destino; cada clic deja una copia más |
| **R** | Rotar — selección, centro de giro, brazo de referencia, destino (o el ángulo escrito) |
| **L** | Espejar — selección y los dos puntos del eje |
| **Esc** | Sale del comando. Sin comando, **haga clic en un objeto** para seleccionarlo, o arrastre una **ventana**; **Shift** agrega; **Supr** borra |
| **Espacio** (un toque) | lo mismo que **Enter**: termina el comando en curso (la polilínea, la cadena de líneas, el contorno de la losa, de la zona y del tejado, los puntos de la cota, la baranda), como en AutoCAD. **Mantener** el Espacio y arrastrar sigue moviendo la vista, y **Espacio + clic** sigue invirtiendo la Selección Rápida |
| **D** | Cota — haga clic en un muro (el muro entero) o en las esquinas; después dónde va la línea |
| **⇧F** | **Alzado**: dos clics definen la línea; después haga clic del lado hacia el que mira (el cursor Ojo). Vea *Alzados (fachadas), como en Archicad* |
| **⇧Y** | **Malla**: haga clic en las esquinas del contorno. Seleccionada, haga clic en un punto y use **Elevar**. Vea *La Herramienta Malla* |
| **⇧E** | **Retícula**: dos clics definen la línea, con una bola en cada extremo. Vea *La Herramienta Retícula* |
| **⇧W** | **Detalle**: dos esquinas de la región y el lugar del marcador — la región ampliada (1:10, 1:5...) tiene pestaña propia |
| **H** | Trama — haga clic dentro de un rectángulo, polilínea cerrada, círculo, elipse, ambiente o contorno hecho de líneas sueltas |
| **Alt** + clic | **Captar Parámetros**: el cuentagotas reconoce el elemento, toma sus propiedades y activa su comando. **Ctrl + Alt** + clic aplica en otro |
| **I** | Muro por la cara: invierte el lado hacia el que crece el muro |
| **O** o **F8** | Activa/desactiva el ortogonal |
| **F10** | Activa/desactiva el polar |
| **G** | Activa/desactiva las guías |
| **⇧L ⇧P ⇧R ⇧C ⇧E ⇧A** | Dibujo 2D: **L**ínea, **P**olilínea, **R**ectángulo, **C**írculo, **E**lipse, **A**rco |
| **⇧B** | **Objeto**: coloca un elemento de la biblioteca (2D o 3D) |
| **⇧X** | **Marquesina**: marca el área que F5 muestra en 3D |
| **F5** | Muestra en 3D la selección o la Marquesina (para recargar la página: Ctrl+R) |
| **⇧D** | **D**ividir: parte el muro, la losa o la línea 2D en dos pedazos por una línea guía o una línea 2D que lo atraviesa (también en la lámina y en el diseño maestro) |
| **⇧T** | Texto — haga clic donde empieza y escriba; **Enter** confirma, **Shift+Enter** hace una línea nueva |
| **⇧M** | **M**edir — la distancia entre dos puntos |
| **Z** | Zona — clic dentro de un ambiente o de un contorno 2D cerrado; o dibújela por rectángulo/polígono |
| **espacio** | En Zona, Losa y Tejado: toma el contorno cerrado bajo el cursor (la varita mágica de Archicad) |
| **RePág / AvPág** | Va al piso de arriba / de abajo |
| **Tab** / Shift+Tab | Con el ratón quieto sobre varios objetos: resalta el siguiente de abajo; el clic selecciona. Sobre la **medida azul** de una puerta o ventana, abre el valor para escribir |
| **C** | **Cerrar** — **durante** un dibujo, cierra el contorno (línea, polilínea, losa, zona, trama). Sin dibujo en curso, C sigue siendo el **Corte** |
| Ctrl+C / Ctrl+V | Copia el dibujo 2D, el texto, la trama y la **imagen** seleccionados y **pega en otra vista** (planta → corte, corte → plano…) |
| **Ctrl+F** | **Buscar y Seleccionar**: la paleta que selecciona por criterios |
| **Ctrl+A** | **Filtro de selección**: toma todo del tipo de la herramienta activa — o los **semejantes** a lo que ya está seleccionado |
| **⇧O** | **Offset**: paralela a una distancia, para muros y dibujos 2D (también en la lámina y en el diseño maestro) |
| **⇧S** | **Stretch**: estira por ventana — la gruesa toma **todos los pisos**; en la lámina y en el diseño maestro, solo las líneas de la hoja |
| rueda | Zoom · **espacio** o botón central desplaza la pantalla |
| Ctrl+Z / Ctrl+Shift+Z | Deshacer / rehacer |
| Ctrl+S / Ctrl+Shift+S | Guardar (sobre el mismo archivo) / Guardar como |

Una franja arriba del área de dibujo siempre dice cuál es el próximo paso.

### Todos los comandos, uno por uno

**La barra de arriba**, de izquierda a derecha:

| Botón | Qué hace | Dónde se explica |
|---|---|---|
| **Nuevo** | empieza un proyecto en blanco o a partir de una **plantilla** | *Abrir*, *Plantillas* |
| **Abrir** | abre un archivo `.ark` (o el `.json` de antes) — o un dibujo de AutoCAD/ZWCAD (`.dxf`, `.dwg`) como proyecto nuevo | *Abrir*, *Abrir un dibujo de AutoCAD* |
| **Guardar** (Ctrl+S) | graba en el archivo del proyecto | *Abrir* |
| **Guardar como** (Ctrl+Shift+S) | graba en un archivo nuevo — o como **plantilla**, en la carpeta TEMPLATES o en la carpeta que usted elija (**Guardar la plantilla en…**) | *Abrir*, *Plantillas* |
| **↶** y **↷** | deshacer y rehacer (Ctrl+Z y Ctrl+Shift+Z) | — |
| **cm / m / mm** | la unidad de lo que se escribe y se muestra | *Unidad* |
| **Planta baja (0,00)** (la lista) | el piso en que se dibuja | *Pisos* |
| **Pisos** | las **Definiciones de Pisos** (también: Navegador, clic derecho en la carpeta de los pisos): Insertar Arriba/Debajo, nombre, elevación, altura, Borrar Piso | *Pisos* |
| **Capas** y la lista **Completa** | la ventana de las capas y la combinación de la pantalla | *Capas* |
| **Ortogonal** (O o F8) | solo horizontal y vertical | *Ortogonal y polar* |
| **Polar** (F10) y el paso (5° a 90°) | el cursor se pega a los múltiplos del ángulo | *Ortogonal y polar* |
| **Guías** (G) | las alineaciones automáticas desde los extremos | *Líneas guía* |
| **Osnap ▾** | qué puntos atraen el cursor | *Osnap*, justo abajo |
| **▦ ▾** | las líneas de cuadrícula y la marca del origen | *La pantalla* |
| **◐ ▾** | el idioma y el tema de colores | *La pantalla* |
| **Calco** (barra de abajo) | otro piso teñido debajo del activo, para dibujar encima | *Calco y Referencia* |
| **Los menús** (la franja de arriba) | Archivo, Edición, Vista, Modelado, Documentación, Opciones, Ventanas y Ayuda; **Vista ▸ Encuadrar** pone el dibujo entero en la pantalla (el antiguo Ajustar) | *Los menús* |
| **El Navegador** (arriba, a la derecha) | Mapa del Proyecto, Mapa de Vistas, Libro de Diseños y Conjuntos de Publicación: doble clic abre; **clic derecho** da los comandos del elemento (Guardar Vista Actual…, Definiciones de Pisos…); la **búsqueda**; arrastrar la vista a la hoja | *El Navegador*, *El Mapa de Vistas* |
| **Plano de Corte de Planta…** (Documentación; y en las Definiciones de Vista de la planta) | la altura del corte relativa al piso, el Rango Relativo de la Planta y el Límite de Visualización Absoluto; OK guarda, Cancelar desiste | *Plano de Corte de Planta* |
| **Elementos no Cortados** (Definiciones del corte o del alzado ▸ Apariencia del Modelo) | Trama de la Textura (presentación, con las imágenes), Color (sin las imágenes) o Nada (técnico); y el Primer Plano de la Trama en Vista | *Elementos no Cortados* |
| **Libro de Diseños** (Navegador, o Documentación ▸ Libro de Diseños) | ＋ Lámina, ＋ Maestro, ＋ Carpeta, Opciones… y ✕; la carpeta Maestros; arrastrar organiza y asigna el maestro | *Libro de Diseños* |
| **Tipo de Giro** (clic en el descanso de la escalera seleccionada) | el descanso plano o con peldaños; de qué tramo salen los peldaños | *Escalera: Tipo de Giro y helicoidal* |
| **Escalera de tres tramos** (Forma ▸ Tres tramos) | tres tramos y dos vueltas de 90° o 180°, cada una con su lado y su giro | *Escalera: Tipo de Giro y helicoidal* |
| **Escalera helicoidal** (Forma ▸ Helicoidal) | los peldaños alrededor de un centro, con la Vuelta y el Radio interior | *Escalera: Tipo de Giro y helicoidal* |
| **Nicho** (Agujeros ▸ Nicho, en muro, losa y cubierta) | el agujero con profundidad, de arriba o de abajo | *Nicho: el agujero con profundidad* |
| **Editar el nicho** (Agujeros ▸ la lista, con el elemento seleccionado) | Pasante o Nicho, profundidad y cara de cada agujero; la ✕ quita solo ese | *Nicho: el agujero con profundidad* |
| **Ventana de selección en el SKETCH** (arrastrar con Seleccionar) | hacia la derecha, lo que queda entero dentro; hacia la izquierda, lo que toque | *SKETCH: ventana de selección* |
| **Arrastrar un DWG o DXF** a la pantalla | entra donde se soltó, en la unidad correcta; en la lámina, la ventana del sello | *Arrastrar un DWG hacia adentro* |
| **Archivo ▸ Imprimir la lámina abierta** | manda la hoja a la impresora | *Por qué no usar "Imprimir" para hacer el PDF* |
| **Mapa de Vistas** (Navegador, el ojo) | vistas guardadas con nombre, escala y capas; ＋ Guardar vista, doble clic abre, Poner en la lámina, Renombrar (F2), ✕ | *El Mapa de Vistas y los Conjuntos de Publicación* |
| **Conjuntos de Publicación** (Navegador, la impresora) | conjuntos de láminas con el formato (PDF único, PDF por lámina, DXF, DWG, SVG); ☑ elige las láminas; Publicar genera todo | *El Mapa de Vistas y los Conjuntos de Publicación* |
| **Muros compuestos** (Opciones ▸ Compuestos…) | muros en capas (revoque, ladrillo, revoque...) con la trama de cada capa en la planta y en el corte; Estructura en el panel y en los muros nuevos; ⇄ Invertir las capas | *Muros compuestos* |
| **Losas y cubiertas compuestas** (Estructura) | la losa y el tejado en capas, paralelas a la cara de arriba en el corte; Usar en: muros, losas, cubiertas en la ventana Compuestos | *Losas y cubiertas compuestas* |
| **Ancho del Navegador** | arrastre el borde izquierdo del Navegador | *El Navegador* |
| **Alto del Navegador** | arrastre la línea justo debajo de la lista (encima de los botones y de Propiedades), en cualquier pestaña; la altura queda guardada | *El Navegador* |
| **Tipos de Línea** (Opciones ▸ Atributos de Elemento ▸ Tipos de Línea…) | continua, discontinua o símbolo; la lista con muestras en la Infobox; crear, duplicar, editar con las banderas, Pegar en el Patrón; Tamaño Modelo o Papel; quedan en el proyecto | *Tipos de Línea* |
| **Tramas vectoriales** (Opciones ▸ Atributos de Elemento ▸ Tramas…) | crear y editar las tramas: la unidad dibujada en la cuadrícula, el tamaño, la rotación, Pegar en el Patrón desde el dibujo, Restaurar de Fábrica; quedan en el proyecto | *Tramas vectoriales: crear y editar* |
| **Orden de Visualización** (Edición ▸ Orden de Visualización) | Traer al Frente, Traer Adelante, Enviar Atrás, Enviar al Fondo, Orden por Defecto: lo que queda adelante entre líneas, objetos, tramas, zonas, imágenes, cotas y textos | *Orden de Visualización* |
| **Marcador de la cota** (Definiciones de la cota ▸ Marcador) | trazo, punto lleno o hueco, flecha llena o abierta, con el tamaño de cada uno; también en PDF y DXF | *Marcador de la cota* |
| **Función Estructural** (Definiciones ▸ Clasificación y Propiedades) | Automática, Elemento Estructural o Elemento No Estructural; en el muro y la cubierta, Contar el peso en el cálculo estructural; en la cubierta, Peso de la cubierta (kN/m²) | *Qué es la Función Estructural* |
| **Para VigaWeb Pro** (Archivo ▸ Exportar ▸ Para VigaWeb Pro…) | el archivo .vigaweb del cálculo estructural, con la verificación antes de guardar | *Exportar a VigaWeb Pro* |
| **Solo la estructura y las cargas** (Archivo ▸ Exportar ▸ El modelo en IFC…, Elementos) | el IFC para el cálculo: lo mismo que lleva Para VigaWeb Pro | *Exportar en IFC para el cálculo* |
| **Fuente de los textos** (Opciones ▸ Fuente de los textos…; Fuente en las Definiciones del texto, zona, rótulo y estilo de cota; Fuente del nombre y de la escala en el Título de la vista en la lámina) | cualquier fuente instalada en la computadora (el ⌕ trae la lista); la del proyecto y la de cada elemento | *Fuente de los textos* |
| **Sombreados .pat** (Opciones ▸ Sombreados de AutoCAD) | importa los patrones de sombreado de AutoCAD (mm o pulgadas) a las tramas; quedan en el proyecto | *Sombreados de AutoCAD (.pat)* |
| **Panel** (Cantidades) | los números grandes, las barras y los ítems por etapa de obra; el clic en la línea selecciona los elementos en la planta | *El panel de las cantidades* |
| **Planilla Excel** (Cantidades) | la planilla con formato: portada, resumen, gráficos y una hoja por tabla, con filtro y totales | *La planilla de Excel, la planilla de presupuesto y el informe en PDF* |
| **Planilla de presupuesto** (Cantidades) | otra planilla, con las columnas de las que usan el SINAPI; usted completa el código, el valor y el BDI | *La planilla de Excel, la planilla de presupuesto y el informe en PDF* |
| **Informe PDF** (Cantidades) | el panel y las tablas en hojas A4 | *La planilla de Excel, la planilla de presupuesto y el informe en PDF* |
| **Insumos y Precios…** (Opciones, o el botón en el panel de Cantidades) | los precios del cemento, la cal, las arenas, la grava, el acero por diámetro, los ladrillos, la teja, las canaletas y babetas...; las dosificaciones, el hormigón por fck y las pérdidas; da el costo de los insumos en el panel, las planillas y el PDF | *Insumos y precios: el costo de la obra* |
| **fck** (Definiciones de la viga, pilar, viga de fundación, cabezal, pilote, losa y dintel) | la resistencia del hormigón (15 a 40 MPa; de fábrica, 20 MPa): cambia la dosificación y el costo | *Insumos y precios: el costo de la obra* |
| **Valor unitario** (Definiciones de la puerta, ventana y portón) | el precio de una unidad, ya con lo que lleva para montar; Todas de este tipo | *Insumos y precios: el costo de la obra* |
| **Antepecho** y **Umbral** (Definiciones ▸ Presupuesto de la ventana y la puerta) | desmarcados, la pieza sale de las cantidades y del presupuesto | *Insumos y precios: el costo de la obra* |
| **Precio por m²** (ventana Acabados) | el precio del acabado, para el costo de las cantidades | *Insumos y precios: el costo de la obra* |
| **Logotipo…** (Cantidades) | la imagen de la portada de la planilla y del informe | *La planilla de Excel, la planilla de presupuesto y el informe en PDF* |
| **IFC** (Archivo ▸ IFC (BIM) ▸ Guardar como IFC…) | el modelo BIM en el traductor elegido: IFC4 para Archicad y Revit, IFC2x3 o Reference View | *Exportar el modelo en IFC (BIM)* |
| **Importar Modelo IFC…** (Archivo ▸ IFC (BIM)) | el modelo externo (estructura, hidráulica, eléctrica) como referencia, filtrado por disciplina, clase y nivel | *Importar modelos IFC externos* |
| **Modelos IFC en el Proyecto…** (Archivo ▸ IFC (BIM)) | mostrar, opacidad, colores, posición, disciplinas, clases, niveles, capas, recargar, borrar | *Importar modelos IFC externos* |
| **Gestor de Clasificación…** (Opciones) | los sistemas de clasificación y el tipo de IFC de cada clasificación | *Clasificación de los elementos* |
| **El Cuadro de Información** (debajo de la barra de edición) | los ajustes principales de lo seleccionado o de la herramienta en una fila; **⚙ Configuración…** abre la ventana completa (OK / Cancelar); doble clic en el icono de la herramienta: la Configuración Predeterminada | *El Cuadro de Información y la Configuración* |
| **La barra de edición** (debajo de la superior) | Mover, Copiar, Rotar, Simetría, Empalme, Recortar, Extender, Dividir, Desfase, Estirar | *Editar* |

**Las herramientas** (la caja de la izquierda, en los grupos de Archicad; las de edición en la barra de edición, arriba):

| Grupo | Herramienta (tecla) | Qué hace | Dónde se explica |
|---|---|---|---|
| Modelado | **Muro** (P) | muros encadenados, por el eje o por la cara | *Dibujar*, *Muro por la cara* |
| Definiciones del muro | **Tope del muro** (Original + 1, + 2..., No vinculado) y **Desfase superior** | el muro sube por los pisos de arriba y aparece cortado en sus plantas | *Altura y base del muro* |
| Definiciones e Infobox del muro, losa, cubierta, pilar y viga | **Planta de Origen** | muestra el piso del elemento; al cambiarla, lleva el elemento a otro piso | *Altura y base del muro* |
| Definiciones e Infobox del pilar | **Tope** (Original + 1, + 2..., No vinculado) | el pilar sube por los pisos de arriba y aparece cortado en sus plantas | *Pilares y vigas* |
| Definiciones del muro | **Acabado en los extremos** (Ninguno, Al inicio, Al final, En ambos extremos) | el revoque (la capa exterior del compuesto) envuelve el extremo libre del muro: planta y cantidades | *Altura y base del muro* |
| Definiciones del muro | **Zócalo** (Tipo, Altura, Espesor, Empotrado, Lado, Material) | el zócalo en la cara, interrumpido en las puertas: 3D, corte, fachada y cantidades (metros) | *Altura y base del muro* |
| Definiciones del muro | **Babeta en el tope (tapia, pretil)** | la chapa de 1 cm con 1 cm de gotero a cada lado: 3D, corte, fachada y cantidades (metros) | *Altura y base del muro* |
| Definiciones del muro | **Ladrillo o bloque**, **Asentamiento** (de pie, acostado), **Mortero de asentamiento** (1,5 o 2 cm) | la tabla Ladrillos y bloques en las cantidades, por el área de mampostería sin vanos, estructura y dinteles | *Altura y base del muro* |
| Modelado | **Abertura** (E) | puertas, ventanas, portón, vano | *Aberturas* |
| Punto de Vista | **Corte** (C) | la línea de corte y el lado hacia el que mira | *Cortes* |
| Modelado | **Losa** (J) | losa de piso o de cielo raso, con huecos y recortes | *Losas* |
| Definiciones de la losa | **Sistema** (Maciza de hormigón, Prefabricada H8 a H25 con cerámica o EPS; en planta baja, Contrapiso) | la tabla Losas: hormigón o capa, regularización de 2 cm, área a revestir, revoque de 2 cm y pintura abajo | *Losas* |
| Modelado | **Tejado** (K) | perímetro, aleros, aguas, canalones | *Tejados* |
| Modelado | **Pilar** (⇧I) y **Viga** (⇧V) | la estructura de hormigón | *Pilares y vigas* |
| Modelado | **Escalera** (U) | escalera recta, en L o en U, por la fórmula de Blondel | *Escaleras* |
| Modelado | **Barandilla** (en el panel de la escalera) | barandilla / pasamanos en un lado de la escalera, 6 modelos; acompaña la escalera | *Escaleras* |
| Modelado | **Rampa** (⇧U) | rampa recta, en L o en U, por la pendiente (NBR 9050: hasta 8,33 %); curva, desvío, descansos y barandilla como la escalera | *Rampas* |
| Modelado | **Barandilla** (⇧H) | barandilla libre: dibujada punto a punto (curvar, crear vértice) o en el contorno de la losa; espesores de las piezas; desplazamiento del eje a la izquierda o a la derecha | *Barandilla libre y los espesores* |
| Barra de edición | **Mover** (M) | lleva la selección de un punto a otro | *Mover* |
| Barra de edición | **Mover por el grip** (paletita; Ctrl copia) | mueve o copia el elemento desde cualquier grip | *Mover y copiar por cualquier grip* |
| Barra de edición | **Alinear con Shift** (sostenido) | moviendo, copiando, tirando de un grip o dibujando: traba la dirección y alinea con el punto de otro elemento | *Alinear con Shift* |
| Barra de edición | **Copiar** (V), **Rotar** (R), **Espejar** (L) | copias, giro y espejo | *Copiar, rotar y espejar* |
| Barra de edición | **Fillet** (F), **Trim** (T), **Extend** (X) | cierra esquinas, borra tramos, extiende extremos | *Fillet, Trim y Extend* |
| Barra de edición | **Dividir** (⇧D) | parte el muro, la losa o la línea 2D en dos por la línea que lo atraviesa; también en la lámina | *Dividir* |
| Barra de edición | **Offset** (⇧O) | la paralela a una distancia; también en la lámina | *Offset* |
| Barra de edición | **Stretch** (⇧S) | estira por ventana, incluso en todos los pisos; en la lámina, las líneas de la hoja | *Stretch* |
| Documentación (Dibujo 2D) | **Línea** (⇧L), **Polilínea** (⇧P), **Rectángulo** (⇧R), **Círculo** (⇧C), **Elipse** (⇧E), **Arco** (⇧A) | el dibujo 2D | *Dibujo 2D* |
| Modelado | **Objeto** (⇧B) | coloca un elemento de la biblioteca (2D o 3D) | *Bibliotecas y Objetos* |
| Caja de herramientas | **Marquesina** (⇧X), con **F5** | marca un área; F5 muestra solo ella en 3D | *Marquesina y F5* |
| Barra superior | **Cortes 3D** | planos que recortan el modelo en la vista 3D | *Cortes 3D* |
| Archivo | **Salir** | cierra el programa; con cambios sin guardar, pregunta antes | *Salir del programa* |
| Ayuda | **Mi cuenta…** | (en el sitio y en la versión instalada) el nombre, el correo, la validez de la licencia y Cerrar sesión | *La cuenta (registro gratuito)* |
| Ayuda | **Acerca de ARKITETUS** | la versión, la fecha de creación, los créditos, el contacto (contato@arkitetus.com.br) y el botón **Apoyar a ARKITETUS** (donación, en www.arkitetus.com.br/doar) | *Salir del programa* |
| Punto caliente de la esquina | **arrastrar sobre la esquina vecina** | borra la esquina (losa, cubierta, malla, zona, trama, lote, polilínea), como en Archicad | *Borrar una esquina* |
| Archivo | **Abrir proyecto de ejemplo** | abre una copia de la casa de ejemplo, con las plantas, los cortes, el 3D y los planos | *El proyecto de ejemplo* |
| Archivo | **Abrir con doble clic** | el `.ark` abre en el programa instalado (y en la aplicación de Edge o Chrome) con el proyecto | *El archivo del proyecto (.ark) y el doble clic* |
| Archivo | **Guardar** (Ctrl+S) | guarda el proyecto y la **copia de seguridad .arkbak** en la misma carpeta; abrir el `.ark` dañado ofrece la copia | *La copia de seguridad (.arkbak)* |
| Ajustes de la losa | **Ubicación del Plano de Referencia** | Superior, Inferior, Superior e Inferior del Núcleo: el plano del desplazamiento; en 3D, la línea azul gruesa | *Losas* |
| Opciones ▸ Acabados y Tramas de imagen… | **OK** / **Cancelar** | OK guarda lo hecho en la ventana; Cancelar sale sin guardar nada | *Una sola ventana: Acabados y tramas de imagen* |
| Edición | **Buscar y Seleccionar…** (Ctrl+F, o la lupa en la barra de arriba) | selecciona por criterios (tipo, capa, nivel, espesor, altura, nombre, ID, Rectángulo de Selección), con **y**/**o**, Copiar Ajustes, Selección **+** y **−** y los conjuntos guardados en el proyecto | *Buscar y Seleccionar* |
| Infobox de la Flecha | **Selección Rápida** (o **Edición ▸ Selección Rápida**) | activada: el clic en cualquier parte selecciona; desactivada: solo el contorno; **Espacio** + clic la invierte | *Selección Rápida* |
| Archivo | **Importar…** | DXF, DWG, PDF, OBJ, STL, GLB, glTF y SKP en un solo lugar | *Importar* |
| Archivo | **Importar…** (un PDF) | la página del PDF se vuelve dibujo 2D editable (líneas, arcos, sombreados, textos y capas), en la escala elegida | *Importar un PDF como dibujo 2D* |
| Archivo | **Importar…** (el croquis, destino Croquis → planta) | el croquis de AutoCAD/ZWCAD se vuelve la planta: muros, puertas, ventanas, pisos, zonas con los nombres y el lote | *El croquis de AutoCAD se vuelve la planta* |
| Archivo | **Bibliotecas y Objetos ▸ Guardar Selección como ▸ Objeto, Puerta, Ventana** | guarda la selección en la biblioteca | *Bibliotecas y Objetos* |
| Infobox | **Superficie ▾** | el material de cada cara del elemento | *Sobreposición de Superficies* |
| Vista 3D | **Renderizar con IA…** (también en Visualización) | imagen realista por IA, sujeta a la geometría: hora del día, **luces encendidas** por lugar, descripción automática, cámara y volumetría siempre fijas (con el aviso cuando la IA las cambia), **referencia de calidad** (la foto aprobada vale para toda imagen nueva), variaciones, calidad (1K, 2K, 4K), galería; **Retocar** con marcas de color (un color y un pedido por elemento); **Ampliar (UpScale)** 2× o 4K; **Modelo** (Nano Banana Pro o 2.1); **Vídeo** de 5 a 15 s (Kling O3 Pro o Seedance 2.0, movimiento, imagen final, costo previsto) | *Renderizar con IA* |
| Visualización | **Planta humanizada con IA…** | la planta (del piso o de una imagen) se convierte en la planta de presentación coloreada, vista desde arriba: pisos por ambiente, mobiliario, jardín y sombras; el trazo original encima (paredes, textos y cotas exactos); la planta entera, sin recortar | *Planta humanizada* |
| Planta (objeto seleccionado) | **Puntos calientes de estirar** del mueble; **Tab** gira el mueble antes de colocar | cambia el ancho y el fondo en la planta (la lista de muebles en el tutorial); 90° por cada Tab | *Mobiliario paramétrico* |
| Render con IA | **⛶ Pantalla completa** (o doble clic en la barra) | la ventana ocupa todo el navegador; la esquina cambia el tamaño | *Renderizar con IA* |
| Gestor de Biblioteca | **Paisajismo** (Bibliotecas en el Proyecto) | árboles, palmeras, arbustos y setos, solo 2D; a mano o geométrico, en color o blanco y negro; planta, fachada y corte | *Paisajismo* |
| Barra de abajo | **Sobreposición Gráfica ▸ Apresentação colorida** (o el **Estilo Presentación** en una combinación) | la planta de presentación sin IA: piso por zona, sombra de las paredes y mobiliario en color; vectorial, en la lámina y el PDF | *Sobreposición Gráfica* |
| Vista 3D | **Pintor de Superficie**, **Visualización de la Superficie en Corte**, **M** (Mover) y los puntos calientes | pinta una cara (también del objeto; Shift: todo su material); el color del corte; edita directamente en 3D | *Editar directamente en 3D* |
| Capas | **Alambre** | en 3D, solo las aristas de lo que está en la capa | *Capas* |
| Modelado | **Malla** (⇧Y) | la superficie por las cotas de los puntos: el terreno, la acera, la calle; Elevar en planta y en 3D, puntos nuevos, agujero, materiales y favoritos | *La Herramienta Malla* |
| Documentación | **Retícula** (⇧E) | la línea de eje con una bola en cada extremo; los puntos calientes alargan y escalonan | *La Herramienta Retícula* |
| Edición | **Captar Parámetros** (Alt + clic), **Aplicar Parámetros** (Ctrl + Alt + clic) | el cuentagotas y la jeringa, en cualquier comando | *Captar y Aplicar Parámetros* |
| Modelado | **Conectar ▸ Operaciones de Elementos Sólidos…** | Sustracción, con extrusión, Intersección y Adición entre elementos | *Operaciones de Elementos Sólidos* |
| Vista | **Zoom** (**−**, **+**, **Ventana**, **Ajustar**, **‹**, **›**, en la barra de abajo) | aleja, acerca, amplía un rectángulo, pone el dibujo entero en la pantalla y vuelve a los zooms anteriores | *Zoom* |
| Visualización | **Vistas Estándar**, **Proyección Paralela**, **Estilos de la Vista 3D** | la cámara y el estilo de la vista 3D | *Navegar en 3D* |
| Modelado | **Editor de Puertas y Ventanas…** | tipo de puerta o ventana por sus medidas; clic en la hoja para dividir | *Editor de Puertas y Ventanas* |
| Modelado | **Abertura ▸ Tipo** (Puertas, Portones, Ventanas) | pivotante, plegable, vaivén, empotrada, con montante; portones basculante, seccional, enrollable, corredizo, batiente y pivotante; ventanas guillotina, batiente, oscilobatiente, proyectante, persiana | *Tipos de puertas, ventanas y portones* |
| Opciones | **Perfiles Complejos ▸ Gestor de Perfil…** | la sección dibujada (tramas) para muro, viga, pilar y moldura | *Perfiles complejos y molduras de techo* |
| Modelado | **Parasoles y paneles** | listones, parasoles de lamas verticales u horizontales y paneles, por la línea de dos clics; modelos listos, la lama por un perfil complejo; en metros en las cantidades | *Parasoles y paneles* |
| Modelado | **Ventana de Esquina** | la misma ventana en los dos muros de una esquina, cada una hasta el extremo, con la esquina abierta | *Ventana de Esquina* |
| Modelado | **Moldura del techo** | la moldura por el ambiente (clic dentro) o libre (las esquinas), a la altura del techo, en metros | *Perfiles complejos y molduras de techo* |
| Modelado | **Vigas de Coronación…** | las vigas en la parte superior de los muros de la planta abierta (el ancho del muro menos el revoque, 30 cm de alto), iguales a las de la herramienta Viga | *Vigas de coronación* |
| Modelado | **Vigas de Cimentación…** | las vigas de cimentación en el piso Cimentación, bajo los muros o una a una, con la armadura | *Armadura y vigas de cimentación* |
| Modelado | **Bloque sobre Pilotes** | el bloque de 1, 2, 3 o 4 pilotes por el eje del pilar bajo el cursor, en la Cimentación; medianera | *Bloques, pilotes y el dintel de cada abertura* |
| Modelado | **Lote (Límite del Terreno)**, **Convertir Polilínea en Lote**, **Revisar las Medianeras de los Bloques** | el límite del terreno, por perímetro o rectángulo, discontinuo solo en la pantalla; el tipo de cada lado; el área del terreno; el bloque de medianera solo | *Bloques, pilotes y el dintel de cada abertura* (El Lote) |
| Modelado | **Pilote excavado** | el pilote por el eje del pilar, con la cara superior en la base de la viga de cimentación | *Bloques, pilotes y el dintel de cada abertura* |
| Definiciones de la abertura | **Dintel/Contradintel** | activar y desactivar; solape o hasta el pilar; ancho; convencional, celosía o junta armada | *Bloques, pilotes y el dintel de cada abertura* |
| 3D + Capas | **Alambre** en la capa de los muros | los dinteles, contradinteles y la junta armada aparecen dentro del muro y siguen cada cambio | *Bloques, pilotes y el dintel de cada abertura* |
| Definiciones del pilar y de la viga | **Armadura (para las cantidades)** | barras longitudinales (CA-50), estribos (CA-60), recubrimiento y separación; hormigón, barras de 12 m y peso del acero | *Armadura y vigas de cimentación* |
| Modelado | **Conectar ▸ Recortar Elementos con la Cubierta…**, **Quitar Recorte con la Cubierta** | el muro llega al tejado, desde cualquier planta | *Tejados: en qué planta se sitúa* |
| Archivo | **Bibliotecas y Objetos ▸ Gestor de Biblioteca** | pestañas, carpetas, búsqueda, iconos o lista, vista previa 3D, duplicar, exportar, borrar | *Bibliotecas y Objetos* |
| Archivo | **Gestor de Biblioteca ▸ Rehacer la planta y las aristas** | el modelo importado con la planta por la vista de arriba y solo las aristas de verdad | *Modelos del 3D Warehouse sin pesar el proyecto* |
| Ajustes del objeto | **Aristas en el 3D** | enciende o apaga las líneas del objeto en el 3D | *Modelos del 3D Warehouse sin pesar el proyecto* |
| Archivo | **Gestor de Biblioteca ▸ Mobiliario** | camas, sofás, sillón, silla, mesas, baño y cocina paramétricos (Ajustes Personalizados) | *Mobiliario paramétrico* |
| Documentación | **Cota** (D) | cotas del muro, por puntos o por línea libre; de **radio** y de **diámetro** | *Cotas*, *Cota de radio y de diámetro* |
| Documentación | **Ctrl + clic** en la cota seleccionada | agrega un punto a la cadena (en una esquina, extremo, marco) o quita un punto (en la línea auxiliar) | *Cotas* |
| Documentación | **Trama** (H) | sombreado dentro de un contorno | *Trama* |
| Documentación | **Texto** (⇧T) | textos de una o varias líneas; a la izquierda, centro, a la derecha o justificado; bloque fijo (Ancho del bloque) o flexible | *Textos* |
| Modelado | **Zona** (Z) | el nombre y el área de cada ambiente | *Zonas* |
| Punto de Vista | **Alzado** (⇧F) | un punto de vista nuevo: la línea, el lado (el cursor Ojo) y el límite horizontal, infinito o limitado; los puntos calientes mueven la línea, el límite, el marcador con el texto o solo el texto | *Alzados (fachadas), como en Archicad* |
| Punto de Vista | **Detalle** (⇧W) | la región de una planta, corte o fachada ampliada a una escala propia, con pestaña para acotar y documentar; acompaña el proyecto | *Detalles* |
| Navegador | **＋** en Hojas de trabajo | un lienzo de dibujo independiente para el croquis (DXF, DWG, imagen); "Mostrar como Calco y Referencia" la pone debajo de la planta | *Hojas de trabajo* |
| Documentación | **Leyenda de acabados** (panel de la zona) | piso, pared, cielorraso, zócalo y umbral del ambiente: los símbolos con el código en el sello y las tablas en los cómputos | *Leyenda de acabados de la zona* |
| Documentación | **Rótulo** (⇧N) | el ID del elemento con una flecha | *Rótulo e ID del elemento* |
| Barra de abajo | **Visualización** (Documentación ▸ Visualización del Modelo) | las Opciones de Visualización del Modelo: la puerta y la ventana enteras, con o sin el sello, solo el vano u ocultas, y el sello de la zona, en combinaciones; cada vista guardada con la suya | *Opciones de Visualización del Modelo* |
| Documentación | **Manija y tirador** (Definiciones de la puerta) | la manija o el tirador de la puerta (palanca, pomo, tubular, asa, cazoleta, antipánico) y el acabado, en el 3D y en las vistas | *Aberturas* |
| Documentación | **Nivel** (⇧Q) | cota de nivel: en la planta (el marcador redondo) y en el corte/fachada (el triángulo) | *Cota de nivel* |
| Documentación | **Imagen** (⇧G) | la imagen (JPG, PNG, WEBP...) en planta, corte, fachada y lámina: recortar, escalar, rotar | *Imágenes, tramas de imagen y texturas 3D* |
| Proyecto | **Tramas de imagen…** | la biblioteca de imágenes que se repiten: tramas y texturas 3D, la carpeta TEXTURAS | *Imágenes, tramas de imagen y texturas 3D* |
| Acabados y tramas de imagen | pestaña **Tramas de imagen**: **Nueva**, **Del ordenador…**, **Renombrar**, **Borrar** | una sola ventana con las dos pestañas; renombra cualquier trama, también las del programa | *Imágenes, tramas de imagen y texturas 3D* |
| Punto de Vista | **Perspectiva** (⇧K) | pone la cámara del 3D por la planta | *Vista 3D* |
| Panel del 3D | **Ojo azul** de la perspectiva / **también en el Mapa de Vistas** | guarda la perspectiva en el Mapa de Vistas, con las Definiciones de Vista (capas, sobrescritura, Estilo 3D) | *La perspectiva en el Mapa de Vistas* |
| 3D | **Caminar** (panel del 3D) | entra en la casa: doble clic en el piso, arrastrar mira alrededor, W/S camina | *Vista 3D* |
| Documentación | **Medir** (⇧M) | la distancia entre dos puntos | *Medir distancia* |
| SKETCH | **Seleccionar** (Espacio), **Línea** (L), **Rectángulo** (R), **Círculo** (C), **Push/Pull** (P), **Goma** (E), **Mover** (M), **Rotar** (Q), **Balde** (B), **Cinta métrica** (T), **Chaflán** (J), **Empalme** (K), **Sígueme** (S), **Componente** (G), **Grupo** (Ctrl+G), **Órbita** (O), **Mano** (H), **Encuadrar** (F) | el modelado libre del mobiliario, en la pestaña SKETCH | *SKETCH* |

**Encima del dibujo, a la derecha:** **┄ Línea guía** (pone una guía), **👁** (muestra y oculta las guías) y
**✕** (borra las guías de la vista) — vea *Líneas guía*.

**Las pestañas, encima del dibujo:** **Planta**, **3D**, **SKETCH** y la **vista abierta** (el corte, la fachada,
el plano...) — las otras se abren desde el **Navegador**. En la planta, la lista **Vista automática / Planta / Cubierta** elige cómo se ve el
piso con tejado (vea *Tejados*).

**La barra de abajo:** a la izquierda, el estado (muros, aberturas, cortes, el osnap del momento y la posición
del cursor); justo después de la posición del cursor, las herramientas de la pantalla — la **Sobreposición** (vea *Sobreposición
Gráfica*), el **Calco** (vea *Calco y Referencia*) y la **Escala**.

**La escala (en la barra de abajo):** un selector solo, que vale para la vista abierta — en la **planta**
muestra y cambia la **escala de la planta**; en un **corte** o una **fachada** (y en su documentación), la
**escala de cortes y fachadas**. El nombre al lado dice cuál es. En el **plano** y en el **3D** desaparece: en
la hoja, cada vista tiene su escala (en la tabla *Vistas en esta hoja*). Las tramas "de papel" y los textos y
marcas de las cotas salen del mismo tamaño impreso en cualquier escala.

**El panel derecho:** *Seleccionado* (solo con el Cuadro de Información oculto — mientras se ve, lo seleccionado
se edita en el Cuadro y en **⚙ Configuración…**), *Herramienta* (las opciones de la
herramienta activa) y *Proyecto* — con **Manual**, **Información del Proyecto…**, **Acabados…**, **Tramas de imagen…**,
**Cantidades…**, la altura del piso y las escalas. Cada uno tiene su sección en este manual.

### Plantillas: empezar un proyecto por su estándar

La **plantilla** es su punto de partida — como el *.tpl* de Archicad: los pisos, las capas y combinaciones, los
estilos de cota, los acabados, las tramas de imagen, los bloques, la **Información del Proyecto**, las escalas,
los planos con la carátula y las hojas de trabajo, listos para cada proyecto nuevo.

**Crear una plantilla:**

1. Arme (o abra) un proyecto con todo como usted quiere empezar.
2. **Guardar como** → en la ventana, en **Plantilla**, dele el **nombre** (por ejemplo *Vivienda estándar*).
3. Marque **Llevar el dibujo junto** solo si la plantilla debe traer muros, losas y cortes (por ejemplo, un lote
   con el muro ya dibujado). Desmarcado, van solo las configuraciones.
4. **Guardar como plantilla**: el archivo va a la carpeta **Documentos\ARKITETUS\TEMPLATES** (en el programa instalado). El
   proyecto abierto sigue igual.
5. O **📁 Guardar la plantilla en…**: se abre la ventana de guardar de Windows y usted elige la **carpeta** y el
   **nombre** del archivo (un pendrive, la carpeta de red de la oficina, OneDrive...). Para empezar un proyecto
   con ella: **Nuevo** → **Elegir un archivo de plantilla…**.

**Empezar por una plantilla:**

1. **Nuevo** → la ventana muestra **Proyecto en blanco** y las plantillas de la carpeta.
2. Haga clic en la plantilla. El proyecto nuevo nace como una **copia** de ella — la plantilla no cambia.
3. El proyecto aún no tiene archivo: **Guardar** pregunta dónde grabarlo.

> [!CONSEJO]
> **Elegir un archivo de plantilla…** abre una plantilla guardada en cualquier carpeta (un `.arkt`
> de un colega, por ejemplo). **Abrir la carpeta TEMPLATES** muestra la carpeta en Windows, para copiar,
> renombrar o borrar plantillas.

## Dibujar con precisión

Osnap, medidas escritas, ortogonal, polar y líneas guía: el cursor va exactamente donde usted quiere.

### Osnap (los puntos que atraen el cursor)

El menú **Osnap ▾**, arriba, activa y desactiva cada tipo de punto:

| Punto | Qué atrae |
|---|---|
| **Endpoint** | los extremos y las esquinas: de los muros (el eje y las **esquinas de las caras**: la arista, la esquina interior, el encuentro en L y en T, la punta suelta, el marco), líneas, polilíneas, losas, cubiertas, pilares, vigas (el eje y las esquinas), escaleras, barandas, rejillas, zonas dibujadas, tramas, objetos de la biblioteca pieza por pieza, imágenes, el punto del texto y el dibujo generado en el corte |
| **Midpoint** | el medio de cada tramo |
| **Centro** | el centro del círculo, la elipse, el arco y el muro curvo |
| **Perpendicular** | el pie de la perpendicular desde el punto anterior |
| **Nearest** | cualquier punto encima de una línea o de una cara |
| **Intersección** | el cruce de dos líneas cerca del cursor: cara con cara, línea con línea, los ejes de la rejilla, la cara de la viga, el lado de la losa, el dibujo de la vista en el plano |

Cerca de uno de esos puntos aparece su marca, y la franja de abajo muestra el nombre (*snap endpoint*, por
ejemplo). La elección queda guardada en la computadora. El osnap vale en **todos** los comandos que piden puntos — medir,
acotar, dibujar, mover, copiar, rotar, espejar, muro, escalera, corte, texto — en la planta, en los cortes, en las fachadas y en
los planos, siempre que el tipo de punto esté activado en el menú. Las **esquinas de las caras de los muros** atraen en todos
(desde el 30/11/2026). Dibujando el **Muro por el eje** (o estirando su punta), la punta del **eje** de otro muro, cuando está
al alcance, gana a la esquina de la cara: es la que une los dos muros. El **dibujo 2D**, la **losa**, la **zona**, la **trama**
y la **cota** toman también el medio y cualquier punto de la cara. En **3D**, el **Medir** y las ediciones toman la punta y el
medio de las aristas visibles (muros, losas, objetos de la biblioteca, mobiliario). En **Medir**, mantener **Alt** desactiva el
osnap en ese clic.

**Lo que atrae** (desde el 09/12/2026): además de muros, losas, cubiertas, pilares, vigas, bloques y pilotes, escaleras, barandillas, mallas, zonas, tramas, imágenes, textos, retículas, el lote y el dibujo 2D, también **el pilar y el muro de otro piso que aparecen cortados en la planta** (el pilar de la Planta baja con la Base en −30 cm en la planta de la Cimentación, el muro que sube), **las cotas** (la línea de cota y las líneas auxiliares; con la herramienta Cota mantienen la alineación de siempre), **las etiquetas** (la punta, el codo y la flecha), **la cota de nivel** y **el mobiliario del SKETCH** en la planta. Con el **Calco y Referencia**, el piso de referencia también atrae.

**Encima de un punto, vale ese punto:** dentro del radio, el extremo gana al punto medio y al centro (la prioridad de siempre); pero con el mouse **encima** de otro punto (el medio del lado del pilar, el centro) y el extremo elegido bastante más lejos, vale el que está bajo el mouse, como en AutoCAD. El extremo del eje del muro sigue ganando a la esquina de la cara, para que los muros se unan.

### Seleccionar lo que está debajo (Tab)

Cuando un objeto está debajo de otro — la losa de cielo raso debajo del tejado, un muro debajo de una
cota —, el clic toma el de arriba. Para llegar al de abajo, como en Archicad:

1. Detenga el ratón sobre el lugar.
2. Pulse **Tab**. El siguiente objeto bajo el cursor queda **resaltado en rosa**, y la franja de arriba
   dice qué es ("Losa de cielo raso (2 de 3)").
3. **Tab** de nuevo pasa al siguiente; **Shift+Tab** vuelve.
4. **Clic** para seleccionar el resaltado (con Shift, se suma a la selección).

Mover el ratón o pulsar Esc desiste. Funciona también mientras se eligen los objetos en Mover, Copiar,
Rotar y Espejar.

**Con el ratón sobre la medida azul de una puerta o ventana**, el Tab hace otra cosa: abre ese número
para que usted **escriba la distancia** hasta el muro, sin tener que acertar el clic en el texto. Solo
cuando no hay medida ni cota bajo el cursor pasa a cambiar de elemento.

### Buscar y Seleccionar (Ctrl+F)

La paleta **Buscar y Seleccionar** de Archicad: selecciona los elementos por **criterios** (el tipo, la capa, el nivel, el
espesor, la altura, el nombre, la ID, el Rectángulo de Selección), en vez de hacer clic uno por uno. Queda abierta sobre el
dibujo mientras trabaja.

1. Ábrala por **Edición ▸ Buscar y Seleccionar…**, con **Ctrl+F** o con el botón de la lupa en la barra de arriba (junto a Rehacer).
2. En **Nombre del Conjunto de Criterios**, elija uno listo: **Todos los Elementos**, **Todos los Elementos 2D** (líneas, textos,
   cotas, tramas, imágenes, rótulos, rejillas, cortes, alzados) o **Todos los Elementos 3D** (muros, puertas y ventanas, losas,
   cubiertas, pilares, vigas, escaleras, barandas, zonas, mallas, objetos).
3. O arme la lista: la primera fila es siempre el **Tipo de Elemento** (es / no es). En **Añadir…**, elija otro criterio (Capa,
   Nivel, ID del elemento, Nombre, Espesor, Altura y, si hay Rectángulo de Selección en la planta, Rectángulo de Selección
   dentro/fuera). Cada fila tiene el operador (es, no es, contiene, =, ≠, >, <) y el valor, en la unidad del proyecto.
4. Entre las filas, **y** u **o**. La **y** une más fuerte, como en la cuenta: *Muro y Planta baja o Losa* toma los muros de la
   planta baja y todas las losas. **Quitar** borra la fila elegida (haga clic en ella antes; la primera queda).
5. **Copiar Ajustes**: seleccione un elemento en el dibujo y haga clic — los valores de las filas pasan a ser los suyos (el tipo,
   la capa, el espesor...). Para hallar *todos los muros iguales a este*: Añadir ▸ Espesor, seleccionar el muro, Copiar Ajustes.
6. Haga clic en **+** (Selección) para **sumar** a la selección lo que cumple los criterios, o en **−** para **quitarlo**. Abajo,
   **Seleccionados** (cuántos están seleccionados) y **Editables** (cuántos de ellos están en la vista abierta, en capa visible y
   desbloqueada).
7. **Guardar como…** guarda la lista con un nombre, **en el proyecto** (va en el archivo); **Renombrar…** y **✕** cambian el
   nombre o borran el conjunto guardado. Los tres listos no se cambian.

Como en Archicad, la búsqueda mira solo la **vista abierta** (el nivel de la planta, la hoja, el corte): lo que está en **capa
oculta o bloqueada** queda fuera. Después de la selección vale todo lo de antes: Mover, Copiar, Supr, la ventana Ajustes,
cambiar la capa.

### Seleccionar todo de una vez (Ctrl+A)

El **filtro de selección** de Archicad: el **Ctrl+A** no toma todo a ciegas — toma lo que tiene sentido
en el momento.

| Situación | Qué toma el Ctrl+A |
|---|---|
| **Una herramienta activa** | todo de su tipo: con **Muro**, todos los muros; con **Abertura**, todas las puertas y ventanas; con **Losa**, **Tejado**, **Zona**, **Cota**, **Texto**, **Trama** o **Corte**, igual; con cualquier herramienta de **Dibujo 2D** (Línea, Polilínea, Rectángulo, Círculo, Elipse, Arco), todo el dibujo 2D |
| **Algo ya seleccionado** | los **semejantes**: un muro seleccionado trae todos los muros; un círculo trae todo el dibujo 2D; muro + texto traen los dos tipos |
| **Sin comando y sin selección** | todo lo que se puede seleccionar en el piso |

Lo que está en una **capa bloqueada u oculta queda fuera** — así se usa la capa para proteger lo que no
se quiere tocar. En el **plano**, el Ctrl+A toma el dibujo de la hoja (líneas, textos, tramas y cotas),
no las vistas.

Después vale todo lo que ya valía para una selección: **Mover**, **Copiar**, **Rotar**, **Espejar**,
**Supr**, cambiar la capa, cambiar la trama, la jeringa.

### Ventana de selección

Sin comando (o en Mover, Copiar, Rotar y Espejar, mientras elige los objetos), haga clic en el vacío y
arrastre:

- **hacia la derecha** — ventana **azul**, contorno continuo: toma solo lo que esté **entero dentro**
- **hacia la izquierda** — ventana **verde**, discontinua: toma **todo lo que toque**

Con **Shift** la ventana se suma a la selección. Hacer clic en el vacío sin arrastrar limpia la selección.

La ventana vale igual **en el plano**: así se toma de una vez un sello importado de DXF, que entra
explotado en cientos de piezas.

### Cursor

Sobre el área de dibujo el cursor es la cruz de AutoCAD: una línea horizontal y una vertical cruzando
la pantalla, con el cuadradito en el centro.

- En los comandos que **eligen objetos** — Fillet, Trim, Extend, y Mover, Copiar, Rotar y
  Espejar mientras usted selecciona — la cruz desaparece y queda **solo el cuadradito**: es la señal de
  que hay un comando esperando que haga clic en un objeto. Cuando el comando pasa a pedir puntos, la
  cruz vuelve.
- **Imán en los grips**: al acercarse a un grip (los cuadraditos azules de lo que está seleccionado),
  el cursor **salta a su centro** y queda allí hasta que aleje el ratón. Haciendo clic en ese momento,
  toma el grip.

### Escribir medidas

Mientras dibuja un muro o mueve algo, **empiece a escribir un número**: se abre una caja junto al
cursor. La **dirección es la del ratón** (con el ortogonal activado, solo derecha, izquierda, arriba o
abajo) y **Enter** confirma. Esc cierra la caja sin aplicar.

La caja tiene también un campo de **ángulo**. Llegue a él con **Tab**, o escriba directo en el formato
de AutoCAD: `300<45` es 300 en la unidad actual a 45°. Si escribe solo el ángulo, la dirección queda
fija y el largo viene del ratón. El ángulo es **absoluto**: 0° apunta a la derecha y crece en sentido
antihorario (90° es hacia arriba, 180° hacia la izquierda). La tecla **<** abre la caja ya en el campo
de ángulo.

### Ortogonal y polar

El programa **siempre abre** con el **ortogonal desactivado** y el **polar activado** (lo que quedó la última vez no cuenta).

Con el **ortogonal** activado, solo derecha, izquierda, arriba y abajo. Desactivado, entra el
**polar**: cuando el ratón pasa cerca de un múltiplo del paso elegido arriba (5°, 10°, 15°, 30°, 45° o
90°), la línea se pega a ese ángulo y aparece un rayo punteado verde con el valor. Con los dos
activados, manda el ortogonal y el botón Polar queda apagado.

### Líneas guía

Es la *línea guía* de Archicad. De cada extremo de muro salen tres alineaciones invisibles: la
horizontal, la vertical y la prolongación del propio muro. Cuando el cursor se acerca a una de ellas el
punto se pega allí y aparece una **línea discontinua azul**, saliendo de un anillo en el extremo que
sirvió de referencia. La franja de abajo muestra `snap alinhamento`.

El caso que más ayuda: usted subió por la izquierda, cruzó por arriba y ahora baja por la derecha. El
ortogonal ya fija la dirección en vertical; la guía horizontal sale del extremo donde empezó el muro.
Lo que se pega es el **cruce de las dos** — entonces el muro termina en la alineación exacta y, al girar
a la izquierda, el encuentro cierra perfecto.

Sin dirección fijada (ortogonal desactivado, o en el primer punto de un muro), el punto se proyecta en
la guía más cercana; si dos guías transversales están cerca, vale el **cruce de las dos** — es la
manera de acertar a la primera una esquina que aún no existe. Las guías también funcionan al estirar un
extremo por **grip**.

El **osnap sigue delante**: cerca de un extremo de verdad, manda el endpoint. El botón **Guías** de
arriba (tecla **G**) desactiva todo esto, y la elección queda guardada.

### Líneas guía (las que usted pone y quedan)

Son las *líneas guía* de Archicad: rectas infinitas, **naranjas y discontinuas**, que usted coloca donde
quiera y que **atraen el cursor** mientras dibuja. No las confunda con las *Guías* de arriba (tecla G),
que aparecen y desaparecen solas. Funcionan en la **planta** y en los **planos**.

**Crear:**

- Haga clic en **┄ Línea guía** en la barra de la esquina superior derecha del dibujo. Pase el ratón
  sobre la **cara** de un muro, su **eje**, el **lado** de una línea, rectángulo, losa, tejado o zona —
  la vista previa de la guía aparece **alineada a él**, en su dirección (horizontal, vertical o
  inclinada) — y haga clic. Lejos de todo, la guía sale **horizontal** pasando por el punto (o por un
  extremo/medio del osnap); con **Shift**, **vertical**.
- O, como en Archicad, **arrastre desde las pestañas naranjas en los bordes del dibujo**: la de la
  izquierda trae una guía vertical, la de arriba una horizontal. Soltando cerca de una cara o lado, se
  alinea a él; soltando fuera del dibujo, desiste.
- En la **planta** y en la **hoja de trabajo**, la guía también se fija en los **ejes del origen** (las flechas X e Y del 0,0): cerca del
  eje X nace horizontal exactamente en y = 0; cerca del eje Y, vertical en x = 0 — haciendo clic con la
  herramienta o arrastrando desde la pestaña. El punto **0,0** también atrae el cursor, como un extremo.
- **En el plano**, la guía se alinea a los **cuatro bordes del papel**, al **marco** (cuando está
  activado), a los dibujos de la hoja, al **marco de las vistas** y a las
  **caras de los muros dentro de las vistas** — es la manera de alinear dos plantas lado a lado y de
  dibujar encima del borde de la hoja.

**Usar:** con cualquier herramienta (muro, línea, cota, losa…), el cursor se pega a la guía, al **cruce
de dos guías** y al cruce de una guía con una cara o lado (marca de cruce en el punto).

**Mover y copiar por el asa** (como en Archicad, y **sin necesitar ningún comando**):

1. **Pase el cursor sobre la guía.** Encima de ella aparece un **asa redonda con la cruz de mover**, y
   el cursor del ratón se vuelve la cruz de arrastrar. Es la señal de que está en la mano.
2. **Pulse el asa y arrastre.** La guía acompaña al ratón, siempre en su dirección, pegándose a las
   caras y esquinas por el osnap. Sale una línea con la **distancia** recorrida, y la posición antigua
   queda marcada en naranja claro. Suelte donde quiera.
3. Para la **medida exacta**, pulse **Tab** en medio del arrastre: la caja abre ya con la distancia
   recorrida, seleccionada — **Enter** confirma, o escriba otro valor y **Enter**.
4. Para **copiar** en vez de mover, dé **un toque en Ctrl** durante el arrastre (la franja de arriba
   pasa a decir *Copiando* y la medida queda verde). Después del Ctrl, el **Tab** escribe la distancia
   de la copia: la guía original queda donde estaba y la paralela nace a la distancia pedida.
5. **Esc** en medio del arrastre devuelve la guía a donde estaba. Soltar quieto, sin arrastrar, no hace
   nada.

El asa solo aparece cuando no hay comando activado y cuando el cursor no está encima de un **grip** o
de una **medida azul** — lo que está seleccionado sigue teniendo la preferencia.

**Copiar por una distancia, sin arrastrar:** detenga el ratón sobre una guía y **empiece a escribir el
número**. La caja de distancia se abre sola:

- **Enter** crea una **paralela** a esa distancia, **del lado en que está el ratón** — pase el ratón al
  otro lado de la guía antes de escribir y la paralela sale hacia allá;
- **Shift+Enter** **mueve la propia guía** esa distancia, en vez de copiar;
- **Esc** desiste.

Con la herramienta **┄ Línea guía** activada vale lo mismo, con una diferencia: allí el **clic** encima
de una guía la **borra** (es la manera de limpiar), y el arrastre sigue moviendo.

Así se marcan los ejes de una alineación: ponga la primera guía en una cara, escriba `300` y Enter, y
la paralela nace a 30 cm. La distancia sigue la **unidad** de arriba (cm, m o mm).

**Mostrar, ocultar y borrar:**

- **👁** muestra u oculta las guías. Ocultas, **no atraen** el cursor. La elección queda guardada.
- Con la herramienta **┄ Línea guía** activada, pase el ratón sobre una guía (queda roja) y **haga clic
  para borrarla**.
- **✕** borra **todas** las guías de la vista. **Ctrl+Z** deshace cualquiera de estas.

Cada piso tiene sus guías y cada plano las suyas; se guardan con el proyecto y **no salen** en la
impresión, en el PDF ni en el SVG.

### Unidad

La unidad se elige arriba (**cm**, **m** o **mm**) y vale para todo lo que se escribe y todo lo que se
muestra. La coma decimal funciona: `2,5` en metros se vuelve 2500 mm. Por dentro el programa guarda
siempre milímetros.

### Unidades del proyecto (trabajo y cotas)

Como las *Unidades de Trabajo* y las *Unidades de Cotas* de Archicad. En el panel **Proyecto**, haga clic en **Unidades…**:

- **Unidades de trabajo** — para dibujar y escribir (la regla, el cursor, los campos del panel y la medida en
  vivo): la **unidad** (m, cm o mm — es el mismo selector de arriba) y los **decimales** (0 a 4; *automático* es
  lo de antes: mm sin decimales, cm con 1, m con 3, sin los ceros del final). Con un número elegido, los valores
  salen siempre con esos decimales (285,350).
- **Unidades de las cotas** — el valor escrito en las cotas de la planta, los cortes y las fachadas, en la
  pantalla, en el plano, en el PDF y en el **DXF** (la cota del AutoCAD mide en la misma unidad, con los mismos
  decimales): la **unidad** (m, cm o mm) y los **decimales** (0 a 4). El estándar es **metro con 2 decimales** (2,85).

**Paso a paso — cotas en centímetros con un decimal:** Proyecto → **Unidades…** → en *Unidades de las cotas*,
Unidad **centímetro** y Decimales **1**. La cota de 2,8535 m pasa a **285,4**. **Volver al estándar** lo
deshace; **Ctrl+Z** también. La elección queda **en el proyecto** (va con el archivo).

### Medir distancia

**⇧M** (o el botón **Medir**, en Documentación) mide la distancia entre dos puntos — sin dejar nada en
el proyecto.
1. Haga clic en el **primer punto** y en el **segundo**. El **osnap** atrae a esquinas, medios y bordes
   de muros, losas, líneas, el dibujo del corte... Con **Alt** pulsado, el punto es donde está el ratón
   (sin osnap). El ortogonal no fija la regla.
2. La regla queda en pantalla, con la **distancia**, el **ΔX** y el **ΔY** (en la vista, el **ΔZ**, la
   diferencia de altura) y el **ángulo**. El aviso de abajo repite los números.
3. El siguiente clic empieza una medida nueva. **Esc** borra la regla.

Vale en la planta, en el corte, en la fachada y en el plano. En la **vista 3D**, es el botón **Medir
distancia** del panel (vea Vista 3D).

## Editar

Mover, copiar, rotar, espejar, estirar y recortar — por los grips y con la alineación del Shift.

### Mover

- **Muro**: los muros que lo tocan acompañan — la sala crece o disminuye en vez de que el muro se suelte. Para desplazar
  **solo** el muro, use el **Mover (✥)** de la paletita de su grip (abajo).
- **Puerta y ventana**: se deslizan a lo largo del muro. Arrastradas con el ratón encima de otro muro,
  **cambian de muro**. Con distancia escrita, solo se deslizan.
- **Corte**: la línea entera se desplaza.
- **Imagen**: se mueve entera, en la planta y en la lámina (el logotipo del cajetín también); la **cota de nivel**, la **baranda libre** y el **lote**, igual.

### Alinear con Shift (como en Archicad)

Para dejar una cosa **alineada** con otra sin medir: sostenga **Shift** mientras mueve, copia, tira de un grip
o dibuja — vale para cualquier elemento, 2D o 3D.

1. Empiece el movimiento como siempre: **M** (o Copiar, o tome un **grip**), haga clic en el **punto base** y
   lleve el mouse en la **dirección** en que el objeto debe ir (a la derecha, por ejemplo).
2. **Sostenga Shift.** La dirección se traba — aparece una **línea naranja de trazos** por el origen — y el
   objeto solo anda por esa línea (como un *ortho* en la dirección elegida; se pega al ángulo polar más cercano,
   o a la dirección del muro, en el grip).
3. Con Shift sostenido, **lleve el mouse a un punto de otro elemento** — el extremo de un muro, la esquina de
   una losa, el medio de una línea (el osnap lo marca). El destino es la **proyección de ese punto en la línea
   trabada**: una línea punteada une el punto al destino. El objeto queda **alineado** con él.
4. **Haga clic** (todavía con Shift) para confirmar. Si suelta Shift antes, la traba sale.

Ejemplo: mover un muro a la derecha hasta alinearlo con el extremo de otro muro más arriba — M, punto base,
mouse a la derecha, Shift, mouse en el extremo del otro muro, clic. La barra de abajo muestra *alineado (Shift)*
mientras la traba vale.
### Grips

![Un muro seleccionado: los grips azules en el dibujo y sus propiedades en el panel de la derecha.](manual/parede-selecionada.jpg?v=590f8240)

Seleccione un muro y aparecen tres cuadraditos azules: los dos **extremos** y el **medio** — en su **línea de referencia** (el eje, o la cara por la que se dibujó; vea *Muro por la cara*). Pasando el
ratón sobre uno de ellos queda rosa; tomándolo, queda rojo.

- **Grip del extremo** — estira el muro. Arrastre y suelte, o haga clic, suelte y haga clic en el
  destino. Osnap, ortogonal y polar funcionan desde el extremo que queda quieto.
  - Cerca de la **dirección en la que se dibujó el muro**, el extremo se pega a ella (aparece el rayo
    "dirección del muro"). Esto vale **incluso con el ortogonal activado**, para no torcer un muro
    inclinado.
  - Manteniendo **Ctrl**, el extremo queda fijado en esa dirección, esté donde esté el ratón.
  - **Escribir** un número da el **nuevo largo** del muro. Con **+50** o **-50**, suma o resta del largo
    actual, manteniendo la dirección.
- **Grip del medio** — mueve el muro entero (y los otros que estén seleccionados).

El muro que comparte el extremo arrastrado va junto y la esquina sigue cerrada — lo que puede inclinar ese otro muro.
Puertas y ventanas quedan a la misma distancia del extremo que no se mueve.

**En la paletita del grip del medio del muro:** **Desplazar arista** lleva los muros conectados (la esquina sigue cerrada); el
**Mover (✥)** lleva solo el muro (y lo que esté seleccionado), y los conectados quedan donde estaban. Por eso la antigua casilla
*Al mover o estirar un muro, llevar los muros conectados a él* salió del panel (11/11): la elección está en la paletita.

### Mover y copiar por cualquier grip — como en Archicad

Todo elemento seleccionado (muro, losa, cubierta, viga, escalera, corte, cota, texto, línea, círculo...)
puede **moverse** — y **copiarse** — por el grip, sin cambiar de herramienta.

**Paso a paso:**
1. Seleccione el elemento (o varios) y haga clic en un **grip**: se abre la **paletita** al lado.
2. Haga clic en el botón **Mover** (las cuatro flechas). En los grips que antes no tenían paletita (la
   punta del muro, la esquina de la línea, el centro del círculo, el texto, la cota...), el primer botón,
   **Editar**, es el de siempre (estirar la punta, mover la esquina...) y ya viene marcado.
3. Lleve el cursor: el elemento entero (toda la selección) se mueve, con el osnap, el ortogonal y las guías.
4. Para **copiar**, dé **un toque en Ctrl**: aparece un **+** al lado del cursor. Otro toque en Ctrl (o el
   **Esc**) apaga la copia y vuelve a mover.
5. Haga clic en el lugar: mueve (o deja la copia ahí, con el original en su lugar). Un segundo **Esc** desiste;
   **Ctrl+Z** deshace.

En la **escalera**, el botón Mover que ya tenía hace lo mismo (y la copia lleva sus barandillas).

### Borrar una esquina (losa, cubierta, malla, zona, trama, lote, polilínea)

Como en Archicad, no hay botón para borrar esquinas: **arrastre la esquina sobre la esquina vecina**.

1. Seleccione la losa (o la cubierta, la malla, la zona dibujada, la trama, el lote, la polilínea).
2. Tome el **punto caliente de la esquina** que va a salir (haga clic en él, o mantenga y arrastre).
3. Llévelo a la **esquina de al lado** (la de antes o la de después en el contorno): el osnap se pega a ella,
   aun con el Ortogonal o el Polar activados, y la vista previa ya muestra el contorno sin la esquina.
4. Haga clic (o suelte): la esquina arrastrada **desaparece**, y sus dos bordes se vuelven uno.

El lado que queda guarda sus ajustes (en la cubierta: el alero y el hastial). Un contorno con **3 esquinas**
no pierde esquina (quedaría sin área), y la polilínea abierta queda con 2 puntos como mínimo. Soltada en
cualquier otro lugar, la esquina solo cambia de lugar, como antes. **Ctrl+Z** devuelve la esquina.

**El contorno más pequeño** (17/12/2026): la losa, la trama, la zona, la cubierta y los otros contornos aceptan hasta **0,01 m²** (10 × 10 cm)
al arrastrar las esquinas o al cerrar el dibujo; por debajo aparece *El contorno quedaría sin área.* (antes el límite era 0,1 m²).

### La paleta del borde (crear vértice, curvar) — como en Archicad

En la **losa** y en la **cubierta**, la paletita se abre también en el grip de **esquina**, con el botón
del **hueco** (vea Losas y Tejados).

Tome el **grip del medio de un lado** — de una línea, una polilínea, un muro, una losa, una cubierta o
una zona — y aparece a su lado una **paletita con tres botones**:

| Botón | Qué hace |
|---|---|
| **↑ Mover el borde** | lo de siempre: el lado se mueve entero, llevando las dos esquinas (en el muro, mueve el muro) |
| **∧ Insertar vértice** | el borde se vuelve **dos**: el vértice nuevo va donde haga clic. La línea se vuelve polilínea; el **muro se vuelve dos muros**, unidos en el punto |
| **⌒ Curvar el borde** | el borde se vuelve un **arco** que pasa por los dos extremos y por el punto que marque |

El modo empieza en **Mover** — quien no abra la paleta sigue dibujando como antes — y el **último elegido
queda guardado** para la próxima vez, como en Archicad. La vista previa muestra la V o el arco mientras
mueve el ratón; **Esc** desiste.

**En el muro, insertar vértice parte el muro en dos.** El muro nuevo hereda espesor, altura, trama,
prioridad y acabados, y cada **puerta o ventana** queda en el pedazo en que cayó su **centro** (las que
ya no quepan se quitan, con aviso). Si el muro era **curvo** y suelta el vértice **encima del arco**, los
dos pedazos siguen curvos; sacando el vértice del arco, los dos salen rectos.

**Curvar vale en la losa y en la zona también.** La losa con un borde curvo sale curva en la planta, en
el corte y en la fachada, y el **área** del panel ya cuenta la panza del arco. En la **cubierta** el botón
queda desactivado: el alero, el hastial y la caída de cada agua se miden lado a lado, en el polígono
recto.

**La trama y la zona siguen el arco.** Aplicando una trama o una zona dentro de un rectángulo (o de una
polilínea, o de una losa) que tenga un **borde curvo**, el relleno y el área van **hasta el arco** — no
se detienen en la cuerda.

### Copiar, rotar y espejar

Valen para **cualquier cosa**: muro, puerta, ventana, línea de corte y objeto 2D, juntos en la misma
selección. Hay dos maneras de elegir lo que se va a transformar:

- **Seleccione antes** y llame el comando: va directo a los puntos.
- **Llame el comando sin nada seleccionado** (vale también para **Mover**): haga clic en los objetos,
  uno por uno — cada clic **suma** a la selección, **Shift**+clic quita, y la ventana también suma.
  Cuando termine, haga clic con el **botón derecho** (o pulse **Enter**). Botón derecho sin nada
  seleccionado termina el comando; **Esc** desiste.

Después:

- **Copiar** (V) — haga clic en el **punto base** y en el **destino**. El comando **sigue activo**: cada
  clic nuevo deja una copia más, como en AutoCAD. La distancia se puede escribir. **Esc** termina.
- **Rotar** (R) — como en Archicad, en **tres puntos**: el **centro de giro** (1), el **brazo de
  referencia** (2) y **hacia dónde va el brazo** (3). En el centro aparece el **transportador**; el brazo de
  referencia queda lleno, el nuevo discontinuo, y el **ángulo** aparece junto al cursor.

  **Paso a paso — girar 30°:**
  1. Seleccione lo que va a girar (o apriete **R**, haga clic en los objetos y **Enter**).
  2. Haga clic en el **centro** (1) — una esquina del objeto, por ejemplo (el osnap la toma).
  3. Haga clic en el **segundo punto** (2) — la esquina opuesta, la punta de una línea, cualquier punto: es el brazo.
  4. Escriba **30** y **Enter** — el giro es a partir del brazo (positivo = antihorario). O haga clic en el destino (3).

  **Paso a paso — alinear un lado con una línea (o con la arista de una losa, la cara de un muro):**
  1. Lleve una esquina del objeto a la punta de la línea (Mover).
  2. **Rotar**: haga clic en esa esquina (1), después en la **otra esquina del mismo lado** (2).
  3. Haga clic en **cualquier punto de la línea** (3) — su punta o su medio, el osnap lo toma: el lado queda alineado.

  **Esc** vuelve un paso (del destino al brazo). Con el **ortogonal** encendido, el destino anda de 90 en
  90°; apáguelo (**O**) para alinear con una línea inclinada.
- **Espejar** (L) — haga clic en los **dos puntos del eje**. El eje aparece discontinuo cruzando la
  pantalla, y el ortogonal y las líneas guía ayudan a dejarlo exactamente vertical u horizontal. Por
  defecto el original **queda en su lugar** y nace la imagen espejada; la casilla *Al espejar, mantener
  el original en su lugar* desactiva esto.

Copiar un **muro lleva junto sus puertas y ventanas**, en la misma posición. Espejar **invierte el lado
de apertura** de las puertas y el lado hacia el que mira el corte — sin eso la puerta espejada abriría
hacia el lado equivocado. Una abertura seleccionada **sin** su muro busca un muro nuevo debajo del
destino; si no encuentra ninguno, el programa avisa.

### Copiar de la planta al corte (Ctrl+C y Ctrl+V)

El **dibujo 2D**, el **texto** y la **trama** son los mismos en cualquier pantalla del programa, así que
pueden viajar entre ellas: de la planta a un corte, de un corte a otro, de la planta al plano.

1. Seleccione lo que quiere llevar (en la planta, en el corte o en la hoja) y pulse **Ctrl+C**. La
   franja confirma cuántos dibujos se copiaron y de dónde.
2. Abra la otra vista — la pestaña del corte, de la fachada o del plano.
3. **Ctrl+V**. El dibujo entra **ya seleccionado**: use **Mover (M)** para llevarlo al lugar exacto.

La copia queda guardada mientras el programa esté abierto, y se puede pegar **cuantas veces** quiera, en
cuantas vistas quiera. Al cruzar entre el modelo (planta y cortes) y la **hoja del plano**, el dibujo se
**voltea automáticamente**, porque la hoja mide de arriba hacia abajo y el modelo de abajo hacia arriba
— así llega a la hoja igual que estaba en la planta. La franja avisa cuando esto pasa.

**Muro, abertura y cota no viajan**: pertenecen al modelo del edificio (tienen altura, piso, un muro
anfitrión) y no tienen sentido sueltos dentro de un corte. Para esos, use **Mover** y **Copiar**
normales, dentro de la misma vista, o *llevar a otro piso*.

### Fillet, Trim y Extend

Funcionan como en AutoCAD, sobre el **eje** de los muros, y **valen también para las líneas y
polilíneas 2D** — en Trim y Extend, lo que corta (o lo que limita) es cualquier cosa del dibujo: otra
línea, un círculo, un arco o el eje de un muro.

- **Fillet** cierra una esquina abierta o limpia un cruce. En cada muro queda el tramo donde usted hizo
  clic; el otro extremo va hasta el encuentro de los ejes. Los dos pasan a compartir el mismo extremo y
  la esquina sale en L con acabado. Los muros paralelos se rechazan. Con **radio**, la esquina se vuelve
  **curva** (vea *Fillet con radio: redondeo y chaflán*, justo abajo).
  - **Dos vigas** (02/12/2026): **F**, haga clic en una viga y después en la otra (o seleccione las dos antes y pulse **F**:
    la esquina sale en el acto, sin la ventana del radio): los ejes van hasta el cruce, queda el tramo marcado de cada una y la **esquina queda llena** (cada viga avanza
    medio ancho de la otra, como cuando las dos se dibujan en la misma esquina). En la viga la esquina es siempre viva.
    Sobre un muro, el clic toma el muro; la viga gana cuando el primer clic ya fue en una viga, cuando está seleccionada o
    fuera del muro.
  - **En el 3D**, el punto caliente de la viga seleccionada queda a la altura marcada en **Sujeto al cursor** (tope, medio o base).
- **Extend** extiende el extremo más cercano al clic, en la propia dirección del muro, hasta el primer
  muro de enfrente, formando una T — **o hasta la primera línea del dibujo 2D** que esté en el camino
  (el límite del terreno, un eje, la alineación de la fachada): el muro se detiene exactamente sobre
  ella. Si el otro muro tiene la **misma trama**, el extremo va hasta su eje y los dos se funden; si
  tiene **trama diferente** (un cerco llegando a la mampostería), el extremo **se detiene en la cara**
  del otro. **El muro más ancho que el resto del otro** (desde 04/12/2026: su extremo pasaría del extremo del otro, como un muro de 70 cm junto a una esquina) **se detiene en la cara**, aun con la misma trama: en el eje entraría en la esquina del vecino. El muro que termina en la cara de otro tampoco se estira hasta el eje en este caso, en planta y en 3D. Si el extremo ya toca un muro, la extensión pasa de él y va hasta el siguiente. La vista
  previa aparece discontinua en verde.
- **Trim** quita el tramo clicado hasta el cruce más cercano de cada lado. Si el tramo está en el
  **medio**, el muro (o la línea) se vuelve dos. En un **contorno cerrado** el corte abre el contorno: se
  vuelve un camino que da la vuelta por el otro lado. Pasando el ratón, el tramo que va a salir aparece
  discontinuo en rojo antes del clic.

Las aberturas que quedarían fuera del muro se quitan, y el programa avisa cuántas.

**Trim con la línea guía (cortar el muro como en Archicad)**: las **líneas guía** también cortan muros.
1. Ponga una línea guía donde el muro debe terminar (botón **Línea guía**, o arrastrando desde la
   pestaña del borde).
2. **T** (Trim) y haga clic en el tramo del muro que debe **salir**: sale hasta la guía (o hasta el otro
   muro que lo atraviesa, lo que esté más cerca).
3. **Shift+clic** no quita nada: **divide** el muro en dos exactamente en la guía (o en el muro) más
   cercana al clic — cada pedazo queda con las aberturas que están en él.

### Dividir (⇧D): partir un muro, una losa o una línea 2D en dos pedazos

**Para qué sirve.** Un muro, una losa o una línea de dibujo que tiene que volverse **dos**, sin perder nada. Por ejemplo:
- una losa que va a tener dos acabados de piso;
- la parte de una losa en voladizo que va a tener otro espesor;
- un muro que cambia de altura o de trama en el medio;
- un muro del que se va a borrar solo un lado.

Es el comando *Dividir* de Archicad.

**Dónde está.** Botón **Dividir**, en el grupo **Edición** (en la columna de la izquierda), o la tecla **⇧D**
(Shift + D). Funciona en la **planta** y también en la **lámina** y en el **diseño maestro** (allí, en las líneas 2D
de la hoja: vea *Dividir, Offset y Stretch en la lámina*).

**La línea 2D también se divide** (línea, polilínea y rectángulo): haga clic en ella y luego en la línea que la
atraviesa. Se vuelve dos pedazos en el cruce (la polilínea cerrada y el rectángulo se vuelven dos polilíneas abiertas).
El arco y el tramo curvo de la polilínea todavía no se parten.

**Qué corta.** Una **línea que atraviese el elemento**:
- una **línea guía** — la naranja discontinua, del botón *┄ Línea guía* (vea *Líneas guía*); o
- una **línea 2D** — línea, polilínea o un lado de rectángulo (el arco y el círculo no sirven).

La línea vale por su **recta entera**: basta que esté en la posición y la dirección correctas; no tiene que
atravesar la losa de borde a borde.

**Paso a paso — dividir una losa en dos:**
1. Dibuje la línea donde la losa se va a partir: **⇧L**, dos clics (con el osnap, por ejemplo en los medios de
   dos bordes) y **Esc**. O ponga una línea guía allí.
2. Pulse **⇧D**. La franja de arriba dice: *Dividir: haga clic en el muro o la losa que se va a partir*.
3. Haga clic **dentro de la losa** (en un muro, en su cuerpo). Queda azul, y la franja pasa a decir: *haga
   clic en la línea guía o la línea 2D que atraviesa el elemento*.
4. Lleve el ratón hasta la línea: aparece **discontinua en naranja**, de punta a punta de la pantalla — es por
   allí que el elemento se va a partir.
5. **Haga clic en la línea.** El aviso confirma: *Dividido en dos por la línea.* Ahora son dos losas.
6. El comando sigue activo, listo para la próxima; **Esc** sale.

Para comprobarlo, pulse **Esc** y haga clic en cada lado: cada pedazo se selecciona solo, con su panel.

**Varios a la vez.** Seleccione antes (Shift+clic, o la ventana de selección) todos los muros y losas que la
misma línea atraviesa y pulse **⇧D**. El comando salta el paso 3, la franja dice *los N elementos*, y un clic
en la línea los parte todos.

**Qué pasa con cada cosa:**

| Elemento | Después de dividir |
|---|---|
| Muro | se vuelve dos, exactamente donde la línea cruza su **eje**; los dos siguen unidos en el punto. Espesor, altura, trama, capa, acabados y prioridad iguales en los dos |
| Puertas y ventanas | quedan en el pedazo en que están |
| Huecos del muro | cada uno va al pedazo en que está |
| Losa | se vuelve dos pedazos (o más, si la línea cruza una losa en L o en U más de una vez), con el mismo espesor, posición, trama, acabados y trama de superficie |
| Bordes vivos y bordes de la losa | quedan en los lados que ya los tenían; el lado nuevo (el del corte) nace discontinuo — haga clic en su bolita para dejarlo vivo |
| Huecos y recortes de la losa | cada uno va al pedazo que toca |
| Cotas y zonas | las sujetas a los muros se rehacen solas |

**Deshacer.** Un **Ctrl+Z** deshace la división entera (todos los elementos de una vez).

**Cuando no funciona — y qué hacer:**
- *"Esta línea no atraviesa el elemento elegido."* — la recta de la línea no cruza ese muro o losa. En el
  muro, la línea tiene que **cruzar su eje**, no correr al lado.
- *"Haga clic en una línea guía o una línea 2D que atraviese el elemento."* — el clic no tomó ninguna línea:
  acerque el ratón hasta que la línea quede naranja y haga clic.
- ¿La línea guía no se toma? Tiene que estar **visible** (el botón 👁 activado).
- El **muro curvo** y el **tejado** aún no se dividen.

**Dividir × Trim.** El **Trim** (T) **borra** el tramo clicado hasta lo que lo corta; el **Dividir** no borra
nada. Para partir un **muro** en el cruce con otro muro o con una línea guía, también se puede usar el
**Shift+clic en el Trim** (arriba). El Dividir hace eso y más: con **línea 2D** también, y también en la
**losa**.

### Stretch: estirar por ventana (y subir una fachada entera)

Tecla **⇧S** (o el botón **Stretch**, en Edición). Es el *stretch* de AutoCAD: una **ventana** dice qué
**extremos** se mueven. Lo que queda fuera de la ventana no se mueve — y por eso el muro **se estira** en
vez de moverse entero.

1. En el panel, elija el **alcance de la ventana**: *fina* (solo este piso) o *gruesa* (**todos los
   pisos**, los de abajo y los de arriba). La ventana gruesa aparece en pantalla con el **trazo
   doble**, para que vea el alcance.
2. Haga clic en las **dos esquinas de la ventana**, alrededor de los extremos que deben moverse. La
   franja de arriba dice cuántos elementos tomó.
3. Haga clic en el **punto base** — normalmente la esquina que está empujando.
4. Haga clic **hacia dónde** va, o **escriba la distancia** (el ortogonal y el osnap valen aquí).
   Mientras mueve el ratón, el dibujo ya aparece estirado.

**Esc** vuelve una etapa por vez (del destino al punto base, del punto base a la ventana); **Ctrl+Z**
deshace todo de una vez, incluso en los pisos de arriba.

**Qué se estira:**

| Elemento | Cómo |
|---|---|
| **Muro** | cada extremo dentro de la ventana se mueve; con los dos dentro, se mueve entero. **Puertas y ventanas quedan en su lugar** (su medida se vuelve a medir sola); si el muro queda demasiado corto, la abertura sale y el programa avisa |
| **Muros conectados** | la esquina que los une es un solo punto: los dos van juntos. El vecino que tiene **un** extremo dentro **se inclina** — es lo que hace AutoCAD |
| **Dibujo 2D** | vértice a vértice en la línea, la polilínea y el rectángulo; **círculo, elipse, arco y bloque** se mueven enteros cuando el **centro** está dentro |
| **Losa, tejado y zona dibujada** | los vértices de dentro (el tejado se rehace del perímetro nuevo) |
| **Línea de corte, texto y sello de la zona** | el punto, cuando está dentro |
| **Cotas** | las sujetas a muros y aberturas se rehacen solas; el punto suelto se mueve si está dentro |
| **Imagen** | se mueve entera cuando está **toda dentro** de la ventana (el logotipo del cajetín, en la lámina y en el diseño maestro) |
| **Trama** | la dibujada: vértice a vértice (el contorno y los huecos), como la losa; toda dentro, se mueve entera con el patrón. La trama de ambiente y la sujeta a un contorno se rehacen por lo que se estiró |
| **Huecos de la losa y la cubierta, cota de nivel, baranda libre y lote** | los vértices (o el punto) de dentro |
| **Vista en la lámina** | se mueve entera cuando el marco está **todo dentro** de la ventana |

**Para qué sirve la ventana gruesa:** usted dibujó un edificio de tres pisos y necesita llevar la
fachada del fondo 40 cm hacia atrás. Ponga la ventana gruesa alrededor de ese muro, empuje 40 cm — y los
tres pisos van juntos, en un solo comando. **No importa en qué piso está**: la ventana gruesa alcanza los
de abajo y los de arriba, porque la vertical es el mismo muro. Con la ventana fina, solo se mueve el
piso en el que está.

### Offset: la paralela a una distancia

Tecla **⇧O** (o el botón **Offset**, en Edición). Es el *offset* de AutoCAD y el *desfase* de Archicad:
crea una **paralela** a una distancia exacta.

1. En el panel derecho, escriba la **Distancia** (queda guardada para la próxima vez).
2. **Haga clic en el elemento** que va a recibir la paralela — un muro o cualquier dibujo 2D.
3. **Haga clic del lado** hacia donde va. No tiene que ser cerca: lo que importa es el lado. Mientras
   mueve el ratón, la paralela aparece en **verde discontinuo**, con la medida al lado.

El comando sigue activo para el próximo elemento; **Esc** suelta lo que se eligió y otro **Esc** sale.
Para **cambiar la distancia sin salir del comando**, basta **escribir el número** y pulsar Enter.

**Qué sale de cada cosa:**

| Elemento | La paralela |
|---|---|
| **Muro** | otro muro, con el **mismo espesor, altura y trama** — sin las puertas y ventanas, que pertenecen al original |
| **Línea y polilínea** | el mismo camino desplazado; las esquinas se encuentran en la prolongación de los lados, como en AutoCAD |
| **Rectángulo y polilínea cerrada** | **todos los lados juntos**: hacia dentro encoge, hacia fuera crece |
| **Círculo y arco** | el mismo centro, con el radio mayor (por fuera) o menor (por dentro); el arco mantiene los ángulos |
| **Elipse** | los dos semiejes crecen o disminuyen |
| **Tramo con esquina redondeada** | sale **concéntrico**: el arco mantiene el centro y cambia el radio |

La casilla **Dejar el original en su lugar (copiar)** viene marcada, como en AutoCAD. Desmarcada, el
comando **mueve** el elemento en vez de copiar.

Si la distancia es tan grande que la paralela se cerraría sobre sí misma — un rectángulo de 3,00 m
encogido 3,00 m, por ejemplo —, el programa **avisa y no hace nada**, en vez de dejar un dibujo torcido.
**Ctrl+Z** deshace cualquier paralela.

### Dividir, Offset y Stretch en la lámina (y en el diseño maestro)

En la lámina y en el diseño maestro, **Dividir**, **Offset** y **Stretch** trabajan en las **líneas de dibujo de la
hoja** (el marco, el cajetín, las líneas que usted dibujó en ella). Antes, elegir uno de ellos llevaba de vuelta a la
Planta. La hoja no tiene plantas: el Stretch mueve solo el dibujo de la hoja (la ventana gruesa no vale aquí), y ningún
muro ni losa del proyecto se toca.

**Paso a paso — alargar una línea del cajetín en el diseño maestro:**

1. En el Navegador, pestaña **Libro de Diseños**, haga **doble clic** en el diseño maestro.
2. Elija **Edición ▸ Stretch** (o **⇧S**).
3. Haga clic en las **dos esquinas de la ventana** alrededor del **extremo** de la línea que va a moverse (el otro
   extremo queda fuera).
4. Haga clic en el **punto base** (el extremo) y en **dónde** va, o escriba la distancia. La línea se estira; los
   extremos fuera de la ventana quedan.

**Dividir una línea de la hoja:** **Edición ▸ Dividir** (⇧D), haga clic en la línea y luego en la que la atraviesa.
**Paralela a una línea de la hoja:** **Edición ▸ Offset** (⇧O), escriba la distancia (en milímetros de papel, ya que la
hoja es el papel), haga clic en la línea y del lado hacia donde va. **Ctrl+Z** deshace cada uno.

### Fillet con radio: redondeo y chaflán

Como el **Redondear/Achaflanar** de Archicad, vale para **muros** y para **líneas 2D**.

**Por la herramienta (F)**

1. Pulse **F** (o el botón *Fillet*). En el panel derecho elija **Redondeo (curva)** o **Chaflán
   (recta)** y escriba el **radio** (o la **distancia** del chaflán), por ejemplo `300` para 3 m.
   **Radio 0** cierra la esquina viva, como siempre fue.
2. Haga clic en el **primer** muro y después en el **segundo**, cada uno **en el tramo que debe
   quedar**. Con el ratón sobre el segundo, la vista previa ya muestra el resultado.

**Por la selección (como en Archicad)**

1. Seleccione los **dos muros** de la esquina (clic y **Shift**+clic).
2. Pulse **F**: se abre la ventana **Redondear / Achaflanar**. Elija *Redondeo* o *Chaflán*, escriba el
   radio y **OK** (o Enter). **Esc** o *Cancelar* cierran sin tocar nada. En cada muro queda el tramo más
   largo a partir de la esquina.

**Qué pasa con los muros**: los dos se recortan en los puntos de tangencia y entre ellos nace un **muro
nuevo** con las propiedades del primero (espesor, altura, trama, capa) — **curvo** en el redondeo,
recto en el chaflán. El radio se mide en el **eje** del muro: con 15 cm de espesor y radio de 3 m, la
cara de dentro queda con 2,925 m y la de fuera con 3,075 m. La sala sigue cerrada, así que la zona, la
trama del ambiente y la losa por contorno acompañan la curva. Si el radio no cabe (la curva pasaría del
extremo de uno de los muros), el aviso dice el **mayor radio que cabe** allí. Las puertas y ventanas del
tramo recortado salen, con aviso.

**Líneas 2D**

- **Dos líneas** que se encuentran: los extremos van hasta la tangencia y entra un **arco** (o una
  línea, en el chaflán) — como el FILLET de AutoCAD. Vale también para el extremo de una polilínea abierta.
- **Esquina de polilínea o rectángulo**: haga clic en los **dos lados de la esquina**. El rectángulo
  sigue siendo **un objeto cerrado**, ahora con la esquina curva dentro de él (trama y zona por contorno
  siguen valiendo).
- **Todas las esquinas de una vez**: marque *Polilínea y rectángulo: todas las esquinas en un clic* y
  haga clic una vez en la polilínea. Por la selección: seleccione la polilínea y pulse **F** — la
  ventana redondea todas las esquinas. La esquina en que el radio no quepa queda como estaba, y el aviso
  cuenta cuántas.
- El **grip del medio** de un tramo curvo cambia la curvatura; el espejo mantiene las curvas hacia el
  lado correcto.

### El cuentagotas y la jeringa sustituyen al Pincel

El Pincel salió del programa. El cuentagotas y la jeringa hacen su papel: vea *Captar y Aplicar Parámetros*.

## Muros y aberturas

Muros rectos y curvos, encuentros, altura y base; puertas y ventanas.

### Muros compuestos (capas, como los Compuestos de Archicad)

El muro **compuesto** está hecho de **capas** — por ejemplo *revoque 3 cm + ladrillo 9 cm + revoque 3 cm*. En la
**planta** y en el **corte**, cada capa sale con su **trama** y la **línea** entre una y otra; el espesor del muro es la
**suma** de las capas. El muro **básico** (el de siempre) tiene una sola trama.

El programa trae cuatro compuestos: **Albañilería 15** (revoque, ladrillo 9 cm, revoque), **Albañilería 20**
(revoque, bloque 14 cm, revoque), **Hormigón 15** (revoque, hormigón 10 cm, revoque) y **Drywall 10** (yeso, montante
75 mm, yeso).

**Paso a paso — dibujar muros compuestos:**
1. Elija la herramienta **Muro** (P).
2. En el panel (o en el **Cuadro de Información**), en **Estructura de los muros nuevos**, elija el compuesto. El
   **espesor** queda fijo en la suma de las capas.
3. Dibuje los muros como siempre. La **línea de referencia** (eje, cara exterior, cara interior) vale igual, y la
   **primera capa** queda en la **cara exterior**.
4. Para volver a los muros simples, elija **Básica (una trama)**.

**Paso a paso — cambiar un muro existente:**
1. Seleccione el muro (o varios).
2. En el panel, en **Estructura**, elija el compuesto (o **Básica**). El espesor pasa a la suma de las capas,
   respetando la línea de referencia del muro.
3. **⇄ Invertir las capas** pasa la primera capa a la otra cara.

**La ventana Compuestos** (**Opciones ▸ Compuestos…**, o el botón **Compuestos…** en el panel del muro):
1. A la izquierda, **Compuestos del proyecto**: los botones **Todos / Muros / Losas / Cubiertas** filtran la lista.
   Cada elemento muestra la **tirita** con los colores de las capas, el **nombre** en negrita, la descripción abajo y
   la línea *3 capas · 15 cm · Muros*. Haga clic en uno para editarlo; **＋ Nuevo** (ya en el uso del filtro),
   **Duplicar** y **Borrar** están abajo.
2. A la derecha, el cuadro **1 Compuesto**: el **nombre**, **Usar en** (Muros, Losas, Cubiertas — en qué lista de
   Estructura aparece) y **dónde se usa** en el proyecto (ej.: *4 muros, 1 losa*).
3. El cuadro **2 Capas**: el **corte del compuesto** dibujado con la **trama real** de cada capa, en proporción (lado a
   lado en el muro, con la *cara exterior* a la izquierda; apilado en la losa y la cubierta, con la de *arriba*
   arriba), el **espesor total** y la **tabla**: el número, el nombre de la capa, el **espesor**, la **trama** (con la
   muestra) y el **color**. **↑ ↓** cambian el orden, **✕** quita la capa, **＋ Capa** agrega una. *Cómo funciona*
   explica las reglas.
4. **OK** guarda — y **todos los muros** con ese compuesto, en todos los niveles, cambian juntos (el espesor también).
   **Cancelar** (o **Esc**) descarta los cambios. Borrar un compuesto vuelve sus muros a básicos.

Los compuestos se guardan en el archivo del proyecto. La **jeringa** (Ctrl + Alt + clic) pasa el compuesto de un muro a otro junto con
el espesor. Las capas de la misma trama se unen donde dos muros se encuentran; tramas distintas quedan separadas por la
línea.

### El encuentro de los muros compuestos (como en Archicad)

Cuando un muro compuesto encuentra otro (la **T** — el muro interior llegando al exterior), el programa resuelve el
encuentro **capa por capa**, por la **prioridad** de cada una — la misma idea de la *prioridad de intersección* de los
materiales de Archicad:
- el **núcleo** (ladrillo, bloque, hormigón) del muro que llega **atraviesa el revoque** del otro y **toca su núcleo**;
  ladrillo con ladrillo queda como una sola pieza, **sin línea** en el encuentro;
- el **revoque** (acabado) del muro que llega **se detiene en el revoque** del otro y se une a él;
- en el **drywall**, el montante atraviesa el revoque y se detiene en el ladrillo; el yeso se detiene en el revoque;
- con **prioridades iguales** y materiales distintos, pierde el muro que **termina dentro** del otro.

**La prioridad de cada capa** está en la ventana **Compuestos**, en la columna **Prioridad**: *Automática* (la capa más
gruesa es el núcleo — albañilería, u hormigón estructural si su trama es de hormigón; las otras son acabado) o uno de
los niveles: **Hormigón estructural (800)**, **Albañilería (400)**, **Madera y teja (300)**, **Acabado (100)**. Cuanto
mayor, más "pasa" la capa en el encuentro.

El encuentro entre dos muros **básicos** sigue como siempre. Vale en pantalla, en la lámina, en el PDF y en el DXF.

### Losas y cubiertas compuestas

La **losa** y la **cubierta** también pueden ser **compuestas**, como el muro: la losa con *piso + contrapiso +
hormigón + revoque*, la cubierta con *teja + estructura de madera* o el *panel sándwich*. En el **corte**, cada capa
sale con su **trama** y la **línea** entre ellas, **paralela a la cara de arriba** (en el faldón inclinado, las capas
siguen la pendiente). La **primera** capa es la de **arriba**. El espesor es la **suma** de las capas.

Ya vienen listos: **Losa 12** (piso, contrapiso, hormigón 8 cm, revoque), **Losa 15** (contrapiso, hormigón 12 cm,
revoque), **Cubierta — teja cerámica y madera** y **Cubierta — panel sándwich 50 mm**.

**Paso a paso — una losa (o cubierta) existente:**
1. Seleccione la losa (o el tejado).
2. En el **Cuadro de Información** o en **⚙ Configuración…**, en **Estructura**, elija el compuesto. El **espesor**
   queda bloqueado en la suma de las capas; **Básica (una trama)** vuelve a lo de siempre.
3. Abra un **corte** que la cruce: aparecen las capas, la primera arriba.

**Paso a paso — las losas y cubiertas nuevas:** elija la herramienta **Losa** (J) o **Tejado** (K) y, en la
configuración de la herramienta (Cuadro de Información o doble clic en el icono), elija la **Estructura**. Todo lo que
dibuje sale compuesto.

**La ventana Compuestos** es la misma de los muros. Cada compuesto tiene **Usar en**: **Muros**, **Losas** y/o
**Cubiertas** — la lista de Estructura de cada elemento muestra solo los compuestos de ese uso. Al dar **OK**, las losas
y cubiertas de **todos los niveles** con ese compuesto cambian juntas.

### Muro curvo

El muro curvo nace del **redondeo** y es **un solo muro**: un clic selecciona la curva entera.

- **Panel**: *Radio en el eje* (escriba otro radio; los extremos quedan donde están) y el botón
  **Enderezar**, que quita la curva. El largo mostrado es el del arco.
- **Grip del medio**: está en la panza del arco. Haga clic en él y en otro punto — el arco pasa a ir de
  un extremo al otro **pasando por allí**. Para mover el muro entero, use **Mover (M)**. Los grips de
  los extremos estiran, como en el muro recto, y llevan juntos los muros conectados.
- **Osnap**: extremo, **medio del arco**, perpendicular y nearest siguen la curva; dibujando encima (2D,
  losa, zona), el medio de las **caras** curvas también atrae. Y el **centro del arco** — el punto de
  donde sale el radio, **fuera del muro** — entra en el osnap como *Centro*: desde él se empieza un muro
  o una línea **radial**, apuntando al medio de la curva, y es donde se apoya la línea de eje de una
  terraza curva. Como ese punto queda lejos del dibujo, **pase el ratón por la curva**: aparecen una
  **cruz naranja en el centro** y el radio discontinuo hasta ella, mostrando dónde está. Luego basta
  llevar el cursor hasta allí — el centro atrae desde más lejos que los otros puntos — y hacer clic.
- **Corte y fachada**: el muro curvo sale cortado y visto sin líneas verticales rayando la superficie
  — solo aparece el contorno de verdad.
- **Aberturas**: puertas y ventanas entran en el muro curvo como en el recto (vea *Aberturas*).
- Trim y Extend **no** tocan el muro curvo: ajuste los extremos por los grips.

### Encuentros de muros

El acabado es automático en cualquier situación:

- **esquina** (dos muros por el extremo) — inglete
- **T en cualquier ángulo** — el muro entra en el otro y el contorno sigue su cara
- **cruce** (uno atraviesa al otro) — el contorno se vuelve la cruz, sin línea por dentro
- **nudo con tres o más muros** — el mismo tratamiento del cruce

Por dentro, los muros se **superponen** en el encuentro, y el contorno dibujado es su **unión**. Esto
vale también para los cortes: un plano que pasa por un cruce muestra un único bloque seccionado.

**Entre materiales diferentes** la regla cambia, como en Archicad. Dos muros con la **misma trama** son
el mismo material y se funden, sin línea. Con **tramas diferentes** — el cerco gris tocando el muro
sombreado, por ejemplo — el muro que llega **se detiene en la cara** del otro, las tramas no se mezclan
y queda **la línea entre ellos**, en la planta y en el corte. Vale tanto para el muro dibujado hasta la
cara como para el dibujado hasta el eje. Por ahora, la regla vale en el encuentro en T; en la esquina
en L y en el cruce de materiales diferentes, queda solo la línea.

### Muro por la cara — línea de referencia

Con la herramienta **Muro**, el panel derecho tiene la **línea de referencia**: la línea que usted
marca puede ser el **eje** del muro (como siempre), la **cara exterior** o la **cara interior**.

- **Cara exterior**: haga clic en las esquinas de fuera de la casa, en sentido **horario**, y el muro
  crece hacia **dentro** — las caras de fuera caen exactamente donde hizo clic.
- **Cara interior**: la línea marcada es la cara de dentro; en sentido horario, el muro crece hacia fuera.
- Dibujando en sentido antihorario, pulse **I** (o **⇄ Invertir lado**) para cambiar el lado.

Mientras dibuja, una franja azul muestra de qué lado quedará el muro. Las esquinas cierran solas,
incluso la última, al hacer clic de vuelta en el primer punto. En el modo por la cara, el osnap toma las
esquinas y las caras de los muros existentes. Una vez hecho, el muro se sigue guardando por el eje —
cambiar su espesor en el panel mueve las dos caras.

**El espesor crece hacia el otro lado.** Al cambiar el **Espesor** en el panel, el muro dibujado por la
**cara** mantiene quieta la cara de referencia (la de los grips) y crece hacia el **lado contrario**; el
dibujado por el **eje** crece hacia los **dos lados**. Los muros conectados por el extremo acompañan, y la
esquina sigue cerrada.

**Los grips quedan en la línea de referencia — como en Archicad.** El muro recuerda por dónde se dibujó:
- dibujado por la **cara exterior** (o **interior**), los tres grips — los dos extremos y el medio — quedan
  **en la cara que usted marcó**. Estirar por un extremo lleva **esa cara** exactamente hasta el punto
  marcado (con el osnap, hasta la esquina o la cara de otro muro), y el otro extremo del eje queda quieto: el
  encuentro con el muro vecino sigue cerrado;
- dibujado por el **eje**, los grips quedan en el medio del espesor, como siempre.

**Cambiar la referencia después:** seleccione el muro (o varios) y, en el panel, **Línea de referencia**:
*Eje*, *Cara exterior* o *Cara interior*. El muro **no se mueve** — solo los grips cambian de línea. La cara
exterior es la que da hacia fuera de la casa (por el contorno de los muros, o por la cara con que se dibujó).
**Ctrl+Z** deshace. En el muro curvo los grips quedan siempre en el eje. El **⇄ Invertir lado** (tecla
**I**) sigue valiendo mientras se dibuja.

### Altura y base del muro

Seleccione el muro: el panel derecho trae, además del espesor,

- **Tope del muro** (como en Archicad):
  - **Original + 1** — lo normal: el muro va del piso al techo de su piso;
  - **Original + 2**, **+ 3**... — sube y atraviesa los pisos de arriba (la escalera, la doble altura, el muro del tanque de agua). Al lado de
    cada opción aparece el nombre del piso donde termina;
  - **No vinculado (altura propia)** — escribe cuánto mide.
  - Vinculado a un piso, **acompaña** si cambia la altura de los pisos.
  - **Desfase superior** (solo el vinculado): sube (positivo) o baja (negativo) el tope respecto al piso vinculado.
  - El muro que sube aparece **cortado en la planta de los pisos de arriba** que atraviesa (1,20 m sobre su piso), unido a los muros de allí, con
    la puerta y la ventana que el plano de corte toma. Para editarlo, selecciónelo en su piso. El 3D, el corte, la fachada y las cantidades usan la altura entera.
    Donde, abajo, hacía la esquina con un muro que no sube, en la planta de arriba su punta llega a la **cara exterior** de ese muro
    (como en el 3D, donde termina recto por encima del otro).
  - Paso a paso: seleccione el muro, **Definiciones…**, sección **Muro**, **Tope del muro** ▸ **Original + 2**, **OK**. Vaya al piso de arriba por el Navegador: está allí.
- **Planta de Origen** (02/12/2026, los *Pisos Vinculados* de Archicad) — justo debajo del Tope del muro, el campo dice **a qué piso pertenece el
  muro**, numerado como en el Navegador (**0. Planta Baja**, **1. ...**). También aparece en la **Infobox**, al lado del Tope, al hacer clic en el
  elemento en la planta o en el 3D. Vale igual para la **losa** (de piso o de techo), la **cubierta**, el **pilar** y la **viga**.
  - **Cambiar la Planta de Origen lleva el elemento** al otro piso, como en Archicad: sus alturas se miden desde el piso, por eso sube o baja con
    él (la puerta y la ventana van con el muro; el Tope sigue siendo *Original + N* desde el piso nuevo).
  - En la **planta**, el elemento sale del piso abierto (el aviso dice adónde fue). En el **3D**, sigue seleccionado y el piso de trabajo pasa a
    ser el suyo. **Ctrl+Z** lo deshace.
  - Paso a paso: haga clic en la losa (en la planta o en el 3D); en la Infobox, **Planta de Origen** ▸ **1. Piso Superior**. Sube a ese piso.
  - En la pantalla estrecha, la Infobox se **compacta** (rótulos y listas más cortos; el nombre entero aparece al dejar el ratón encima) para que
    todos los campos sigan en ella, la Capa incluida.
- **Esquina de muros con alturas diferentes** (01/12/2026, como en Archicad) — en la esquina en L, la planta muestra el inglete; en 3D, en el
  corte y en el alzado, por encima del tope del muro más bajo el más alto termina **recto** (su punta cubre la esquina). Es automático: basta
  dar alturas diferentes a los dos muros. El programa entiende el encuentro por el dibujo, como Archicad:
  - **Empalme (las puntas de los dos en el mismo punto, inglete en la planta):** por encima del bajo, el alto termina **recto**, cubriendo la esquina.
  - **El alto llevado hasta la cara del bajo** (con **Extender** o el punto caliente, y el bajo pasando): el alto **se detiene en la cara**.
    En la planta la junta queda llena; en 3D, por encima del bajo, el alto no entra en él. Lo mismo en la T y con la punta del alto en el eje del bajo.
  - **La punta del alto en la cara exterior del bajo:** por encima del bajo, el alto pasa por encima hasta su punta.
  - **El muro bajo recortado con la cubierta** (Recortar Elementos con la Cubierta, con el tope en el plano del tejado): vale lo mismo. El muro
    más alto de la esquina (de tope plano, como el pretil con el remate) termina **recto** por encima del tejado, hasta la cara exterior del
    recortado, sin el inglete a la vista; por debajo del tope del recortado, la esquina sigue siendo suya. Si el recortado queda más alto que el
    otro en la esquina, nada cambia.
  - **Un muro que llega a la esquina de dos muros altos:** su esquina queda entera; el muro solo se apoya.
  - **El bajo apoyado en el alto:** el alto ya está entero, nada cambia. Tampoco en el cruce ni donde se encuentran tres o más muros.
  - **En la planta, toda esquina en L sale como el empalme**, como sea que se hayan juntado las puntas (una en la cara interior y la otra en
    la exterior, las dos en el eje, las dos en la cara exterior): el inglete y, en los muros compuestos, cada capa una L, con el revestimiento
    exterior rodeando la esquina. El 3D sigue el dibujo, como arriba. En la T de verdad (el otro muro pasa más allá de la esquina), el núcleo
    del que llega toca el núcleo del que pasa y el revoque se detiene en el núcleo. Ninguna capa queda encima de otra.
  - **Dos muros básicos de materiales diferentes** (el muro de trama negra y el pretil blanco): la esquina es de uno solo, como en Archicad.
    Se la queda el de mayor **prioridad**; en el empate, el **más alto**, que llega recto hasta la cara exterior del otro, y el otro solo se apoya en él.
    Con la misma altura y la misma prioridad, el inglete.
- **Ladrillo o bloque** (25/11/2026) — para que las **cantidades** cuenten los ladrillos del muro. Paso a paso:
  1. Seleccione el muro (o varios) y abra **Definiciones…**; en la sección **Muro**, elija el **Ladrillo o bloque** en la lista: ladrillo
     macizo 5 × 10 × 20; cerámico de 6 huecos 9 × 14 × 19 y 9 × 14 × 24; de 8 huecos 9 × 19 × 19, 9 × 19 × 24 y 9 × 19 × 29; bloque
     cerámico 14 × 19 × 29 y 14 × 19 × 39; bloque de hormigón 9, 14 y 19 × 19 × 39 cm (ancho × alto × largo). **No calcular** es el estándar.
  2. **Asentamiento**: **De pie** (el ancho del ladrillo en el espesor del muro, lo habitual) o **Acostado** (la altura en el espesor:
     el muro queda más grueso). **Mortero de asentamiento**: **1,5 cm** (estándar) o **2 cm**.
  3. Abajo aparecen las unidades por m² y el espesor que da el ladrillo asentado (y el del muro, si es distinto). Haga clic en **OK**.
  4. En **Cantidades…**, la tabla **Ladrillos y bloques**: el área de mampostería, las unidades por m² y el total (sin pérdidas).
  - La cuenta: unidades por m² = 1 ÷ ((largo + junta) × (alto + junta)); el 9 × 14 × 19 de pie con 1,5 cm da 31,47 por m².
  - El área es la de mampostería **sin los vanos, pilares, vigas, losas, dinteles y antepechos**. Desde el 25/11/2026 el dintel y el
    antepecho de hormigón también salen del **volumen de mampostería** y entran en la columna "Estructura descontada".
  - El Cuentagotas (Alt + clic) lleva el ladrillo de un muro a otro. La arena, el cemento y la cal del mortero entran después, con las dosificaciones.
- **Babeta en el tope (tapia, pretil)** (13/11/2026) — la chapa sobre el tope del muro: 1 cm de alto y **1 cm de gotero a cada lado**
  de la cara (en el muro de 15 cm la chapa tiene 17 cm; abierta, con las dos alas, 19 cm; en las esquinas, las babetas de los dos muros se encuentran en la línea del inglete, sin sobra ni hueco; en la punta donde el otro muro es más bajo, la babeta termina recta, donde el muro termina arriba). Paso a paso:
  1. Seleccione la tapia o el pretil (puede ser más de uno) y abra **Definiciones…**.
  2. En la sección **Muro**, marque **Babeta en el tope (tapia, pretil)** y haga clic en **OK**.
  3. La babeta aparece en el **3D**, en el **corte** (con la trama de chapa, la misma del canalón) y en la **fachada**, por todo el
     largo, también en el muro curvo. En el pretil va en su tope, por encima del techo. La **puerta**, el **portón** o la **ventana** que llega
     al tope del muro, o lo pasa (el portón de 2,40 m en el muro de 1,80 m), **interrumpe la babeta**: allí no hay mampostería encima, y la
     chapa se detiene en el borde del vano, en el 3D y en las cantidades.
  4. En las **cantidades** entra en metros, por ancho de chapa: *Babeta en el tope de tapia y pretil (chapa de 17,0 cm, desarrollo 19,0 cm)*.
  - El muro que queda debajo de un agua (el hastial) no recibe babeta: su tope no es recto. Desmarque la casilla para quitarla.
- **Acabado en los extremos** (17/12/2026) — en el muro **compuesto** con el extremo libre (sin otro muro apoyado), el revoque exterior lo
  envuelve y cierra el extremo, como en obra. Paso a paso:
  1. Seleccione el muro (o varios) y abra **Definiciones…**; en la sección **Muro**, en **Acabado en los extremos**, elija **Al inicio**,
     **Al final** o **En ambos extremos** (el inicio y el final son los del dibujo del muro). Haga clic en **OK**.
  2. En la planta, las capas interiores (el ladrillo) terminan antes del extremo y la capa exterior lo cierra, con su espesor.
  - El extremo que toca otro muro no recibe el acabado. En el muro simple, el extremo lleva 2 cm de revoque.
  - En las **cantidades**, el área de los extremos entra en **Salpicado y revoque** (*Extremos de los muros*), con el volumen del revoque.
- **Zócalo** (12/12/2026) — la franja del zócalo pegada a la cara del muro, desde el piso hasta su altura. Paso a paso:
  1. Seleccione el muro (o varios) y abra **Definiciones…**; en la sección **Muro**, marque **Zócalo**.
  2. **Tipo de zócalo**: Poliestireno (blanco), MDF blanco, Madera maciza, Cerámico (del piso), Porcelanato o Granito o mármol. Cada tipo
     trae las medidas de mercado (poliestireno 10 × 1,3 cm; granito 7 × 2 cm); cambie la **Altura** y el **Espesor** si hace falta.
  3. **Empotrado en el revoque**: al ras del muro; desmarcado, sobresale, con el espesor hacia afuera.
  4. **Lado del zócalo**: En los dos lados, Cara del lado izquierdo o Cara del lado derecho (los mismos lados de la Sobrescritura de Superficies).
  5. **Material del zócalo**: un acabado, uno del programa o una trama de imagen (vacío: el color del tipo). Haga clic en **OK**.
  - **Se interrumpe solo** en puertas, portones y vanos que llegan al piso (la ventana, con alféizar por encima del zócalo, no corta). En
    las esquinas, los zócalos de dos muros se encuentran en la línea del inglete.
  - Aparece en el **3D**, en el **corte** y en la **fachada**. En las **cantidades**, en metros, por tipo, altura y material.
- **Elevación de la base** — cuánto sube o baja la base respecto al piso. **Negativa** baja (la viga de
  cimentación que arranca debajo del piso, como en su corte); **positiva** levanta (murete, antepecho de
  balcón, muro que nace sobre la losa de un entrepiso).

El panel muestra el resultado en cotas absolutas — *base en la cota -0,40 m, tope en +2,80 m* — para
comprobar antes de generar el corte. Con altura **propia**, se mide **a partir de la base**: base 0,90 y
altura 1,10 dan un murete de 0,90 a 2,00.

Las puertas y ventanas siguen midiéndose **desde el piso**: bajar la base no mueve la ventana, solo hace
que la mampostería debajo de ella baje más.

### Aberturas

**En el muro curvo** todo funciona igual: la posición se mide **a lo largo del arco** y la abertura abre
el vano en la curva — en el corte aparecen el antepecho y el dintel cortados. La hoja de la puerta y las
líneas de la ventana se dibujan rectas, entre las jambas. Mover (M) lleva la abertura **por la curva**.
La diferencia: las medidas azules hasta el muro no aparecen — escriba la distancia en los campos *A la
izquierda* / *A la derecha*.

Al insertar una **puerta batiente** (70, 80 o 90), el primer clic posa la puerta en el muro y el segundo
confirma **hacia qué lado abre**: mueva el ratón antes de hacer clic y la vista previa acompaña. El lado
del muro en que está el ratón define hacia dónde gira la hoja, y la mitad del vano define dónde queda la
bisagra — las cuatro combinaciones salen del mismo movimiento. **Esc** cancela la inserción. Las
ventanas y la puerta corredera entran con un solo clic.

**Por dónde el cursor sostiene la abertura** — en el panel de la herramienta Abertura: por el
**centro** (como siempre), por la **esquina izquierda** o por la **esquina derecha**. Izquierda y
derecha son las del muro como aparece en pantalla (en un muro vertical, abajo y arriba), cualquiera que
haya sido el sentido en que se dibujó. Antes del clic, la abertura ya aparece posada bajo el cursor; con
el osnap, se puede apoyar su esquina exactamente en una esquina del muro.

Seleccione una puerta o ventana y cambie el **tipo** en el panel de propiedades — el centro queda donde
estaba y las medidas pasan a las del nuevo tipo. Las puertas batientes tienen además **invertir lado** e
**invertir bisagra**. Cada tipo tiene su propio símbolo en la planta: hoja y arco (batiente), dos hojas
superpuestas (corredera), una hoja corriendo por fuera del vano (**puerta corredera de 1 hoja, 90**),
vidrio único (fija).

En la **fachada** y en el **corte** también aparecen dibujadas, con marco, hojas y vidrio — y se pueden
seleccionar y editar allí mismo. Vea *Puertas y ventanas en la fachada y en el corte*.

**Puerta corredera de 1 hoja**: la hoja corre **por fuera del muro**, apoyada en una de las caras. Como
en la puerta batiente, el primer clic posa la puerta y el segundo confirma: el **lado del muro** en que
está el ratón es la cara en que corre la hoja, y la **mitad del vano** en que está es hacia donde abre.
En la planta aparecen la hoja cerrada, la hoja abierta discontinua y una flecha del sentido. Después, en
el panel, **Cambiar la cara** e **Invertir el sentido**.

**Medida hasta el muro más cercano**: con una puerta o ventana seleccionada aparecen dos medidas azules,
del muro más cercano de cada lado hasta la jamba — la cara del muro que llega allí, o el extremo del
muro; otras puertas y ventanas en el camino no cuentan. Las medidas tienen el mismo tamaño con cualquier
zoom. Para ajustar, **haga clic en el número** y escriba la nueva distancia (Enter); si el número es
demasiado pequeño para acertar el clic, detenga el ratón encima y pulse **Tab** — da lo mismo. O escriba
en los campos *A la izquierda* y *A la derecha* del panel. Si la abertura no cabe, se apoya en el
extremo del muro y un aviso lo explica.

**Etiqueta**: marque *Mostrar la etiqueta* en el panel de la abertura y aparecen dos líneas alineadas
con el muro, del lado de fuera de la hoja — el **nombre** arriba y **ancho x alto** abajo (`J1` /
`1,50 x 1,20`), como en Archicad. El nombre automático es P1, P2... para puertas y J1, J2... para
ventanas; escriba otro en *Nombre en la etiqueta*. El texto tiene la altura del estilo de cota Estándar
y sale en el papel como las cotas. Hacer clic en la etiqueta selecciona la abertura. Para que las
aberturas nuevas ya entren con etiqueta, marque la misma opción en el panel de la herramienta Abertura.

**El tamaño y el color del texto de la etiqueta** (desde 04/12/2026, como el Marcador de la abertura en Archicad):

1. Seleccione la abertura (o varias: Mayús + clic, o Buscar y Seleccionar) y abra las **Definiciones** (Ctrl+T).
2. En la sección **Etiqueta**, con *Mostrar la etiqueta* marcado: **Tamaño del texto (mm en papel)** (vacío = el de las cotas) y **Color del texto**.
3. **Como la abertura** vuelve al color de la abertura. **OK**. Vale en la pantalla, la lámina, el PDF, el SVG y el DXF; seleccionada, la abertura sigue azul.

Para que las próximas salgan iguales, capte una con el cuentagotas (Alt + clic).

**Manija y tirador** (09/12/2026): seleccione la puerta (o varias), abra las **Definiciones** (Ctrl+T) y, en la sección **Manija y tirador**, elija el **Tipo** (manija de palanca, pomo, tirador tubular de 60 cm, tirador asa de 30 cm, tirador cazoleta embutido, barra antipánico por dentro, o ninguno) y el **Acabado** (cromado, inox cepillado, negro mate, dorado). La pieza queda del lado contrario a la bisagra (en la corredera, en la punta que se tira), a 1,00 m del piso, de los dos lados de la hoja, y aparece en el **3D**, en las **fachadas** y en los **cortes**. Vale para las puertas del Editor y para las de antes (de abrir y correderas).

**Puerta de madera en la planta**: la puerta batiente (las de madera 60, 70, 80, 90 y la de dos hojas)
muestra los dos **marcos** en el vano y la **hoja abierta con su espesor**, apoyada en el marco de la
bisagra, con el arco discontinuo hasta el marco opuesto. En el panel de la puerta:
- **Marco**: el ancho del marco (el mismo de la fachada).
- **Espesor de la hoja** (estándar 3,5 cm).
- **En la planta: marcos y espesor de la hoja**: desmarque para volver al símbolo simple (una línea).

**Portón basculante** (Puertas > *Portón basculante 3,00 x 2,40*): en la planta, la línea del portón
cerrado y la **proyección discontinua** de la hoja abierta hacia dentro (la mitad de la altura); en la
fachada, las lamas de la chapa con la V apuntando hacia arriba; en el 3D, la chapa. *Invertir el lado
hacia donde bascula* cambia el lado.

**Antepecho negativo (puertas y portones):** la puerta y el portón aceptan **antepecho negativo** — escriba,
por ejemplo, **-0,30** en *Antepecho*: la abertura baja 30 cm por debajo del piso, hasta el suelo de un muro
rebajado o de una rampa. La ventana sigue con antepecho de cero hacia arriba.

**Vano libre** (Puertas > *Vano libre de paso* y Ventanas > *Vano libre de ventana*): la abertura en el
muro **sin carpintería, hoja ni vidrio**. En la fachada y en el corte aparece solo el hueco; en el 3D, el
vano vacío.

**Pasar las propiedades de una ventana a otra (y de una puerta a otra)**: con la ventana seleccionada,
**Pasar a otras ventanas ⟶** activa la **jeringa** ya con sus propiedades. Haga clic en las otras
ventanas: cada una recibe el tipo, las medidas, las hojas, el material, el marco, la moldura, los
acabados y la etiqueta — y queda en su lugar. Una puerta pasa solo a puertas, una ventana solo a
ventanas. **Esc** termina.

**La etiqueta** de la abertura seleccionada tiene dos **grips**: el del **medio** mueve el texto (sigue
sujeto a la abertura y se mueve con ella) y el del **extremo** gira. En el panel: **Ángulo de la
etiqueta (°)** y **Etiqueta de vuelta a su lugar**.

### Prioridad de materiales (quién pasa por dentro de quién)

En el encuentro de dos elementos cortados — la losa de hormigón con la mampostería, por ejemplo —
**el que tiene la prioridad mayor pasa entero y recorta al otro**, como en Archicad. Por eso la franja
de la losa atraviesa el corte sin falla, y es el muro el que se detiene en su cara.

Los valores que ya vienen listos:

| Elemento | Material | Prioridad |
| --- | --- | --- |
| Losa | Hormigón estructural | 800 |
| Muro | Mampostería | 400 |
| Tejado | Madera y teja | 300 |

Para cambiarlo en un elemento: selecciónelo, y en el panel derecho use **Prioridad en la intersección**.
Sirve para el caso contrario también — a un muro de hormigón que debe pasar por dentro de la losa basta
darle 800 y 400 a la losa.

Vale tanto para la losa de piso (desfase 0, que queda dentro de los muros de abajo) como para la de
cielo raso desplazada (que quedaría dentro de los muros del piso de arriba): en los dos casos la losa
manda en el encuentro.

### Puertas y ventanas en la fachada y en el corte

Las puertas y ventanas salen dibujadas:

- **En la fachada**: el **marco** alrededor del vano, cada **hoja** con su **bastidor** y el **vidrio** (o
  el tablero, en la puerta de madera) dentro. En la abertura **batiente**, una **V discontinua** con la
  punta en la **bisagra** — es como el plano dice hacia dónde abre. En la **proyectante**, la V apunta
  hacia arriba, porque está sujeta arriba. Una abertura que está en la fachada del fondo no aparece en la
  del frente: lo que está delante esconde lo que está detrás.
- **En el corte**: la abertura atravesada por el plano aparece como la **hoja de canto** — la línea del
  vidrio vista de perfil, del antepecho al dintel.

**Para cambiar el dibujo**, seleccione la abertura (en la planta, en la fachada o en el corte) y use
*Hojas y bastidores*, en el panel:

| Campo | Qué hace |
|---|---|
| **Hojas** | de 1 a 6. La ventana corredera nace con 2, la puerta-balcón con 4. Vale **en la planta también**: cuatro hojas correderas salen en cuatro trazos, y la puerta de dos hojas abre por los dos marcos, con un arco de medio ancho cada una |
| **Marco** | el espesor del marco alrededor del vano (estándar 5 cm) |
| **Bastidor de la hoja** | el espesor del bastidor de cada hoja, alrededor del vidrio (estándar 4 cm) |

**El vidrio no es transparente.** En la fachada y en el corte, el vano de la abertura **tapa** lo que
está detrás — sin eso se vería la casa entera a través de la ventana y el dibujo saldría recargado. Si
quiere ver a través de una de ellas (una puerta-balcón que muestra el fondo del terreno, por ejemplo),
marque **Vidrio transparente** en el panel de *esa* abertura. Es por abertura, y no por corte como en
Archicad: se puede dejar una transparente y las otras no.

**La biblioteca** tiene puertas de 60, 70, 80 y 90, puerta de dos hojas de 1,60, puerta corredera de
vidrio, puerta corredera de 1 hoja, puerta-balcón de 4 hojas, portón basculante, vanos libres, ventana de
baño fija, proyectante 0,80 x 0,60, ventanas correderas de 2 y de 4 hojas y ventana fija de 2,00 x 1,20.

**El material del marco y el de las hojas** se eligen en el **Editor de Puerta/Ventana** (desde el 13/11/2026, para puertas,
ventanas y portones):
1. Seleccione la abertura y abra **Opciones…**.
2. Haga clic en la pestaña **Editor de Puerta/Ventana** y en la página **Marco y Hoja**.
3. En **Material del Marco**, elija una de las **Maderas** (Madera, Ipé, Cumarú, Jatobá, Angelim, Itaúba, Cedro, Freijó, Tauari, Imbuia,
   Caoba, Peroba rosa, Roble, Nogal, Pino, Eucalipto y la madera pintada de blanco o de negro) o aluminio, hierro o PVC (el marco nunca es de vidrio): **solo el marco** cambia de
   color en la vista y la perspectiva del Editor. Cada madera tiene **su propia veta** (anillos, poros y manchas propios: el Angelim de franjas anchas y contrastadas, el Freijó de rayas finas y rectas...), y en el 3D la veta **corre a lo largo de cada pieza**: sube por los montantes y la hoja de la puerta y se acuesta en los travesaños (desde el 17/11/2026).
4. Para la hoja, haga clic en la página **Tipo de Hoja** y en una hoja del dibujo del Editor. En **Material**, elija madera,
   aluminio, hierro, PVC o **Vidrio** (la hoja de vidrio, como la puerta de vidrio templado). La carpintería alrededor de la hoja
   sigue su material; en la hoja de vidrio, queda en el material de la abertura. En la parte con el Relleno Vidrio, el Material
   es el de la carpintería alrededor del vidrio.
5. **OK**: la abertura (o todas las del tipo, si no marca *Solo esta*) queda con esos materiales en el 3D, el corte, la fachada
   y las cantidades (la hoja de vidrio cuenta como vidrio).

En las Definiciones de la abertura ya no están **Material / De la carpintería** (solo cambiaba el montante, y tenía Vidrio en la
lista) ni **Acabados** (porcelanato, pintura, trama en cortes y vistas): acabado y trama son de muro, losa, viga, pilar y
cubierta. Solo la abertura que el Editor no dibuja guarda el **Material** allí.

## Pisos y estructura

Pisos, losas, pilares, vigas, escaleras, rampas, barandillas y tejados.

### Pisos

Un **proyecto nuevo** ya viene con dos pisos, **Planta Baja** y **Planta de Cubierta**, cada uno con 3,15 m de altura libre, y, debajo de ellos, la **Cimentación** (de −0,30 m hasta la Planta Baja), donde van las vigas de cimentación. Para cambiarlos, use el botón **Pisos**. Un archivo abierto o una plantilla trae sus propios pisos.

El proyecto puede tener **varios pisos** — planta baja, pisos de arriba, sótanos — hasta 20. Usted
dibuja siempre en **un piso a la vez**, el que aparece en la lista de arriba (al lado de la unidad).

**Cambiar de piso:** elija en la lista de arriba, o use **RePág** (sube) y **AvPág** (baja). La selección
se limpia y el comando en curso se cancela.

**Crear un piso** — paso a paso, para una casa de dos plantas:

1. Abra la ventana **Definiciones de Pisos** (como en Archicad): en el Navegador, **clic derecho** en **Plantas** (la
   carpeta de los pisos) ▸ **Definiciones de Pisos…** — o el botón **Pisos**, arriba. La lista tiene el más alto arriba
   (como en el edificio): **N.º** (0 la planta baja), **Nombre**, **Elevación** (la cota), **Altura hasta el siguiente**,
   **Corte** e **Ítems**.
2. Haga clic en el **número** del piso de referencia (ej.: la planta baja) y en **Insertar Arriba**. El piso nuevo entra
   **justo encima** de él, con la misma altura, y los de arriba **suben** esa altura (con todo lo que tienen); usted **ya
   pasa a dibujar en él**. **Insertar Debajo** pone el piso nuevo justo debajo del elegido (él y los de arriba suben;
   debajo del más bajo, nadie sube).
3. **OK** (o la **✕**) cierra la ventana guardando los cambios. **Cancelar** deshace **todo** lo que se cambió en ella.
4. La planta baja aparece **en gris** debajo, solo de referencia: no se puede seleccionar ni tocar desde
   aquí. Los extremos y las esquinas de los muros de abajo **atraen el osnap** — úselos para dibujar los
   muros de arriba exactamente sobre los de abajo.
5. Dibuje los muros del piso normalmente. No se "empalman" con los de la planta baja, aunque pasen por
   el mismo lugar.

Para **aprovechar muros de la planta baja**, en vez de redibujarlos: en la planta baja, seleccione los
muros (y lo que más quiera: líneas, cotas, textos), y en el panel derecho, en **Otro piso**, elija el
destino y haga clic en **Copiar** (los deja aquí y pone una copia allá, en el mismo lugar) o **Llevar**
(los quita de aquí y los pone allá). Las puertas y ventanas van junto con el muro.

**En la ventana Definiciones de Pisos:**

- **Nombre** — haga clic y escriba (por ejemplo "Superior", "Cubierta técnica").
- **Elevación** (la cota del piso) y **Altura hasta el siguiente** (de piso a piso) — las dos en la **unidad del proyecto** (en cm, si el proyecto está en cm), y las dos se
  escriben en **cualquier piso**, como en el diálogo Definiciones de Pisos de Archicad:
  - cambiar la **altura** sube o baja **todos los pisos de arriba** (el edificio entero crece o se encoge);
  - cambiar la **cota** mueve **solo ese piso**: cambian la altura del de abajo y la suya, y los demás quedan donde están. En el más bajo, solo
    cambia su altura.
  - Ejemplo: Planta Cubierta en 315 y una Planta Sala 1,20 m arriba. Escriba **435** en la cota de la Planta Sala (o **120** en la altura de la
    Planta Cubierta): la Sala va a +4,35.
  - La cota queda siempre entre la del piso de abajo y la del de arriba; la altura mínima es 1 cm.
- **Borrar Piso** borra el piso elegido (haga clic en su número) **y todo lo que está en él** (pide confirmación; se puede
  deshacer con Ctrl+Z); los de arriba bajan. Para ir a un piso, use el Navegador (doble clic) o la lista de arriba.
- **Insertar Debajo** en el más bajo crea un sótano.
- *Mostrar el piso de abajo en gris* — desmarque para dibujar sin la referencia. Las **puertas y
  ventanas** del piso de abajo aparecen en gris junto con los muros.

Las **losas** y los **tejados** se dibujan con sus propias herramientas (vea abajo), cada uno en su piso.
Los **cortes y las fachadas** muestran el edificio entero, con todos los pisos apilados. La línea de
corte, marcada en cualquier piso, vale para todos.

La altura de cada piso se cambia **solo aquí**, en la ventana **Definiciones de Pisos** (columna *Altura hasta el siguiente*) — el campo que
estaba en el panel Proyecto salió (08/10).

### Mostrar en los pisos (el elemento en otras plantas)

Como el *Mostrar en Plantas* de Archicad. Cada **muro**, **losa**, **cubierta**, **pilar** y **viga** elige en
qué **plantas** aparece además de la de su piso, y **cómo** aparece en las otras. Es lo que pone los cercos y
las aceras de la planta baja en la **planta de cubierta**, en gris claro, o muestra discontinua la losa del
piso de arriba.

Lo que viene de otro piso **atrae el osnap** (las esquinas, el medio y el lado — y la perpendicular) y la **línea
guía** se pega a sus lados, como si estuviera aquí: se puede alinear el muro de la planta baja con el borde de la
losa del piso superior proyectada.

**Paso a paso — los cercos de la planta baja en la planta de cubierta:**
1. En la **planta baja**, seleccione los cercos y las aceras (clic y **Shift**+clic, o la ventana de
   selección).
2. En el panel, en **Mostrar en los pisos**, elija **Aparece en la planta: En el propio y en el de arriba**.
3. En **En los otros pisos**, elija cómo aparecen allí: **Gris claro** (solo las aristas en gris claro,
   sin trama ni relleno), **Discontinuo** o **Solo el contorno (línea llena)**.
4. Vaya a la **planta de cubierta** (o abra el plano): están allí, en el estilo elegido.

Las opciones de **Aparece en la planta**:

| Opción | En qué plantas aparece |
|---|---|
| Solo en su propio piso (el estándar) | solo en la planta de su piso |
| En el propio y en el de arriba | también en la planta del piso justo arriba |
| En el propio y en el de abajo | también en la planta del piso justo abajo |
| En el propio, el de arriba y el de abajo | en los dos vecinos |
| En el propio y en todos los de arriba | en todas las plantas por encima de él (la planta de cubierta de una casa de dos plantas, por ejemplo) |
| En todos los pisos | en todas las plantas |

Detalles:
- En los otros pisos el elemento **solo aparece**: no se selecciona, no se edita y no atrae el osnap allí.
  Para tocarlo, vaya a su piso.
- Vale en la **pantalla**, en el **plano** y en el **PDF/SVG/DXF** — y el marco de la planta en el plano
  crece para que quepa lo que vino de otro piso.
- La **puerta, el portón y la ventana** del muro van juntos, en el mismo estilo (el portón del muro aparece en
  la planta de cubierta, en gris como el muro).
- La **capa** sigue mandando: en una capa oculta, no aparece en ningún lugar.
- Con varios elementos seleccionados, la elección va a todos. **Ctrl+Z** deshace.
- Esto es distinto de *Mostrar el piso de abajo en gris* (ventana **Pisos**), que pone **todo** el piso de
  abajo en gris, **solo en la pantalla**, como referencia para dibujar.

### Calco y Referencia (otro piso teñido debajo)

Como el *Calco y Referencia* de Archicad: **otro piso** aparece **debajo** del que usted está dibujando,
**teñido de un color** (naranja al principio), para dibujar un piso encima del otro — la planta de cubierta
sobre la planta baja, el superior sobre la planta baja, el sótano debajo de ella.

**Paso a paso — dibujar la cubierta sobre la planta baja:**
1. Vaya a la **planta de cubierta** (lista de arriba, o **PageUp**).
2. Haga clic en **Calco**, en la **barra de abajo**. Se abre la ventana *Calco y Referencia*.
3. Marque **Mostrar la referencia**. El piso de abajo (la planta baja) aparece entero — muros, puertas,
   ventanas, zonas, tramas, cotas — **en naranja**, debajo del dibujo de la cubierta.
4. En **Referencia**, elija **qué** piso sirve de referencia (cualquiera, de arriba o de abajo).
5. En **Color de la referencia**, haga clic en un cuadradito (naranja, azul, verde, magenta, gris) o elija
   **cualquier color** en el último, el selector de color.
6. **Intensidad de la referencia** — arrastre: más fuerte o más apagada (10% a 100%).
7. **Intensidad del piso activo** — arrastre para **apagar un poco el piso en el que está** y ver mejor la
   referencia (20% a 100%; vuelva a 100% para lo normal).
8. Dibuje: **todo lo que está en la referencia atrae el osnap** — los extremos, medios y caras de los muros,
   la escalera, la viga, el pilar, la losa, la cubierta, la trama y el dibujo 2D (línea, polilínea,
   rectángulo, círculo, elipse, arco, bloque). Los elementos nuevos caen exactamente sobre los de la referencia.
9. **⇄ Intercambiar referencia y activo** — va al piso de la referencia, y el actual pasa a ser la
   referencia (para comprobar de un lado y del otro).

El control queda **solo en el botón Calco del pie** (la ventana Pisos ya no tiene el botón Referencia).

Detalles:
- La referencia **solo aparece**: no se selecciona ni se edita. Para cambiarla, vaya a su piso.
- Vale **solo en la planta, en la pantalla**: no va al plano, al PDF, al SVG ni al DXF.
- Mientras el calco está activo, toma el lugar del *piso de abajo en gris*.
- La elección (activo, piso, color e intensidades) queda guardada en el computador.
- Para apagarlo: desmarque **Mostrar la referencia** (el botón **Calco** de la barra de abajo queda encendido
  mientras está activo).


### Hojas de trabajo (el croquis como referencia)

![Calco y Referencia: la Cimentación aparece en naranja debajo de la planta baja. La hoja de trabajo aparece de la misma forma.](manual/folha-referencia.jpg?v=d160edc3)

La **hoja de trabajo** es un lienzo de dibujo **independiente**, como el de Archicad: no es un piso ni una vista
del modelo. En ella entra el **croquis** — la planta en DWG/DXF del relevamiento, la imagen escaneada, el dibujo
2D — y puede aparecer **debajo de la planta**, como referencia para dibujar encima.

1. En el Navegador (Mapa del Proyecto), haga clic en el **＋** al lado de **Hojas de trabajo** (o en el botón
   **＋ Hoja de trabajo** de abajo). La hoja se abre (su pestaña tiene el nombre en cursiva). Cambie el
   **nombre** en el panel (por ejemplo *REF PLANTA DWG*).
2. **Insertar DXF / DWG…** pone el dibujo de AutoCAD/ZWCAD en la hoja (líneas, textos, sombreados, bloques). **Insertar imagen…** usa la herramienta Imagen. También se puede
   dibujar, acotar y escribir en ella.
3. **Mostrar como Calco y Referencia**: vuelve a la planta, con el dibujo de la hoja **debajo**, en el color de
   la referencia (naranja). Los extremos y las líneas del croquis **atraen el osnap** — dibuje los muros encima.
4. ¿Cambió el dibujo de la hoja? La referencia cambia junto. Para apagarla: botón **Calco** en la barra de abajo
   (la ventana también elige otra hoja o un piso como referencia, el color y la intensidad).

> [!NOTA]
> La hoja de trabajo está en mm del mundo, como la planta: lo que se dibuja en ella coincide con el proyecto.
> Puede ir al plano como cualquier vista. **Borrar la hoja** (en el panel) quita la hoja y lo que tiene.

### Losas

**Ubicación del Plano de Referencia (como en Archicad).** El plano que da la altura de la losa: el
**Desplazamiento** se mide desde él. En la losa básica, **Superior** (el predeterminado, el de siempre) o
**Inferior**; en la compuesta con núcleo (las capas de hormigón o de mampostería entre los acabados), también
**Superior del Núcleo** e **Inferior del Núcleo**.

1. Seleccione la losa y abra los **Ajustes** (o use la Infobox): **Ubicación del Plano de Referencia**.
2. Elija el plano. Como en Archicad, el desplazamiento queda y **la losa se reposiciona**: con Inferior, la base de
   la losa pasa a estar en el desplazamiento. El campo pasa a llamarse **Desplazamiento del plano de referencia**,
   y el panel muestra la cota superior y la del plano.
3. En la **vista 3D**, la losa seleccionada muestra el plano de referencia como una **línea azul gruesa**, con la
   forma de su cara superior.
4. Para las losas nuevas, la herramienta **Losa** tiene el campo **Plano de Referencia**.

**Junta entre elementos en el mismo plano (como en Archicad).** En los alzados y en 3D, la línea entre dos
elementos cuyas caras quedan en el **mismo plano** desaparece: el muro que sube hasta la cara superior de la losa,
el borde de la losa y el antepecho encima, todos enrasados por fuera, forman una sola cara (desde el 30/11/2026
también cuando las caras se superponen, como la losa apoyada en el muro). Las esquinas reales y los bordes sin nada
del otro lado siguen.

**El borde (la cara del espesor), como en las "Opciones de bordes" de Archicad.** Cada lado de la losa
tiene el acabado de su cara lateral:

- **Automático** (el estándar): donde la losa apoya en el muro exterior, en el 3D queda **retranqueada
  dentro del muro** (hasta el eje), como en la obra — la fachada pasa lisa por fuera, sin la franja ni
  las líneas del espesor. Donde la losa sobresale del muro (balcón, alero de losa), el borde aparece con
  la pintura de los muros.
- **Lado a lado, por el panel:** seleccione la losa; en **Bordes**, cada lado aparece con el rumbo y el
  largo (*Lado 1 — sur, 815 cm*) y su lista de acabado. El lado que está eligiendo queda **resaltado en
  naranja** en la planta.
- **Por la planta:** seleccione la losa y haga clic en el **cuadradito azul** del medio del lado (no en
  la bolita hueca un poco hacia fuera — esa activa y desactiva el borde vivo). En la paletita que
  aparece, el último botón es el del **acabado**. En la ventana, elija el acabado de la lista (o
  *Hormigón visto*) y **Aplicar a**: *Borde clicado* o *Todos los bordes de la losa*. OK.
- **Todos de una vez:** en el panel de la losa, **Acabado de todos los bordes**.
- Eligiendo un acabado para un lado (incluso *Hormigón visto*), ese borde **aparece** en el 3D, con él.

El borde aparece en la vista 3D (y en Renderizar con IA). Cada borde puede tener un acabado diferente.

1. Vaya al piso de la losa (lista de arriba) y pulse **J** (o el botón **Losa**, en Construcción).
2. En el panel derecho, elija el **espesor**, la **posición** y la **trama en el corte**:
   - **Piso** — la cara superior de la losa queda en la cota del piso (la losa de piso);
   - **Cielo raso (techo)** — la cara superior queda en el techo del piso (la losa de cubierta, debajo
     del tejado);
   - **Trama de la losa en el corte** — el relleno que la losa cortada muestra en los cortes (hormigón
     armado, por ejemplo), con color, fondo, escala y ángulo, igual que la trama de los muros.
3. Haga clic en las esquinas de la losa. Las esquinas de los muros atraen el cursor. Para cerrar, haga
   clic en la **primera esquina**, o use el **botón derecho**, **Enter** o la tecla **C**. **Esc** borra la
   última esquina.

**Escribiendo las medidas, como en el muro:** con la primera esquina ya marcada, **mueva el ratón en la
dirección del lado** y **escriba la medida** — la caja se abre sola, **Enter** pone la esquina
exactamente a esa distancia. **Tab** cambia al campo del ángulo, y `400<30` también funciona. Así se
dibuja una losa de balcón de 3,00 × 2,50 sin ningún muro en que apoyarse.

**El último lado cierra alineado:** las esquinas que ya marcó pasan a **proyectar alineación** (las
guías discontinuas de la tecla **G**). Al acercarse a la vertical o la horizontal de la primera esquina,
el cursor se pega a ella y aparece la línea discontinua — así el contorno cierra bien, sin sobra ni
falta. Vale también en la **Zona por polígono**, en el **perímetro del tejado** y en la **Trama punto a
punto**.

Además, siempre que el punto en curso quede **alineado con una esquina ya marcada**, una **línea
discontinua azul sale de esa esquina hasta el punto**, con una bolita en el origen — es la confirmación
de que el contorno va a cerrar en el lugar correcto. Aparece **incluso cuando la medida del lado se
escribió**, que es justamente cuando el cursor no está encima de la alineación.

**Losa por rectángulo, con las medidas X e Y:** en el panel de la herramienta, **Cómo dibujar: Rectángulo —
dos esquinas o X e Y**.
1. Haga clic en la **primera esquina** (las esquinas y las caras de los muros atraen el cursor).
2. Haga clic en la **esquina opuesta** — o **empiece a escribir** la medida: se abre la caja con **X** e **Y**;
   **Tab** pasa de una a la otra, **Enter** confirma. El lado hacia el que crece la losa viene del ratón
   (muévalo al lado correcto antes de escribir).
3. La losa nace con el espesor, la posición y la trama del panel.

Para volver a dibujar por las esquinas, **Cómo dibujar: Polígono — haga clic en las esquinas**.

**Atajos para no contornear a mano:**

- **Barra espaciadora** (la varita de Archicad): lleve el cursor **dentro** de una habitación cerrada por
  muros — o de un rectángulo, círculo, elipse o polilínea cerrada — y pulse **espacio**. La losa sale
  lista con ese contorno. Es la manera rápida de hacer las losas de piso de la planta baja, habitación
  por habitación.
- **Losa en el ambiente clicado** (en el panel): arma el próximo clic. Haga clic dentro del ambiente y
  la losa nace allí — lo mismo que la barra espaciadora, para quien prefiere el ratón.

La barra espaciadora solo se vuelve varita en las herramientas **Zona**, **Losa** y **Tejado**, y solo
antes de la primera esquina. Después de que empezó a contornear — y en cualquier otra herramienta —
sigue siendo el **arrastre de la pantalla**. Un contorno con huecos entra solo por el lado de fuera: la
losa no queda perforada.

Después, seleccione la losa (clic dentro de ella) para cambiar espesor, posición, **trama en el corte**
y un **desfase** de la cara superior (para rebajar la losa de un baño, por ejemplo, escriba −5). Las
esquinas y el medio de cada lado tienen grips. En la planta, la losa de piso aparece con discontinuo
corto y la de cielo raso con discontinuo largo.

**Bordes vivos (el borde visible del piso):** la losa de una terraza, de un balcón o de un área de
servicio tiene lados que **aparecen de verdad** en el dibujo — el borde del piso, donde termina — y
lados que quedan escondidos detrás del muro. Con la losa seleccionada, aparece una **bolita justo al
lado del medio de cada lado**, un poco hacia fuera de la losa:

- **haga clic en la bolita** y ese lado pasa a ser **vivo**: sale en **línea llena**, un poco más
  gruesa, como en el dibujo de arquitectura; haga clic de nuevo y vuelve al discontinuo;
- la bolita queda **azul llena** en los lados vivos y **blanca** en los discontinuos;
- queda **fuera** del lado a propósito: en el **medio** del lado vive el **grip que estira ese lado** (el
  cuadradito azul). Antes las dos cosas estaban en el mismo punto y la bolita robaba el clic;
- en el panel de la losa, los botones **Todos vivos** y **Todos discontinuos** resuelven la losa entera
  de una vez.

Lo que es vivo sale lleno también en el corte del plano, en el PDF y en el SVG. Y el contorno de la losa
— vivo o discontinuo — lo usan la **Zona** y la **Trama** para cerrar un ambiente que no tiene muro por
todos los lados.

**Trama de la superficie (en la planta)**: con la losa seleccionada, **Mostrar la trama de la
superficie** dibuja el piso visto desde arriba dentro de ella — el despiece de la cerámica, el césped
del jardín —, en la planta y en el plano, debajo de los muros (como la "superficie de cubierta" de
Archicad). Elija el patrón en el editor o en **Copiar la trama de** un acabado de la biblioteca
(Cerámica 30 x 30, Porcelanato 60 x 60, Césped, Tierra...). La **escala** en el **modelo** da el tamaño
de la pieza (3 = 30 cm).

**Huecos en la losa** (shaft, escalera, vacío de doble altura) — como el *Restar del polígono* de
Archicad:
1. Dibuje el contorno del hueco con las herramientas 2D: **círculo**, **rectángulo**, **elipse** o
   **polilínea cerrada**.
2. Seleccione la losa y elija **perforar**: por el botón **Perforar con un contorno 2D…** del panel, o
   haciendo clic en un **grip** de la losa (una esquina o el medio de un lado) — la **paletita** se abre
   con el botón del hueco.
3. Lleve el cursor **dentro** del contorno y **haga clic** (o pulse **Espacio**).

El hueco sale con la forma del dibujo. **Hueco de dentro × recorte del borde**: el contorno que queda
**entero dentro** de la losa es un hueco — en la planta recibe la **X fina** de "vacío". El que **sobrepasa
el borde** (o lo toca) no es hueco: es un **recorte** — el borde de la losa pasa a contornear el rasgo,
**sin X**, y el pedazo del dibujo que queda fuera de la losa aparece solo discontinuo fino, con la losa
seleccionada (como en Archicad). En el 3D y en el corte la losa sale recortada, sin ninguna pared de hueco
fuera de ella. El hueco aparece en la planta (el contorno con una X fina), en el corte, en la fachada y en el
3D, y **se descuenta** del área y del volumen de la losa en las cantidades. El dibujo 2D se puede borrar:
el hueco queda. **Quitar el último** deshace; la **varita** (la barra espaciadora en la herramienta Losa)
ya trae los contornos de dentro del ambiente como huecos. Mover, copiar, girar y espejar la losa llevan
los huecos junto. En el 3D, en el corte y en la fachada la losa perforada sale con las caras **lisas**: solo
las aristas del borde y de los huecos, sin empalmes ni puntitos, por más huecos y recortes que tenga.

**Los compuestos en las cantidades: capa por capa** (26/11/2026) — el muro, la losa y la cubierta hechos con un **compuesto** (ventana
**Compuestos**) entran en las cantidades por sus capas, y no por el espesor entero:
- Cada capa tiene una **función**, sacada del nombre y de la trama: **Hormigón**, **Mampostería** (ladrillo, bloque), **Mortero** (revoque,
  emboço, salpicado, contrapiso, regularización), **Acabado** (piso, cerámica, yeso) u **Otro** (maderamen, teja, montante).
- **Losa compuesta:** el hormigón es solo la capa de hormigón ("Laje 12": 8 cm, 1,00 × 1,00 × 0,08 = 0,080 m³, y no 0,120); el mortero de
  arriba es la **regularización**, el de abajo el **revoque**, el acabado de arriba el revestimiento. En el suelo, las capas de abajo no cuentan.
- **Muro compuesto:** la **mampostería** es solo el núcleo (el ladrillo de 9 cm de "Alvenaria 15"), ya sin vanos, estructura y dinteles; el
  mortero de cada lado es el **revoque** de esa cara (el área de la cara × el espesor); la capa de hormigón va a **Muros de hormigón**.
- **Muro simple** (sin compuesto): la mampostería es el espesor entero y el **revoque es de 2 cm** en cada cara.
- **Cubierta compuesta:** cada capa por el **área inclinada** × el espesor.
- En **Cantidades…**: la tabla **Capas de los compuestos** (cada capa con el área y el volumen) y, en la de revoque, la columna **Revoque (m³)**.

**La losa en las cantidades: el Sistema** (25/11/2026) — paso a paso:
1. Seleccione la losa y abra **Definiciones…**. La **Posición** dice si es **Piso** o **Cielo raso**.
2. **Sistema**: **Maciza de hormigón** o **Prefabricada (viguetas)**. En la prefabricada, elija el **Tipo** (H8, H12, H16, H20 o H25) y
   el **Relleno** (Cerámica/bovedilla o EPS/telgopor); el espesor de la losa pasa a ser la altura del relleno más la capa (H12 en piso: 16 cm).
3. La losa de **Piso en la planta baja** (en el suelo) es el **contrapiso**: el Sistema muestra **Contrapiso de hormigón** y la prefabricada queda desactivada.
4. En **Cantidades…**, la tabla **Losas**, losa por losa:
   - **Piso en el suelo:** el hormigón del contrapiso (en el espesor), la **regularización de 2 cm** y el **área a revestir**; nada abajo.
   - **Piso sobre la planta baja:** el hormigón (maciza) o la **capa de 4 cm** (prefabricada), la regularización de 2 cm y el área a
     revestir encima; el **revoque de 2 cm** y la **pintura** abajo.
   - **Cielo raso:** el hormigón (maciza) o la **capa de 5 cm** (prefabricada); el revoque de 2 cm y la pintura abajo.
   - La tabla **Losas prefabricadas** suma el área por tipo y relleno, y la del **Hormigón** separa Losas, Capa de las losas
     prefabricadas y Contrapisos.
   - Arena, grava y cemento: cuando se definan las dosificaciones.

**Retranqueo del borde (el revoque)** — paso a paso, para la losa que apoya en los muros:
1. Dibuje el perímetro de la losa por las **caras de afuera** de los muros (el osnap toma las esquinas).
2. Seleccione la losa y, en el panel, haga clic en **Retranquear 2 cm (revoque)** — o escriba otro valor en
   **Retranqueo del borde** (1,5 a 3 cm es el revoque; 0 quita el retranqueo).
3. La losa pasa a quedar ese tanto **hacia adentro en todos los lados**, en la estructura desnuda: en la
   **fachada** y en el **3D** su borde desaparece detrás de la cara del muro, y en el **corte** aparece la franja
   del muro del revoque al lado de la losa. En la **planta** la losa también aparece retranqueada (y el área del
   panel ya sale con el retranqueo); el perímetro dibujado, donde están los grips, aparece fino y discontinuo con
   la losa seleccionada.

Incluso sin retranqueo, la **junta enrasada** ya no raya el dibujo: la arista que cae **dentro** de otra cara del
mismo plano (la losa en el plano de la cara del muro) no aparece en la fachada ni en el 3D, y en el corte la cara
del muro que sube por detrás ya no atraviesa la losa cortada.

### Pilares y vigas (la estructura)

Son los elementos de **hormigón**: tecla **⇧I** (o el botón **Pilar**) y **⇧V** (o **Viga**), en el grupo
Construcción. Los dos nacen en la capa **Estructura** y tienen **prioridad sobre la mampostería** — el
muro descuenta su volumen en el corte, en la fachada y en las cantidades.

**El pilar**

1. En el panel derecho, elija la **sección**: *rectangular o cuadrada* (ancho × profundidad, con
   ángulo propio) o **circular** (diámetro).
2. En **Sujeto al cursor**, haga clic en uno de los **nueve puntos del cuadradito** — es el mismo dibujo
   de Archicad: el borde es la sección del pilar y los puntos son el eje, las cuatro esquinas y el medio
   de los cuatro lados (en la sección circular, el centro y los cuatro cuadrantes). El punto elegido
   queda azul y su nombre aparece al lado.
   - **Desfase en X** y **Desfase en Y** (01/12/2026): el cursor queda alejado del punto, **hacia fuera** del
     pilar. P. ej.: la esquina inferior izquierda con **1,5** y **1,5 cm** — haga clic en la esquina del muro
     terminado (con el revoque) y el pilar entra en el ladrillo, con el revoque ya descontado. En la esquina valen
     los dos; en el medio de una cara, solo el de esa cara; en el eje, ninguno. Negativo: hacia dentro. Es solo de
     la inserción (el pilar colocado no lo guarda).
3. Haga clic donde va. **Las esquinas y las caras de los muros atraen el cursor** — así se encaja el
   pilar en la esquina del muro — y la vista previa muestra la sección ya en el lugar donde va a caer.

**Hasta dónde va el pilar:** nace en el **piso** y sube hasta el **techo**. En el panel hay dos ajustes
independientes:

- **Subir el tope** — lleva el tope más allá del techo (para que entre en el piso siguiente);
- **Subir o bajar la base** — baja la base (zapata, viga de cimentación) o la levanta.

Quien prefiera dar la medida directamente cambia **Tope** a *No vinculado (altura propia)* y escribe la altura.

**El Tope vinculado al piso** (02/12/2026, como el del muro y el de Archicad): **Original + 1** es el techo del piso del pilar (lo de siempre);
**Original + 2**, **+ 3**... llevan el pilar hasta el techo del piso de arriba, atravesando los pisos (el pilar de dos plantas, el tanque de agua).
Al lado de cada opción aparece el nombre del piso. **Subir el tope** sigue valiendo desde ahí (negativo para parar bajo la viga). El pilar que sube
aparece **cortado en la planta de los pisos de arriba** que atraviesa; para editarlo, selecciónelo en su piso. El 3D, el corte, la fachada, el IFC
y las cantidades (hormigón y armadura) usan la altura entera. Justo debajo del Tope, la **Planta de Origen** (vea en los Muros) dice de qué piso es
el pilar, y al cambiarla lo lleva a otro.

**La viga**

1. En el panel, la **sección** (ancho × alto) y dónde se sujeta: **techo del piso** (lo normal — la viga
   cuelga de la losa) o **piso** (viga de cimentación). **Subir o bajar** la mueve.
2. En **Sujeto al cursor**, el mismo cuadradito de nueve puntos — aquí es la **sección de la viga**:
   - en **horizontal**, la línea que dibuja es la **cara izquierda**, el **eje** o la **cara derecha**
     (izquierda y derecha en el sentido en que dibuja);
   - en **vertical**, la cota de referencia toca el **tope** de la viga (lo normal, cuelga), su
     **medio**, o la **base** (la viga se asienta encima, como una viga de piso).
   - **Desfase en X** y **Desfase en Y** (01/12/2026; en Z no hay: para eso, **Subir o bajar**): la **X** aleja
     los **extremos** de la viga de los puntos marcados, hacia dentro (1,5 cm = el revoque de los muros en los
     extremos); la **Y** aleja la línea dibujada de la **cara** elegida, hacia fuera de la viga (con el eje en la
     cuadrícula, no vale). Negativo: lo contrario. En la viga seleccionada, en las Definiciones, cambiar el desfase
     mantiene la línea dibujada y mueve el cuerpo.
3. Haga clic en los **dos extremos**. Las esquinas y las caras de los muros atraen el cursor, y la vista
   previa muestra el ancho y la medida.

**Estirar la viga:** selecciónela y tire de uno de los **grips de los extremos**. Están en la esquina
por donde se insertó la viga — si la dibujó por la cara, el grip está en la cara. Tirando, la viga queda
más larga o más corta, y la cara de referencia sigue en su lugar.

**En planta, la viga no estropea el dibujo del muro.** En el panel, el campo **En planta**:

| Opción | Cómo aparece |
|---|---|
| **bordes discontinuos** (estándar) | los dos bordes en línea discontinua y **sin relleno** — la viga está por encima del plano de corte, y la trama del muro de abajo sigue legible |
| **bordes continuos** | línea llena, para la **viga vista**, fuera del muro |
| **no aparece en la planta** | para la viga embutida, cuando no quiere ningún trazo encima de la mampostería |

Esto vale **solo en la planta**: en el **corte** y en la **fachada** la viga se dibuja como cualquier
elemento **seccionado**, con su trama (hormigón armado por defecto).

**La estructura embutida no raya el dibujo.** Cuando el pilar o la viga está **entero dentro del muro**,
no dibuja ningún borde en las vistas — antes se escapaban algunos trazos de la pieza que estaba en el
muro del fondo, por ser superficies pegadas una a la otra. Donde el corte atraviesa la pieza, sigue
apareciendo cortada, con su trama; y un pilar **mayor que el muro** sigue mostrando el contorno, porque
allí realmente aparece.

**Seleccionar lo que está dentro del muro:** detenga el ratón encima y pulse **Tab** — el resaltado pasa
por el pilar, la viga y el muro, uno por vez, y el clic toma lo que esté resaltado. Es el mismo Tab de
la losa y de la cubierta.

**Copiar a otro piso:** seleccione los pilares y las vigas y use *llevar* o *copiar a otro piso*, en el
panel de lo seleccionado — la pieza copiada nace en el piso de destino.

**La capa Estructura apagada:** los pilares y las vigas **desaparecen del dibujo**, pero siguen
**descontando el volumen** del muro, de la losa y de la cubierta que atraviesan. Ocultar la capa es una
decisión de dibujo, no de obra: el hormigón no se vuelve mampostería.

**Volumen:** el panel de cada pieza muestra la sección, las cotas de base y tope, la altura (o el largo)
y el **volumen en m³** — es lo que alimenta las cantidades de hormigón.

### Armadura y vigas de cimentación

El pilar, la viga y la viga de cimentación guardan su armadura para las **cantidades y el presupuesto**. **No aparece en el dibujo**.

**La armadura de un pilar o de una viga:**
1. Seleccione el pilar o la viga y haga clic en **Definiciones…**. Para las piezas que todavía va a dibujar, use el panel de la herramienta Pilar o Viga.
2. Abra la sección **Armadura (para las cantidades)**.
3. Complete:
   - **Barras longitudinales:** la cantidad y el **Diámetro (CA-50)**: 8,0 mm (5/16"), 10,0 mm (3/8") o 12,5 mm (1/2").
   - **Recubrimiento.**
   - **Estribo (CA-60):** 5,0 mm (3/16") o 6,3 mm (1/4"), y la **Separación de los estribos**.
   - **Gancho del estribo, en cada punta.** El valor por defecto es 5 cm, el mínimo de la NBR 6118. Con 0, el estribo es solo el rectángulo.
   - **Adicional en cada barra:** el empalme o el anclaje, si quiere contarlo.
4. Debajo, el resumen de la pieza: la longitud de las longitudinales y cuántas barras de 12 m, el tamaño de **un estribo**, cuántos estribos y cuántas barras de 12 m, y el peso del acero.

**Las cuentas:**
- **Estribo** = perímetro de la sección − 8 × recubrimiento + los 2 ganchos. En un pilar de 20 × 30 con 3 cm de recubrimiento: 100 − 24 = 76 cm, más 10 cm de ganchos = 86 cm. En el pilar redondo, π × (D − 2 × recubrimiento) + ganchos.
- **Cantidad de estribos** = la luz ÷ la separación, redondeado hacia arriba, + 1. En el pilar, la luz es su altura; en la viga, la longitud menos el recubrimiento de las dos puntas.
- **Longitudinales** = la cantidad × (la altura del pilar, o la longitud de la viga menos los recubrimientos de las puntas, + el adicional).
- **Barras de 12 m** = la longitud total ÷ 12 m, redondeado hacia arriba.
- **Peso** = la longitud × la masa nominal de la NBR 7480: 5,0 mm: 0,154 kg/m; 6,3 mm: 0,245; 8,0 mm: 0,395; 10,0 mm: 0,617; 12,5 mm: 0,963.

**Vigas de cimentación:**
- El documento nuevo ya nace con el piso **Cimentación**, de −0,30 m hasta la Planta baja. Cambie su altura en **Pisos** si hace falta.
- Las vigas de cimentación son las vigas de ese piso, con la cara superior en la **base del muro** que está encima (con la Base 0, en el piso de la Planta baja).

1. **Modelado ▸ Vigas de Cimentación…**
2. Escriba la **Sección** (ancho y alto) y la **Armadura**.
3. Elija **dónde**: **Bajo todos los muros del piso** (la Planta baja) o **Bajo los muros seleccionados**.
4. Haga clic en **Crear bajo los muros**. Cada muro recibe una viga por su eje; el muro curvo se vuelve tramos rectos. Pedirlo de nuevo no duplica las vigas.

**La esquina:** cuando dos vigas terminan en el mismo punto sin estar en línea (la esquina en L), cada una se alarga media anchura de la otra, y la esquina queda llena. Vale también para la viga dibujada con la herramienta **Viga**. Las vigas de cimentación que ya existían ganan la esquina al **Crear bajo los muros** de nuevo. En la T, la viga que llega ya queda dentro de la otra. En el hormigón, el trozo en que dos vigas se encuentran cuenta **una sola vez**. En la planta, el contorno sale sin la línea de una viga dentro de la otra.
5. O haga clic en **Dibujar una a una**: el programa va al piso Cimentación con la herramienta **Viga**, que allí ya usa la sección y la armadura de la viga de cimentación. Haga clic en las dos puntas de cada viga.

En el proyecto que aún no tiene la Cimentación, se crea 0,30 m debajo del piso más bajo, y los otros pisos no se mueven.

**La viga de cimentación acompaña al muro:** cada viga creada bajo un muro queda ligada a él. Cambie la **Base** del muro (en las Definiciones o en la Infobox, por ejemplo −30 cm) y la viga baja junto, con la cara superior siempre en la base del muro, en 3D, cortes, fachadas y cantidades. La viga dibujada una a una sobre el eje de un muro también se liga sola, y las vigas de cimentación de proyectos anteriores pasan a acompañar el muro al abrir el archivo. La cara superior de la viga ligada queda **siempre** en la base del muro: en las **Definiciones** de la viga, **Subir o bajar** aparece bloqueado (para cambiar la altura, cambie la Base del muro). **Acompañar la base del muro** muestra la liga; solo desmarcándola la viga queda suelta, a la altura que usted escriba.

### Perfiles complejos y molduras de techo

![El Gestor de Perfil: la lista de los perfiles, la vista previa y dónde se usa cada uno.](manual/gestor-de-perfil.jpg?v=88bfdb00)

**Perfil complejo** (como el de Archicad: Opciones ▸ Perfiles Complejos): la sección dibujada (una o más tramas), usada en el **muro**, la
**viga**, el **pilar** y la **moldura del techo**. El proyecto nuevo trae algunos listos (molduras, buña, moldura de cielorraso, pilar en L y en T,
viga T, murete con albardilla).

**Crear o editar un perfil:**
1. **Opciones ▸ Perfiles Complejos ▸ Gestor de Perfil…** A la izquierda, la lista: **Nuevo**, **Duplicar**, **Capturar** y **Borrar**. En el
   medio, la **vista previa** del perfil (la **cruz roja es el origen**: muro, el eje en la base; viga, el eje en la cota de referencia; pilar,
   el centro; moldura, la esquina del muro con el techo). A la derecha, el **Nombre** y **Usar con**. La ventana se **estira por la esquina de
   abajo a la derecha**; el botón **⛶ Encuadrar**, en la esquina de arriba junto a la ✕, la hace ocupar la pantalla. En la vista previa, la **rueda del mouse** acerca y aleja, el **arrastre** mueve la vista, y los botones **−**, **+** y **Ajustar** quedan junto a Editar…. **OK** guarda; **Cancelar** desiste.
2. **Editar…** (o doble clic en el nombre o en la vista previa) abre el perfil en el **Editor de Perfil**, en el **área de dibujo** (la pestaña
   *Perfil: nombre*), como en Archicad: un área de dibujo 2D de verdad, con zoom, osnap, Ortogonal, medidas tecleadas y **todas las
   herramientas 2D**: Línea, Polilínea, Rectángulo, Círculo, Elipse, Arco, Cota, Texto, y **Mover, Copiar, Rotar, Simetría, Empalme,
   Recortar, Extender, Dividir, Equidistancia, Estirar**. Las de modelado (Muro, Losa...) no valen allí.
3. **Solo las TRAMAS entran en el perfil** (como en Archicad): dibuje la sección con líneas y, con la herramienta **Trama**, **haga clic
   dentro** de cada área cerrada. Una trama dentro de otra es un **hueco** (el pilar hueco: el perfil circular con el círculo de dentro sale hueco en planta, 3D, corte y hormigón). Las líneas, cotas y textos quedan como **apoyo** del dibujo.
4. **Seleccione una trama** para elegir la **Trama**, el **Color** y, en *En el perfil*, el **Material (nombre)** y el **Material en el 3D**.
5. **Guardar Perfil** (en el panel) pasa las tramas al perfil; los elementos que lo usan reciben la forma nueva. **Cerrar el editor** vuelve
   a la planta.

**Un dibujo de la planta como perfil:** dibuje la sección en la planta, selecciónela y elija **Opciones ▸ Perfiles Complejos ▸ Capturar Perfil
de la Selección**: las áreas que el dibujo cierra se vuelven las tramas de un perfil nuevo, *Personalizado*, abierto en el Editor de Perfil
(el origen en la esquina de abajo a la izquierda). También vale copiar en la planta (**Ctrl+C**) y pegar en el editor (**Ctrl+V**).

**Usar el perfil:** seleccione el elemento, abra **Definiciones…** y elija: en el **muro**, el **Perfil complejo**; en la **viga**, la
**Sección**; en el **pilar**, la **Sección**. Aparece en el **3D**, el **corte**, la **fachada** y las **cantidades** (el hormigón por el área).

**Moldura y cornisa del techo** (Archicad lo hace con la viga de perfil complejo; aquí el comando la pone sola):
1. **Modelado ▸ Sanca e moldura do forro**. En el panel: el **Perfil**, **Dibujar**: **Por el ambiente** o **Libre**, y **Subir o bajar del techo**.
2. **Por el ambiente:** haga clic dentro del ambiente: la moldura corre por todo el perímetro, en la cara interior de los muros. **Libre:**
   haga clic en las esquinas; clic en la primera para cerrar, o **Enter** para terminar abierta.
3. La altura: el **techo** es el fondo de la losa que cubre el ambiente (sin losa, el techo de la planta), más el Subir o bajar.
4. Cada tramo es una viga con el perfil (Definiciones); las esquinas en inglete; en las **cantidades**, en metros, por perfil.

### Parasoles y paneles

El listón de madera, el parasol de aluminio y el panel de listones metálicos, como lo hace el Muro Cortina de Archicad con las lamas; aquí es
un solo elemento, puesto por la línea. Paso a paso:
1. **Modelado ▸ Parasoles y paneles**. En el panel de la herramienta, el **Modelo** (listones verticales de madera 5 × 2,5 cm, listones anchos,
   parasol vertical de aluminio a 45°, aletas verticales, parasol horizontal de aluminio, parasol horizontal de madera, panel de listones
   metálicos negros) o **Personalizado**.
2. **Lamas**: **De pie (vertical)** o **Acostadas (horizontal)**. La **Sección de la lama**: **Rectangular** (el **Ancho** y el **Espesor**) o
   un **perfil complejo** del proyecto (Opciones ▸ Perfiles Complejos); con el perfil, las medidas vienen de él.
3. El **Espaciado, eje a eje**, el **Ángulo de la lama** (0° = la cara en el plano del panel; 90° = las aletas de frente), la **Altura**, la
   **Base sobre el piso**, el **Material (3D)** y el **Color en planta y corte**.
4. Haga clic en el **inicio** y el **final** de la línea del panel: las lamas quedan centradas en ella; la primera y la última en los extremos,
   y el espaciado se ajusta para caber. La vista previa muestra las lamas antes del segundo clic. El **Ortogonal**, el **Polar** (0°, 15°, 30°,
   45°... como en el muro), las **líneas guía** y el osnap valen desde el primer clic; escriba un número para la **longitud** exacta (Enter).
5. Seleccionado, los **puntos calientes** son los de la polilínea: el de los extremos y las esquinas **se mueve** (estira o acorta); el del
   **medio de cada tramo** abre la paletita: **mover el tramo**, **punto nuevo** (el parasol se vuelve una polilínea, en L o en V) o **curvar**
   (el tramo en arco). Las lamas siguen el camino.
- Seleccionado, las **Definiciones** muestran el editor del parasol; cambiar rehace las lamas. Los puntos calientes, **Mover**, **Rotar** y
  **Ctrl+Z** funcionan como siempre.
- Aparece en **planta**, **3D**, **corte** y **fachada**. En las **cantidades**, sale de la estructura y entra en **Carpinterías**, en metros de lama.

### Ventana de Esquina

Como la herramienta Ventana de Esquina de Archicad: la misma ventana en los dos muros de una esquina, sin el muro en la esquina. Paso a paso:
1. **Modelado ▸ Ventana de Esquina**. En el panel, la **Ventana**, el **Ancho en cada muro**, la **Altura** y el **Antepecho**.
2. Haga clic en un muro recto, **cerca de la esquina**: el programa busca la esquina más cercana y pone la ventana en los dos muros, cada una
   hasta el extremo. La vista previa muestra los dos vanos.
3. La esquina queda abierta en **3D**, **corte** y **planta**; en la planta, el dibujo de las dos se encuentra en el inglete.
- Una Ventana de Esquina por esquina, solo en la esquina de **dos** muros rectos (no alineados, no curvos, sin perfil complejo).
- Cada una se estira sola por el punto caliente del extremo exterior. Llevada lejos de la esquina, se vuelve una ventana común.
- El **Ancho** escrito (en la Infobox o en las Definiciones) crece siempre hacia el lado del muro: el extremo de la esquina queda en la esquina,
  sea cual sea el sentido en que se dibujó el muro.

**Vigas de coronación** (la viga en la parte superior de los muros, hecha sola; Archicad no tiene el comando):
1. Abra la planta de los muros (por ejemplo **0. Planta Baja**) y elija **Modelado ▸ Vigas de Coronación…**
2. La **Sección**: de fábrica, el **ancho es el espesor del muro menos el revoque de los dos lados** (1,5 cm de cada lado: el muro
   de 15 cm lleva la viga de 12 cm; el de 20 cm, la de 17 cm; el compuesto por la suma de las capas) y la **altura es 30 cm**.
   Desmarque la casilla para escribir un solo ancho. Lo que escribe queda para la próxima vez.
3. Elija **dónde**: **En la parte superior de todos los muros de la planta** (la abierta) o **de los muros seleccionados**.
4. Haga clic en **Crear sobre los muros**: cada muro recibe una viga por el eje, con la **parte superior en la del muro**, de arriba
   hacia abajo (el de altura fija, en la suya). Las esquinas quedan llenas; pedir de nuevo no duplica; **Ctrl+Z** las quita.
5. Las vigas son iguales a las de la herramienta **Viga** (las mismas Definiciones: armadura, trama, planta, anclaje): cambie la
   sección, la altura y el resto en las **Definiciones** de cada una. O haga clic en **Dibujar una a una**: la herramienta **Viga**
   ya con esta sección.

**Las planillas** (**Documentación ▸ Cantidades…**, también en el CSV, el XLSX y en la lámina):
- **Vigas de cimentación — hormigón y armadura**, **Pilares — hormigón y armadura** y **Vigas — hormigón y armadura**. Una fila por pieza (VB1, P1, V1…, o su nombre) con: el piso, la sección, la altura o la longitud, el hormigón, las longitudinales (cantidad, diámetro, la longitud de cada una y el total, las barras de 12 m), los estribos (diámetro, separación, un estribo, la cantidad, el total, las barras de 12 m) y el acero en kg. Hay una fila de total.
- **Acero — resumen por diámetro**: lo que hay que comprar, por acero (CA-50 y CA-60) y diámetro. Tiene la longitud, las barras de 12 m (por el total, aprovechando los sobrantes de una pieza en otra), la masa por metro y el peso.
- En la tabla **Hormigón**, las vigas de cimentación tienen su propia fila.
- Las planillas no suman pérdidas: agregue el margen del presupuesto.

### Bloques, pilotes y el dintel de cada abertura

![La planta de cimentación: los cabezales, los pilotes, los pilares y las vigas de cimentación, con la grilla.](manual/planta-fundacao.jpg?v=ed74c961)

Los bloques y las brocas nacen en la capa **Cimentación** (los pilares y las vigas siguen en Estructura). El proyecto anterior gana esa capa
al abrir, y los bloques y brocas que estaban en Estructura van a ella, visibles u ocultos como estaban en cada combinación.

**Bloque sobre pilotes:**
1. **Modelado ▸ Bloque sobre Pilotes.**
2. Lleve el cursor hasta un pilar. Se ilumina, con el bloque que va a entrar. En la Cimentación, los pilares del piso de arriba aparecen en trazos.
3. Haga clic. El bloque entra por el eje del pilar, en el piso **Cimentación**. Su cara superior queda en la de la viga de cimentación, que es la base del pilar.

**Acotar la planta de cimentación:** con la herramienta **Cota**, en el piso Cimentación, el cursor atrae el **eje** de cada pilote, el centro del bloque, sus esquinas y el medio de sus lados.

**Pilote excavado:** **Modelado ▸ Pilote excavado** y el clic en el pilar. El pilote entra en su eje con la cara superior en la **base de la viga de cimentación** que pasa sobre el pilar (desde el 09/12/2026: la viga se hormigona sobre los pilotes); sin viga ahí, en la base del pilar. Cada pilar recibe una sola cimentación.

**La vista previa del bloque de medianera** (desde el 09/12/2026): con el Lote dibujado y el **Bloque de medianera** en *Automático (por el lote)*, el bloque que aparece en el cursor ya es el que va a entrar, hacia dentro del lote.

**Los pilares en la planta de la Cimentación** (desde el 09/12/2026): el pilar de la Planta baja con la **Base** debajo del piso (−30 cm, tocando la cara superior de la viga de cimentación) aparece cortado en la planta de la Cimentación, como el pilar que sube aparece en la planta de arriba. Solo se dibuja ahí: para cambiarlo, vaya a la Planta baja.

**Las medidas** (selecciónelo y haga clic en **Definiciones…**):
- **Bloque:**
  - el número de pilotes (1 a 4), la altura, el ancho y el largo;
  - la distancia entre pilotes (eje a eje; por defecto 3 diámetros) y del pilote a la cara del bloque (por defecto 15 cm);
  - **Girar el bloque 90°**.
  - Con 2 pilotes, quedan en la dirección del lado mayor del pilar. Con 3, el bloque es el triángulo de esquinas cortadas.
- **Bloque de medianera:** cuando el pilar está en el límite del terreno, el bloque no puede quedar centrado. Elija el lado: la cara del bloque toca la cara del pilar, y los pilotes quedan hacia adentro. El pilar queda fuera del centro de los pilotes, y por eso el bloque de medianera necesita una **viga de equilibrio** hasta el bloque de un pilar interior. Dibújela con la herramienta **Viga** en la Cimentación.
- **Pilotes:** diámetro y profundidad.
- **La cara superior:** **Subir o bajar la cara superior** cambia la cota del bloque o del pilote. La viga de cimentación, el pilar y la Cimentación también se cambian en sus propios campos.
- **Armadura de los pilotes:** la longitud de la armadura (puede ser menor que el pilote), las barras longitudinales y el diámetro, y los estribos con diámetro y separación. Es la misma cuenta del pilar redondo.
- La armadura del **bloque** no entra en las cantidades, porque necesita el cálculo estructural. El hormigón del bloque sí entra.

**El Lote, el límite del terreno (desde el 20/11/2026):** es por él que el programa sabe dónde está la medianera y pone el bloque de
medianera solo.

1. **Modelado ▸ Lote (Límite del Terreno)** (o el botón **Lote** en la caja de herramientas, en el grupo Documentación).
2. En el panel, **Cómo dibujar**: **Perímetro** (haga clic en las esquinas del terreno; de nuevo en la primera esquina, o Enter, para
   cerrar) o **Rectángulo** (dos esquinas opuestas, o la primera esquina y escriba el frente y el fondo, con Tab entre los campos).
3. El lote queda **discontinuo en naranja solo en la pantalla**: no sale en la lámina, el PDF, el SVG, el DXF ni en la imagen de la planta
   humanizada. Vale en todos los pisos; un lote nuevo reemplaza al anterior.
   **El osnap toma el lote:** las esquinas, el medio de cada lado y cualquier punto del borde atraen (el muro nace en la medianera).
4. Con el lote seleccionado, el panel muestra el **área**, el **perímetro** y el tipo de cada lado: **Frente (calle)**, **Medianera
   lateral** o **Medianera de fondo** (el lado más bajo de la planta nace como el frente). Las esquinas se mueven por los **puntos
   calientes**; Supr lo borra.
5. El área va al campo **Área do Terreno** de la Información del Proyecto (si está vacío o lo escribió el lote; el valor que usted
   escribió allí se queda).
6. **El bloque de medianera solo:** con el lote dibujado, el **Bloque sobre Pilotes** que, centrado en el pilar, pasaría de la línea del
   lote entra como **bloque de medianera** del lado de la medianera (el aviso lo dice). En la Configuración del bloque, **Bloque de
   medianera**: **Automática (por el lote)** es el estándar; elegir un lado (o "No") es su elección, y el programa ya no la cambia.
   **En la esquina del lote** el bloque pasa de las dos líneas: toca las dos medianeras (la medianera de esquina: a la derecha y arriba,
   a la izquierda y abajo...), con 1, 2 o 4 pilotes. El de **3 pilotes** gira solo para que la cara recta del triángulo toque la medianera;
   en la esquina no cabe con el pilar dentro (el triángulo no tiene esquina en escuadra), y el aviso pide 1, 2 o 4 pilotes.
7. **Modelado ▸ Revisar las Medianeras de los Bloques** rehace la medianera de los bloques automáticos (también los de antes del lote) y
   avisa cuántos elementos (pilares, bloques, muros) pasan de la línea del lote.
8. **Modelado ▸ Convertir Polilínea en Lote:** el levantamiento del topógrafo en DWG/DXF: seleccione la polilínea cerrada (o el
   rectángulo) del terreno y se convierte en el lote.

La viga de equilibrio automática y los retiros e índices (tasa de ocupación, aprovechamiento) todavía no se hacen por el lote.

**Dintel y contradintel** (Definiciones de la abertura, sección **Dintel/Contradintel**):
1. Marque **Dintel** y **Contradintel** (solo en ventanas), o desmarque el que no va a existir.
2. **Tipo:**
   - **Hormigón armado.**
   - **Junta armada (ladrillo macizo):** en lugar de la pieza de hormigón, una sola barra en todo el muro, a la altura del dintel y a la del contradintel. Elija el diámetro de la barra; entra en el acero. La barra **no pasa** por los vanos que cruzaría (la puerta que atraviesa la línea del contradintel) ni por dentro de un **dintel de hormigón** a la misma altura: con la junta en la ventana y el dintel de hormigón encendido en la puerta de al lado, el tramo del dintel de la puerta sale de la barra, en el 3D, en el panel y en las cantidades.
3. **Hasta:**
   - **Solape de cada lado.** Por defecto 30 cm; escriba otro si quiere.
   - **Hasta el pilar más cercano, en ese muro.** El campo del solape queda apagado: la pieza va hasta el pilar. Si de un lado todavía no hay pilar, ese lado queda con el solape y el resumen lo dice. Cuando el pilar entre, el dintel llega hasta él solo.
   - **El vano vecino:** la pieza nunca atraviesa otra abertura del mismo muro que esté a su altura. Con la puerta al lado de la ventana, de cara superior igual, el dintel pasa por encima de la puerta hasta el pilar; el contradintel de la ventana, a la altura de la puerta, se detiene en su borde. Vale también para el solape.
   - **El dintel vecino:** dos dinteles del mismo muro, a la misma altura, nunca ocupan el mismo tramo. Entran primero los que van hasta el pilar, después los más largos. Si la ventana va de pilar a pilar por encima de la puerta y del vano, su dintel queda **cubierto** (el resumen de la puerta lo dice) y no se cuenta de nuevo en el hormigón ni en el acero. Dos ventanas cercanas, con solape, se encuentran: el lado acortado aparece como "dintel vecino".
4. **Ancho:**
   - Vacío, es automático: yendo hasta el pilar con armadura convencional, es la cara del pilar vuelta hacia el dintel (la menor de los dos lados); si no, el espesor del muro.
   - Escrito, vale el número.
   - Nunca pasa del espesor del muro.
5. **Alturas** del dintel y del contradintel: 10 cm, el valor por defecto del proyecto.
- Los campos siempre muestran el valor que vale: el escrito o el por defecto (el solape y las alturas del proyecto, el ancho automático). Borre el campo para volver al valor por defecto.
6. **Armadura:**
   - **Convencional:** barras y estribos, como la viga.
   - **Celosía:** elija el modelo; entra solo la longitud.
7. Debajo, el resumen: la longitud, hasta dónde va de cada lado, la sección y el hormigón.

**Ver los dinteles en 3D:** se modelan solos, dentro del muro, con la misma cuenta de las planillas.
1. Abra el **3D**.
2. Haga clic en **Capas** y marque **Alambre** en la capa de los muros. Cierre.
3. Los muros quedan solo con las aristas, y dentro de ellos aparecen, en hormigón, el dintel y el contradintel de cada abertura; la junta armada aparece como la barra de acero, cortada donde cruza un vano.
4. Si cambia la abertura, el pilar o el muro (mover, ensanchar, pasar del solape a "hasta el pilar", desactivar el contradintel), el 3D se rehace con los dinteles en el lugar nuevo.
- Con el muro macizo quedan escondidos y ni entran en el 3D: el programa no se vuelve más pesado.
- El clic en un dintel selecciona su abertura, para abrir las Definiciones.
- Los dinteles siguen la capa de la estructura (la de los pilares): oculta, desaparecen; en Alambre, solo las aristas.
- En el corte y la fachada, nada cambia.

**Seleccionar y editar en 3D:** el clic en el **bloque**, los **pilotes** o el **pilote excavado** selecciona la cimentación (y el piso pasa a ser la Cimentación). Después, **Definiciones…** para las medidas y el **Mover** del 3D, como en el pilar.

**Las planillas:**
- **Bloques y pilotes — hormigón y armadura de los pilotes:** pieza por pieza, con el hormigón del bloque y de los pilotes y su armadura.
- **Dinteles y contradinteles — hormigón y armadura:** pieza por pieza, con el lado que va hasta el pilar.
- **Celosías de dinteles y contradinteles:** por modelo, con la longitud y las barras de 12 m.
- **Junta armada:** la barra por muro y por línea.
- Todo entra también en el **resumen del acero** y en la tabla **Hormigón**. Donde la viga de cimentación pasa sobre el bloque, el trozo común cuenta una sola vez.

### Escaleras

![Escalera y rampa en U en la planta, con las barandillas.](manual/escadas-planta.jpg?v=d080da5b)

La herramienta **Escalera** (tecla **U**, en Construcción) hace la escalera **recta**, **en L** o **en U**, ya
calculada por la **fórmula de Blondel** (63 cm ≤ 2c + h ≤ 64 cm, c = contrahuella, h = huella). Usted no
escribe el número de peldaños: el programa mide el **desnivel entre los pisos** y lo divide en contrahuellas
iguales de como máximo 18 cm; la huella sale de la fórmula. **Si la altura del piso cambia, la escalera se
rehace sola** — más o menos peldaños, la nueva contrahuella y huella, el tramo más largo o más corto.

Ejemplo: 2,80 m de piso a piso → **16 contrahuellas de 17,5 cm** y **huella de 28,5 cm** (2 × 17,5 + 28,5 = 63,5 cm ✓).

**Paso a paso — una escalera en L que sube al piso de arriba:**
1. Quédese en el piso del que **sale** la escalera (la planta baja, por ejemplo).
2. Haga clic en **Escalera** (o apriete **U**). El panel de la derecha muestra las opciones y el **cálculo**.
3. En **Forma**, elija **En L**. En **Sentido**, **Sube** (al piso de arriba) o **Baja** (al de abajo — solo
   disponible cuando existe un piso abajo).
4. En **Giro**, diga hacia qué lado gira (**a la izquierda** o **a la derecha**) y, en **Peldaños en el
   descanso**, **1** (descanso plano) o **2** (el descanso dividido en la diagonal, en abanico).
5. Revise el **Ancho** (1,20 m al principio) y el cuadro del cálculo: desnivel, contrahuellas, huella, 2c + h
   y si está dentro de Blondel. Lo que sale de la norma aparece **en rojo**.
6. En la planta, haga clic en el **medio del primer peldaño** y después donde va el **primer tramo**: el
   **ortogonal**, el **polar** y el **osnap** valen a partir del primer clic (con el ortogonal encendido, la
   escalera sale exactamente horizontal o vertical). Para un **ángulo exacto**, después del primer clic
   **escriba el ángulo** en grados y **Enter** (0 = a la derecha, 90 = hacia arriba, 180 = a la izquierda,
   270 = hacia abajo). Listo: la escalera nace entera, con el descanso y el segundo tramo. Después, el campo
   **Rumbo del 1.er tramo (°)**, en el panel de la escalera seleccionada, gira la escalera al ángulo escrito.

**Las opciones (en el panel de la herramienta y en el de la escalera seleccionada):**

| Opción | Qué hace |
|---|---|
| **Forma** | Recta, En L, En U, Tres tramos o Helicoidal. |
| **Sentido** | Sube al piso de arriba o baja al de abajo. |
| **Giro** (L y U) | El lado hacia donde gira. |
| **Peldaños en el descanso** | L: 1 (plano) o 2 (abanico en la diagonal). U: 1, 2 o 3 (abanico desde el medio del descanso). |
| **Huellas en el 1.er tramo** (L y U) | Vacío = la mitad; escriba para poner más peldaños en un tramo que en el otro. |
| **Hueco entre tramos** (U) | El espacio entre los dos tramos (10 cm al principio). |
| **Ancho** | El ancho de la escalera. |
| **Contrahuella máxima** | 18 cm al principio: el programa usa el menor número de contrahuellas por debajo de eso. |
| **Huella** | Vacío = por la fórmula de Blondel; escrita, se **comprueba** (aviso fuera de 28 a 32 cm o fuera de Blondel). |
| **Estructura** | **Monolítica** (losa inclinada por debajo), **Cascada** (plegada: la chapa doblada — la contrahuella queda debajo de la chapa de la huella; arriba, la losa), **Flotante** (solo las huellas, en voladizo) o **Con viga central** (espina de pez). Cada una con su espesor (y la viga con ancho y altura). |
| **Materiales** | El acabado de la **huella** (pisada) y de la **contrahuella**, de la biblioteca del proyecto (granito, madera...). Van al 3D y a las cantidades. |
| **Numerar los peldaños** | Enciende y apaga los números (1 en el primer peldaño de abajo). |
| **Línea de huella** | La línea en el eje de la escalera, con el **círculo** donde se empieza a andar y la **flecha** donde se llega, y la letra **S** (sube) o **D** (baja). |
| **Mostrar en los pisos** | Solo en el actual, en el actual y el de arriba, en el actual y el de abajo, o en todos. Al principio, en el actual y en el piso al que llega. |

**Osnap y líneas guía:** las esquinas, el medio y la arista de cada peldaño, del descanso y del abanico atraen el
cursor (también la escalera de otro piso que aparece en la planta) — para dibujar, acotar y poner la línea guía
sobre la escalera.

**En la planta:** en el piso del que **sube**, los peldaños por debajo del **plano de corte** (1,50 m) salen
llenos y los de arriba **discontinuos**, con la **línea de quiebre** — y la línea de huella con **S**. En el
piso del que **baja** (el de arriba, para la escalera que sube), aparece entera, vista desde arriba, con **D**.

**Los grips del tramo** — con la escalera seleccionada, cada tramo tiene un grip al **inicio**, en el **medio** y
al **final** (el inicio del 1.er tramo es el origen). El inicio y el final son las puntas del tramo: quedan quietas
cuando usted mueve el medio.

**Descansos — en el medio del tramo y empujados por los grips** (como en Archicad):

- **Descanso en el medio de un tramo** (recta, L o U): seleccione la escalera y, en el panel, en
  **Descansos**, haga clic en **Descanso en el medio del tramo 1** (o 2). El descanso entra en el medio del
  tramo, con el ancho de la escalera de largo, y **cuenta como un peldaño**: la escalera de 15 peldaños queda
  7 + descanso + 7 (la numeración salta el descanso). **Quitar el descanso del tramo** lo deshace.
- **Empujar** — los grips de las puntas y de los descansos abren la **paletita** con dos modos:
  - **Estirar** (la huella se estira o se acorta): el número de peldaños de cada tramo queda; la huella de un
    lado se acorta y la del otro se estira (el panel avisa si sale de Blondel).
  - **Redistribuir** (la huella queda la de Blondel): los peldaños **pasan de un tramo al otro**, de una huella
    en una; el total queda igual y la numeración se rehace sola.

**Paso a paso — subir el descanso del medio de la escalera recta:** seleccione la escalera → tome el grip del
**descanso** → en la paletita, **Redistribuir** → llévelo hacia arriba dos huellas y haga clic: el tramo de
abajo queda con 9 y el de arriba con 5 (era 7 y 7), la huella sigue en 28,5 cm y la llegada no se mueve. Con
**Estirar**, los dos tramos quedan con 7 y las huellas de abajo se estiran y las de arriba se acortan.

**Los bordes, el largo, el desvío y la curva del descanso del medio** (en la recta, la L y la U):
- El descanso del medio tiene un grip en **cada borde** (el de abajo y el de arriba). Tirar de un borde hacia afuera
  **agranda** el descanso (hacia adentro, lo achica): en **Estirar**, las huellas de ese lado se acortan (o se
  estiran); en **Redistribuir**, la huella queda la de Blondel y los peldaños de ese lado pasan al otro.
- El **largo del descanso** (1,20 m por defecto — el ancho de la escalera) también se escribe en el panel, en
  *Largo del descanso del tramo N*.
- En el grip del **centro** del descanso, la paletita también tiene **Desvío** (la escalera se dobla en el
  descanso, que se vuelve la pieza de esquina) y **Curva** (el tramo entero se curva, con el descanso adentro) —
  el inicio y la llegada quedan quietos.

**Descanso al inicio y al final** (recta, L y U): en el panel, en *Descansos*, marque **Descanso al inicio** (el
primer peldaño se vuelve un descanso — el "primer peldaño grande") y/o **Descanso al final** (el último peldaño se
vuelve el descanso de llegada). Cada uno ocupa el lugar de un peldaño (el total queda igual) y tiene su largo
(1,20 m por defecto) en el campo de abajo. Vale junto con el descanso del medio y el del giro.

**El círculo y la flecha de la línea de huella:** en *Dibujo en la planta*, **Círculo** (el diámetro del círculo
donde empieza la escalera) y **Flecha** (el largo de la flecha donde llega), en **mm en el papel** — 2,4 y 3 por
defecto; salen del mismo tamaño impreso en cualquier escala.

**En la escalera en L y en U** (con el descanso del giro plano):

| Grip | Estirar | Redistribuir |
|---|---|---|
| **1** — el inicio | el inicio se mueve y las huellas del 1.er tramo se estiran o se acortan | el 1.er tramo pierde (o gana) peldaños y el 2.º gana (o pierde); el descanso queda |
| **2** — la entrada del descanso (final del 1.er tramo) | hacia atrás: el descanso crece y las huellas del 1.er tramo se acortan | el descanso crece y los peldaños pasan del 1.er al 2.º tramo |
| **3** — la salida del descanso (inicio del 2.º tramo) | hacia adelante: el descanso crece y las huellas del 2.º tramo se acortan | el descanso crece y los peldaños pasan del 2.º al 1.er tramo |
| **4** — la llegada | el 2.º tramo se estira o se acorta | el 2.º tramo gana (o pierde) peldaños y el 1.º pierde (o gana); el descanso queda |

En la **U**, el descanso crece solo del lado empujado. **Descanso del giro en el tamaño estándar**, en el panel,
vuelve al cuadrado; **Ctrl+Z** deshace cada empujón. En el origen y en el inicio del 2.º tramo la paletita
también tiene **mover** (lleva la escalera entera).

**Curvar un tramo** — paso a paso:
1. Seleccione la escalera (clic en un peldaño).
2. Tome el grip del **medio del tramo** y, en la **paletita**, elija **Curvar** (el botón de la derecha).
3. Lleve el cursor hacia el lado y haga clic: el tramo se vuelve el **arco que pasa por las dos puntas** y por el
   punto — el inicio y el final **quedan quietos**, los peldaños se reparten por el arco (se vuelven trapecios) y
   el resto de la escalera no se mueve.

**Desvío en el tramo** (el botón del medio de la paletita, como en el muro y en la línea): tome el grip del medio,
elija **Desvío** y haga clic: la línea de huella va del inicio al **punto de desvío** y de él al final, en dos tramos
rectos — el tramo "empujado" hacia un lado, con las puntas quietas.

**Mover por cualquier grip:** con la escalera seleccionada, **todo grip** de ella (el inicio, el medio y el
final de cada tramo, el descanso y sus bordes — en la recta, en la L y en la U) tiene **Mover** en la paletita
(el primer botón): la escalera entera se mueve, sin cambiar de forma. En los **bordes del descanso del medio**
la paletita tiene también **Curvar** (el tramo se curva con el descanso dentro), y en la **llegada de la
escalera recta con descanso**, **Redistribuir** (los peldaños pasan del tramo de abajo al de arriba y el
descanso queda en su lugar — igual al grip del inicio).

**Estirar un tramo:** arrastre el grip del **final** en el rumbo del tramo (o hacia atrás): el tramo queda más largo
o más corto, y el descanso y el 2.º tramo acompañan.

Como en Archicad, cada peldaño queda **a escuadra con la línea de huella** donde cae (radial en la curva — también el primero y el último); en el **desvío**, los peldaños de cada tramo quedan a escuadra con él y solo los del **quiebre** se vuelven piezas de esquina, en abanico desde la esquina de adentro. Vale para las cuatro estructuras.

**Monolítica con descanso:** la losa inclinada del tramo se une al descanso por debajo con una **cuña** de
hormigón — la losa ya no se despega del descanso cuando la contrahuella es más alta que el espesor del descanso.
En la escalera **curva** (y en la L y la U curvas) el fondo de la losa es una superficie continua (helicoidal),
sin rendijas entre peldaños, y la cuña también une el tramo al descanso.

**Numeración:** el descanso (del inicio, del medio, del giro o del final) también muestra el número de la huella que ocupa.

**Editar un peldaño** (forma libre, como en Archicad) — paso a paso:
1. Seleccione la escalera y, en el panel, en **Editar un peldaño**, elija el número del peldaño (el
   **descanso** también está en la lista, por su número).
2. El peldaño queda naranja y **solo sus grips** aparecen (los de la escalera se ocultan mientras edita).
3. El grip de una **esquina** mueve solo esa esquina; arrastre y haga clic donde va (el osnap ayuda a tocar
   el borde de la losa o el muro).
4. El grip del **medio de un lado** mueve el **lado entero**, paralelo a sí mismo (las dos esquinas juntas) —
   tirar del lado de arriba agranda solo la huella de ese peldaño. En la **paletita** de ese grip,
   **esquina nueva** pone una esquina ahí (para un recorte o un chaflán).
5. La forma queda guardada por los **dos bordes** del peldaño (el de abajo y el de arriba): si la escalera
   cambia (mover, girar, curvar, estirar), el peldaño editado **la acompaña** — en la curva se deforma con la
   escalera y sigue pegado al peldaño de abajo y al de arriba (el descanso también). **Peldaños en la forma normal** lo deshace todo;
   elija **— ninguno —** para salir de la edición.

**Las reglas en la Monolítica y en la Cascada (plegada):** el peldaño no puede invadir al vecino.
- En un peldaño **del medio** (y en el descanso), los bordes que tocan el peldaño de abajo y el de arriba **no se
  mueven**: no tienen el grip del medio, y sus esquinas solo **se deslizan a lo largo del borde, hacia afuera**
  del ancho de la escalera. Los lados (izquierdo y derecho) solo van **hacia afuera**.
- En el **primer** peldaño, el borde del frente es libre: sus esquinas y su medio van hacia afuera y hacia atrás
  (también en diagonal); el borde que toca el 2 sigue la regla de arriba.
- En el **último** peldaño, el fondo es libre: sus esquinas y su medio van hacia afuera y hacia adelante
  (también en diagonal); el borde que toca el penúltimo sigue la regla de arriba.
- Nada entra en el peldaño: tirada hacia adentro, la esquina se detiene en el borde.

En la **Flotante (voladizo)** y en la **Con viga central (espina de pez)** la edición es libre. Las reglas valen
también en la escalera curva, en la L y en la U (el descanso del giro incluido).

En la **monolítica**, la parte del peldaño editado que queda en el ancho de la escalera sigue siendo un peldaño
lleno, unido a la losa del tramo; lo que pasa del ancho (las **alas**) sale como una placa con la huella y el
espesor de la losa.

**La llegada de la escalera curva** (losa paralela al muro): con el tramo curvado, el último peldaño llega
torcido respecto al borde de la losa. En el panel, en **Editar un peldaño**:
- **Llegada a escuadra** — el último peldaño llega al borde de la losa y la esquina que no llegaba queda en
  **ángulo recto** (situación 1);
- **Llegada achaflanada** — el último peldaño llega al borde de la losa con el lado en **diagonal** (situación 2).

La esquina que pasaba del borde se corta en él. El borde de la losa es la recta por la llegada, a escuadra con el tramo.

**Barandilla y pasamanos** — un elemento propio, sujeto a un **lado** de la escalera (izquierdo o derecho de
quien **sube**). Acompaña la escalera: curvada, desviada, estirada, con descanso — la barandilla se rehace;
recta de nuevo, vuelve recta. Seis modelos: **Barandilla (balaústres)**, **Con pasamanos doble (NBR 9050)**
(pasamanos a 70 y 92 cm), **Barandilla clásica**, **De vidrio (balcón)**, **De vidrio con poste** y **De vidrio con pasamanos**.

Paso a paso — poner la barandilla:
1. **En la escalera nueva:** en el panel de la herramienta Escalera, en **Barandilla / pasamanos**, elija el
   **Lado** (izquierdo, derecho o ambos) y el **Modelo** — toda escalera dibujada sale con ella.
2. **En la escalera existente:** seleccione la escalera, elija el **Modelo** y haga clic en **Lado izquierdo**,
   **Lado derecho** o **Ambos lados**. Hacer clic de nuevo en un lado que ya tiene una solo cambia el modelo.

Paso a paso — editar la barandilla:
1. Haga clic en la **línea de la barandilla** en la planta (las dos líneas finas junto al borde de la escalera;
   **Tab** alterna entre ella y la escalera) — o haga clic en ella **en la vista 3D**: el panel es el mismo, y
   **Supr** también la borra.
2. En el panel: **Modelo**, **Lado**, **Altura** (desde el borde del peldaño; 1,10 m por defecto), **Retiro del
   borde** (5 cm) y, en las de balaústres, el **Espaciado de los balaústres** (11 cm).
3. **Postes de la barandilla** (modelos con poste): el **Vano máximo entre postes** y el **Pie de los postes**.
   Los postes quedan siempre en el **medio de la huella** (nunca en la arista del peldaño) y en las esquinas del
   giro, con el pie **en el piso** de abajo. El ajuste del pie baja (negativo, empotrado en el peldaño) o sube
   solo el pie — la parte de arriba sigue en el pasamanos. En el **pasamanos doble (NBR 9050)**, la
   **Prolongación del pasamanos en las puntas** (30 cm).

En el descanso el pasamanos no hace escalón: llega al descanso y sube en rampa hasta el tramo siguiente. El
vidrio del **vidrio con poste** y del **vidrio con pasamanos** baja en escalones hasta las huellas (no flota).
4. **Supr** quita solo la barandilla; borrar la escalera quita sus barandillas. Copiar la escalera copia las
   barandillas; reflejar cambia el lado (queda del mismo lado en el dibujo). En el 3D el vidrio sale transparente
   y el metal en hierro; en el corte y la fachada aparece con la escalera. Está en la capa **Escaleras**.

En el tramo curvo, con desvío o estirado, los peldaños dividen la **línea de huella** en partes iguales; si la huella
ahí sale de 28–32 cm o de Blondel, el panel avisa en rojo (*Tramo 1: huella de ... en la línea de huella*). Para
**deshacer**: en el panel de la escalera, **Tramo 1 recto de nuevo** (quita la curva o el desvío) y **Tramo 1 en el
largo de Blondel** (quita el estirado) — o **Ctrl+Z**.

**En el resto del programa:** la escalera entra en el **corte** (con la trama de hormigón), en la **fachada**,
en el **3D** (con el material de la huella y de la contrahuella), en el **plano**, en el **PDF** y en el **DXF**,
y en las **cantidades** (la tabla **Escaleras**: contrahuellas, contrahuella, huella, 2c + h, áreas de huellas y
contrahuellas, hormigón). Queda en la capa **Escaleras**, y Mover, Copiar, Rotar, Espejar, Stretch, Supr, Ctrl+A
y Llevar/Copiar a otro piso valen para ella.

### Rampas

La herramienta **Rampa** (tecla **⇧U**, en **Construcción**) hace la rampa de un piso al otro con todo lo que
tiene la escalera: forma **recta, en L o en U**, tramos que **curvan** y **desvían** por los grips, **descansos**
(en el medio, al inicio, al final y en la vuelta), la **barandilla** y el mismo dibujo en planta, en corte y en
3D. El largo sale del **desnivel** entre los pisos y de la **pendiente** (NBR 9050: como máximo **8,33 %**);
cambió la altura del piso, la rampa se rehace.

1. Elija **Rampa** (⇧U). En el panel: forma, sentido (sube/baja), ancho (NBR 9050: mínimo 1,20 m),
   **Pendiente (%)**, la estructura (**Losa inclinada** o **Maciza**, llena hasta el piso), el material del piso
   y la **barandilla** — por defecto el **pasamanos doble** a los dos lados (la NBR pide pasamanos a 70 y 92 cm a
   los dos lados de la rampa); elija *sin barandilla* si no la quiere.
2. Elija el **Modo**:
   - **Hasta un piso** (por la pendiente — NBR 9050): en *Hasta el piso*, el de arriba (por defecto) u otro más
     arriba (o abajo, en la que baja); el largo sale del desnivel y de la **Pendiente (%)**.
   - **Libre**: la rampa tiene el **Largo de la rampa** (en planta, solo la parte inclinada) y el **Desnivel** que
     quiera (vacío = hasta el piso vecino) — la pendiente sale de ellos. Por encima de 8,33 % la rampa sale igual;
     el panel solo avisa. En la rampa recta, el **segundo clic** ya da el largo.
3. Haga clic en el **medio del inicio de la rampa** y después en el **rumbo** (o escriba el ángulo) — en la libre
   recta, en el **final**.
4. La **barandilla** acompaña la rampa sola: cambió el largo, la pendiente, el modo, el piso de llegada, curvó,
   desvió o puso descanso — se rehace.
5. Seleccionada, el panel muestra el desnivel, la pendiente real, el largo en planta y **avisa la NBR 9050**:
   pendiente por encima de 8,33 %, ancho por debajo de 1,20 m y el **descanso** que falta (con 8,33 %, uno cada
   0,80 m de desnivel; hasta 6,25 %, cada 1,00 m; hasta 5 %, cada 1,50 m). Use **Descanso en el medio del tramo**,
   o la forma en L o en U.
6. Los grips son los de la escalera: el del medio del tramo **curva** o **desvía** (la paleta), el del final
   **estira** (la pendiente cambia: el panel avisa si pasa de 8,33 %), los del descanso empujan el descanso.
7. **En el 3D, el corte y la fachada** la rampa sale **lisa** (también curva o con desvío): solo las aristas — el borde, los lados, el inicio y el final —, sin las líneas de los pedazos ni de los triángulos de la curva.
   **En la planta:** el contorno de la rampa (sin las divisiones), la línea con la **flecha** y la **S/B**, y la
   **pendiente** (i = 8,33 %) al lado; por encima del plano de corte, discontinua, como la escalera.
8. **En las cantidades:** la tabla **Rampas** (forma, estructura, pendiente, largo, ancho, piso y hormigón),
   separada de la de las escaleras.

### Barandilla libre y los espesores

![En 3D: la rampa con pasamanos doble, la escalera con barandilla clásica y de vidrio, y la barandilla libre en el borde de la losa.](manual/escadas-3d.jpg?v=bc3699d3)

**La barandilla LIBRE** — fuera de la escalera: en el balcón, en el borde de un altillo, en cualquier camino.
Herramienta **Barandilla** (tecla **⇧H**, en **Construcción**):
1. En el panel: el **modelo**, la **altura** y la **elevación** (el pie por encima del piso).
2. **Dibujar:** haga clic en los puntos del camino; **Enter** termina; un clic en el **primer punto** cierra;
   **Esc** vuelve un punto.
3. **En el contorno de la losa:** en *Cómo*, elija *En el contorno de la losa* y haga clic en la losa — la
   barandilla sigue su contorno, a la altura de la **cara superior**, retirada del borde (*Retiro del borde de la
   losa*). Los lados **pegados a un muro** quedan fuera (el balcón: solo los lados libres); desmarque *Saltar los
   lados pegados a muros* para el contorno entero. Con la losa seleccionada, el botón **Barandilla en el
   contorno** hace lo mismo.
4. **Curvar y desviar:** seleccionada, los grips son los de la polilínea — el del **vértice** se mueve; el del
   **medio de un lado** abre la paleta: **mover** el lado, crear un **vértice** (un cambio de dirección) o
   **curvar** (el arco pasa por el punto). Mover, Copiar, Rotar y Espejar valen para ella.
5. En las esquinas las barras se encuentran a **inglete**; un camino cerrado no tiene puntas.
6. **Desplazamiento del eje:** en el panel de la herramienta (antes de dibujar) o en el de la barandilla
   seleccionada, escriba la distancia y elija **Hacia la izquierda** o **derecha** (de quien dibuja, andando
   del primer punto al último). Toda la barandilla sale **paralela** a los puntos marcados, apartada de ellos —
   los clics en el borde de la losa y la barandilla, por ejemplo, 5 cm hacia adentro. En el contorno de la
   losa, el mismo campo es el retiro del borde (izquierda = hacia adentro de la losa).

**El desplazamiento en la barandilla de la escalera y de la rampa:** seleccione la barandilla; además del
**Retiro del borde**, el **Desplazamiento del eje** empuja toda la barandilla a la **izquierda** o a la
**derecha** de quien sube — y sigue acompañando la escalera o la rampa cuando cambia.

**Las puntas limpias** (toda barandilla, de escalera, de rampa o libre): el pasamanos, los travesaños, las barras y
el vidrio se detienen en la cara del **primer y del último poste** — nada sobra hacia afuera. Los **balaústres**
quedan solo entre los postes, repartidos por igual en cada vano. El **pasamanos doble** se prolonga 30 cm en las
puntas (NBR 9050) y termina con la **vuelta**: los dos pasamanos unidos en la punta, sin punta suelta.

**Los espesores de las piezas:** seleccione la barandilla; en **Espesores de las piezas**, solo los de su modelo —
**poste** (sección), **pasamanos** (ancho y alto), **travesaño inferior**, **balaústre**, **barras intermedias** y
**pasamanos de mano** del doble, **vidrio**, **perfil de la base** del de vidrio. **Espesores por defecto del
modelo** los devuelve.

### Tejados: en qué planta se sitúa (como en Archicad)

El tejado se sitúa **en la planta donde lo dibuja**, y su cota es el **Apoyo** (la separación desde la planta; en Archicad, *Desfase de la Línea Pivote*), que aparece en la Infobox y en las Definiciones, junto con la **Cota de apoyo**. Si la planta se redefine en Plantas, el tejado la acompaña. Los nombres de las plantas son libres: **"Cubierta" no tiene que ser una planta específica**, y puede tener tantos tejados como quiera, cada uno en su planta.

**Paso a paso: planta superior parcial, con dos tejados**
1. En **Modelado ▸ Plantas…**, deje Planta Baja, 1.ª Planta y Cubierta (cambie el nombre de la Planta Cubierta y cree una planta más).
2. Dibuje los muros de la Planta Baja y, en la 1.ª Planta, solo la parte que existe arriba.
3. Vaya a la **1.ª Planta**, active el **Tejado** (K) y dibuje la cubierta de la planta baja. Nace a 0 de la planta, en la cota de 3,15 m, y no recorta los muros de la 1.ª Planta.
4. Vaya a la **Cubierta** y dibuje el tejado de la 1.ª Planta: nace en la cota de 6,30 m.
5. Para subir un hastial, use **Recortar Elementos con la Cubierta** (abajo).

**Dónde nace el tejado nuevo:** en la planta donde se dibuja (Apoyo 0). Solo en la **primera** y en la **última** planta, si ya tienen muros, empieza encima de ellos: en la primera no hay nada debajo que cubrir, y en la última aún no hay planta superior. Para cambiarlo, escriba el **Apoyo** o la **Cota de apoyo**. Un tejado con Apoyo mayor que 0 sigue haciendo subir solos los muros de su planta, como antes.

#### Recortar Elementos con la Cubierta (el muro llega al tejado)

Los muros llegan al tejado solo cuando usted lo pide. El muro sube si el tejado está arriba, o se recorta si está abajo. Sigue conectado: si cambia la pendiente, el muro acompaña.

1. Seleccione los muros (**Shift** para más de uno), aunque el tejado esté en otra planta.
2. **Modelado ▸ Conectar ▸ Recortar Elementos con la Cubierta…** (o el botón **Recortar con la Cubierta…** en las Definiciones del muro).
3. En la ventana, los tejados que están sobre los muros ya vienen marcados. Revíselos y haga clic en **Recortar**.
4. Para deshacer: seleccione el muro y use **Modelado ▸ Conectar ▸ Quitar Recorte con la Cubierta**. Vuelve a su altura, y ningún tejado lo recorta.

El muro que pasa del tejado sube solo en el tramo cubierto. En la esquina con un muro más alto (el peto, por ejemplo), el más alto termina recto por encima del tejado, sin el inglete a la vista (ver *Esquina de muros con alturas diferentes*). Con peto, el muro bajo el lado marcado sube solo, incluso con el tejado en la planta superior. **Diferencia con Archicad:** allí se hace clic en el tejado con el cursor; aquí es una lista, porque la planta no muestra el tejado de otra planta. Por ahora el comando vale para muros, no para pilares ni vigas.

### Tejados

> El antiguo **tejado automático de 4 aguas** (una casilla en el panel Proyecto) **ya no existe**. Los
> tejados los hace la herramienta de abajo. Un proyecto antiguo guardado con él activado sigue abriendo
> igual.

El tejado se dibuja **en el piso en que se apoya** — normalmente el último piso con muros: toca el tope
de ellos. **Solo los muros de ese mismo piso suben como hastial** hasta el tejado; los de los pisos de
abajo siguen deteniéndose en su techo, debajo de la losa. Si dibuja el tejado en un piso de cubierta
vacío, creado arriba, ningún muro sube solo: use **Recortar Elementos con la Cubierta** (arriba).

**Paso a paso** — una casa en L con dos aguas:

1. Pulse **K** (o el botón **Tejado**). En el panel, elija la **teja** (su pendiente usual ya viene
   llenada), compruebe la pendiente y el espesor, y elija la **trama del tejado en el corte**.
2. **Contornee el perímetro** donde va a quedar el tejado: haga clic en las esquinas por la cara exterior
   de los muros (las esquinas atraen el cursor) y cierre haciendo clic en la primera esquina — o use
   **Perímetro = contorno de los muros**, en el panel, que lo hace solo.
3. **Haga clic en los lados que van a tener alero.** Cada lado marcado recibe una flecha verde apuntando
   hacia fuera; hacer clic de nuevo lo desmarca. Termine con el **botón derecho** (o Enter).
4. Escriba el **alero** (por ejemplo 60) y **Enter**.
5. Escriba cuántas **aguas** — **1**, **2** o **4** — y **Enter**.
6. Con **2 aguas**, mueva el ratón: **arriba o abajo** del centro del tejado, cae hacia **frente y
   fondo** (cumbrera acostada); **a los lados**, cae hacia los **laterales** (cumbrera de pie). La vista
   previa aparece en naranja. **Haga clic** para confirmar. Con **1 agua**, el ratón indica el lado **más
   bajo**. Con 4 aguas no hay nada que elegir.

El tejado aparece en la planta con las líneas de las aguas (alero, cumbrera, limatesas y limahoyas) y una
**flecha de caída con la pendiente** en cada agua. Un aviso muestra la **cota de la cumbrera** y el
**área de tejado**. **Esc** vuelve una etapa en cualquier momento.

**Ajustando después** — haga clic dentro del tejado para seleccionarlo. En el panel:

- **Teja** y **Pendiente (%)**: cambiar la teja pone su pendiente usual. Por debajo de la pendiente
  mínima de referencia el panel avisa (compruebe siempre la indicada por el fabricante).
- **Aguas**: 1, 2 o 4. **Caída** (2 aguas) o **Lado más bajo** (1 agua).
- **Forma**:
  - **Cumbrera única** — planos enteros con una sola cumbrera atravesando el tejado, incluso en planta
    en L (los aleros de las alas más estrechas quedan más altos);
  - **Cada lado es agua o hastial** — el tejado sigue la planta: cada ala tiene sus aguas, con limatesas
    en las esquinas de fuera y **limahoyas** en las esquinas de dentro, todos los aleros a la misma
    altura (como el tejado por perímetro de Revit). Es lo que usa el de 4 aguas.
- **Aguas y hastiales** (botón): haga clic en los lados que son **hastial** (no desaguan) — los otros
  se vuelven aguas — y aplique con el botón derecho. Así se hace, por ejemplo, un tejado de dos aguas que
  sigue una planta en L, o uno de tres aguas.
- **Lados con alero** (botón): marque de nuevo los lados con alero y aplique con el botón derecho. La marca queda guardada aun
  con el alero en 0; el valor escrito en **Alero en los lados marcados** va **solo a los lados marcados** (sin ningún lado marcado, a todos).
- **Alero**: la medida en los lados marcados.
- **El agua corre**:
  - **Hacia fuera — cumbrera en el medio** (lo normal): el agua baja hacia los bordes.
  - **Hacia dentro — canalón en el medio (mariposa)**: las aguas se invierten y bajan hacia el medio,
    donde queda un canalón central. Los bordes junto a los muros quedan altos.
- **Apoyo**: del piso hasta la **cara inferior del tejado en la parte más baja**. En el agua hacia fuera,
  es la altura junto al muro. En la mariposa, es la altura en el canalón del medio.
- **Pretil**: cuánto pasan los muros en pretil **por encima de la cumbrera** (la parte más alta del
  tejado). Con 0, terminan a la altura de la cumbrera.
- **Ángulo de Arista** (como en Archicad, en las Definiciones de Cubierta): cómo se corta la punta del agua.
  - **Vertical (a plomo)**, el estándar: el borde es un corte vertical.
  - **Perpendicular (a escuadra con el agua)**: el borde queda a 90° del agua. En el alero, la cara inferior retrocede; en el
    borde alto, avanza. Vale en el corte, la elevación, el 3D, el IFC y las cantidades.
  - Paso a paso: seleccione el tejado ▸ **Definiciones** ▸ **Ángulo de Arista** ▸ elija ▸ OK.
  - En el **pretil** el tejado toca el muro y queda siempre a plomo; en el **hastial** las dos formas son iguales. El agua con
    hueco (claraboya) queda a plomo. El ángulo personalizado y el ángulo por borde de Archicad aún no existen.
- **En el corte**, las capas de la estructura (teja, listones y cabios) siguen la pendiente del agua en todo su largo, también donde
  la losa o la línea de una planta pasa por ella (11/11: antes la teja salía acostada en esos puntos).
- Información: **cota de la cumbrera**, área en planta y **área inclinada** (la de tejas).

#### Alero o pretil, lado a lado (como el "recortar al tejado" de Archicad)

Con **un** tejado seleccionado, el panel lista sus lados: número, hacia dónde mira el lado (norte, sur,
este u oeste), largo y si es hastial. Cada lado tiene dos opciones:

- **Alero**: el tejado pasa por encima del muro, y el muro se **recorta** debajo de él (en el lado de
  hastial, sube inclinado hasta el agua). El campo de al lado es la **medida del alero** de este lado.
  Con **0**, el tejado se detiene a ras de la cara exterior del muro, sin alero.
- **Pretil**: el muro de este lado **sube** hasta la altura del pretil. El tejado se detiene en su **cara
  interior**, sin alero, con un canalón apoyado en el muro cuando el agua baja hacia allí.

Al hacer clic en un lado de la lista, queda **en naranja** en la planta. Los botones **Todos con alero**
y **Todos con pretil** cambian todos los lados de una vez.

Los lados se pueden mezclar. Un ejemplo: pretil al frente y al fondo y alero en los laterales. En ese
caso, los muros laterales (los hastiales) suben hasta el tejado, incluso en el pedazo que queda dentro
del espesor del pretil.

**Muros interiores**: aparece cuando hay algún lado con pretil.
- **Quedan a su altura** (el estándar): el tejado pasa por encima de los muros interiores.
- **Suben hasta el tejado**: los muros interiores se recortan por la cara inferior del tejado.

Sin pretil, los muros interiores que quedan enteros debajo del tejado siempre suben hasta él.

**Canalones**: esta opción viene activada. El canalón es una chapa en U con el **ancho** y el **alto**
elegidos (estándar 25 × 15 cm) y queda justo debajo del borde bajo del tejado:
- **junto a los pretiles**, en los lados adonde llega el agua;
- **en el medio**, en el tejado mariposa;
- **en la punta del agua sin alero** (alero 0, sin pretil), como en el tejado de dos aguas hacia fuera con las dos puntas sin alero
  (un canalón en cada punta). El canalón queda **dentro del límite del tejado**, pegado a él (no encima del muro de fuera), y la
  teja retrocede para entrar en él, como en el pretil: no hace falta empujar el borde del tejado hacia dentro.

**Retroceso de la teja en el canalón** (en las Definiciones del tejado, junto al ancho y al alto del canalón): la distancia del
límite del tejado (la cara de fuera del canalón) a la punta de la teja. El estándar es el ancho menos los 5 cm que la teja entra en
el canalón: 20 cm en el canalón de 25. Va de 2 cm al ancho del canalón. El canalón pedido en un lado **con** alero (Con canalón)
sigue colgado en la punta del alero. El **área del tejado** (en planta y la inclinada, la de tejas, en las cantidades) ya sale **sin la
franja que ocupa el canalón**: el tejado de 4,30 × 10,90 m con canalón en las dos puntas y retroceso de 20 cm da (4,30 − 0,40) × 10,90 = 42,51 m² en planta. Las **perforaciones** que atraviesan
el tejado (claraboya, chimenea) también salen del área: la de 1 × 1 m quita 1,00 m², la que queda en las dos aguas cuenta una vez, y la
que pasa del borde quita solo la parte de dentro. El **nicho** (el rebaje que no atraviesa) no quita nada: la teja continúa.

En los lados con alero no hay canalón, porque el agua cae libre. El panel muestra cuántos canalones hay
y el largo total.

La **punta del tejado entra 5 cm en el canalón**, pasando por encima del ala interior, tanto en el agua
hacia fuera como en la mariposa. Al aumentar el ancho del canalón, el tejado se acorta junto y sigue
entrando solo 5 cm. El ala queda justo debajo de la cara inferior del tejado, sin tocarla. Los tramos de
canalón en la misma línea se vuelven un solo canalón.

**Trama del canalón en el corte**: queda justo debajo de la trama del tejado, en el panel. El canalón
tiene su trama (estándar: gris de chapa), separada de la del tejado, para que las dos se distingan en el
corte. Los canalones aparecen en el corte, en la fachada y en el 3D (en chapa metálica), y en la planta
con un discontinuo corto.

**Receta — 2 aguas sin alero, escondido detrás del pretil** (el caso común en el municipio):
1. Dibuje el tejado por el **contorno de los muros** (la cara exterior).
2. Elija **2 aguas**, **Todos con pretil**, **El agua corre: hacia fuera**.
3. **Apoyo** = altura del muro en el punto en que el tejado toca, por ejemplo 0,70 m.
4. **Pretil** = cuánto pasa el muro de la cumbrera, por ejemplo 1,00 m.

**Dónde entra canalón, lado a lado.** En la lista de los lados, cada lado tiene también la elección del
canalón:
- **Canalón: automático** (el estándar): el canalón entra en **todo lado con pretil hacia donde escurre
  el agua**, incluso en los muros de los **entrantes** de un tejado en L, U, T o Z, donde el borde del
  tejado queda a otra altura. Cada canalón queda a la altura de su borde. El lado en que el agua **sube**
  (el lado alto de un agua) queda sin canalón, porque allí el agua corre lejos del muro y el remate es
  un babero;
- **Con canalón**: pone el canalón igual. En el lado alto, va junto al muro, por debajo del tejado. En
  el **alero**, queda **colgado en la punta**: el ala interior 5 cm por debajo del tejado y el resto
  hacia fuera;
- **Sin canalón**: quita el canalón de ese lado.

El canalón solo entra en los lados **a nivel**, perpendiculares a la caída; en los lados inclinados (los
hastiales) la elección no tiene efecto.

**La flecha y el texto de la pendiente.** **Texto de la caída (mm)** es la altura del texto en mm
impresos (el estándar es 2). La flecha acompaña: es medida de papel, como los textos, y sale del mismo
tamaño en el plano en cualquier escala. Con el tejado seleccionado, cada agua tiene un **grip** en la
flecha:
1. haga clic en el grip;
2. haga clic en el lugar nuevo, dentro de la misma agua.

Soltada fuera del agua, la flecha no se mueve y el programa avisa. **Flechas en el medio** devuelve todas
al automático, en el medio de cada agua. Mover, girar y espejar el tejado llevan las flechas junto.

**Hueco en la cubierta** (claraboya, chimenea — o el recorte del borde): igual que el de la losa — el contorno 2D, el botón
**Perforar con un contorno 2D…** en el panel del tejado (o el de la paletita del grip) y el clic dentro
de él. Las aguas pierden el pedazo y el área del tejado se descuenta.

**Receta — mariposa**: igual a la anterior, pero con **El agua corre: hacia dentro**. El **Apoyo** pasa a
ser la altura del canalón central.
- **Trama en el corte**: el relleno del tejado cortado en los cortes. Cuando la trama del tejado, la de
  la losa y la de los muros son diferentes, el corte muestra la línea entre ellas; iguales, se funden.

Las **esquinas** y el **medio de cada lado** del perímetro tienen grips. Mover, copiar, rotar y espejar
funcionan como en cualquier objeto. En los **cortes y fachadas** el tejado aparece con los muros subiendo
como **hastial** hasta él, o como **pretil** por encima de él, según el lado.

**¿Planta o cubierta?** Al lado de las pestañas de la planta hay un selector:

- **Vista automática** (lo normal) — en el piso que tiene tejado, la planta se ve **desde arriba**, como
  la planta de cubierta: el tejado sale con línea llena y los **muros que están debajo salen
  discontinuos**, sin trama y sin los símbolos de puerta y ventana. En los pisos sin tejado, planta.
- **Planta** — el corte horizontal pasa por debajo del tejado: los muros salen llenos, con trama, y el
  **tejado sale discontinuo**, porque está por encima del corte. Úsela para trabajar en los muros de ese
  piso.
- **Cubierta** — fuerza la vista desde arriba en cualquier piso.

La losa de cielo raso queda debajo del tejado, y el clic dentro de la casa toma el tejado: para
seleccionar la losa, detenga el ratón allí y use el **Tab**.

## Dibujo 2D y anotación

Líneas y figuras, cotas, tramas, textos, rótulos y las zonas con el cuadro de áreas y la leyenda de acabados.

### Dibujo 2D

Mantenga **Shift** y pulse la inicial de la figura — ⇧L línea, ⇧P polilínea, ⇧R rectángulo, ⇧C
círculo, ⇧E elipse, ⇧A arco, ⇧B bloque — o use los botones del grupo **Dibujo 2D**, a la izquierda.

| Herramienta | Cómo se dibuja |
|---|---|
| **Línea** | dos clics; sigue **encadenando** desde el último extremo hasta que pulse **Enter** |
| **Polilínea** | un clic por vértice; **Enter** o doble clic termina, y hacer clic de nuevo en el **primer punto** cierra el contorno |
| **Rectángulo** | dos esquinas opuestas — o **escriba X e Y** (Tab cambia de campo); sale como polilínea cerrada de 4 puntos, igual que en AutoCAD |
| **Círculo** | centro y después el radio — que puede **escribirse** |
| **Elipse** | centro, el extremo de un eje (que también da la inclinación) y el ancho del otro |
| **Arco** | inicio, fin y un punto **por donde pasa el arco** |

**Cerrar el contorno con la tecla C** (el *Close* de AutoCAD): dibujando con **Línea** encadenada o con
**Polilínea**, pulse **C** y el programa une el último punto al primero y termina el comando — sin
tener que apuntar al punto de partida. La misma tecla cierra el contorno de la **Losa**, de la **Zona**
dibujada y de la **Trama** punto a punto. Con menos de tres puntos no hay qué cerrar, y el programa avisa.

**Color de la línea**: en el panel de la herramienta está el campo **Color**, que vale para los
próximos dibujos (queda guardado en el navegador; el botón **Color del tema** vuelve a lo normal). Para
cambiar lo que ya está dibujado, selecciónelo y use el campo **Color** del panel de propiedades. Sin
color elegido, el dibujo sale en el color de la **capa**, como siempre — y así sigue saliendo en el
plano y en el PDF.

Todo lo que ya existía vale aquí: **osnap**, **ortogonal**, **polar**, **líneas guía** y **largo
escrito**. Los objetos también entran en el osnap — los extremos y los vértices como *endpoint*, el
medio de cada tramo como *midpoint*, y el centro de círculo, elipse y arco por el nuevo **Centro**.

**En los muros, el osnap del dibujo 2D toma la CARA**, no el eje: las esquinitas del dibujo — esquina,
encuentro en T, jamba de puerta y ventana — como *endpoint*, el **medio de cada tramo dibujado de la
cara** como *midpoint*, y la cara entera como *nearest* y *perpendicular*. Es el mismo comportamiento de
la Losa, el Tejado y la Zona dibujada. Los que siguen trabajando por el **eje** son la herramienta
**Muro** (los muros se encuentran por el eje) y la **Cota**, que fija la medida al medio del eje del muro.

El **Tipo de Línea** (continua, discontinua, trazo y punto, símbolo: ver *Tipos de Línea*) se elige en el panel derecho antes de dibujar, y se
puede cambiar después en el panel de propiedades. Seleccionado, cada objeto muestra sus **grips**: los
vértices en la línea y la polilínea; centro y radio en el círculo; centro y los dos semiejes en la
elipse; los dos extremos y la panza en el arco — tirando de la panza el arco se rehace por los tres
puntos. En la línea, el rectángulo y la polilínea hay también un grip **en el medio de cada lado**:
lleva el lado entero (sus dos vértices). En la línea, esto mueve la línea entera; en el **rectángulo**,
el lado se mueve solo hacia fuera o hacia dentro, y el rectángulo sigue siendo rectángulo.

Estos objetos son **anotación de la planta**: no se vuelven volumen y no aparecen en los cortes ni en
las fachadas. Sirven para lo que el muro no resuelve — mobiliario, proyecciones, límite del terreno,
detalles.

### Cotas

**Una sola herramienta**: botón **Cota** o tecla `D`. Descubre por el clic lo que usted quiere, y la
**dirección sale del muro** — horizontal, vertical o inclinada — sin elegir nada:

| Usted hace clic | Sale |
|---|---|
| en el **cuerpo de un muro**, y después donde va la línea | el **muro entero**: el espesor de los muros que llegan a los extremos, los tabiques que lo tocan y las **jambas de cada puerta y ventana**. Ej.: `0,15 · 2,93 · 0,90 · 1,60 · 1,50 · 2,55 · 0,15`. Solo con detener el ratón sobre el muro, la vista previa ya muestra la cota |
| en **puntos**, uno tras otro — cuantos quiera —, después el **botón derecho** (o Enter), y entonces donde va la línea | la cadena entre los puntos, **recta**, como en Archicad: esquinas, extremos, jambas o cualquier lugar; pueden estar a los dos lados del espesor, a alturas diferentes, y todos se proyectan en la dirección del muro. Sirve para acotar solo un tramo (el muro y el vano) o varios elementos en una sola línea (el muro y el cerco que continúa). Con un solo punto, el botón derecho cancela |
| en una **línea libre** (dos clics fuera de los muros) que cruza muros | el espesor de cada muro cruzado y cada vano libre |

**La cota vertical siempre se lee de abajo hacia arriba** (09/12/2026), con el texto del mismo lado de la línea, como en la planta: también la hecha de arriba hacia abajo y la casi vertical (los puntos marcados hasta 2° fuera de plomo, como en el corte con la cara de la losa y la del piso desencontradas). Antes, salía con el texto al revés y del otro lado de la línea.

La cota del muro **se rehace sola**: puerta o ventana nueva, abertura movida, tabique nuevo o borrado —
la cota cambia junto. Cuando las esquinas clicadas pertenecen a más de un muro (los dos lados de una
esquina, por ejemplo), vale la dirección en la que el ratón queda **al lado** de los puntos.

**Agregar o quitar un punto de la cota** (desde el 10/12/2026, como en Archicad): seleccione la cota y, con **Ctrl** presionado, haga clic **en un punto** (la esquina de un muro, el extremo, el marco): entra en la cadena y el tramo se vuelve dos (la cota intermedia). **Ctrl + clic en la línea auxiliar** de un punto de la cota quita ese punto (los dos tramos se vuelven uno). La línea de cota queda donde estaba. Vale para la cota horizontal, vertical e inclinada, en la planta y en los cortes y fachadas. La cota necesita al menos dos puntos. En Mac, Cmd + clic.

**Esc** vuelve un paso (deshace el último clic).

**La cota queda sujeta a los muros.** Con la herramienta de cota, las **esquinas visibles** — esquinas,
encuentros en T, **jambas de puerta y ventana** — atraen como *endpoint*, y las caras como *nearest* y
*perpendicular*. La esquina clicada queda **amarrada** a lo que la forma: estire, mueva o gire el muro,
o mueva la puerta, y la cota acompaña sola.

Si el muro al que la cota está sujeta se **borra**, la cota **no desaparece**: queda congelada en el
último valor y aparece en **rojo**, y el panel avisa que está **huérfana**. Deshacer el borrado
devuelve el vínculo.

**Estilos de cota** — como en AutoCAD y Archicad. El **estilo** guarda el tamaño del texto, el tamaño
del tic y si la cota tiene **líneas de referencia** y **línea de cota**. Cambió el estilo, **cambian
todas las cotas que lo usan**, de una vez (Ctrl+Z deshace). Vienen dos listos: **Estándar** (con las
líneas) y **Solo el texto** (el número, sin ninguna línea, en el lugar donde estaría la línea).

- **Antes de acotar**: con la herramienta Cota activa, el panel derecho muestra el estilo de las cotas
  nuevas — elija, edite, o cree uno con **Nuevo estilo**.
- **Después**: seleccione la cota; el panel muestra su estilo. Cambiar en el menú pasa solo esa cota a
  otro estilo; editar los campos cambia el estilo (y todas sus cotas); **Nuevo estilo** copia el actual
  y pasa la cota al nuevo, que usted edita sin tocar las otras; **Borrar estilo** lleva sus cotas al
  primer estilo de la lista.

El estilo guarda también el **Color de las líneas** (línea de cota, líneas de referencia y tics) y el
**Color del texto**, en dos campos separados: se puede dejar la referencia gris claro y el número
negro, o marcar en rojo las cotas de una revisión. Los dos campos están justo debajo del tamaño del
texto, valen para todas las cotas del estilo, y el botón **Volver al color del tema** deshace la elección.

Texto y tic son en **mm impresos** — no cambian con la unidad cm/m de arriba, de 0,5 a 20 mm, con coma
(`2,5`). Un archivo hecho antes de los estilos abre igual: cada tamaño diferente se vuelve un estilo.

**El texto sigue el estándar brasileño**: metros con dos decimales y coma (`3,85`), encima de la línea.
Las medidas de papel se vuelven medidas del dibujo por la **escala de la planta** (en la barra de abajo,
1:50 al inicio) — por eso el texto crece y disminuye con el zoom, como en Archicad, y desaparece cuando
queda demasiado pequeño para leer. Cuando el texto no cabe al lado del vecino, cambia de fila (debajo
de la línea, después arriba de nuevo) en vez de encimarse.

**Cotas alineadas**: al posicionar la línea, si pasa cerca de la línea de **otra cota paralela**, se
pega a la alineación de la otra, y la franja avisa "alineada con la otra cota". Así, las cotas hechas
por partes salen en la misma línea. El grip de la línea hace lo mismo: para alinear dos cotas ya
hechas, arrastre la línea de una cerca de la otra.

**Editar**: seleccione la cota haciendo clic en la línea o en el texto. El panel muestra los valores, el
total (suma de los valores **ya redondeados**, que es lo que el revisor comprueba), el **desfase de la
línea** editable y el estilo. Los grips: el del **medio de la línea** aleja o acerca la línea de cota;
en la cota por esquinas, el de **cada punto medido** sujeta la cota a otra esquina.

**Mover, copiar, rotar y espejar** valen para la cota. Seleccionada junto con los muros, sigue sujeta
(en la copia, sujeta a los muros copiados). Movida **sola**, se suelta y mide el lugar nuevo — como la
cota asociativa de AutoCAD.

### Cota de radio y de diámetro

![La cota de radio en el muro curvo: del centro al arco, con la flecha en el arco y el texto del radio.](manual/cota-raio.jpg?v=a9b5df89)

Para el muro curvo, el círculo y el arco: **R 2,50** (del centro al arco) o **Ø 5,00** (de lado a lado), con la
flecha en el arco.

1. Tecla [[D]] (Cota). En el panel, en **Tipo de cota**, elija **Radio (R)** o **Diámetro (Ø)**.
2. Haga clic en el **muro curvo** — en el **eje** o en una de las **caras** (el radio sale de la línea marcada) —,
   en un **círculo** o en un **arco** del dibujo 2D.
3. Haga clic donde van la **línea** y el **texto**: la línea gira alrededor del centro y va hasta el mouse.

La cota es **asociativa**: cambió la curva del muro o el radio del círculo, cambia el valor. Su grip gira la
línea. Si borra el muro, la cota queda con el último valor (en rojo, como la cota huérfana). Vuelva el **Tipo de
cota** a **Lineal** para acotar muros y puntos de nuevo.

### Trama (sombreado)

Tecla **H** o botón **Trama**. En el panel, el campo **Contorno** elige cómo se define la región:

| Contorno | Cómo se usa |
|---|---|
| **automático** (estándar) | Haga clic **dentro** de un rectángulo, polilínea cerrada, círculo, elipse, de un **ambiente cerrado por muros** (una habitación) — o de **cualquier región cerrada por el dibujo**, aunque sea de líneas sueltas y del contorno de la losa: pasando el ratón, la región ya aparece rellena |
| **dibujar punto a punto** | Haga clic en las esquinas del contorno, con **osnap**; **Enter**, **botón derecho** o un clic de vuelta en el primer punto cierra y rellena |
| **por rectángulo** | Dos clics, en las esquinas opuestas |

Lo que esté **entero dentro** de la región — un círculo dentro del rectángulo, un pilar en el medio de
la sala, los asientos dentro del contorno de un sofá — queda fuera, como **isla**, en los tres modos.

**No tiene que ser un objeto cerrado.** Cuatro **líneas sueltas** dibujadas con el comando Línea, un
muro de un lado y una línea del otro, el **contorno de la losa** cerrando el área de servicio abierta
— el programa arma la región a partir de **todos los trazos del dibujo** (muros, líneas, polilíneas,
rectángulos, círculos, elipses, arcos, los dibujos dentro de los bloques y el contorno de las losas),
corta en los cruces y toma la menor vuelta cerrada alrededor del clic. Si nada cierra de verdad,
**avisa** en vez de inventar un contorno torcido. Los contornos cerrados que caigan dentro se vuelven islas.

En el modo **punto a punto** el **osnap funciona normalmente**: las esquinas, los medios y las caras de
los muros atraen el cursor, y la tecla **C** cierra el contorno. Es el camino para lo que **ningún
contorno cierra solo**: la franja entre el contorno de un mueble y las piezas de dentro de él, un
pedazo de una habitación, un área irregular en el terreno. En el modo **automático** el clic sigue
libre, sin osnap — allí lo que importa es dentro de qué región hizo clic.

En la habitación, la trama va hasta la cara interna de los muros y cierra en la línea del muro en los
vanos de puerta. **Acompaña a los muros**: mueva un muro de la habitación y la trama se rehace; si la
habitación deja de estar cerrada, la trama queda donde estaba, huérfana.

**Patrones**: Sólido, Líneas a 45°, Líneas cruzadas, Ladrillo, Hormigón, Hormigón armado, Tierra, Césped
y Arena. El **Césped** (13/11/2026) es el de Archicad: matas de tres hojas que salen del mismo punto, en hileras desencontradas;
la **escala** cambia el tamaño de las matas y la distancia entre ellas. Para cada trama: **color** (los cuadraditos son atajos; el campo abre cualquier color),
**fondo** (o sin fondo, transparente), **escala**, **ángulo** y **tamaño**:

- **en el papel** — el dibujo impreso es igual en cualquier escala: la línea a 45° queda a 1,8 mm de la
  vecina en la planta a 1:100 y en el corte a 1:25. Es lo normal para el sombreado de representación;
- **en el modelo** — tamaño real: en una escala menor la trama queda más densa. Sirve para lo que tiene
  medida de verdad, como un despiece de piso.

Elija todo **antes**, en el panel de la herramienta Trama, o **después**: seleccione la trama haciendo
clic dentro de ella y cambie en el panel. El panel muestra también el **área** (la región menos las
islas, en m²).

**La trama queda sujeta al contorno**: tire de un vértice del rectángulo o cambie el radio del círculo,
y acompaña. Si el contorno se borra o se abre, la trama queda donde estaba y el panel avisa que está
**huérfana**. Mover, copiar y rotar funcionan como en las cotas: junto con el contorno, sigue sujeta (la
copia, sujeta a la copia); **sola**, se suelta. Al girar, el patrón gira junto.

**Trama dibujada (punto a punto o por rectángulo)**:
- El **osnap** toma las esquinas, los medios y los bordes de las **losas** y de las **cubiertas** (y de
  las otras tramas dibujadas): la trama nace exactamente en el borde de la losa.
- **Por rectángulo con medidas**: haga clic en la primera esquina y **escriba** — se abre la caja **X**
  e **Y** (Tab pasa de una a la otra). El lado hacia el que crece el rectángulo viene del ratón. Vale
  también para la zona por rectángulo.
- Seleccionada, la trama dibujada tiene **grips** en las esquinas y en el medio de cada lado (tire para
  cambiar el contorno; la paletita del grip del medio inserta un vértice o curva el borde) y las
  **bolitas** junto al medio de cada lado: haga clic para que el borde quede **vivo** (el borde dibujado
  en línea llena, en el color de la trama).
- **Copiar la trama de**: en el panel de la trama, elija un acabado de la biblioteca (Cerámica 30 x 30,
  Porcelanato, Césped...) y la trama copia su patrón, color y tamaño de pieza.

### Tipos de Línea

Como en Archicad, la línea tiene un **Tipo de Línea**: continua, discontinua (2:1, 3:1, 5:2, punteada, de eje, HIDDEN...) o
**símbolo** (Círculos, Cuadrados, X, Flecha, Zigzag, Ondulada, Aislamiento Térmico, Tierra, Canto Rodado y otros). Vale
para la línea, la polilínea, el rectángulo, el círculo, la elipse y el arco, y sale igual en la pantalla, la lámina, el PDF,
el SVG y el DXF.

**Elegir el tipo:**
1. Seleccione el dibujo (o tome la herramienta, para los siguientes).
2. En la Infobox (o el panel derecho), haga clic en el botón **Tipo de Línea**: muestra el nombre y la muestra.
3. Se abre la lista con las muestras. Escriba en **Buscar Líneas** para filtrar (p. ej. *zig*) y haga clic en el tipo.

**Crear y editar tipos:** **Opciones ▸ Atributos de Elemento ▸ Tipos de Línea…** (o el botón **Tipos de Línea…** al pie de la lista).
1. A la izquierda, la lista con la muestra, el **Nombre** y el **Tipo** (Sólido, Discontinuo, Símbolo). Haga clic en el
   título de la columna para ordenar; **Buscar Líneas** filtra.
2. Haga clic en un tipo: a la derecha, **Editar Tipo Seleccionado**. La Línea Continua no se puede editar.
3. **Discontinua:** la **bandera negra** marca el fin del trazo y la **blanca**, el fin del intervalo. Arrastre las banderas
   en horizontal o escriba **Trazo** e **Interv.**. **◀ ▶** pasan de un trazo a otro; **+ Trazo** añade otro trazo e
   intervalo (el trazo y punto tiene dos), **− Trazo** quita.
4. **Símbolo:** la bandera negra es el fin del dibujo (el **Trazo**) y la blanca, el espacio hasta el siguiente (**Interv.**).
   Para dibujar su símbolo:
   - dibuje el sello en la planta con líneas, polilíneas, arcos y círculos, selecciónelo y pulse **Ctrl+C**;
   - en **Tipos de Línea…**, haga clic en **Nuevo…**, elija **Símbolo**, dé el nombre y **OK**;
   - haga clic en **Pegar en el Patrón**. La caja del dibujo queda centrada en la línea y empieza en 0; el Trazo pasa a
     ser su ancho. (Sin nada copiado, vale lo que esté seleccionado.)
   - **Copiar del Patrón** hace lo contrario: lleva el símbolo para pegar (**Ctrl+V**) en la planta, editarlo y pegarlo de vuelta.
5. **Escalar con la planta (Tamaño Modelo)**: los valores son medidas del modelo, en la unidad del proyecto, y el dibujo
   crece y disminuye con la escala. **Escala independiente (Tamaño Papel)**: los valores son mm de papel, y el dibujo sale
   del mismo tamaño en cualquier escala. Cambiar de uno a otro convierte los valores por la escala de la planta, sin
   cambiar lo que se ve.
6. **Nuevo…** (Discontinua o Símbolo), **Duplicar**, **Renombrar** (o escriba en el campo **Nombre**) y **Borrar**. El dibujo
   con una línea borrada pasa a salir continuo.
7. **OK** guarda los tipos **en el proyecto** (el archivo abierto en otra computadora dibuja igual); **Cancelar** deshace
   todo lo que cambió en la ventana. **Ctrl+Z** deshace el OK.

Diferencias con Archicad: la lista no tiene carpetas, y el tipo de línea vale solo para el dibujo 2D (los muros, las cotas y
el resto siguen con su trazo). Los trazos de antes (*Tracejada* y *Traço e Ponto*, en Tamaño Modelo) siguen en la lista con
el mismo dibujo. Los nombres de fábrica son los de la Ayuda de Archicad; los dibujos son de ARKITETUS.

### Tramas vectoriales: crear y editar (Opciones ▸ Atributos de Elemento ▸ Tramas…)

Como en Archicad (*Editar Trama Vectorial* y *Trama de Símbolo*), la trama vectorial es una **unidad** con líneas dentro, que se
repite en filas y columnas. Las de fábrica (Líneas a 45°, Ladrillo, Hormigón, Césped...) se pueden cambiar en el proyecto, y usted
puede crear las suyas. Entran en la lista de patrones de toda trama (muros, losas, compuestos, tramas 2D, zonas) y salen iguales en
la pantalla, en la lámina, en el PDF, en el SVG y en el DXF (el HATCH de AutoCAD).

**Crear una trama:**
1. **Opciones ▸ Atributos de Elemento ▸ Tramas…**.
2. Haga clic en **Nuevo…**, escriba el nombre y **OK**. La trama nueva nace con una línea en la unidad de 3 × 3 mm.
3. En **Editar el Patrón (la unidad)**, dibuje: **clic y clic** en la cuadrícula para cada trazo (dos clics en el mismo punto hacen
   un punto). Los extremos van siempre a la cuadrícula. Las líneas grises alrededor son las unidades vecinas: muestran si el dibujo
   empalma.
4. Haga clic en un trazo para elegirlo (queda rojo): arrastre los cuadraditos de los extremos para cambiarlo, o **Borrar trazo**
   (o la tecla **Supr**). **Limpiar** quita todos. **Esc** cancela el trazo que se está dibujando.
5. **Cuadrícula**: de 2 × 2 a 24 × 24 divisiones de la unidad.
6. **Tamaño de la Unidad del Patrón**: **Ancho** y **Altura** en mm de papel (el dibujo acompaña). **Rotación**: gira el patrón.
7. La **Vista previa** muestra la trama repetida; **Mostrar Unidad del Patrón** resalta una unidad; **−** y **+** alejan y acercan.
8. **OK** guarda en el proyecto; **Cancelar** deshace todo lo que cambió en la ventana; **Ctrl+Z** deshace el OK.

**Dibujar la trama en la planta (Pegar en el Patrón):**
1. Dibuje el motivo en la planta con líneas, polilíneas, arcos y círculos. Para marcar el tamaño de la unidad, dibuje un
   **rectángulo alrededor de todo** (no se vuelve línea de la trama).
2. Seleccione todo y presione **Ctrl+C**.
3. En **Tramas…**, elija la trama (o **Nuevo…**) y haga clic en **Pegar en el Patrón**. Las medidas pasan al papel por la escala
   de la planta, y los extremos van a la cuadrícula de 24 divisiones.
4. **Copiar del Patrón** hace lo contrario: lleva la unidad (con el rectángulo) para pegar (**Ctrl+V**) en la planta, editar y
   pegar de vuelta.

**Cambiar una trama de fábrica:** elíjala en la lista y edite como arriba. **Restaurar de Fábrica** vuelve el dibujo y el nombre
originales. **Duplicar** hace una copia para editar; **Renombrar** (o el campo **Nombre**) cambia el nombre; **Borrar** solo vale
para las del proyecto y las del .pat: los elementos con la trama borrada pasan a **Líneas a 45°**.

Diferencias de Archicad: las tramas sólidas no se editan; las del .pat (familias de rectas de AutoCAD) solo se renombran o se
borran; el motivo pegado se convierte en líneas (el arco y el círculo se vuelven tramos rectos en la cuadrícula), para que la trama
salga igual en el HATCH del DXF; no hay las categorías Dibujo, Corte y En Vista (toda trama aparece en todas las listas).

### Orden de Visualización (lo que queda adelante)

Como en Archicad (**Edición ▸ Orden de Visualización**), los elementos que se superponen se dibujan en un orden: por defecto, las
anotaciones (textos y cotas) adelante, después las líneas 2D, los objetos de la biblioteca, las estructuras (muros, losas, pilares),
las tramas y las zonas, y las imágenes atrás. Son 14 **niveles**: el 1 queda delante de todos y el 14 detrás de todos; cada tipo
nace en su nivel (anotación 5, líneas 6, objetos 7, estructuras 8, tramas y zonas 9, imágenes 10). En el mismo nivel, decide el
tipo; en el mismo tipo, el orden en que fueron dibujados.

1. Seleccione los elementos (líneas, polilíneas, círculos, arcos, rectángulos, objetos, tramas, zonas, imágenes, cotas, textos).
2. **Edición ▸ Orden de Visualización** y elija:
   - **Traer al Frente**: encima de todos los demás (un nivel arriba del de más adelante);
   - **Traer Adelante**: un nivel hacia adelante;
   - **Enviar Atrás**: un nivel hacia atrás;
   - **Enviar al Fondo**: detrás de todos los demás;
   - **Orden por Defecto**: vuelve al nivel del tipo.
3. **Ctrl+Z** deshace.

Vale en la planta, en las vistas (la documentación de los cortes y las fachadas), en las hojas de trabajo y en la lámina, y sale
igual en el PDF, el SVG y el DXF. Ejemplo: una trama de piso que debe quedar encima de una línea de eje, o una imagen que debe pasar
encima de una trama.

Diferencia de Archicad: solo los elementos 2D cambian de nivel. Los muros, las losas, los pilares, las vigas y los techos quedan
juntos en el nivel 8 (así las juntas siguen limpias); para poner algo detrás de ellos, envíe ese algo atrás (el nivel 9 o más). En la
lámina, las vistas (los dibujos) quedan siempre al fondo; en la vista de corte o de fachada, el dibujo generado queda al fondo.

### Sombreados de AutoCAD (.pat)

Los patrones de sombreado de AutoCAD (el archivo **.pat** — el *acadiso.pat* que trae, o el de un fabricante de
revestimientos) entran en ARKITETUS como **patrones de trama**.

**Paso a paso:**
1. **Opciones ▸ Sombreados de AutoCAD (.pat)…** abre la ventana.
2. Haga clic en **⇲ Importar .pat…** y elija el archivo. La lista al lado indica la **unidad**: déjela en
   **automática** (el archivo en pulgadas, como *acad.pat*, se reconoce y pasa a mm) o elija **mm** o **pulgadas**.
3. Cada patrón aparece en la ventana con su **muestra**. Desde ahí está en la lista de **Patrón** de toda trama — muro,
   losa, techo, compuesto, trama 2D — con **(.pat)** en el nombre (ej.: *ANSI31 (.pat)*). La escala y el ángulo de la
   trama valen como en los otros patrones.
4. **✕** al lado de un patrón lo quita del proyecto; **⇱ Exportar .pat** graba los patrones del proyecto en un .pat.

Los patrones quedan **guardados en el proyecto**: el archivo abierto en otro computador dibuja igual, en pantalla, en
el PDF y en el DXF. Importar de nuevo un patrón con el mismo nombre reemplaza el viejo. **Ctrl+Z** deshace la
importación.

### Trama de los muros — en la planta y en el corte

Cada muro tiene su trama, con los mismos patrones y colores. **Es la misma trama en la planta y en el
corte**: la cambió en un muro, y el corte que lo atraviesa ya sale con la trama nueva. Seleccione el
muro y cambie en **Trama — planta y corte**, en el panel; para los **muros nuevos**, la trama se elige
en el panel de la herramienta Muro. Sin elección, el muro es gris sólido, como siempre fue. Cambiando de
Sólido a un patrón de líneas, las líneas pasan a negro (el gris claro desaparecería en el papel blanco).

### Marcador de la cota: trazo, punto o flecha

Como en Archicad (el *Marcador* de la cota), la punta de la línea de cota, en cada punto medido, puede ser:
**Trazo a 45°** (el de siempre), **Punto lleno**, **Punto hueco**, **Flecha llena** o **Flecha abierta**.

1. Seleccione una cota y abra las **Definiciones** (el botón en la Infobox).
2. En el estilo de la cota, elija el **Marcador**.
3. Ajuste el tamaño en el campo de al lado (**Trazo**, **Punto** o **Flecha**, en mm impresos): el trazo y la flecha por el
   largo, el punto por el diámetro. Al cambiar el marcador, viene el tamaño de fábrica de cada uno (1,2 mm el punto, 2,5 mm la
   flecha).
4. Como todo el estilo, vale para todas las cotas que lo usan. Con flechas, cada tramo de la cadena tiene las suyas (en el punto
   del medio, dos). Sale igual en la pantalla, en la lámina, en el PDF, el SVG y el DXF.

### Fuente de los textos (y las fuentes de la computadora)

Los textos del dibujo pueden usar cualquier fuente instalada en la computadora, y cada sistema usa las suyas: en Windows, las de
Windows; en el Mac, las del Mac; en Linux, las de Linux. El primer clic en un campo **Fuente** ya trae la lista de las fuentes
instaladas (en Edge, Chrome y el programa instalado; el navegador pide el permiso una vez); en el navegador que no da la lista
(Firefox, Safari), aparecen las fuentes comunes del sistema, y cualquier otra instalada se escribe por el nombre.

- **La fuente del proyecto:** **Opciones ▸ Fuente de los textos…**. Escriba el nombre de la fuente o elíjala en la lista; el
  botón **⌕** trae las **fuentes instaladas en esta computadora** (en Edge, Chrome y el programa instalado; el navegador pide el
  permiso una vez). La muestra enseña la letra. **OK** la aplica en todos los textos del dibujo: los textos, las cotas, los
  sellos de las zonas y de las aberturas, los rótulos, los títulos y el sello de la lámina. Vacío: la fuente del programa.
- **La fuente de un elemento:** en las Definiciones del **texto**, de la **zona** (el sello), del **rótulo** y del **estilo de
  cota**, el campo **Fuente** (con el mismo ⌕). Vacío: la del proyecto.
- **Ctrl+Z** deshace.

Dónde sale: en la pantalla, en la lámina, en la impresión y en el SVG, la fuente elegida; en el **DXF/DWG**, el estilo de texto
con el archivo de la fuente (por ejemplo *times.ttf*), que AutoCAD y ZWCAD encuentran en Windows; en el **PDF**, que usa las
fuentes estándar del PDF (sin incrustar la fuente), la familia más parecida: **Helvetica** para las sin serifa, **Times** para las
con serifa y **Courier** para las de ancho fijo. El proyecto abierto en una computadora sin la fuente muestra la más parecida.

### Textos

1. Tecla **Shift+T** (o botón **Texto**, en Documentación).
2. En el panel derecho, elija la **altura** (en mm impresos — 2,5 es lo normal; títulos 5) y la
   **alineación**: a la izquierda, centro, a la derecha o **justificado** (los cuatro botones del Archicad).
3. Haga clic en el dibujo donde empieza el texto. Se abre una caja: escriba.
   - **Enter** confirma.
   - **Shift+Enter** cambia de línea (texto de varias líneas).
   - **Esc** desiste.
4. El comando sigue activo: haga clic en otro lugar para el siguiente texto.

**Editar:** sin comando activo, haga **doble clic** en el texto — la caja se abre con el texto dentro. O
selecciónelo con un clic y cambie en el panel derecho: el texto, la **altura**, el **ángulo** (en grados;
90 pone el texto de pie) y la alineación. Borrar todo el contenido de la caja borra el texto.

**Texto de varias líneas alineado:** a la izquierda, todas las líneas empiezan en el mismo punto; a la
derecha, todas terminan en el mismo punto — medido con la letra real, en la pantalla, en la lámina, en PDF y SVG
(también el texto importado de otro programa).

**Bloque de texto fijo o flexible** (como en Archicad), para un párrafo largo dentro de un recuadro:
1. Seleccione el texto y, en el panel, escriba el **Ancho del bloque (mm)** (mm impresos, como la altura). Ej.: 180.
2. El texto pasa a ser un **bloque fijo**: la línea que supera el ancho **se corta sola en la palabra**. Vacío,
   el bloque es **flexible**: solo los saltos que usted escribió (Shift+Enter).
3. En **Alineación**, elija **justificado**: cada línea se estira hasta el borde del bloque, menos la última del
   párrafo — el texto queda un rectángulo, como en el rótulo de la municipalidad. Sin el ancho del bloque, las
   líneas se estiran hasta la más larga.
4. En el DXF, el justificado sale a la izquierda (con las mismas líneas).

**Mover:** tire del grip azul (el punto donde empieza el texto), o use Mover, Copiar, Rotar y Espejar
como en cualquier objeto. **Rotar un grupo de textos** (también en la lámina): cada texto gira con el grupo,
hacia el mismo lado, alrededor del punto que usted eligió; en la lámina, el ángulo escrito es el de la pantalla
(positivo = antihorario), como en la planta. La altura es de papel: en la planta a 1:50 o a 1:100, el texto sale impreso
del mismo tamaño. Los textos quedan en la capa **Textos** y en el piso en que se escribieron.

### Cota de nivel (como en Archicad)

La herramienta **Nivel** (tecla **⇧Q**, en **Documentación**) pone la **cota de nivel**: la altura de un
elemento medida desde el **0 de la planta baja** (±0,00, +3,15, -0,45...). Se **calcula en cada dibujo**: si la
losa, el muro o la cubierta cambian, o si cambia la altura de un piso, la cota cambia sola.

**En la planta** — el marcador redondo (el círculo con dos cuartos llenos y la cruz) con la cota al lado:
1. Elija **Nivel** (⇧Q) y, en el panel, la **Altura del texto** y el **Diámetro del marcador** (mm en el papel).
2. Haga clic **en la losa**, **en el muro** o **en la cubierta**: la cota es la de su **tope** (en la cubierta,
   el tope del faldón en ese punto). Haciendo clic **fuera** de ellos, vale el **piso del nivel**. Ejemplos: en
   la losa de la planta baja, **±0,00**; en la planta de cubierta, en la losa a 3,15 m, **+3,15** — automáticamente.
3. Selecciónela para cambiar la altura del texto y el diámetro; el panel muestra a qué está sujeta (tope de
   la losa, del muro, de la cubierta o el piso del nivel).
   En la **malla**, la cota es la de la **superficie en ese punto** (en una rampa, cambia según el lugar); la losa y la cubierta encima de ella
   ganan el clic.
4. El **grip** la lleva a otro lugar — y pasa a ser la del elemento que esté ahí. En la paletita del grip,
   **Mover** (con **Ctrl**, copiar). **Supr** la borra.

Las cotas de nivel quedan en la capa **Cota Nível** (cota de nivel): apáguela para quitarlas todas de una vez. Un proyecto anterior gana esa capa
al abrirse, y sus cotas de nivel (plantas, cortes y fachadas) que estaban en la capa de las cotas pasan a ella.

**En el corte y en la fachada** — el triángulo con la cota encima (en la **malla**, va a su **tope** en esa vertical de la vista):
1. Abra el corte (o la fachada) y elija **Nivel** (⇧Q); en el panel, la **Altura del texto** y el **Tamaño del
   triángulo** (mm en el papel).
2. Haga clic **en la losa**, **en la cubierta** o **en el muro** cortado: el triángulo va a su **tope** y queda
   **sujeto**: si el elemento sube o baja (o cambia la altura del nivel), el triángulo **sube y baja con él**.
   Cerca de una **línea de nivel**, queda sujeto al piso de ese nivel. En el **vacío**, vale la altura del punto.
3. Va a la **lámina**, al **PDF** y al **SVG** con el corte.

### Rótulo e ID del elemento (como en Archicad)

**El ID del elemento** es el nombre que un elemento lleva en la documentación: *Muro Ladrillo 15cm*,
*Teja Fibrocemento i=10%*, *Tanque de agua 500 litros*, *Revest. Cerámica*. Seleccione el elemento y
escriba en el campo **ID del elemento**, justo debajo de la Capa, en el panel derecho. Vale para **muro,
puerta, ventana, losa, cubierta, pilar, viga, trama y dibujo 2D / bloque** — con varios seleccionados,
el ID va a todos. El del **acabado** (la cerámica, la textura) está en la ventana **Acabados…**, en el
campo *ID del elemento*.

**El Rótulo** (⇧N, en *Documentación*) muestra ese ID con una flecha:

1. **⇧N** (o el botón *Rótulo*). Pasando el ratón, el elemento que se va a rotular queda **resaltado en
   naranja**.
2. **Haga clic en el elemento** — la punta de la flecha nace allí.
3. **Haga clic donde va el texto** — es la *rodilla*: de ella sale un tramo horizontal (el hombro) y el
   texto viene después, hacia el lado en que hizo clic.

**El rótulo acompaña al ID:** no guarda el texto, guarda *a quién* apunta. Cambió el ID en el panel del
elemento (o en el panel del propio rótulo), cambian todos sus rótulos. Un elemento **sin ID** muestra
una descripción: *Muro 15 cm*, *Losa 10 cm*, *Pilar 30x30*, *Teja Fibrocemento i=10%*, la familia de la
ventana, el nombre del bloque o del acabado.

**En el corte y en la fachada** el Rótulo funciona igual, y toma también lo que solo existe en el
dibujo generado: el muro cortado, la losa, la cubierta, la puerta y la ventana, el pilar, la viga — y la
**franja del acabado** (haga clic en el azulejo del baño y el rótulo muestra *Revest. Cerámica*). El
rótulo del corte queda en la documentación de ese corte y va al plano junto con él.

**El canalón y el remate** (08/12/2026): en el corte y en la fachada, el Rótulo con clic en el **canalón** muestra el nombre del
canalón, y no el de la teja; con clic en el **remate** (la chapa del tope del muro con *Remate en el tope*), muestra el nombre del
remate, y no el del muro. En la planta, el Rótulo con clic en el canalón del tejado también. El nombre viene de las Definiciones:
**Nombre del canalón** (en el tejado, junto al ancho del canalón) y **Nombre del remate** (en el muro, debajo de *Remate en el tope*),
para canalones y remates de materiales diferentes. En blanco: *Canalón metálico* y *Remate metálico galvanizado*. El mismo nombre sale
en las **cantidades**, una línea por nombre.

**El texto en varias líneas** (09/12/2026, como en Archicad):

1. Con la Flecha, haga **doble clic en el texto de la etiqueta**: el cuadro de texto se abre ahí, con su texto.
2. **Shift + Enter** corta la línea donde está el cursor; **Enter** guarda; **Esc** desiste.
3. O, con la etiqueta seleccionada, escriba en el campo **Texto de la etiqueta** del panel (Shift + Enter corta la línea).

Si solo corta las líneas del texto automático, la etiqueta **sigue el ID** (cambió el ID, cambia la etiqueta, con los cortes en las mismas palabras). Escribiendo otro texto, se queda con su texto. Borre todo para volver al automático. Ctrl+Z deshace.

**El estilo** (Info Box de la herramienta, para los próximos; panel del rótulo seleccionado, para él):
**altura del texto** y **tamaño de la flecha** en mm de papel (salen del mismo tamaño en cualquier
escala), **color del texto**, **color de la línea y de la flecha**, y la punta: **flecha llena, flecha
abierta, punto, tic o sin flecha**. El estándar es texto negro con línea y flecha rojas, como en Archicad.

**Editar después:** haga clic en el texto (o la línea) del rótulo para seleccionarlo. En el panel:
**Apunta a** lista todo lo que está en la punta de la flecha (en el corte, el acabado y el muro debajo de
él) — cámbielo allí si el clic tomó al vecino; **ID del elemento** cambia el ID del elemento apuntado.
Los **grips** mueven la punta de la flecha y la rodilla; **Mover, Copiar, Rotar, Espejar** y **Stretch**
llevan el rótulo junto; **Supr** lo borra. Borrando el **elemento**, sus rótulos salen junto (el Ctrl+Z
trae los dos). El rótulo nace en la capa **Textos**.

### Zonas (ambientes)

La zona da **nombre y área** a cada habitación, como en Archicad.

1. Tecla **Z** (o botón **Zona**).
2. Haga clic **dentro de una habitación** cerrada por muros — o **dentro de un rectángulo, círculo,
   elipse o polilínea cerrada** del dibujo 2D, o de una región que **las líneas del dibujo y el contorno
   de la losa** cierren (vea *Ambiente abierto*, abajo). La zona aparece pintada, con un **sello** en el
   medio: el nombre genérico ("Ambiente 1") y el área en m². La **barra espaciadora** hace lo mismo en el
   punto del cursor.
3. Haga clic dentro de las otras habitaciones, una por una. El mismo contorno no recibe dos zonas.
4. Para dar el nombre: pulse **Esc**, haga clic en el sello (o en cualquier lugar dentro de la
   habitación) y escriba en **Nombre de la habitación**, en el panel derecho — "Sala", "Dormitorio 1",
   "Baño".

**Área permeable, jardín, proyección — zona sin muros:** dibuje el contorno con **Rectángulo**,
**Círculo**, **Elipse** o **Polilínea cerrada** (en Dibujo 2D) y aplique la zona dentro de él. Así se
arma el área permeable que exige el municipio: el contorno queda en el dibujo y la zona da el nombre y
los m², que entran en el cuadro de áreas. La zona queda **sujeta a ese contorno** — estire o mueva el
rectángulo y el área se rehace sola.

**Ambiente abierto de un lado — el área de servicio, la terraza, el balcón:** una habitación que solo
tiene muro en dos o tres lados no es un contorno cerrado. El programa cierra lo que falta con
**cualquier trazo que esté allí**: las **líneas, polilíneas y rectángulos** del dibujo 2D — incluso
cuatro líneas sueltas hechas con el comando **Línea** — y el **contorno de la losa** de piso. Basta que
el clic caiga dentro de una región que cierre de verdad. Si nada cierra, el programa **avisa** en vez de
crear una zona cortada en diagonal: dibuje una línea en el lado abierto (o haga la losa) y haga clic de
nuevo.

**La losa manda, cuando es la menor.** Entre la habitación de los muros, un contorno 2D y lo que cierran
las líneas y las losas, el programa se queda siempre con la **menor** área alrededor del clic. Es lo
que hace que la **losa de un balcón** dibujada en medio del terreno se vuelva su zona: haga clic dentro
de la losa y la zona nace con el área de la losa, no con la del terreno entero. En las habitaciones
normales las tres detecciones dan el mismo resultado, así que nada cambia en lo que ya dibujó.

**Tamaño y color del texto:** con la zona seleccionada, el panel tiene **Altura del texto (mm)** y
**Color del texto**. La altura se mide **en el papel**, como la cota: 3 mm es el estándar, y la línea del
área sale un poco menor que la del nombre. En una planta llena, 2 mm hace que el sello quepa en el
pasillo; en un plano de implantación, 5 mm hace que el nombre se lea de lejos. Para las **próximas**
zonas, los mismos campos están en el panel de la herramienta Zona.

**El nombre en más de una línea** (como el sello de zona de Archicad):

1. Seleccione la zona (clic en el sello) y abra **Definiciones…**.
2. En **Nombre del ambiente**, pulse **Enter** donde debe cortar la línea: "Área" ↵ "de Servicio". El
   sello sigue centrado en el mismo punto.
3. O elija **Cortar el nombre: Automático (por el ancho del ambiente)**: el nombre más ancho que el
   ambiente se corta solo en las palabras (una palabra nunca se parte). Las zonas nuevas ya nacen así; las
   anteriores quedan como estaban hasta que usted elija. Con el sello llevado fuera del ambiente, no corta.
4. En la **Infobox** el campo del nombre es ancho y el corte aparece como **↵**; para poner un corte
   escribiendo allí, use **Shift+Enter** (el Enter solo confirma).

En el cuadro de áreas, las cantidades, el nombre en los cortes y el IFC, el nombre va en una sola línea.

**La altura del área y mostrar el área:** en las Definiciones de la zona, **Altura del nombre (mm)** y
**Altura del área (mm)** son separadas; con la del área vacía, sale 5/6 de la del nombre, como siempre.
Desmarcar **Mostrar el área** saca el área del sello (el nombre queda centrado); el área sigue en el
cuadro de áreas y en las cantidades.

**El área acompaña a los muros:** mueva, estire o borre un muro y el área se rehace. Si la habitación
deja de estar cerrada, o si se borra el contorno 2D, la zona queda **huérfana** — el sello queda rojo y el
panel avisa — y mantiene la última área. El área es el **área útil**: medida por la cara interior de los
muros, descontando pilares y muros sueltos en el medio; en las puertas, la zona cierra en la línea del
muro.

**Ambiente integrado — separar la cocina de la sala:** cuando una habitación solo tiene una zona pero el
municipio exige las áreas separadas, use los otros dos modos del panel de la herramienta, en **Cómo
marcar la zona**:

- **Rectángulo — dos esquinas**: haga clic en una esquina y en la opuesta;
- **Polígono — haga clic en las esquinas**: haga clic en las esquinas y cierre en la primera, con el
  **botón derecho** o **Enter**; **Esc** borra la última.

En esos dos modos el **osnap funciona normalmente** — las esquinas, los medios y las caras de los muros
atraen el cursor, como en la Losa —, así que la división entre la sala y la cocina toca exacta la cara
del muro. En el modo **Automática** el clic sigue libre, sin osnap: allí lo que importa es dentro de qué
ambiente hizo clic, y pegarse a un muro haría que la zona escapara de la habitación.

Dibujando **dentro** de un ambiente, la zona sale **exactamente como la dibujó** — incluso en un área
abierta, sin muros por todos los lados. Puede dibujar pasando por encima de los muros: entonces la zona
se **recorta por el ambiente alrededor**. Y eso mantiene la promesa de siempre — **mueva el muro y el
área se rehace**, porque el polígono se recorta de nuevo por los muros a cada dibujo. Las esquinas de la
zona dibujada tienen **grips**, para ajustar la división después. En una habitación en L, la zona vale
en la pierna donde se dibujó.

**Sello:** tire del grip azul para sacarlo del medio (en una sala amueblada, por ejemplo); el botón
*Sello de vuelta al centro* lo devuelve. **Ángulo del sello:** en el panel de la zona — resuelve el
pasillo estrecho, en que el nombre y el área no caben en horizontal; escriba 90 y el sello acompaña el
pasillo. **Color:** en el panel de la zona, o para las próximas en el panel de la herramienta.

**Cuadro de áreas:** con la herramienta Zona activa, el panel derecho muestra todas las zonas, **por
piso**, con el subtotal de cada piso y el **total del proyecto**.

Las zonas quedan en la capa **Zonas** — oculte la capa para ver la planta sin los colores y los sellos.

### Leyenda de acabados de la zona

![La leyenda de acabados en el sello de la zona y en el panel: ○ piso, △ pared, □ cielorraso, ⬡ zócalo, ◇ umbral.](manual/legenda-acabamentos.jpg?v=b7b430a7)

Como en Archicad: cada ambiente dice lo que tiene en el **piso**, la **pared**, el **cielorraso**, el **zócalo**
y el **umbral** — en el sello de la zona, debajo del área, cada uno es un **símbolo con el código** del acabado
adentro:

| Símbolo | Dónde |
|---|---|
| ○ círculo | piso |
| △ triángulo | pared |
| □ cuadrado | cielorraso |
| ⬡ hexágono | zócalo |
| ◇ rombo | umbral |

1. Cree los acabados en la biblioteca (panel **Proyecto → Acabados…**). El **código** del símbolo es el **ID
   del elemento** del acabado (por ejemplo *P-01*); sin él, es el **número** del acabado en la biblioteca
   (1, 2, 3…).
2. Seleccione la zona (clic en el sello o dentro del ambiente). En el panel, en **Leyenda de acabados**, elija
   el acabado de cada parte (*— ninguno —* lo quita).
3. La marca **en la leyenda** de cada línea prende o apaga el símbolo en el sello — apagado, sale de la planta
   pero sigue en las tablas.
4. **Tamaño de los símbolos (mm):** medido en el papel, como la altura del texto.
5. Varias zonas seleccionadas: lo que elija vale para todas (lo que difiere entre ellas aparece como
   *(varios)* y no cambia).

**Las tablas:** en **Cómputos…** aparecen dos tablas nuevas (también en el CSV y en la lámina):

- **Acabados de los ambientes** — cada zona con el área, el perímetro y el código de cada parte;
- **Leyenda de acabados** — qué es cada código y **cuánto** de él va en la obra: piso y cielorraso en m² (el
  área de la zona), pared en m² (el perímetro por la altura del piso, sin los vanos de puertas y ventanas),
  zócalo en m (el perímetro sin las puertas) y umbral en unidades (uno por puerta del contorno; la puerta
  entre dos ambientes cuenta una vez), con los ambientes donde está.

## Cortes, fachadas y 3D

Las vistas generadas del modelo: documentar el corte y la fachada y navegar en 3D.

### Cortes

![El corte generado del modelo — cambió la planta, el corte se rehace solo.](manual/corte.jpg?v=e9181844)

![El corte transversal, con el tejado, los canalones y los nombres de los ambientes.](manual/corte-transversal.jpg?v=db126b66)

Después de los dos clics de la línea, el corte pregunta hacia dónde mira:

- línea **horizontal**: **↑** hacia arriba o **↓** hacia abajo
- línea **vertical**: **←** izquierda o **→** derecha
- o **haga clic** del lado deseado

Las flechas de la marca en la planta muestran la dirección elegida, y el corte generado muestra lo que
se ve en ese sentido. Para cambiarlo después, seleccione la línea del corte: el panel tiene los dos
botones de dirección y la profundidad de visión. La línea seleccionada tiene **grips**: en los dos
**extremos**, para estirar o acortar la línea en su dirección, y en el **medio**, para mover la línea
entera. Una línea de menos de 50 cm se rechaza.

**Tirar de la cabeza del corte no mueve la documentación.** La medida a lo largo del corte sale de un
**punto fijo** (donde empezaba la línea cuando nació el corte), y no del extremo de la línea. Por eso, al
estirar o acortar la línea por los grips, el dibujo del corte y todo lo documentado en él (cotas, textos,
tramas, dibujo 2D, rótulos) quedan donde están — solo aparece o desaparece lo que entra o sale de la línea.
*Corte antiguo que ya quedó con la documentación desplazada:* vuelva la cabeza adonde estaba cuando se hizo
la documentación y, en el panel del corte, haga clic en **Alinear por la cabeza actual**.

**El corte es del tamaño de la línea.** Solo entra en el dibujo lo que está **entre los dos extremos**
de la línea y, detrás de ella, hasta la **profundidad de visión**. Un muro que pasa al lado del extremo,
sin cruzar la línea, no aparece. Para incluir algo, estire la línea por el grip del extremo hasta que
pase por él; para ver más lejos detrás del corte, aumente la profundidad en el panel.

**Alinear la cabeza de un corte con la de otro** (01/12/2026): seleccione el corte, haga clic en el punto caliente del
extremo (la cabeza, donde está el marcador) y lleve el ratón cerca de la vertical (u horizontal) de la cabeza del otro
corte: la **guía de alineación** aparece discontinua y el punto se pega a ella; haga clic. Los extremos de los otros
cortes y alzados también atraen en el osnap. Solo vale trabajando en un corte o un alzado (sus puntos calientes, o las
herramientas Corte y Alzado): en los otros comandos, las líneas de corte, que cruzan el proyecto, no estorban.

**El marcador del corte (como en las Opciones de Sección de Archicad)**: seleccione la línea de corte y
elija en el panel, en **Marcador**:
- **Símbolo**: *Flecha simple* (el de antes), *Círculo con la letra y triángulo* (el de Archicad: el
  triángulo relleno apunta hacia donde mira el corte) o *Triángulo relleno con la letra*.
- **Cabeza**: en los dos extremos o en el medio.
- **Tamaño del símbolo (mm)**: medido en el papel, sale igual en cualquier escala.
- **Línea**: continua o **segmentada** (solo un tramo en cada extremo, con el largo en mm).

Lo que se elige se vuelve el estándar de los próximos cortes.

**El nombre de los ambientes en el corte**: toda **zona** que la línea de corte atraviesa muestra su
**nombre** en el medio del tramo cortado, con la base del texto **apoyada en el piso**, en negrita, con
la altura y el **color del texto** de la zona. En el panel de la vista del corte, **Mostrar el nombre de
los ambientes cortados** lo activa y desactiva, solo en ese corte.

**Zona que no es ambiente — el Área Permeable:** es zona (para el cuadro de áreas), pero su nombre **no
aparece en los cortes**. Cada zona tiene, en su panel, **Mostrar el nombre en los cortes**: desactívelo en las
que no son ambientes (jardín, proyección, acera). La zona llamada **Área Permeável** ya viene desactivada;
actívela si quiere. **El nombre nunca desaparece** (desde el 09/12/2026): cuando el tramo cortado es más estrecho que el texto (a 1:100 el texto se duplica
en el modelo), el nombre **se corta en las palabras** (*Área de / Servicio*) y, si la palabra más larga aún no cabe, **se achica hasta
el 60%**. Las líneas suben desde el piso. Antes, el nombre que no cabía no se escribía.

**Hueco en el muro por el corte o por la fachada**:
1. Abra el corte (o la fachada) en que el muro aparece **de frente**.
2. Dibuje el hueco con las herramientas 2D: **círculo**, **rectángulo**, **elipse** o **polilínea cerrada**.
3. Haga clic en el muro (queda seleccionado) y, en el panel, **Perforar con un dibujo 2D de esta vista…**
4. Haga clic **dentro** del dibujo (o pulse **Espacio**). El hueco atraviesa el espesor entero del muro,
   con la forma del dibujo — aparece en el corte, en las fachadas, en el 3D y se descuenta de la
   mampostería en las cantidades.

El dibujo 2D se puede borrar después: el hueco queda. **Quitar el último hueco** (en el panel del muro)
lo deshace.

- **Vale también en el muro curvo**: el hueco atraviesa la curva **en la dirección en que usted miraba**
  en la vista (como una broca empujada de frente). Mover, girar o espejar el muro lleva el hueco junto.
- Las caras del muro perforado salen **lisas**, en la fachada, en el corte y en el 3D: sin las rayas de
  arriba abajo que aparecían en los extremos del círculo, y sin el "peine" de líneas dentro del hueco
  redondo.

### Alzados (fachadas), como en Archicad

El **Alzado** es un punto de vista con **línea** y **marcador** en la planta, como el corte. El proyecto ya viene con
**cuatro**: **Fachada sur, norte, este y oeste**, con el marcador alrededor del edificio. Se **seleccionan, editan y
borran** como cualquier elemento, y puede crear los que quiera. Mientras nadie toque uno de los cuatro, su línea sigue al
edificio sola y la vista muestra el edificio entero, visto desde afuera.

**Paso a paso — crear un alzado:**
1. **Punto de Vista ▸ Alzado** (tecla [[⇧F]]). En la configuración de la herramienta, elija el **Límite horizontal**
   (Infinito o Limitado).
2. Haga clic en los **dos extremos** de la línea, en la planta.
3. Aparece el **cursor Ojo**: haga clic del **lado** hacia el que mira el alzado (o use las flechas). Con el límite
   **Limitado**, ese clic también marca la **línea límite**.
4. El alzado entra en **Alzados**, en el Navegador. **Doble clic** en el nombre, o en el marcador en la planta, abre la
   vista.

**Los puntos calientes** — haga clic en el alzado (en el marcador o en la línea): aparecen los puntos azules. Haga clic en
un punto y después en el destino:
- los **extremos de la línea** alargan la línea, en su dirección;
- el **medio de la línea** mueve la línea;
- el punto **detrás del símbolo** mueve el **marcador con el texto**. Queda donde lo ponga, aunque la línea cambie después;
- el punto **del texto** mueve **solo el texto**; el símbolo queda en su lugar;
- con el límite Limitado, el punto de la **línea límite** cambia hasta dónde ve el alzado.

**La configuración** (**⚙ Configuración…** o la barra de arriba):
- **ID de Referencia** y **Nombre**: el número en el marcador y el nombre en el Navegador y en el título de la vista (en
  el Navegador, **F2** también renombra);
- **Mostrar en los niveles**: en todos, o en uno solo;
- **Mirando hacia**: cambia el lado;
- **Límite Horizontal**: **Infinito** muestra todo lo que está detrás de la línea, siempre que no quede oculto;
  **Limitado** muestra solo lo que está entre la línea y la línea límite (la **Profundidad**);
- **Marcador**: el texto de arriba, el tamaño en mm de papel, **Imprimir el marcador en las láminas**, y los botones que
  devuelven el marcador a la línea y el texto al símbolo.

**Cómo se recorta la vista:** llega solo hasta los **extremos de la línea**. Si falta parte del edificio, alargue la
línea. Si la línea atraviesa el edificio, aparece **cortado**, como en un corte.

**Borrar:** seleccione y pulse **Del** (o **Del** en el nombre, en el Navegador). **Ctrl+Z** lo devuelve. La línea y la
región son solo de pantalla: no salen en la lámina. El marcador sale si **Imprimir el marcador en las láminas** está
activado: viene activado en los alzados nuevos y desactivado en los cuatro de fábrica, para que las láminas que ya tiene
no cambien. El marcador, la línea y la región siguen la capa de los cortes.

### Documentar el corte y la fachada

![La fachada: las aberturas, los niveles y el dibujo 2D que usted agregue.](manual/fachada.jpg?v=de760275)

La pestaña de un **corte** o de una **fachada** abre la vista **en el mismo lienzo de la planta** — ya
no es un dibujo bloqueado. El dibujo generado del modelo (muros cortados con trama, lo que se ve, las
marcas de nivel) es el **fondo**: se rehace solo cuando usted cambia la planta. Encima de él usted
documenta, y lo que dibuja queda guardado **en esa vista**.

**Qué vale aquí:** **Cota**, **Texto**, **Trama** y el **Dibujo 2D** (línea, polilínea, rectángulo,
círculo, elipse, arco), con **osnap** en los extremos, medios y líneas del dibujo generado, **líneas
guía**, **zoom y desplazamiento**, **grips**, **Mover/Copiar/Rotar/Espejar**, **Supr** y **Ctrl+Z**.
Elegir una herramienta de proyecto (Muro, Abertura, Losa…) vuelve a la planta, porque es allí donde se
dibuja el modelo.

**La cota que acompaña al proyecto:** al acotar, el cursor se pega a las **alturas del modelo** — piso y
techo de cada piso, **antepecho** y **dintel** de cada abertura, base y tope de muro, losa y cumbrera (la
marca del osnap es un trazo con cruz). La cota sujeta a esas alturas **se rehace con el proyecto**:
cambió la altura libre de 2,80 a 3,00 en la planta, la cota del corte pasa a medir 3,00 sola. **Lo mismo
vale para las aberturas**: la cota sujeta al antepecho o al dintel de una ventana acompaña **esa**
ventana — cambie su altura, antepecho o ancho en la planta, o cambie el tipo, y la cota del corte ya
sale con el valor nuevo, sin acotar de nuevo. Dos ventanas iguales en muros diferentes no se confunden:
vale la que está **debajo del punto que usted marcó** en el corte. Un punto marcado libremente queda
donde se puso.

**Dónde aparece esto:** en la pantalla, en el **viewport del plano** (junto con las marcas de nivel) y
en el **PDF** — es el mismo dibujo.

**La escala** de la vista es la **escala de los cortes** del proyecto (el selector **Escala** de la barra de abajo, con el corte abierto; antes en el panel
derecho): define el tamaño de los textos, las cotas y las tramas en el papel, y las plumas se afinan
solas de 1:25 a 1:200.

Cada corte y cada fachada guarda su documentación; se guarda con el proyecto y no se mezcla con la planta.

### Líneas de nivel en el corte y la fachada

Cada piso puede marcar su nivel en el corte y en la fachada, como en Archicad: un **trazo fino
discontinuo** atravesando el dibujo y, a la derecha, la **cota** (`±0,00`, `+2,80`, `-0,15`) con el
**nombre del piso** debajo.

Para activarlo o desactivarlo: abra **Pisos**, arriba, y use la columna **Corte** — una marca por piso,
igual que en las Opciones de Plantas de Archicad. Desmarcado, ese nivel desaparece de los cortes y de
las fachadas; el dibujo no cambia en nada más.

El nombre que aparece es el de la columna **Nombre** de la misma ventana, en mayúsculas — renómbrelo
allí (por ejemplo "PLANTA BAJA", "CUBIERTA") y el corte acompaña.

**El desvío del nombre** (08/12/2026, como el codo de Revit y el escalonamiento de la cabeza de la Retícula): cuando dos pisos
quedan muy cerca (la Fundación a 30 cm de la Planta baja), los nombres se superponen. Para apartarlos:

**Llevar los nombres hacia el lado** (desde el 10/12/2026): el mismo punto caliente, arrastrado a la **derecha** o a la izquierda, lleva los nombres de **todos** los niveles de esa vista juntos (alineados), y la línea discontinua va hasta ellos; arrastrado hacia arriba o abajo, sigue siendo el desvío de ese nombre. Ctrl+Z deshace. **Toda línea de nivel activada aparece**, también arriba o abajo del dibujo (antes, sin la Retícula, el nivel por encima del tejado quedaba fuera).

1. Abra el corte o la fachada con la **Flecha**.
2. Lleve el ratón cerca de la línea de nivel: aparece el **punto caliente** azul en su extremo, del lado del nombre.
3. **Arrastre** el punto hacia arriba o hacia abajo (o haga clic, lleve el ratón y haga clic otra vez). El nombre va con él y la
   línea hace el desvío: un tramo a 45° y el recto hasta el nombre. **Esc** cancela.
4. Para deshacer, traiga el punto cerca de la línea (el desvío desaparece) o use **Ctrl+Z**.

El desvío es de cada corte y de cada fachada y sale igual en la lámina, en el PDF, en el SVG y en el DXF.

### Seleccionar en el corte y en la fachada

En el corte y en la fachada, el dibujo generado **también se puede clicar**. Pulse **Esc** y haga clic
en un muro seccionado, una losa, una cubierta, un pilar, una viga o una **puerta o ventana**: queda
**azul** y el panel derecho abre sus propiedades, las mismas de la planta.

- **Es el mismo elemento de la planta**, no una copia: cambiar allí el espesor del muro, el ancho, el
  alto o el antepecho de la ventana lo cambia en el proyecto entero, en un solo paso del **Ctrl+Z**.
- **Tab** pasa a lo que está **detrás** — el orden es del más cercano al observador al más lejano, y lo
  que se cortó viene primero.
- Se puede seleccionar incluso lo que es de **otro piso** y aparece en ese corte (el programa avisa de
  qué piso es) y editarlo desde allí, sin cambiar de piso.
- **Supr** borra el elemento **del proyecto** — es del piso, no del dibujo de la vista. El programa
  avisa, y el Ctrl+Z lo devuelve.
- Una capa apagada o bloqueada no se puede seleccionar, como en la planta.
- Lo que aún **no** se hace en la vista: **mover** y tirar de **grips**. Eso sigue siendo trabajo de planta.

### Detalles (la región ampliada que acompaña el proyecto)

![La pestaña del detalle D-01 en 1:20: el fondo es el dibujo del proyecto dentro de la región (punteada), y el panel con la escala y el origen.](manual/detalhe.jpg?v=eafb64b6)

El **detalle** es un pedazo de una **planta**, **corte** o **fachada** ampliado a una escala propia (1:10,
1:5...) para acotar y documentar — como la herramienta Detalle de Archicad.

1. En la planta, el corte o la fachada, tecla [[⇧W]] (botón **Detalle**, en Documentación). En el panel, el
   **nombre** (*D-01*, *D-02*... sale solo) y la **escala**.
2. Haga clic en las **dos esquinas** de la región y después donde va el **marcador** (el círculo con el nombre,
   unido a la región).
3. El detalle tiene su propia **pestaña** (con ◎). Ábralo por la pestaña — o con **doble clic** en el marcador.
4. En la pestaña, el fondo es el dibujo del proyecto dentro de la región, a la escala del detalle. **Acote,
   escriba, ponga tramas y dibujo 2D** encima: es la documentación del detalle, a su escala (la barra de abajo
   muestra *Escala del detalle*).
5. Para el plano: en el **Mapa de vistas**, el detalle aparece como cualquier vista.

> [!IMPORTANTE]
> El detalle **se actualiza solo**: el fondo es el dibujo del modelo, en vivo. Cambió el muro, la losa, la
> abertura dentro de la región — el detalle muestra lo nuevo, en la pantalla, en el plano y en el PDF.

En el panel del detalle: **Ir al origen**, **Encuadrar**, el **título** y la **escala**. De la planta entran solo los elementos de construcción
(muros, aberturas, losas, escaleras...); las cotas y los textos de la planta quedan fuera — la documentación del
detalle se hace en él.

**El marcador en el origen — cambiar la región, mover el círculo, borrar:**

1. En la planta, el corte o la fachada de origen, con **ningún comando** ([[Esc]]), haga clic en el **borde** de la región o en el **círculo** del detalle. Queda azul, con los **grips**.
2. Arrastre el grip de una **esquina** o del **medio de un lado**: la región crece o se achica (el lado opuesto queda) y el fondo del detalle cambia junto.
3. Arrastre el grip del **círculo**: el marcador va a otro lugar (la línea hasta la región se rehace). En la paletita del grip, **Mover el elemento entero** lleva la región y el círculo juntos.
4. En el panel, **Círculo (radio)** y **Texto** achican o agrandan el marcador (en mm de papel: 3 a 10 mm el círculo, 1,8 a 5 mm el texto). El próximo detalle nace del mismo tamaño.
5. [[Delete]] borra el detalle: el marcador, la pestaña, su documentación y su vista en los planos. [[Ctrl+Z]] deshace.

El doble clic en el círculo (o **Abrir el detalle** en el panel) abre su pestaña.

**Acotar y rotular dentro del detalle:** el **osnap** toma los extremos, los puntos medios y las líneas del dibujo de fondo (el corte, la fachada o la planta de origen), y la cota se puede prender a las **alturas del modelo** (piso, techo, antepecho, dintel...), como en el corte. El **Rótulo** ([[⇧N]]) hace clic en el elemento del fondo — el muro, la losa, la abertura — y muestra su **ID del elemento**.

> [!CONSEJO]
> La cota prendida a una altura **acompaña el proyecto**: cambie la altura del muro, del pretil, de la losa o del piso a techo y la cota del detalle (y del corte) va junto. El muro bajo un lado con **pretil** sube hasta él — la cota en el tope de ese muro sigue el mayor de los dos. Haga clic **en el elemento cortado** (el osnap en su extremo): a alturas iguales, la cota se prende al muro cortado allí, no al del fondo. Las cotas **antiguas** (de antes del 30/10) que quedaron sueltas en el tope de un muro bajo pretil se prenden a él solas al abrir el proyecto.

**En el plano**, la escala de cada vista va de **1:1 a 1:500** (el detalle en 1:5 o 1:10, la implantación en 1:500). Eligiendo un detalle en el **Mapa de vistas**, su escala ya viene marcada.

### Marquesina y F5: solo un área en 3D (como en Archicad)

1. Haga clic en **Marquesina** (<kbd>⇧X</kbd>), arriba en la caja de herramientas.
2. En **Plantas**, elija **Todas las Plantas** (el contorno **grueso**: toma el área en todos los pisos) o **Planta Única** (el contorno fino: solo el piso activo).
3. En **Geometría**, elija **Rectángulo** (dos clics) o **Rectángulo girado** (tres clics: la base inclinada y el ancho).
4. Haga clic en las esquinas sobre la planta.
5. Pulse <kbd>F5</kbd>: el 3D se abre mostrando **solo el área**, recortada en el contorno. La pestaña pasa a decir *3D / Marquesina, Todas las Plantas*.
6. Para volver: **Mostrar Todo en 3D**, en el aviso sobre el 3D, o en **Visualización ▸ Elementos Vista 3D**.

Con la Marquesina colocada, <kbd>Ctrl</kbd>+<kbd>A</kbd> selecciona todo lo que tenga alguna parte dentro. <kbd>Esc</kbd> quita la selección y, después, la Marquesina; dibujar otra reemplaza la anterior; cambiar de herramienta no la quita.

Con **elementos seleccionados**, <kbd>F5</kbd> muestra **solo ellos**, aun con la Marquesina en pantalla: manda la selección, como en Archicad.

> [!NOTA]
> En el navegador, <kbd>F5</kbd> recargaba la página. En ARKITETUS es este comando; para recargar, use <kbd>Ctrl</kbd>+<kbd>R</kbd>.

### Selección Rápida (como en Archicad)

Desactivada, solo el clic en el **contorno** selecciona: el medio del muro, del pilar y de la viga no toma nada. Ayuda cuando hay un elemento sobre otro.

Decide si el clic de la herramienta **Flecha** toma el elemento por cualquier parte o solo por el contorno. Viene **activada**.

**Activar y desactivar:** con la **Flecha** activa (<kbd>Esc</kbd>), haga clic en el botón del **imán** en la Infobox, justo después del nombre de la herramienta. Encendido es activado. El mismo comando está en **Edición ▸ Selección Rápida**. El programa guarda su elección.

- **Activada:** haga clic en cualquier parte del elemento: en medio de la losa, de la zona, de la trama, del pilar o del texto. Con el ratón quieto, el cursor muestra un **imán**.
- **Desactivada:** haga clic en el **contorno** o en la línea de referencia (el cursor muestra una **marca verde**). En el texto, haga clic en una **esquina**. Hacer clic en la superficie no selecciona: empieza la ventana de selección. Es la forma de tomar un muro que está sobre una losa o una zona sin tomar la losa o la zona. Con doble clic, el texto solo se abre para editar por la esquina.

El clic justo al lado del borde, a pocos píxeles, también toma el elemento, en los dos estados: no hace falta acertar la línea ni hacer clic dentro de él.

**Invertir solo por un clic:**

1. Con la Flecha activa, mantenga <kbd>Espacio</kbd>. El botón del imán muestra el estado invertido, y la barra superior lo confirma.
2. Haga clic en el elemento (<kbd>Shift</kbd> suma a la selección).
3. Suelte <kbd>Espacio</kbd>. Vuelve el estado de antes.

Con otra herramienta, <kbd>Shift</kbd> + <kbd>Espacio</kbd> + clic vuelve a la Flecha y selecciona.

Vale en la planta, el corte, el alzado, la lámina y en 3D, donde el contorno es la **arista** del elemento. En la lámina, la vista insertada se toma por cualquier parte del marco; la regla vale para lo dibujado en la lámina. <kbd>Tab</kbd>, sobre varios elementos, recorre solo los que el clic tomaría.

> [!NOTA]
> Como en ARKITETUS **Espacio + arrastrar** mueve la vista, sigue moviéndola: solo el clic quieto invierte la Selección Rápida. Espacio en Zona, Losa y Tejado sigue siendo la varita mágica.

### Cortes 3D (como en Archicad)

**Superficie cortada:** por donde pasa el Plano de Corte, la superficie sale **negra**. En la vista 3D, en **Visualización de la Superficie en Corte**: **Personal** usa el color que elija; **Usar Atributos del Elemento** pinta cada elemento en el color de su material.

Los **Planos de Corte** recortan el modelo en la vista 3D, para ver el interior. Se guardan en el proyecto y en las vistas guardadas; no cambian el modelo ni los cortes de la documentación. Valen hasta **9 planos** a la vez.

**Crear:**

1. Active **Cortes 3D** en la barra superior (o en **Visualización ▸ Elementos Vista 3D**). Aparecen las **pestañas** naranjas en los 4 lados de la ventana, en 3D y en la planta.
2. **Arrastre una pestaña hacia adentro**: el plano entra por ese lado y el modelo se recorta en vivo, con la superficie cortada tapada. El plano se detiene antes de ocultar todo el modelo.
3. Haga clic en **Finalizar** (o **Cancelar**, o <kbd>Esc</kbd>). Durante el arrastre las pestañas se vuelven **papeleras**: soltar sobre ellas desiste.

**Mover (desplazar) un plano ya creado.** El botón **Cortes 3D** debe estar activado.

1. En **3D**, pase el ratón por el **borde** del plano: se pone **azul**, el cursor cambia y la barra superior lo confirma. En la **planta**, sin ningún comando activo (<kbd>Esc</kbd>), pase por la **línea** discontinua del plano.
2. **Arrástrelo** hasta el lugar. También vale como en Archicad: **haga clic** en el borde, mueva el ratón y **haga clic** de nuevo.
3. En 3D, haga clic en **Finalizar**. En la planta, el plano queda donde lo colocó.

**Borrar un plano.** Elija uno de estos caminos:

- Tome el plano por el borde: las pestañas se convierten en **papeleras** rojas. Llévelo a una de ellas y suelte.
- **Botón derecho** en el borde (o en la línea) ▸ **Borrar Plano de Corte**.
- Para quitar todos: **Visualización ▸ Elementos de Vista 3D ▸ Borrar Todos los Planos de Corte**, o botón derecho en una pestaña.

**Girar e invertir:** el **botón derecho** en el borde ofrece también **Girar Plano de Corte**, **Invertir la Dirección del Plano de Corte**, **Mostrar Planos de Corte** y **Crear Plano de Corte Personalizado**.

> [!NOTA]
> Los planos de las pestañas superior e inferior son horizontales y no tienen línea en la planta: edítelos en 3D. Desactivar el botón **Cortes 3D** muestra el modelo entero sin borrar los planos.

**Plano Personalizado:** tres puntos sobre el modelo, en 3D; en la planta, dos puntos de la línea y un tercero para el lado que queda visible.

**A partir de un corte:** en el panel del corte seleccionado, **Crear un Plano de Corte Aquí** pone un plano en la misma línea. Los dos quedan independientes.


**El plano terminado es transparente** (desde el 19/11/2026): después de **Finalizar**, el plano ya no tiene el paño, solo el borde
naranja, para no tapar lo que queda debajo del corte. Para alejarlo, moverlo o llevarlo a la papelera, pase el mouse por el **borde**: se
enciende en azul. Mientras el plano está en edición (antes de Finalizar), el paño sigue, para ver dónde corta.

### Vista 3D (orbitar, perspectivas y la imagen para el fotorrealismo)

![La vista 3D realista, con el cielo y las texturas de los acabados.](manual/vista-3d.jpg?v=afdc7827)

![La perspectiva guardada de la sala y la cocina, con el mobiliario.](manual/3d-sala.jpg?v=333db821)

![El patio, con las aberturas y el césped.](manual/3d-patio.jpg?v=50ba746f)

![El garaje, con la puerta plegable de vidrio abierta a la sala.](manual/3d-garagem.jpg?v=dcd97960)

![La combinación de capas ESTRUTURA: los muros en Alambre, con los pilares, las vigas y las losas a la vista.](manual/3d-estrutura.jpg?v=239d4c09)

La pestaña **3D**, justo después de la *Planta*, muestra el proyecto entero en tres dimensiones — los
mismos muros, losas, cubiertas, pilares, vigas, puertas y ventanas del corte, con los **acabados** en las
caras (la cerámica hasta 1,50 m, la pintura encima, la textura de fuera), la **teja** de la cubierta, el
**vidrio** transparente y la **sombra del sol**. Cambió algo en la planta, el 3D ya viene correcto.

**Elementos con huecos y aberturas**: el muro con hueco (redondo, rectangular, cortando el borde; **recto o curvo**), el muro
con puerta o ventana, la losa y la cubierta con huecos salen con la **cara lisa** desde cualquier ángulo —
de frente o bien de lado, seleccionados (el azul) o no. Por dentro, el programa arma el elemento en pedazos
alrededor del hueco, pero quita de la malla las caras escondidas entre un pedazo y otro y "cose" la cara de
adelante (sin rendijas); solo aparecen las caras de verdad: el frente, el fondo y el contorno del hueco.

**Medir en el 3D**: en el panel, **Medir distancia** y dos **clics** en el modelo — la regla naranja
aparece encima del 3D y el panel muestra la distancia, el ΔX, el ΔY y el ΔZ. Con **Atraer a las esquinas
(osnap)**, el punto va a la esquina más cercana de la cara clicada; desactivado, queda donde hizo clic.
Arrastrar sigue orbitando. **Esc** (o el botón de nuevo) termina.

**Con el ratón:**

| Gesto | Hace |
|---|---|
| arrastrar | **orbita** alrededor del centro |
| botón derecho, botón central o **Shift**+arrastrar | **mueve** la vista (desplazamiento) |
| rueda | **acerca** al punto que está bajo el cursor |
| doble clic en un muro, en el tejado... | pone el **centro de la órbita** allí |
| **F** | encuadra el proyecto entero |
| **clic** (sin arrastrar) en un elemento | lo **selecciona**: queda en azul y el panel muestra sus propiedades |
| **Shift**+clic | suma el elemento a la selección (o lo quita) |
| clic en el cielo o **Esc** | limpia la selección y el panel vuelve a las opciones de la vista |

**Editar por el 3D.** Haga clic en un muro, puerta, ventana, losa, tejado, pilar o viga. El panel
derecho pasa a ser el del elemento, el mismo de la planta: la altura del muro, el ancho y el antepecho de
la ventana, la pendiente y los lados del tejado, los acabados, la capa, el ID... El 3D se rehace al
momento. Vale también para los elementos de **otro piso** (el tejado del piso de arriba, por ejemplo),
sin cambiar de piso. **Supr** borra lo seleccionado y **Ctrl+Z** deshace, como en la planta. El azul de
la selección no sale en la imagen guardada ni en Renderizar con IA. Al entrar en la pestaña 3D con algo
seleccionado en la planta, el panel sigue siendo el de la vista: solo cambia cuando hace clic en un
elemento en el 3D.

**El panel derecho:**

- **Estilo** — *Realista* (texturas y sombra), *Colores* (liso) o *Maqueta blanca* (todo blanco, con las
  aristas, como una maqueta de papel).
- **Sombras del sol**, **Líneas de las aristas**, **Terreno** (el césped) y **Mostrar hasta** un piso
  (los de arriba desaparecen — se puede ver la planta baja por dentro). Las **aristas** salen negras y firmes, como en Archicad (desde el 17/11/2026).
- **Nivel del terreno (m)** — la altura del césped respecto al piso de la planta baja (0,00). **Vacío =
  automático**: justo debajo del piso y de la losa de piso más baja de la planta baja — aparece la
  acera rebajada. Escriba un valor (−0,30 baja el césped; +0,20 lo sube, como un relleno) o use
  **▼ 10 cm** / **▲ 10 cm**. Borrando el campo, vuelve al automático.
- **Sol** — la **dirección** (norte, noreste, este...) y la **altura** sobre el horizonte, arrastrando.
- **Cámara** — el **lente** (24 mm es el gran angular de arquitectura; 35 a 50 mm, la vista natural), la
  **altura del ojo** y **Verticales rectas**: la perspectiva de 2 puntos de la fotografía de
  arquitectura, con las aristas de los muros de pie. **Mirada del peatón** pone el ojo a 1,60 m del
  piso, mirando en horizontal.

**Exportar el modelo 3D:** en **Archivo ▸ Exportar ▸ El modelo 3D en OBJ / STL / GLB**: **OBJ** (con el MTL de los colores, en un
.zip; en metros, Y arriba — Blender, SketchUp, renderizadores), **STL** (binario, en milímetros — impresión 3D) y **GLB**
(glTF, en metros, con los colores y las texturas — Sketchfab, visores web). Va la casa con el mobiliario, como está en la
vista (el *Mostrar hasta* vale; el terreno no va). (Los botones que estaban en el panel del 3D salieron el 11/11: el menú hace lo mismo.)

**El Esc en el 3D** quita la selección y termina lo que esté en curso (medir, mover, pintar, la Mano), pero **no vuelve a la
planta**: para eso, la pestaña **Planta**.

**Caminar — entrar en la casa para poner las cámaras:**

1. En el panel del 3D, haga clic en **Caminar (entrar en la casa)**.
2. Haga **doble clic en el piso** del ambiente (o en la encimera de un mueble): el observador va hasta allí, a **1,60 m**
   del piso de ese nivel, mirando en la misma dirección. Si el tejado tapa, elija el nivel en **Mostrar hasta**.
3. **Arrastre** para **mirar alrededor** (el ojo queda quieto). La **rueda** y **W/S** (o ↑/↓) caminan; **A/D** van
   de lado; **← →** giran; **RePág/AvPág** suben y bajan. Con **Shift**, pasos mayores.
4. Encontró el ángulo: **Guardar esta perspectiva**. **Esc** (o el botón de nuevo) sale de Caminar.

**Perspectivas.** **Guardar esta perspectiva** guarda la cámara actual en el proyecto, con nombre. En la
lista: **Ir** vuelve a ella, **Grabar** la cambia por la cámara actual, **✕** la borra; el nombre se
escribe allí. También se puede posicionar la cámara **en la planta**, como en Archicad: herramienta
**Perspectiva** (⇧K, en *Documentación*), un clic donde está el observador y otro hacia donde mira — la
cámara nace a 1,60 m del piso, con las verticales rectas, y la vista 3D se abre en ella. Las cámaras
aparecen en la planta en morado (solo en pantalla, no salen en el plano).

**La perspectiva en el Mapa de Vistas** (como las plantas y los cortes, con las Definiciones de Vista):
1. En la lista de perspectivas, haga clic en el **ojo azul** de su línea. (Para las nuevas: marque **también
   en el Mapa de Vistas** debajo de **＋ Guardar esta perspectiva**; la casilla queda recordada en este
   ordenador. En el Navegador, el botón derecho en la perspectiva ▸ **Guardar Vista Actual…** hace lo mismo.)
2. Se abre la ventana **Guardar Vista**: el **Nombre** viene Por Mapa de Proyecto (el de la perspectiva), la
   **Combinación de Capas**, la **Sobrescritura Gráfica** y, en **Solo 3D**, el **Estilo 3D** (Realista,
   Estándar, Maqueta blanca, Alambre; como en Archicad, el estilo se guarda con la vista).
3. **Crear**: la vista entra en el **Mapa de Vistas**, con el icono azul de la cámara. El **doble clic** en
   ella abre el 3D con su cámara, capas, sobrescritura, Cortes 3D y estilo.

La vista queda **vinculada** a la perspectiva: renombrada la perspectiva, el nombre de la vista la sigue; el
**Grabar** de la perspectiva lleva la nueva cámara también a la vista. Borrada la perspectiva, la vista sigue,
con la cámara y el último nombre.

**La vista 3D en la lámina** (la vista guardada en el Mapa de Vistas):
1. Abra la lámina (Libro de Layouts) y, en el **Mapa de Vistas**, **arrastre** la vista 3D a la hoja — o
   selecciónela y haga clic en **Poner en la lámina**, o elija *Vista 3D — nombre* en el selector **Vista** del
   panel e **Insertar en la hoja**.
2. Entra con **180 × 101,3 mm** (16:9), con la imagen de su cámara, en sus **capas**, **Cortes 3D** y **Estilo
   3D**, y el título con el nombre (sin escala: la perspectiva no tiene escala).
3. Seleccionada, los **cuadraditos azules** del marco cambian el tamaño (la imagen se rehace en la nueva
   proporción); o escriba el **Ancho** y la **Altura del marco** en el panel. La combinación de capas se cambia
   en la lista de la hoja.
4. Si cambia el proyecto, la cámara (el **Grabar** de la perspectiva) o el estilo, la imagen se rehace sola, **en
   segundo plano** (la lámina abre enseguida con la imagen de antes; la 1.ª vez, con *Calculando…*, y la nueva entra sola).
   En la pantalla sale a 150 dpi; en el **PDF** y en el **SVG** (como imagen), a 300 dpi; en el **DXF/DWG** solo el marco.

**La imagen.** Elija la **resolución** (Full HD, 2K, 4K, A4 a 300 dpi, o el tamaño de la pantalla) y
**Guardar imagen (PNG)**: sale el encuadre de la pantalla, en alta resolución, listo para llevar a una
herramienta de renderizado fotorrealista.

### Render con IA: su cuenta de fal.ai

**Renderizar con IA** y la **Planta humanizada con IA** usan **fal.ai**, un servicio **de pago, de otra empresa**. Cada usuario tiene su
**propia** cuenta, su propia clave y sus propios créditos. Funciona igual en el programa instalado (Windows, Mac y Linux) y en el navegador.

> **De quién es la responsabilidad:** la cuenta, la clave, los créditos y los gastos en fal.ai son **suyos**. ARKITETUS no vende, no cobra, no
> administra ni devuelve créditos; las dudas de cobro se resuelven con fal.ai. Todo el resto de ARKITETUS funciona sin esa cuenta.

**1. Crear la cuenta**

1. Abra https://fal.ai/login. El sitio está en inglés; el navegador puede traducir la página.
2. Entre con su cuenta de **Google** o de **GitHub**.
3. Use siempre la misma forma de entrar. Listo: se abre el panel (**Dashboard**).

**2. Comprar créditos**

1. Abra https://fal.ai/dashboard/billing.
2. Agregue créditos (**Add credits** o **Top up**). El pago es en **dólares**: la página muestra los valores y las formas de pago aceptadas.
3. Empiece con poco. Con US$ 10 salen cerca de 66 imágenes en 2K. Los créditos comprados **valen 365 días**.
4. Si la página ofrece recarga automática, déjela **desactivada**: así nunca gasta más de lo que compró.

**3. Crear la clave**

1. Abra https://fal.ai/dashboard/keys y haga clic en **Create Key** (o **Add key**).
2. Póngale un nombre, por ejemplo **ARKITETUS**, y elija el permiso **API** (es suficiente).
3. **Copie la clave en el momento**: aparece **una sola vez**. Si la pierde, cree otra y borre la anterior.

**4. Poner la clave en ARKITETUS**

1. En el 3D, haga clic en **Renderizar con IA…** (o **Visualización ▸ Planta humanizada con IA…**).
2. Haga clic en el engranaje, **Configurar servicio…**.
3. Péguela en **Su clave del servicio** y haga clic en **Guardar**. Aparece **fal.ai** con el punto verde.
4. En el navegador, deje marcado **Recordar la clave en este navegador** solo en su computadora. Desmarcado, desaparece al cerrar la pestaña.

**5. Generar y seguir los gastos**

1. Antes de generar, la ventana muestra el costo previsto, debajo del botón **Generar**.
2. El gasto real y el saldo están en el panel de fal.ai (**Usage & Billing**).

| Qué | Precio aproximado en fal.ai (diciembre de 2026) |
|---|---|
| 1 imagen en 1K o 2K (Nano Banana Pro) | US$ 0,15 |
| 1 imagen en 4K (Nano Banana Pro) | US$ 0,30 |
| 1 video de 5 segundos (Kling) | US$ 0,56 |

Los precios son de fal.ai y pueden cambiar: revíselos en su sitio.

**Cuide la clave:** quien tiene su clave gasta sus créditos. No la envíe por correo o mensaje, ni la deje en una computadora que no es suya. Si
desconfía, bórrela en https://fal.ai/dashboard/keys y cree otra. Para quitarla del programa: **Configurar servicio… ▸
Borrar la clave**.

**Si aparece un error:**

| Mensaje | Qué hacer |
|---|---|
| **fal.ai rechazó la clave** | la clave se copió incompleta, se borró o venció: péguela de nuevo o cree otra |
| **Sin crédito en su cuenta de fal.ai** | compre créditos en fal.ai/dashboard/billing |
| **fal.ai no permitió que esta clave use el modelo** | cree una clave con el permiso **API**, sin limitar los modelos |
| **Sin conexión con fal.ai** | revise la internet y si la red de la empresa no bloquea fal.ai |

### Renderizar con IA

Una imagen realista de la vista 3D, hecha por IA, sujeta a la geometría del proyecto: la cámara y todo lo modelado quedan como están; la IA
cambia solo los materiales, la luz y el entorno vacío. (El antiguo botón Guardar paquete para IA salió el 11/11: Renderizar con IA hace el
camino entero.)

1. En el **3D**, ajuste la cámara: la imagen sale de ese encuadre. Sale en una de las proporciones de la IA (16:9, 3:2, 4:3, 5:4, 1:1, 21:9
   y las verticales), la más cercana a la ventana del 3D, y la vista va a la IA ya en esa proporción: con otra, la IA cambiaba el encuadre
   para que entrara. Si la ventana del 3D es más ancha que la proporción, la lente se abre un poco, y todo lo que la pantalla muestra de un
   lado al otro sigue en la imagen (sobra un poco de cielo y de suelo, que la IA completa).
2. Haga clic en **Renderizar con IA…** (en el panel de la vista 3D o en **Visualización ▸ Renderizar con IA…**).
3. Elija el **Estilo** (la hora del día): Día soleado, Atardecer, **Atardecer (hora azul)** (justo después de la puesta del sol: el de las
   fotos de arquitectura con las luces encendidas), Noche, Nublado o Interior.
   - **Luces encendidas**: haga clic en los lugares que deben tener luz: **Garaje**, **Losas y aleros**, **Entrada** (puerta y portón
     peatonal), **Apliques en la fachada**, **Jardín** e **Interior encendido** (las ventanas). La IA pone una luminaria en cada lugar
     elegido. Con Día soleado las luminarias casi no se ven (el aviso lo dice): para verlas, use Atardecer, Atardecer (hora azul) o Noche.
4. Revise la **Descripción del proyecto** (el programa la escribe: pisos, cubierta, materiales de la fachada, portón, ventanas, césped).
   Se puede editar; **Volver a la descripción automática** la deshace.
5. En **Qué más quiere en la imagen**, escriba lo que quiera, en su idioma (ej.: un lapacho amarillo a la izquierda, un auto en el garaje).
   El programa arma solo el pedido en inglés para la IA (la arquitectura como fue proyectada, los materiales como los reales, la hora del
   día, las luces, la fotografía) y envía su texto junto, entre comillas.
6. **Agregar el entorno**: vegetación, cielo, vereda y calle.
7. Ya no hay Fidelidad (salió el 12/11/2026): la **cámara**, el encuadre y **todo lo modelado** (muros, tapias, losas, cubiertas, pilares,
   vigas, portones, puertas, ventanas y vanos, escalones, vereda, cordón, calle y césped) quedan siempre como están. La IA cambia solo los
   **materiales** (como los reales, en los mismos colores y diseños: la piedra se vuelve piedra, el vidrio refleja), la **luz** de la hora
   elegida y el **entorno vacío** (el cielo y el suelo más allá de lo modelado se vuelven el barrio: casas, tapias, árboles y jardines, nunca
   delante de la obra). La calidad de foto es la misma en todos los estilos.
8. **Modelo**: **Nano Banana Pro** (el recomendado, el predeterminado) o **Nano Banana 2.1** (más nuevo y más barato). En la prueba real del
   13/11, con las mismas fachadas, el 2.1 cambió la cámara (dejó la foto más de frente) en 3 de 5 imágenes; el Pro la mantuvo. La nota bajo
   los botones lo dice; use el 2.1 para borradores y revise en **Comparar**. La elección vale también para **Retocar** y queda guardada en el navegador.
9. **Variaciones**: 1 a 4 imágenes de una vez (cada una se cobra; la ventana empieza con 1). **Calidad**: **1K** (borrador), **2K** (la
   predeterminada) o **4K**. Debajo de **Generar** aparece el costo del modelo elegido: en el Pro, cerca de US$ 0,15 por imagen en 1K y 2K,
   y US$ 0,30 en 4K; en el 2.1, cerca de US$ 0,05, 0,07 y 0,14.
10. La primera vez, marque el **aviso de privacidad**: la imagen de la vista sale del ordenador y va al servicio de IA.
11. **Generar**. Las imágenes entran en la **galería**, agrupadas por la perspectiva guardada donde estaba la cámara (o "Vista libre").
    Haga clic en una miniatura para verla grande; **Comparar** muestra la vista del 3D y la imagen lado a lado, con una división que se
    arrastra (clic o arrastre en el escenario); **Descargar (PNG)** o **Borrar**. La galería queda guardada en este navegador, por proyecto.
12. **El aviso de encuadre.** Cada imagen nueva se compara con la vista: el programa compara las aristas de las dos (el material puede
    cambiar; la línea del muro, de la losa y del vano, no). Si no coinciden, arriba del escenario aparece: **Esta imagen puede haber cambiado
    la cámara o la volumetría del proyecto**. Revísela en **Comparar** y, si cambió, haga clic en **Generar** de nuevo: la IA no siempre
    obedece, y cada intento se cobra.

**Referencia de calidad** (para que toda imagen salga con la calidad de la foto que más le gustó):
1. En la galería, haga clic en la imagen que más le gustó (la vegetación, el asfalto, la vereda, las casas vecinas y el cielo como en una
   foto de verdad) y, arriba del escenario, haga clic en **Usar como referencia**. O, en la tarjeta **Referencia de calidad**, haga clic en
   **Elegir una imagen de la computadora…** y elija la foto.
2. La foto aparece en la tarjeta. Desde entonces, **toda imagen nueva** (cualquier estilo, cualquier proyecto) va a la IA junto con ella,
   como modelo de la **calidad de foto**: la IA copia el realismo de la vegetación, la calle, la vereda, el barrio y el cielo, pero **no** su
   obra, su encuadre ni su hora (la obra y la cámara vienen de su proyecto; la hora, del Estilo elegido). El precio no cambia.
3. Queda guardada en este navegador, para todos los proyectos. **Quitar la referencia** (en la tarjeta) o hacer clic de nuevo en **Usar
   como referencia** la desactiva.

**Si aparece un error:** **ARKITETUS dejó de responder al Render** quiere decir que el programa se trabó: cierre y abra ARKITETUS de nuevo
(el proyecto y la galería siguen guardados). **La conexión se cortó en medio del
pedido**: intente de nuevo. El servidor anota cada error, con la hora, en el archivo `servidor.log` de la carpeta `.arkitetus` de su usuario
(en Windows, `C:\Users\<usted>\.arkitetus`).

**Vídeo** (un vídeo corto, de 5 a 15 segundos, a partir de una imagen de la galería):
1. Con la imagen en el escenario, haga clic en **Vídeo**. Se abre el panel debajo de la barra.
2. **Modelo**: **Kling O3 Pro** (el recomendado: el más fiel al proyecto, en 1080p, con movimiento suave) o **Seedance 2.0**
   (cinematográfico, con movimiento amplio, en 720p o 1080p; en la prueba del 13/11 inventó un pasillo al lado del garaje y cambió una
   ventana: revíselo antes de mostrar).
3. **Duración**: 5, 8, 10 o 15 segundos.
4. **Movimiento de cámara**: Órbita a la derecha o a la izquierda, Acercar, Alejar, Subir (grúa), Paseo lateral o Cámara fija (solo se
   mueven la luz y las hojas).
5. **Imagen final (opcional)**: otra imagen de la galería. La cámara va de la imagen del escenario hasta ella, y la IA tiene poco espacio
   para inventar: es la forma más fiel de mover la cámara. Genere antes la imagen de la otra posición, con el mismo estilo y la misma
   referencia de calidad. Con la Imagen final, el Movimiento queda desactivado.
6. En **Qué más quiere en el vídeo**, escriba lo que quiera (p. ej.: las luces encendiéndose).
7. Al lado de **Generar el vídeo** aparece el **costo previsto**: el precio por segundo × la duración. Kling O3 Pro: US$ 0,112 por segundo
   (5 s, cerca de US$ 0,56). Seedance 2.0: US$ 0,30 por segundo en 720p y US$ 0,68 en 1080p (5 s en 720p, cerca de US$ 1,52).
8. **Generar el vídeo**: tarda de 1 a 5 minutos. El vídeo entra en la galería (la miniatura con ▶), en el grupo de la imagen, y se
   reproduce en el escenario. **Descargar (MP4)** guarda el archivo; **Borrar** lo quita de la galería.

**Ampliar (UpScale)** (solo aumentar el tamaño de la imagen, sin cambiar nada en ella):
1. Con la imagen en el escenario, haga clic en **Ampliar (UpScale)**.
2. Elija **Ampliar 2×** (el doble del ancho y del alto) o **Ampliar a 4K** (2160 px en el lado menor). Cada botón muestra el tamaño nuevo
   en píxeles y el costo (menos de 2 centavos de dólar).
3. La imagen ampliada entra en la galería como **versión nueva** ("Ampliada 2×" en el título), y la anterior sigue allí; **Comparar**
   muestra las dos. **Descargar (JPG)** guarda la ampliada (en JPG, porque en PNG pasaría de 20 MB). La imagen que ya tiene 4K no se amplía a 4K.

**Retocar** (corregir partes de la imagen generada, del 3D o de la computadora): usted raya cada elemento con un color y dice qué hacer
con él; la IA encuentra el elemento entero bajo el trazo y cambia solo eso.
1. Con la imagen en el escenario, haga clic en **Retocar**.
2. Elija un **color** en la barra (verde, azul, rojo, amarillo, naranja, morado) y haga un **trazo con el Pincel** sobre el elemento: no
   hace falta contornearlo, basta pasar por encima del portón, la ventana, la losa.
3. En el campo del color (aparece con su nombre), escriba qué hacer: "pinte el portón de negro".
4. Para otro elemento, elija **otro color**, raye y escriba ("cierre la abertura con pared"). Cada color es un elemento y un pedido.
   - **Goma** borra el trazo (de cualquier color); **Tamaño** cambia el grosor; **Borrar la marca** borra todos los colores.
   - **Polígono** (clic en las esquinas y cierre en el primer punto o con doble clic; **Retroceso** quita el último punto, **Esc** desiste) y
     **Rectángulo** marcan el **área exacta**: la IA no busca el elemento, usa el área tal como está.
5. (Opcional) **Ver lo que entendió la IA**: la IA (SAM 2) muestra, en un color más claro, el elemento que reconoció bajo cada trazo. Si
   tomó de más o de menos, raye de nuevo (o use el Polígono).
6. (Opcional) El campo de abajo vale **para toda la imagen** ("día nublado"). **Sin ninguna marca**, solo él vale, para toda la imagen.
7. **Aplicar el retoque**. El programa envía la imagen con las áreas de color y una línea por color en una sola llamada al modelo de edición
   (Nano Banana Pro, en 2K) y aprovecha el resultado **solo dentro de cada elemento**: el resto de la imagen queda igual. Si un color no cambió, FLUX
   Fill rehace exactamente esa área.
8. El resultado entra en la galería como una **versión nueva**, en el mismo grupo, y **Comparar** se abre con el antes y el después. Se puede
   retocar de nuevo la versión nueva cuantas veces quiera. Cada paso se cobra en fal.ai: reconocer cada color cuesta poco; la edición, como una imagen.

**Cambiar el acabado por un material de referencia** (desde 04/12/2026: poner el ladrillo de una foto en lugar del jardín vertical, la piedra
en el muro, la madera en el portón):
1. Con la imagen en el escenario, haga clic en **Retocar**, elija un **color** y marque la superficie (el trazo con el Pincel, o el área exacta
   con el **Polígono**: en una pared en perspectiva, cuatro clics en las esquinas).
2. En la línea del color, haga clic en **Material…** y elija la **foto del material** (PNG, JPG o WEBP: la foto de una pared de ladrillo, de
   una piedra, de un deck). O arrastre la imagen a la línea. La miniatura y el nombre aparecen en la línea; la **✕** quita el material.
3. El texto del color pasa a ser **opcional**: escriba solo un detalle, si quiere ("colocado en horizontal", "juntas finas").
4. **Aplicar el retoque**. La foto del material va junto con la imagen marcada al modelo de edición (Nano Banana Pro), que aplica **solo el
   material** (las piezas, el color, la textura y las juntas) en la superficie marcada, siguiendo la perspectiva y la luz de la escena; los
   objetos de la foto del material (muebles, la TV, las lámparas) no vienen. Fuera del área marcada, nada cambia.
   - Se puede usar un material distinto en cada color (hasta seis) y mezclarlos con colores que solo tienen texto, en el mismo retoque.
   - En la galería, la versión nueva dice el material usado ("Verde: material ladrillo").
   - La foto del material se reduce a 1024 px antes de salir del ordenador; no se guarda en la galería ni en el proyecto.

**Una imagen de la computadora** (la captura de otro programa, una foto de la maqueta): en **Origen**, elija **Imagen de la computadora**,
haga clic en el área punteada y elija la imagen (PNG, JPG o WEBP), o arrastre el archivo sobre ella o sobre el escenario. En **Qué es la
imagen**, descríbala (opcional: casa moderna de dos pisos, portón de garaje...). El resto es igual: estilo, entorno, variaciones
y **Generar**. En la galería queda en el grupo **Imagen: nombre del archivo**, y **Comparar** muestra la imagen original como el antes. La
imagen se **recorta al centro** a la proporción de la IA más cercana (la de 1555 × 825 queda en 1467 × 825, en 16:9), y la tarjeta lo
avisa: con otra proporción, la IA cambiaba el encuadre.

**Planta humanizada** (la planta se convierte en la planta de presentación coloreada, vista desde arriba: pisos de verdad, mobiliario con
textura, jardín, piscina y la sombra de las paredes):
1. Abra **Visualización ▸ Planta humanizada con IA…** (o, en la ventana del Render, en **Qué generar**, haga clic en **Planta
   humanizada**). La ventana se abre sin salir de la planta.
2. En **Origen**, elija:
   - **Planta del proyecto**: la planta del piso que está en la pantalla, con el mobiliario, las zonas, los textos y las cotas. Para otro
     piso, cambie el piso en la barra de arriba. Los nombres de las zonas aparecen en **Ambientes** y van a la IA, para que elija el piso
     de cada uno (madera en el dormitorio, porcelanato en la sala, cerámica en el baño).
   - **Imagen de la computadora**: haga clic en el área punteada y elija la imagen de la planta (PNG, JPG o WEBP), o arrastre el archivo
     a ella o al escenario. Si la imagen es pequeña (menos de 1.400 px), la tarjeta avisa: la IA no lee bien los textos y las cotas; use
     la planta exportada en alta resolución.
3. Elija el **Estilo**: **Realista** (texturas de verdad y sombras suaves, como un folleto inmobiliario), **Acuarela** (pintado a mano,
   como un croquis de presentación) o **Colores suaves** (colores claros y lisos, casi sin sombra).
4. En **Qué más quiere en la planta**, escriba lo que quiera (ej.: personas en la sala, auto blanco en el garaje).
5. **Pintar el jardín, la piscina y la vereda**: las áreas abiertas del lote reciben césped, plantas y árboles vistos desde arriba, agua
   en la piscina y piso en la vereda.
6. **Mantener el trazo exacto** (activado): las líneas de la planta original (paredes, puertas con el arco, ventanas, textos y cotas) van
   **encima** de la pintura de la IA, y así la IA no puede cambiar una pared, un texto o una cota. De la planta del proyecto, el trazo va
   sin el mobiliario, sin los colores de las zonas y sin las tramas (eso lo pinta la IA); de la imagen, solo lo que es casi negro (la trama
   clara y los colores de la imagen no ensucian la pintura). Desactivado, queda solo la imagen de la IA.
7. **Modelo**, **Variaciones** y **Calidad** como en la foto (Nano Banana Pro, cerca de US$ 0,15 por imagen en 2K y US$ 0,30 en 4K).
8. **Generar**. La planta va **entera**: en vez de recortar los bordes, el programa agranda la hoja en blanco hasta la proporción de la IA
   más cercana (la planta de 509 × 878 va en una hoja 9:16). La imagen entra en la galería en el grupo **Planta humanizada: nombre del
   piso** (o del archivo), y **Comparar** muestra la planta original como el antes. **Retocar**, **Ampliar** y **Descargar** funcionan
   como en la foto.

**Pantalla completa (desde el 20/11/2026):** el botón **⛶** en la barra de la ventana (o el doble clic en la barra) hace que la ventana del
Render ocupe todo el navegador; de nuevo, vuelve. Fuera de la pantalla completa, la **esquina de abajo a la derecha** cambia el tamaño de
la ventana, y la imagen acompaña.

**Configurar servicio…** guarda **su clave** de fal.ai (el paso a paso está en *Render con IA: su cuenta de fal.ai*). En el programa instalado, queda
solo en la computadora; en el navegador, solo en ese navegador. No va al proyecto, y **nunca debe pegarse en chats ni correos**.

**Proveedores:** **De prueba** (solo en el programa instalado) no usa internet ni gasta crédito (devuelve la propia imagen de la vista), para conocer la ventana; **fal.ai**
genera de verdad y cobra en su cuenta de fal.ai; revise el gasto en fal.ai ▸ Usage. El render usa **Nano Banana Pro** (el modelo de imagen
de Google, Gemini 3 Pro Image): convierte la vista del 3D en foto manteniendo la arquitectura, y fue el que salió mejor en la prueba con un
proyecto real (11/11/2026), comparado con FLUX Kontext Pro (el de antes), FLUX.2 Pro y Seedream 4.5. Pone en las imágenes una marca de agua
invisible (SynthID), que no aparece en la imagen. **Ampliar** usa **SeedVR2**, que solo agranda la imagen. La vista va a la IA sin las
líneas negras de las aristas (la IA copiaba el trazo como si fuera parte de la obra).

**La cuenta, los créditos y la clave:** vea *Render con IA: su cuenta de fal.ai*. Son responsabilidad de cada usuario.

**El borde de la losa en el 3D.** La cara del espesor de la losa sigue, sola, el acabado del muro
exterior justo debajo — la pintura o la textura de la fachada continúa en ella, sin esa franja de
hormigón alrededor de la casa. Para otra cosa en un borde, vea *El borde (la cara del espesor)*, en
**Losas**.

**El color de los acabados en el 3D.** En la ventana **Acabados…**, el campo **Color en la vista 3D** da
el color de la pintura, de la cerámica o de la piedra; la textura viene del **tipo** del acabado
(pintura, textura, revestimiento, piso, piedra) y el tamaño de la pieza, de la escala de la trama
(3 = 30 cm).

> La vista 3D usa **WebGL2**, que tienen los Chrome, Edge, Firefox y Safari actuales. En un navegador sin
> él, el programa avisa y el resto sigue funcionando.

### Escalera: Tipo de Giro y helicoidal

**Peldaños en el descanso (Tipo de Giro).** En la escalera en L o en U, el descanso de la vuelta puede ser plano o repartido en peldaños.

1. Seleccione la escalera (haga clic en ella con la Flecha).
2. Haga clic de nuevo, ahora **en el descanso**. Se abre la paletita **Tipo de Giro**, con los dibujos:
   - en L: **Descanso plano** o **2 peldaños: en diagonal** (del rincón interior a la esquina exterior);
   - en U: **Descanso plano**, **2 peldaños: en el medio**, **3 peldaños: el medio y la esquina del 1.er tramo**, **3 peldaños: las dos esquinas**, **3 peldaños: el medio y la esquina del 2.º tramo**, **4 peldaños: las dos esquinas y el medio** o **3 peldaños: en escuadra**.
3. Haga clic en el dibujo que quiere. La escalera cambia al instante, y la paletita queda abierta para comparar.
4. En **Los peldaños de más salen**, elija **del 1.er tramo**, **del 2.º tramo** o **de los dos tramos**. El total de contrahuellas no cambia: los peldaños que gana el descanso salen del tramo elegido.
5. **Esc** cierra la paletita.

Lo mismo está en las Opciones de la escalera: **Tipo de Giro** y **Peldaños de más salen**.

**Escalera de tres tramos.** Tres tramos y dos vueltas: la escalera alrededor de un hueco, la en Z, la en zigzag o la que vuelve y todavía gira de lado.

1. Elija la herramienta **Escalera** (tecla **U**) y abra las **Definiciones…**.
2. En **Forma**, elija **Tres tramos**.
3. En **1.ª vuelta** y **2.ª vuelta**, elija el ángulo de cada una: **90° (en L)**, en la que el tramo siguiente sale hacia el lado, o **180° (en U)**, en la que vuelve al lado del anterior. En la de 180° aparece el **Hueco** entre los tramos.
4. En **Lado de la 1.ª vuelta** y **Lado de la 2.ª vuelta**, elija a la izquierda o a la derecha (de quien camina).
5. En el **Tipo de Giro** de cada vuelta, deje el descanso plano o repártalo en peldaños. Una vuelta puede ser plana y la otra no.
6. En **Huellas en el 1.er tramo** y **Huellas en el 2.º tramo**, escriba cuántos peldaños van en cada uno; el resto queda en el 3.º. Vacíos, los tramos quedan iguales. El total de contrahuellas sale del desnivel, como en las otras.
7. **OK**, haga clic en el medio del primer peldaño y después en el rumbo del primer tramo.
8. Para cambiar el giro de un descanso después: seleccione la escalera y haga clic **en ese descanso**; la paleta se abre con sus dibujos.

Todo lo que vale en la escalera en L y en U vale en ella: las cuatro estructuras, las barandillas de los dos lados, los tramos que curvan y desvían, el descanso en el medio del tramo y los puntos activos. Al tirar de la entrada o la salida de un descanso con **redistribuir**, los peldaños pasan solo entre sus dos tramos vecinos. Si un tramo pasa por encima de otro con menos de 2,10 m libres, las Definiciones avisan. La **Rampa** también tiene la forma Tres tramos.

**3 peldaños: en escuadra** (vuelta de 180°): un peldaño cuadrado en cada esquina y, en el medio, uno con el ancho del **Hueco**, con los cortes rectos en lugar del abanico. Con el hueco menor de 25 cm, pasa al ancho de la huella.

**Escalera helicoidal.** En **Forma**, elija **Helicoidal**. Los peldaños giran alrededor de un centro, todos iguales, con la huella de Blondel medida en la línea de huella (en el medio del ancho).

1. Con la herramienta **Escalera**, elija **Helicoidal** y haga clic en el origen y en la dirección del primer peldaño, como en las otras.
2. En las Opciones, elija la **Vuelta** (a la izquierda, antihorario; a la derecha, horario) y el **Radio interior**, el vacío del medio.
3. La nota muestra cuántos grados gira la escalera alrededor del centro y el diámetro exterior.

La baranda, el corte, el 3D, la planta y las cantidades acompañan el giro. La helicoidal solo tiene el punto activo del origen: curvar, desviar y estirar el tramo no se aplican.

> [!NOTA]
> Diferencias con Archicad: el Tipo de Giro tiene los dibujos de los peldaños en el descanso, no el "compensado" con cálculo propio; la helicoidal no tiene el poste central (el radio interior queda vacío).

**La estructura con peldaños en el descanso y en la helicoidal.** En la **Monolítica (losa inclinada)**, la losa pasa por debajo de los peldaños del descanso como pasa por los del tramo: sin rendija entre un peldaño y otro, y el fondo es una superficie lisa, sombreada sin las aristas de cada peldaño. En la **Con viga central (espina de pez)**, la viga es **una sola pieza**, continua y lisa: corre por la línea de huella, bajo el medio de los peldaños, por los tramos, por la vuelta del descanso (plano o con peldaños) y por la curva de la helicoidal, tocando el fondo de cada huella.

### Nicho: el agujero con profundidad

El agujero del muro, de la losa y de la cubierta puede atravesar (**Pasante**) o tener una profundidad (**Nicho**).

1. Elija el elemento como para agujerear: la losa o la cubierta, en la planta; el muro, en un corte o un alzado en que aparece de frente. El muro **cortado** por la línea del corte, o visto **de perfil**, no ofrece el agujero ni el nicho; tampoco la losa y la cubierta, en el corte y el alzado (se agujerean en la planta).
2. En el panel, en **Agujeros**, marque **Nicho** y escriba la **Profundidad**.
3. En la losa y en la cubierta, elija **A partir de**: **arriba** (un rebaje) o **abajo** (una moldura). En el muro, el nicho queda en la cara que muestra la vista.
4. Haga clic en **Agujerear…** y luego dentro del contorno 2D, como en el agujero de siempre.

En un muro de 30 cm, el nicho de 25 cm deja 5 cm atrás. Si la profundidad pasa del espesor, el agujero sale pasante, y el aviso lo dice. El nicho aparece en el 3D, en el corte y en el acabado de la cara; la cara de atrás queda entera.

**Editar después de hecho.** Seleccione el muro, la losa o la cubierta: en **Agujeros**, la lista muestra cada agujero en una línea, en el orden en que se hizo, con el número y la medida.

1. Pase el mouse sobre la línea: el agujero se enciende en naranja en el dibujo (en la planta, para la losa y la cubierta; en la vista abierta, para el muro).
2. En cada línea, cambie **Pasante** o **Nicho**, escriba la **Profundidad** y elija **desde arriba** o **desde abajo** (losa y cubierta) o la **cara izquierda** o **derecha** (muro, yendo de su inicio a su fin).
3. La **✕** de la línea quita solo ese agujero. Cada agujero cambia solo; los otros siguen como estaban.

La profundidad va de cero al espesor del elemento; para atravesar, use **Pasante**.

### Navegar en 3D (como en SketchUp e IngeTrazo)

La vista 3D gira alrededor del **punto bajo el cursor**, y ese punto queda quieto en la pantalla. Un pequeño círculo marca el pivote mientras gira.

| Gesto | Qué hace |
|---|---|
| **Botón central** (o izquierdo) y arrastrar | Orbita alrededor del punto bajo el cursor |
| **Shift** + arrastrar, o **botón derecho** | Desplaza: el punto agarrado sigue al cursor |
| **Rueda** | Acerca o aleja del punto bajo el cursor; llega a 3 cm de la pieza sin atravesarla |
| **Doble clic** | Pone el centro de la órbita en el punto del clic |
| **H** / **O** | Mano: el botón izquierdo pasa a desplazar; **O** vuelve a orbitar |
| **F** | Encuadra todo el modelo, con transición suave |

**Barra sobre la vista:** Iso, Superior, Frente, Derecha, Fondo e Izquierda llevan a la vista estándar, con transición. **Perspectiva / Paralela** alterna la proyección; en paralela, la pieza tiene el mismo tamaño cerca o lejos. Lo mismo está en **Visualización ▸ Vistas Estándar**, **Proyección Paralela** y **Estilos de la Vista 3D**. En el modelo, los ejes son rojo (x), verde (y) y azul (z), fuertes en el lado positivo; apáguelos en **Ejes**, en el panel. **Las opciones de la vista van en el proyecto:** el estilo (Realista, Estándar, Maqueta, Alambre), las sombras, las aristas, los ejes, el Terreno, el sol, el "hasta la planta", la resolución de la imagen y, en la planta, la elección **Vista automática / Planta baja / Cubierta** se graban en el archivo al guardar. Abierto en otro ordenador, el proyecto se ve igual. Cambiar una de ellas deja el proyecto con cambios por guardar (el • en el nombre). Un archivo antiguo, sin ellas, abre con las últimas elecciones hechas en este ordenador.

**Estilos:** **Realista** (texturas y sombra), **Predeterminado** (colores y aristas), **Maqueta** blanca y **Alambre** (en blanco, con la puerta y la ventana como en la lámina; lo lejano se atenúa).

**La imagen:** como en SketchUp, la cara mantiene el color del material y solo cambia de tono según su dirección; el fondo es claro, y el suelo no aparece, salvo el césped si activa **Terreno**. La sombra cae en un suelo invisible.

**Cubo de vistas:** en la esquina, gira con la cámara. Haga clic en una cara para ir a su vista; arrástrelo para orbitar.

#### Editar directamente en 3D

Haga clic en un elemento: aparecen sus puntos calientes. **El cuadrado azul** estira o lleva (como en planta), en lo alto de la pieza. **El triángulo naranja** sube y baja la altura del muro y del pilar. **M** (o el botón **Mover** de la barra) activa Mover: arrastre para llevar lo seleccionado. **Shift** bloquea el eje, el arrastre avanza de 1 en 1 cm, un contorno azul muestra dónde quedará la pieza, y **Esc** cancela. Ctrl+Z deshace.

#### Atracción y distancia escrita, en 3D

Durante la edición en 3D el cursor es atraído por los **puntos finales** y los **puntos medios** de las aristas (un punto verde y uno celeste). Así, el extremo de un muro cae exacto en la esquina de otro elemento.

1. Seleccione el elemento en 3D con un clic.
2. Arrastre un punto caliente cerca de la esquina de destino. Cuando aparezca el punto, suelte. Con **Ctrl** apretado, la atracción no actúa.
3. Para escribir la distancia: **haga clic y suelte** en el punto caliente, o pulse **M** y haga clic en el elemento. El elemento queda unido al ratón.
4. Mueva el ratón en la dirección correcta, **escriba la distancia** y pulse **Enter**. **Esc** cancela.

#### Calidad en movimiento

El programa mide el tiempo del cuadro mientras la cámara se mueve. En una tarjeta gráfica débil, la imagen sale más pequeña y sin suavizado durante el movimiento, para seguir fluida. Cuando la cámara se detiene, la imagen vuelve a la calidad máxima. No hay nada que configurar.

#### El trazo del 3D

Las aristas tienen 1 píxel, suavizado. Lo que está dentro de otro sólido (el pilar dentro del muro, la losa entrando en el muro) no aparece, de cerca ni de lejos. De lejos, las líneas pequeñas de la carpintería se desvanecen poco a poco, para que la ventana no se vuelva una mancha negra.

En el estilo **Alambre**, el trazo que se ve de frente sale oscuro, y el que está detrás de algún elemento sale muy claro: se puede leer la forma y seguir viendo a través.

El elemento de una **capa en Alambre** se toma por la **arista**, como en Archicad. Lejos de las aristas, el clic atraviesa y toma lo que está detrás. La **puerta**, la **ventana** y el **portón** del muro en Alambre se toman por su propio trazo y, con la **Selección Rápida** encendida, también por su interior (el vidrio, la hoja): haga clic dentro de la abertura y queda seleccionada, con sus Definiciones y puntos calientes. El muro se sigue tomando por sus aristas.

### Captar y Aplicar Parámetros (el cuentagotas y la jeringa)

Como en Archicad, tome todas las propiedades de un elemento del proyecto y úselas en el próximo que dibuje, o páselas a otro ya dibujado. Vale para muro, losa, cubierta, pilar, viga, escalera, baranda, puerta y ventana, trama, texto, zona, cota de nivel, rótulo y retícula. La posición y el nombre del elemento nunca pasan.

**Para dibujar igual a un elemento existente:**

1. Apriete **Alt** y haga clic en el elemento que sirve de modelo, con o sin comando activo. El cursor se vuelve un cuentagotas.
2. El programa reconoce qué es, muro, losa, cubierta, pilar, viga, línea, texto o cualquier otro, y **activa su comando**.
3. Dibuje: el nuevo nace con el espesor, la altura, el compuesto, las superficies y la capa del captado.

Después de captar, todavía puede cambiar cualquier valor en la Infobox. En 3D, el programa vuelve a la planta, donde se dibuja el elemento.

**Puerta, ventana y portón:** captar una abertura elige su tipo en la herramienta Abertura, y las siguientes de ese tipo salen con las medidas y los ajustes de la captada. Si después elige **otro tipo** en la lista de la herramienta, la nueva sale del tipo elegido, con sus medidas (desde 02/12/2026; antes, la abertura captada se insertaba en lugar de cualquier tipo elegido).

**Para aplicar en elementos ya dibujados:**

1. Capte el modelo con **Alt** + clic.
2. Apriete **Ctrl + Alt** y haga clic en cada elemento que va a recibir, todos los que quiera. El cursor se vuelve una jeringa.

Entre elementos del mismo tipo, pasa todo; línea, polilínea, círculo, elipse y arco cuentan como el mismo tipo. Entre tipos diferentes, pasan solo la capa y la trama. Las propiedades de una puerta pasan solo a otra puerta, y las de una ventana, a otra ventana. Cada aplicación es un paso de Ctrl+Z.

También están los dos botones al comienzo de la **Infobox**, y **Edición ▸ Captar Parámetros** y **Aplicar Parámetros**. El cuentagotas vale para el próximo clic. La jeringa sigue valiendo hasta el **Esc**, o hasta que haga clic en el botón de nuevo. Funciona en planta, en 3D, en las láminas y en las vistas.

### La Herramienta Retícula (como en Archicad)

La Retícula es la línea de eje con un marcador, la "bola", en cada extremo. Sirve para numerar los ejes de muros y pilares.

**Crear:**

1. **Documentación ▸ Retícula** (tecla [[⇧E]]).
2. En **Designación automática**, el estándar es **Por la dirección**: las líneas **horizontales** reciben **números** (1, 2, 3...) y las
   **verticales**, **letras** (la primera vertical es la **A**, después B, C, D...), cada secuencia por su cuenta. La inclinada sigue la
   dirección que más pesa. También se puede elegir una sola secuencia para todas: 1, 2, 3 o A, B, C (o a, b, c; o I, II, III). Si quiere,
   ponga **Prefijo** y **Sufijo**, o escriba un **Nombre personalizado** solo para la próxima.
3. Haga clic en los **dos extremos** de la línea. El nombre sale en la secuencia (la vista previa ya muestra el nombre por la dirección del ratón).

La retícula nueva nace siempre en la capa **Retícula** (Capas ▸ *Capa de los elementos nuevos*). El proyecto anterior gana esta capa al
abrirse, y las retículas que habían quedado en la capa General pasan a ella una vez; las que estaban en una capa elegida se quedan donde están.

**Editar con los puntos calientes** (seleccione la retícula con un clic):

- **En el borde del marcador**: alarga o acorta la línea, sin salir de su dirección. **Las cabezas se alinean**, como en las líneas de corte:
  llevando el extremo cerca de la altura (o del plomo) de la cabeza de otra retícula, aparece la línea guía y el punto se pega a ella. Vale
  también al dibujar la retícula nueva, e incluso antes de haber muros en el proyecto.
- **En el codo**, el cuadrado en la línea, cerca del marcador: **escalona**. El marcador sale hacia el lado junto con un tramo de la línea, y un tramo inclinado los une. Es lo que acomoda las bolas cuando dos quedan muy cerca. De vuelta cerca de la línea, el escalonamiento desaparece.
- **En el medio**: lleva la línea entera.

**Definir** (Infobox o **Definiciones…**, con la retícula seleccionada):

- **Nombre**: lo que va escrito dentro de la bola, cualquier texto.
- **Tamaño de la bola** y **Tamaño del texto**, en mm de papel.
- **Marcador** en cada extremo: encendido o apagado.
- **Línea de Retícula**: **Segmentada** (el trazo de eje), **Completa** u **Oculta** (solo los tramos junto a las bolas).
- **Color**, **Capa** y **Mostrar en el piso** (todos, o solo uno).
- **Visualizar en Vista 3D**: la retícula aparece en 3D, solo como línea.

En las **secciones** y los **alzados**, la retícula aparece sola: la línea vertical, con la bola arriba, donde cruza la sección. En el alzado, las que corren en la dirección de la mirada. Sale igual en la pantalla, en la lámina, en PDF, DXF y SVG.

### Operaciones de Elementos Sólidos (como en Archicad)

Un elemento (el **Objetivo**) cambia de forma por causa de otro (el **Operador**). Por ejemplo, el muro es cortado por la escalera. El vínculo sigue valiendo: si el Operador cambia, el Objetivo acompaña. El Operador no cambia, y hasta puede estar en una capa apagada, donde sigue cortando.

**Paso a paso:**

1. **Modelado ▸ Conectar ▸ Operaciones de Elementos Sólidos…** La paleta queda abierta mientras trabaja.
2. Seleccione el Objetivo, el muro, y haga clic en **Obtener Elementos del Objetivo**.
3. Seleccione el Operador, la escalera, y haga clic en **Obtener Elementos del Operador**.
4. Elija la operación y haga clic en **Ejecutar**.

**Las operaciones:**

- **Sustracción**: quita del Objetivo lo que el Operador ocupa.
- **Sustracción con Extrusión hacia Arriba**: quita también todo lo que está encima del Operador, hasta la parte superior del Objetivo. Es la que corta el muro bajo la escalera.
- **Sustracción con Extrusión hacia Abajo**: quita también todo lo que está debajo del Operador, hasta la base del Objetivo.
- **Intersección**: queda solo la parte común.
- **Adición**: la forma del Operador pasa a formar parte del Objetivo.

La forma nueva aparece en 3D, en secciones, alzados, IFC y cantidades. La **planta no cambia**, como en Archicad.

En **Mantener Operaciones**, en la misma paleta, seleccione un elemento para ver sus vínculos. La **✕** borra el vínculo.

Valen como Objetivo y como Operador: muro, losa, cubierta, pilar, viga, escalera y baranda. **Cortar Elementos por la Cubierta** ahora también acepta pilar y viga.

### La Herramienta Malla (como en Archicad)

La Malla es una superficie definida por las **cotas de sus puntos**, interpolada entre ellos: el terreno, el césped, la acera, la calle, la rampa. El material de arriba, el de los lados y el de abajo se eligen por separado.

**Crear:**

1. **Modelado ▸ Malla** (tecla [[⇧Y]]).
2. En **Método de geometría**, elija:
   - **Poligonal**: haga clic en las esquinas y en la primera para cerrar.
   - **Rectangular**: dos esquinas opuestas.
   - **Rectangular Rotada**: dos clics en el primer lado y el tercero da el ancho.
   - **Malla Regular Inclinada**: dos esquinas opuestas y, en la ventana, las **Divisiones** y la **Elevación** de tres esquinas. La cuarta sale del plano de ellas.
3. Dentro de un ambiente cerrado, también vale la **barra espaciadora**: la malla sale con su contorno.

**Definir** (Infobox, panel o **Definiciones…**):

- **Altura**: cuánto baja por debajo del Plano de Referencia. Si un punto queda más abajo, la base baja junto, para que el sólido nunca quede del revés.
- **Separación**: la altura del Plano de Referencia, medida desde el piso.
- **Método de construcción**: **Solo Superficie**, **Superficie con Límite** (arriba y lados) o **Borde Sólido** (cerrada).
- **Apariencia 3D**: **Todas las Aristas Acentuadas** (los pliegues a la vista), **Acentuación Definida por el Usuario** (suave, con pliegue solo en las cumbres que dibujó) o **Todas las Aristas Suaves**.
- **Superficie de arriba, de los lados y de abajo**: césped, tierra, asfalto, acera, bordillo, rampa, los acabados del proyecto, las texturas o un color. Con la malla seleccionada, es el botón **Superficie ▾** de la Infobox.
- **Favoritos**: Césped - Terreno, Césped - Área Permeable, Césped - Parterre de Acera, Acera - Paso Público, Acera - Rampa de Bordillo, Bordillo, Rampa - Vehículos y Calle - Asfalto. Un clic aplica los materiales y la altura.
- **Trama de la superficie (en la planta)**: marque **Mostrar la trama de la superficie** en Definiciones y elija el dibujo, como en la losa: el césped, la acera, el asfalto. Sale en la planta, en la lámina, en PDF, DXF y SVG, por debajo de los muros.
- **Curvas** (en la planta y en 3D): **Mostrar Todas las Cumbres** (las líneas que unen puntos de cotas diferentes), **Mostrar Cumbres Definidas por el Usuario** (solo las que dibujó; es el valor por defecto) o **Ocultar las Cumbres** (solo el contorno: la cara queda lisa, en planta y en 3D).
- **Trama en sección**.

**Curvar un lado:**

1. Seleccione la malla.
2. Haga clic en el punto caliente del **medio del lado**.
3. En la paleta pequeña, haga clic en **Curvar la arista**, el último botón.
4. Haga clic por donde pasa el arco.

La cota corre a lo largo del arco, de una esquina a la otra. Para volver a la recta, cúrvela de nuevo con el punto sobre la línea recta.
- En Definiciones, la tabla **Puntos de la malla** trae la cota de cada punto, para escribirla directo. Ahí también aparecen el área y el volumen.

**Elevar un punto, en planta:**

1. Seleccione la malla con un clic: cada punto muestra la cota.
2. Haga clic en el punto caliente de la esquina o del punto. En la paleta pequeña, haga clic en **Elevar**.
3. En la ventana **Altura del Punto de la Malla**, escriba la cota y pulse **OK**. La cota puede medirse desde el **Plano de Referencia** o desde el **Cero del Proyecto**.

La cota de un punto no cambia la de los vecinos. **Aplicar a Todos** pone todos los puntos en la misma cota, y **Borrar el punto** lo quita de la malla.

**Elevar un punto, en 3D:**

1. Haga clic en la malla para seleccionarla.
2. Haga clic en el punto caliente, que está a su altura. En la paleta, haga clic en **Elevar Z**.
3. Mueva el ratón hacia arriba o hacia abajo: aparecen la línea amarilla, las gomas hasta los vecinos y la etiqueta **Elevación**. Haga clic para confirmar, o **escriba la cota** y pulse **Enter**. **Esc** cancela.

En la misma paleta, **Mover** lleva el punto por la planta y **Cota…** abre la ventana. Arrastrar el punto caliente también lo mueve: el punto es atraído por las esquinas.

**Añadir puntos:**

- **Un punto:** seleccione la malla y haga clic en **Añadir punto**, en el panel derecho. Después haga clic en la malla, en planta o en 3D. El punto nace sobre la superficie.
- **Una línea o un polígono:** con la malla seleccionada, active la herramienta **Malla** y dibuje dentro de ella. Termine la línea con el botón derecho o la tecla **C**, o cierre el polígono en el primer punto. En la ventana **Nuevos Puntos de la Malla**, elija:
  - **Sin Sup. de Adaptación**: los puntos quedan en la cota que escriba.
  - **Adaptar a las Aristas del Usuario**: los puntos quedan sobre la superficie actual.
  - **Adaptar a todas las Aristas**: también sobre la superficie, y esta no cambia nada.

Los puntos entran como una **cumbre**, una línea que siempre aparece. Los puntos fuera del contorno no entran.

**Crear un agujero:** con la malla seleccionada y la herramienta Malla, dibuje un polígono cerrado, entero dentro de ella. En la ventana, marque **Crear Agujero**.

**Perforar con un contorno 2D** (desde 04/12/2026, como en la losa y la cubierta): dibuje el hueco con las herramientas 2D (círculo, rectángulo, elipse o polilínea cerrada), entero dentro de la malla; seleccione la malla y, en el panel de la derecha, haga clic en **Perforar con un contorno 2D…**; lleve el cursor dentro del dibujo y haga clic (o pulse Espacio). El borde del hueco queda en la superficie. La lista de huecos aparece en el mismo panel: la **✕** quita uno (**Quitar el último** quita el último). El dibujo 2D se puede borrar después: el hueco queda.

Mover, Copiar, Rotar, Reflejar, Stretch, Capas, el cuentagotas y las Operaciones de Elementos Sólidos valen para la malla. Aparece en 3D, en secciones, alzados, en la lámina, en PDF, DXF y SVG. En planta, sale el contorno y las curvas.

### Sobreposición de Superficies (como en Archicad)

Da un material a cada cara del elemento, sin cambiar el elemento: muro (las dos caras y los extremos), losa y tejado (superior, base y bordes), pilar y viga (lados, superior e inferior). Vale para el 3D.

**Por la Infobox:** seleccione el elemento y haga clic en **Superficie ▾**. En cada fila, elija un **Acabado**, una **Trama de imagen** o un color (el cuadradito al lado). Las listas traen los de **Opciones ▸ Acabados y Tramas de imagen…** (allí se crean, cambian y borran); los materiales listos (césped, asfalto, hormigón…) son los acabados **del programa**, al final del grupo. **Como el elemento** quita la sobreposición. **Vinculadas** hace que todas las caras usen el mismo material. Lo mismo está en la ventana **Definiciones**.

**Pintor de Superficie (el balde):** en la vista 3D, sin nada seleccionado, elija el **Material** en el panel (o **Color elegido** y el color al lado) y haga clic en **Pintar una cara**. El siguiente clic en 3D pinta solo esa cara y sale, como en Archicad. **Esc** cancela. Vale para muros, losas, cubiertas, pilares, vigas y también para los **Objetos** (el modelo importado y el mobiliario): en el objeto, el clic pinta la cara y **Shift + clic** pinta todas las caras de ese material; solo cambia ese objeto colocado. **Como el elemento** quita la pintura.

**Sustituir el extremo usando los muros adyacentes** (solo en el muro): la cara del extremo del muro toma el material de la cara del vecino que está en el mismo plano.

**El extremo solo** (desde 02/12/2026, como el "Sobrescribir usando Muros Adyacentes" de Archicad): con el Extremo en **Como el elemento**, la punta del muro que toca el plano de la cara de otro muro toma el material de esa cara (su Sobreposición o sus acabados, en las mismas alturas): en la esquina de dos muros de ladrillo, el ladrillo rodea la esquina, sin la franja gris. Con un material propio en el Extremo, vale el suyo, a menos que **Sustituir el extremo usando los muros adyacentes** esté marcado.

**En las fachadas y los cortes** (desde 02/12/2026): las caras del muro con Sobreposición de Superficies aparecen en las vistas con el material elegido (la trama de imagen, el color), sobre los acabados de esa cara. Cómo aparecen (con las imágenes, solo el color o nada) se elige en cada corte y alzado: vea **Elementos no Cortados**, abajo. En la losa, el pilar, la viga y la cubierta la sobreposición aún vale solo en 3D.

**Todas las listas de acabado traen las tramas de imagen** (desde 02/12/2026): el borde de la losa, las franjas de acabado de la cara, la escalera, la rampa, la zona y la leyenda listan los **Acabados**, los acabados **del programa** y las **Tramas de imagen** (las suyas, como "Madeira - ANISIO", y las del programa). Elegir una trama de imagen crea (o reutiliza) el acabado "Textura – nombre" con ella, que aparece en 3D y en las vistas.

### Elementos no Cortados: vista técnica o de presentación (como en Archicad)

En el corte y el alzado, las caras vistas (las que la línea no corta) con acabado o Sobreposición de Superficies pueden aparecer de tres maneras, como en **Definiciones de Corte ▸ Apariencia del Modelo** de Archicad:

1. Seleccione la línea del corte o el marcador del alzado en la planta (o haga clic en la pestaña de la vista) y abra las **Definiciones** (Ctrl+T).
2. En **Apariencia del Modelo**, elija **Elementos no Cortados**:
   - **Superficie – Trama de la Textura** (el predeterminado): las tramas de imagen (ladrillo, madera) y los colores. Es la vista de **presentación**.
   - **Superficie – Color**: cada acabado en su color (la media de la imagen), sin las imágenes.
   - **Nada**: el dibujo **técnico**, solo las líneas.
3. **Superficie – Primer Plano de la Trama en Vista** (marcada): los trazos de las tramas vectoriales (cerámica, porcelanato) por encima, en cualquiera de los tres. Desmárquela para quitarlos.
4. **OK**. La vista, la lámina, el PDF y el SVG cambian juntos; cada corte y cada alzado guarda la suya (un corte técnico y una fachada de presentación en el mismo proyecto).

**Diferencia con Archicad:** los modos con sombreado y la Pluma Uniforme aún no existen.

### SKETCH — modelado libre del mobiliario

**En qué planta:** con más de una planta en el proyecto, al hacer clic en **SKETCH** el programa pregunta cuál es la referencia. La ventana lista las plantas, con los muros y las piezas de mobiliario de cada una. La planta elegida queda en el suelo, y lo que dibuje se guarda en ella: aparece en su planta, en 3D, en las secciones y en la lámina. Solo el mobiliario de esa planta aparece y se puede editar en SKETCH; para cambiar, use **Planta de referencia** en el panel, sin salir. Si cambia la cota de una planta, su mobiliario la acompaña.

![La pestaña SKETCH: la casa translúcida como referencia y la barra de herramientas para modelar dentro de ella.](manual/sketch.jpg?v=4ff86b02)

La pestaña **SKETCH** (al lado de **3D**) es la mesa de **modelado libre**, al modo de SketchUp: para la
mesada de la pileta, el armario, la isla de la cocina. Usted dibuja líneas en el espacio; el **lazo cerrado se
vuelve cara**; el **Push/Pull** tira de la cara y le da volumen. El **proyecto aparece como referencia** — los muros de la
cocina están ahí, y sus esquinas atraen el cursor.

**Navegar:**

| Gesto | Qué hace |
|---|---|
| botón del **medio** arrastrando | orbita |
| **Shift** + botón del medio, o el botón **derecho** | mueve la vista |
| **rueda** | acerca al punto bajo el cursor |
| **F** | encuadra el sketch y el proyecto |
| **Órbita** (O) y **Mano** (H) | lo mismo con el botón izquierdo (para el trackpad) |

**Los ejes** salen del 0,0 del proyecto solo hacia los lados **positivos**: el **rojo** (x) hacia el este de la planta,
el **verde** (y) hacia el norte y el **azul** (z) hacia arriba.

**La inferencia** — el cursor se pega y dice dónde está:

| Marcador | Quiere decir |
|---|---|
| punto **verde** — *Extremo* | el extremo de una arista (del sketch o del proyecto) |
| punto **cian** — *Medio* | el medio de una arista |
| cuadrado **rojo** — *En la arista* | sobre una arista |
| rombo **azul** — *En la cara* / *En el proyecto* | sobre una cara del sketch, o sobre el muro, la losa del proyecto |
| línea **roja**, **verde** o **azul** — *En el eje* | dibujando, alineado con el eje x, y o z desde el último punto |

Para **trabar el eje**: **→** (rojo), **←** (verde), **↑** (azul) — de nuevo, o **↓**, destraba. O mantenga
**Shift** cuando la línea esté en el eje.

**Dibujar una mesada (paso a paso):**

1. Abra la pestaña **SKETCH**. Si el proyecto ya tiene muros, aparecen translúcidos.
2. **R** (Rectángulo): haga clic en una esquina en el piso — de preferencia el **extremo** del muro (verde) — y
   en la esquina opuesta. O, después del primer clic, **escriba** `0,60;2,40` (en la unidad del proyecto) y
   **Enter**.
3. **P** (Push/Pull): haga clic en el rectángulo, suba el mouse y haga clic — o **escriba** `0,90` y **Enter**.
   La caja de 0,90 m está lista.
4. Para la **tapa** con 2 cm de vuelo: **R** de nuevo sobre la cara de arriba de la caja y **P** hacia arriba.
5. Tire del **tope** de una caja y se **estira** (queda más alta). Con **Ctrl** en el primer clic del
   Push/Pull, crea un volumen **nuevo** encima y mantiene la cara divisoria.
6. **Hasta otra cara, con precisión:** después del clic en la cara, lleve el mouse a una cara **paralela** (el
   tope de otra pieza): la medida se ajusta a su plano y aparece **Hasta la cara**. Haga clic y la cara se detiene ahí.
7. La cara que **no puede pasar** de un punto (el fondo de la caja; el fondo de un rebaje que está en parte en un
   escalón) **se detiene en el límite** y aparece **En el límite**. En el límite exacto, lo que quedó con altura cero
   **se cierra**: el rebaje desaparece y la cara se une a la vecina.
8. **Doble clic** en una cara con el Push/Pull: se mueve la **misma distancia** de la última vez.

> [!CONSEJO]
> Un rectángulo dibujado **sobre** una cara y tirado **hacia afuera** se vuelve un **resalto**; empujado
> **hacia adentro**, un **rebaje** (el nicho, el tirador ahuecado). Tocando el borde, su lateral continúa el de la caja
> y, empujado hacia adentro, **entalla** la cara del lado (sin dejar una cara pegada a ella).

**Las herramientas** están en la barra de la izquierda, con la tecla de cada una junto al nombre. La **flechita ‹**
arriba de la barra la **recoge** hacia la izquierda: quedan solo los **iconos** (pase el mouse para ver el nombre y la
tecla); la **›** la abre de nuevo, con los nombres. El programa recuerda la elección. El encabezado de arriba muestra solo
el paso de la herramienta activa y las teclas que no están en la barra (Shift, Ctrl, Supr, G, las flechas y la navegación).


| Herramienta | Tecla | Cómo se usa |
|---|---|---|
| **Seleccionar** | Espacio | clic en la cara o en la arista; **Shift** suma; **doble clic** toma el **objeto entero** (todo lo que está unido a la cara o a la arista); **Supr** borra |
| **Línea** | L | clic punto a punto (o escriba el largo y Enter); termina cuando cierra una cara, o con **Esc** |
| **Rectángulo** | R | dos esquinas; en el piso, o **sobre la cara** en la que cayó el primer clic (incluso de pie) |
| **Círculo** | C | el centro y el radio (o escriba el radio) |
| **Push/Pull** | P | clic en la cara y en la distancia (o escríbala); el mouse en una cara paralela lleva **hasta la cara**; se detiene en el límite (el fondo); el **doble clic** repite la última distancia |
| **Goma** | E | clic en las aristas: salen con sus caras (el círculo sale entero); la línea entre dos caras del mismo plano, al salir, las une; **arrastrando**, las aristas por donde pasa el mouse quedan rojas y salen juntas al soltar |
| **Mover** | M | el punto base y el destino; un toque en **Ctrl** copia (el **+** en el cursor) — también antes del punto base |
| **Rotar** | Q | el centro, la partida y la llegada (o los grados) |
| **Balde** | B | clic en la cara o en el grupo, con el color del panel; en lo **seleccionado**, pinta toda la selección de una vez |
| **Componente** / **Grupo** | G / Ctrl+G | lo seleccionado se vuelve componente / grupo; **doble clic** abre, **Esc** cierra |
| **Cinta métrica** | T | clic en una arista y aleje: nace la **línea guía** discontinua paralela a ella (o escriba la distancia); desde un punto, mide y deja un punto guía |
| **Chaflán** | J | clic en la arista de la esquina y escriba la medida: la esquina sale cortada a 45° |
| **Empalme** | K | clic en la arista y escriba el radio: la esquina sale redondeada (lisa) — también el borde entero del agujero o del cilindro, y el extremo donde se encuentran dos líneas |
| **Sígueme** (sweep) | S | con el camino (las líneas) seleccionado, clic en la cara del perfil: corre a lo largo del camino |

**Ctrl+Z** y **Ctrl+Y** deshacen y rehacen como en el resto del programa. El sketch se graba en el proyecto
(en el mismo archivo).

**La referencia del proyecto** (en el panel): **Planta** — el contorno de los muros del piso, en el suelo
(el estándar: se puede entrar al ambiente y dibujar; las esquinas atraen el cursor) —, **3D** (el proyecto
translúcido) o **Ninguna**.

**El círculo** es **una curva sola**: un clic de la **goma** lo borra entero, y la selección lo toma entero.
Tirado por el Push/Pull, el lateral sale **liso** (sin las líneas de pie). Los **lados** del círculo (24 a 96;
48 de salida) están en el panel. Escribiendo la distancia del Push/Pull, el signo manda: `-0,30` empuja hacia adentro.

**Grupos y componentes** — el armario entero, separado de la mesada:

1. Seleccione las caras y aristas (**Ctrl+A**, todo; o el doble clic en una cara, que toma la cara con sus
   aristas, y **Shift** para sumar).
2. **G** crea un **componente**; **Ctrl+G**, un **grupo**. Los dos guardan la geometría junta, y lo que se dibuja
   afuera no se pega a ellos.
3. **Doble clic** en el grupo lo **abre** para editar (el resto se apaga); **Esc**, o un clic afuera, lo cierra.
4. En el **componente**, las copias comparten la misma definición: abrir una y cambiarla cambia **todas** (las
   puertas iguales de un armario). **Hacer único** (en el panel) separa una copia de las otras.
5. En el panel del seleccionado: el **nombre**, la **capa** (la capa apagada lo esconde), **Abrir para editar** y
   **Explotar** (la geometría vuelve a ser suelta, en su lugar). En **Componentes del modelo**, **Insertar** pone
   una copia más donde usted haga clic.

**Mover, copiar y girar:**

1. **M** (Mover): haga clic en el punto base y en el destino — con la inferencia y los ejes, o **escriba la
   distancia** y Enter. **Un toque en Ctrl** activa la **copia** (de nuevo, vuelve a mover). Sin nada
   seleccionado, el primer clic elige lo que está debajo.
2. **Q** (Rotar): haga clic en el centro (sobre una cara, el eje es su normal; si no, el vertical), en la
   dirección de partida y en la de llegada — el giro se pega de 15 en 15°; o **escriba los grados** y Enter (ya justo
   después del centro). El **eje del giro** aparece en el transportador, en su color, y en el encabezado; **→ ← ↑** cambian
   al rojo, al verde o al azul en cualquier momento — el círculo acostado en el suelo, girado alrededor del azul, no cambia:
   para ponerlo de pie, use **→** o **←**. Al final, el aviso dice alrededor de qué eje giró.

**El Balde** (B): elija el color en el panel (u **Otro color**) y haga clic en la cara — o en el grupo cerrado,
que queda entero de ese color.

- **Pintar el objeto entero de una vez:** seleccione antes (el **doble clic** toma el objeto entero), pulse
  **B** y haga clic en cualquier cara **seleccionada** — todas las seleccionadas salen pintadas en un solo clic (caras y
  grupos juntos).
- **Sin selección**, el clic en una **superficie lisa** (el lateral del cilindro, el empalme) pinta la superficie
  entera, no una franja.

**Arrastrar para mover o copiar** (como el Mover por el grip de la planta):

1. Con **Seleccionar**, elija lo que va (el doble clic toma el objeto entero; vale grupo, componente, cara y arista).
2. **Pulse sobre lo seleccionado y arrastre**: va junto, con la inferencia y los ejes. Suelte en el destino.
3. **Un toque en Ctrl** — antes de arrastrar o en medio del arrastre — activa la **copia**: aparece el **+** junto al
   cursor y, al soltar, el original queda y la copia nace en el destino (y queda seleccionada). Otro toque vuelve a mover.
4. En el **Mover** (M) es igual: el toque en Ctrl puede venir antes del punto base.

**El objeto entero con un doble clic:** con **Seleccionar**, el **doble clic** en una cara o una arista toma todo
lo que está unido a ella — la tabla entera, sin la caja de al lado. Después: **G** la hace componente, **M** mueve,
**Supr** borra. (En el grupo cerrado, el doble clic sigue **abriendo** el grupo.)

**La Cinta métrica y las líneas guía** (T) — para dibujar a una distancia exacta de una arista:

1. Pulse **T** y haga clic sobre la **arista** de referencia (el borde de la encimera, por ejemplo).
2. Aleje el cursor hacia el lado donde nacerá la guía y **escriba la distancia** (por ejemplo **0,05**) y
   Enter — o haga clic donde quiera. Nace la **línea guía**: discontinua, paralela a la arista, de punta a punta de la pantalla.
3. Con **Línea**, **Rectángulo** o **Círculo**, el cursor **se pega a la guía** (*En la guía*) y a donde ella cruza una
   arista u otra guía (*Intersección*, el punto verde). Dos guías cruzadas dan el centro exacto del círculo.
4. Haciendo clic en un **punto** (un extremo) en vez de la arista, la cinta solo **mide** y deja un **punto guía** (una crucecita).
5. La guía se borra con la **goma** (un clic en ella), con **Seleccionar** + **Supr**, o todas a la vez en el
   panel: **Borrar las guías**.

**Chaflán (J) y empalme (K)** — la esquina de la encimera cortada o redondeada:

1. Pulse **J** (chaflán) o **K** (empalme) y haga clic en la **arista de la esquina** (entre dos caras).
2. Aleje el cursor para ver la vista previa, o **escriba la medida** (el retranqueo del chaflán, el radio del
   empalme — por ejemplo **0,02**) y Enter.
3. Con varias aristas **seleccionadas** antes (Shift), el clic en una de ellas las hace todas.
4. El empalme sale **liso** (las líneas de dentro no aparecen); su número de caras sigue los **lados del
   círculo** del panel (48 lados → 12 caras en el cuarto de vuelta).

**En el borde del agujero** — redondo o **rectangular** — **o del cilindro**: seleccione el borde (Shift+clic en las
aristas) o solo haga clic en una arista; las esquinas del agujero rectangular salen en **inglete**. En la curva entera: clic en el borde y escriba la medida — la vuelta entera
sale achaflanada (o redondeada) en un clic. **En el extremo de dos líneas** (la esquina donde se encuentran, o la esquina
de una cara plana): clic justo en el punto y escriba la medida — las dos líneas retroceden y nace la recta (o el arco).

En la esquina recta, vale para la esquina entre **dos caras** con **tres aristas en cada extremo** (la esquina de la caja). Dos esquinas
que se encuentran en un vértice: haga una cada vez — la segunda parte de la primera.

**Traer un modelo 3D (.skp, .obj, .stl, .glb, .gltf)** (desde el 18/11/2026, como en Archicad: el modelo se vuelve un **Objeto de la
Biblioteca Incrustada**; el SKETCH queda solo con lo que se modela en él):

1. **Archivo ▸ Importar…** y elija el archivo (del 3D Warehouse, de Sketchfab, de un fabricante, el suyo): mobiliario,
   vegetación, árboles, autos, para componer la escena. El destino es **Objeto de la biblioteca**. En el **OBJ** y el
   **STL**, que no dicen la unidad, la ventana tiene **Unidad del archivo** (por defecto **metro** en el OBJ y **mm** en el
   STL) y **Hacia arriba** (**Y** en el OBJ, **Z** en el STL). El **GLB/glTF** siempre es metro.
2. El modelo entra en la **Biblioteca Incrustada** y la herramienta **Objeto** ya queda con él: haga clic en la planta para
   colocarlo (cuantas veces quiera). Se mueve, gira, se espeja, tiene la **Elevación de la base**, aparece en el 3D, en los
   cortes, en las fachadas y en la lámina, y se selecciona en todos ellos.
3. Los **colores y las texturas** vienen juntos: las texturas se vuelven **tramas de imagen** del proyecto, en el tamaño de
   la baldosa del SketchUp. Para cambiar, use el **balde** en el 3D (el **Pintor de Superficie**, abajo).
4. **Archivo ▸ Abrir** un .skp que no es de ARKITETUS abre un **proyecto nuevo** con el modelo entero como un Objeto, en el
   lugar en que estaba en el archivo, y la vista **3D** abierta: listo para **Renderizar con IA**.

El modelo es **una sola pieza** (no se edita por dentro: para eso, el SketchUp). Lee archivos del SketchUp 2013 hasta los
actuales; lo oculto (capa apagada, pieza oculta) no viene. La lectura es del **OpenSKP** (código abierto, MIT; hecho por
ingeniería inversa, sin Trimble) y solo se carga al importar.

**Modelos del 3D Warehouse sin pesar el proyecto** (desde el 18/11/2026):

- **En el archivo, compacto:** el modelo va en puntos enteros, sin repetición, y la dirección de las caras se rehace al abrir. El
  sofá de 8.303 triángulos pasó de 1,3 MB a unos 150 KB; su archivo entero, de 5,3 MB a 185 KB. El aviso del Importar dice cuánto
  ocupará el modelo en el proyecto. Diez copias del mismo modelo pesan como una (las copias solo apuntan a él).
- **La planta limpia, por la vista de arriba:** el modelo se "fotografía" desde arriba y el símbolo de planta es solo el límite: el
  contorno, el límite entre las piezas (los cojines, el brazo, el asiento) y los pliegues que se ven desde arriba (la costura entre los
  cojines). Las líneas de adentro de cada pieza, el capitoné y lo que queda abajo no aparecen. Vale para cualquier modelo importado
  (el sofá de 3.568 líneas quedó con 95).
- **Solo las aristas de verdad:** el borde y la arista viva (más de 30° entre las caras). La unión entre los triángulos de una
  superficie curva no se vuelve línea en el 3D ni en la planta.
- **Aristas en el 3D, por objeto:** seleccione el objeto, abra los **Ajustes** y desmarque **Aristas en el 3D**: solo él queda sin
  las líneas en el 3D (en el corte y la fachada el contorno sigue).
- **El modelo importado antes de estos cambios:** en el **Gestor de Biblioteca**, elija el elemento y haga clic en **Rehacer la
  planta y las aristas**.
- **La biblioteca de este ordenador:** en el Importar, **Guardar también en la biblioteca de este ordenador** viene marcado: el modelo
  queda en el ordenador (en el almacenamiento grande del navegador) y aparece en todos los proyectos.
- **Prefiera modelos livianos** ("low poly"): para **Renderizar con IA** rinden igual, porque la IA da el acabado.

**Modelo pesado:** el programa sigue ágil con decenas de miles de caras — la geometría de cada pieza se calcula una vez,
el deshacer no copia el modelo y el cursor ignora las piezas lejos de él —, pero para el mobiliario prefiera modelos
livianos: el archivo del proyecto queda más pequeño. Por encima de 30 mil caras el aviso lo recuerda.

**El agujero que atraviesa:** dibuje el círculo en la encimera y, con el **Push/Pull**, empújelo el **espesor entero**
(escriba **-0,1** en una tabla de 10 cm, o lleve el cursor hasta la arista de abajo): el fondo desaparece y la cara de abajo
queda agujereada — el agujero de verdad, que se ve de los dos lados.

**El Sígueme (sweep)** — el tubo, el pasamanos, la moldura:

1. Dibuje el **camino** con la **Línea** (puede tener curvas: las líneas unidas una a la otra).
2. Dibuje el **perfil** (el círculo) en el suelo, selecciónelo (doble clic) y póngalo **de pie**: **Q** (Rotar), una
   **flecha** elige el eje del giro (**→** rojo, **←** verde, **↑** azul), clic en el centro, la partida y escriba **90**.
3. Lleve el perfil hasta el **extremo del camino**: **M** (Mover), clic en el **Centro** del círculo (atrae el cursor) y
   en el extremo de la línea.
4. Seleccione el **camino** (clic en la primera línea, **Shift**+clic en las otras), pulse **S** y haga clic en el
   **perfil**: corre a lo largo del camino. En las curvas sale el **inglete**; el lateral del círculo sale liso — y, en el
   camino con **arco** (la esquina redondeada con el Empalme), la pieza sale **lisa también en la curva**, sin los anillos
   de cada tramo; solo la esquina de verdad (la L sin arco) queda marcada. Camino
   cerrado (la vuelta de la encimera): el perfil da la vuelta entera.

**Texturas (las tramas de imagen):** en el panel, en **Textura**, elija una de las **tramas de imagen** del proyecto
(madera, mármol, porcelanato... y las suyas, de *Opciones ▸ Acabados y Tramas de imagen…*) — el balde se queda con ella; haga
clic en la cara (o en el grupo). La textura sale en el **tamaño real** de la trama y **sigue la arista más larga** de
la cara; se mueve y gira junto con el grupo.

**Alinear la textura (como el UV):** seleccione la cara pintada — el panel muestra **Textura de la cara**:

- **Girar 90°** (la tabla de pie pasa a acostada) o el **Ángulo** escrito;
- **Escala (%)** — 200 deja la pieza con el doble del tamaño;
- **Desplazar en el ancho / en el alto** — para ajustar la junta en el borde;
- **Alinear a la arista** — vuelve al estándar.

Con varias caras seleccionadas, el ajuste vale para todas.

**El mobiliario en el proyecto (fase 4):** lo que se modela en SKETCH aparece solo:

- en la **planta** del nivel en que está la pieza: las líneas vistas desde arriba (la encimera, el contorno del armario) —
  de la pieza **curva** (el tubo, el cilindro), solo el **contorno**, sin las líneas de las facetas; la
  pieza que empieza por encima de **1,50 m** del piso (el armario alto) sale **discontinua**. Va también a la lámina, al
  PDF y al DXF (la capa *mobiliario*);
- en el **3D**, con los colores y las texturas;
- en los **cortes** y en las **fachadas**: las aristas vistas (de la pieza curva, la silueta), tapando lo que está detrás; en el corte, solo lo que está
  más allá del plano de corte.

La capa apagada del grupo esconde la pieza en todos ellos. El mobiliario **no entra en las cantidades**.

**Mostrar u ocultar el mobiliario:** en el panel **Proyecto** (en la planta, sin nada seleccionado) — o en el panel del
SKETCH, en *Mostrar lo que se modeló aquí* —, tres casillas: **en la planta**, **en los cortes y vistas** y **en el
3D**. Apagada, el mobiliario desaparece de allí (también de la lámina, del PDF y del DXF); queda grabado en el proyecto,
y el **Ctrl+Z** lo devuelve.

> [!NOTA]
> **Próximas etapas de la fase 5:** las tramas .pat; las cantidades en XLSX y CSV; y el IFC. (Abrir y guardar en .skp: vea *Abrir y guardar en .skp*.)

## Materiales y cantidades

Acabados, imágenes y texturas — y las tablas de cantidades sacadas del propio dibujo.

### Acabados (pintura, textura, cerámica, piedra)

El acabado no es del elemento entero: es **de cada una de sus caras** — y en el muro, de una **franja de
altura** de la cara. Así se dice "cerámica hasta 1,50 m y pintura encima, por dentro; textura por fuera".

**La biblioteca** está en el panel derecho, en **Proyecto → Acabados…**. Ya viene con pintura interior,
pintura exterior, textura exterior, **cerámica 30 x 30**, porcelanato 60 x 60, cielo raso de yeso y los
otros de abajo. La ventana tiene la **biblioteca en lista** a la izquierda (el color de cada uno, el nombre y, en el número
azul, en cuántas caras está aplicado — el clic lo abre) y, a la derecha, el acabado elegido en tres partes: **El acabado**
(nombre, tipo, ID, espesor), **En la vista 3D** (el color y la textura de imagen) y **En las vistas y en los cortes** (la
trama). Cómo aplicarlo queda en **Cómo aplicar**, al pie de la ventana. De cada uno usted cambia:

- el **nombre** y el **tipo** (pintura, textura, revestimiento cerámico, piedra, cielo raso, piso,
  abertura, césped, tierra);
- el **espesor** de la capa (es lo que aparece dibujado en el corte);
- **Mostrar su trama en las vistas y en los cortes** — la cerámica viene activada, la pintura
  desactivada (la pintura no cambia el dibujo, solo las cantidades);
- la **trama**: el editor de siempre — patrón, **color de las líneas**, fondo, escala, ángulo y *en el
  papel* o *en el modelo*. En la cerámica, el tamaño es **en el modelo** y la **escala da el módulo**:
  3 = pieza de 30 cm, 6 = pieza de 60 cm. ¿Quiere la junta trabada? Cambie el patrón a **Junta a medias**.

**Nuevo** crea un acabado a partir del elegido — así se hace la "Cerámica 20 x 20 del baño de servicio".
**Borrar** lo quita de la biblioteca y **de las caras donde estaba**, en todos los pisos.

**Aplicar en un muro:** pulse **Esc**, haga clic en el muro y vaya a *Acabados*, en el panel. Aparecen
las dos caras — **Cara exterior (norte)** y **Cara interior (sur)**, por ejemplo: el **rumbo** entre
paréntesis es para que compruebe en pantalla cuál es cuál, sin duda. El programa sabe qué cara da hacia
fuera de dos maneras: por el **contorno de la casa**, cuando el muro forma parte de él, y por la **línea
de referencia con que lo dibujó** — ¿lo trazó por la *cara exterior*? esa línea es la de fuera, incluso
en un muro suelto que no cierra ningún contorno. Cuando no hay cómo saberlo (un tabique interior dibujado
por el eje), el panel llama a las caras **Cara 1** y **Cara 2**, con el rumbo igual. Elija el acabado en
*Aplicar* y haga clic en **Aplicar en esta cara**. La franja entra en la lista con dos números: **desde**
y **hasta**, en cm, medidos **desde el piso**. Deje el *hasta* vacío para ir **hasta la losa**. La ✕
quita la franja. Aplicando una franja encima de otra, la nueva gana donde las dos se cruzan.

**Revestir un baño entero de una vez:** cree la **zona** de la habitación (tecla **Z**, clic dentro),
pulse **Esc**, haga clic en su sello y use *Acabado del ambiente*: elija la cerámica, escriba **150** en
*Hasta la altura* y haga clic en **Aplicar en los muros del ambiente**. Todas las caras que dan hacia
dentro de esa habitación — y solo ellas — quedan revestidas. El botón **Quitar** deshace.

**El color de los trazos, la escala y el mostrar** están justo debajo de *Aplicar*, en el mismo panel:
son del **acabado elegido** y valen en todas las caras del proyecto que lo usan (es un estilo, como el de
la cota). El botón **Acabados…** abre la biblioteca para el resto — patrón de la trama, fondo, ángulo,
espesor. Cuidado de no confundirlo con **TRAMA — PLANTA Y CORTE**, que es la trama de la *mampostería* de
ese muro.

**Losa y cubierta** tienen *Piso (cara superior)* y *Cielo raso (cara inferior)*. **Pilar y viga** tienen
una sola aplicación, de la pieza entera. La **abertura** no tiene acabado: el material del marco y de la hoja
se elige en el **Editor de Puerta/Ventana** (página Marco y Hoja) y entra en la tabla de aberturas.

**Dónde aparece el acabado:**

- **En el corte**, la franja sale dibujada junto a la cara, con su espesor y su trama — y la
  **mampostería retrocede**, como en Archicad. El tope del azulejo se vuelve una línea. El revestimiento
  **se detiene en la puerta y en la ventana** solo, y el pedazo encima del dintel sale separado.
- **En la fachada y en la parte vista del corte**, la cara revestida sale sombreada — allí la cerámica
  30 x 30 aparece como una cuadrícula de 30 cm, y la textura exterior como su granulado. Lo que está
  delante esconde lo que está detrás.
- **En la planta**, no: a 1:50 la capa de 1 cm sería solo ruido.

**Tres maneras de ocultar los sombreados** — del más fino al más grueso:

1. **Solo en esta vista:** abra el corte o la fachada, y en el panel derecho (sin nada seleccionado)
   desactive **Mostrar las tramas de acabado**, en *Acabados en esta vista*. Es el caso común: el corte en
   que el sombreado del azulejo estorba más de lo que informa. El revestimiento **sigue aplicado** en las
   caras y **sigue contando en las cantidades** — solo no se dibuja allí. Vale también en el viewport del
   plano y en el PDF.
2. **Solo este acabado, en todo el proyecto:** desactive su *Mostrar la trama* — en el panel del muro o
   en la ventana Acabados.
3. **Todas de una vez:** desactive **Mostrar las tramas de acabado** al final de la ventana Acabados.

**Los acabados de la biblioteca**: además de la pintura, la textura, la Cerámica 30 x 30, el Porcelanato
60 x 60 y el cielo raso, vienen la **Cerámica 60 x 60**, el **Azulejo 30 x 30**, el **Césped** y la
**Tierra** (los tipos *Césped* y *Tierra / suelo*, con la trama y la textura 3D de césped y de tierra —
para el jardín, el talud, la acera verde). Los proyectos antiguos los reciben al abrirse.

**Duplicar y cambiar el tamaño de la pieza**: en la ventana Acabados, **Duplicar** hace una copia del
acabado elegido (*… (copia)*). Cambie el **Nombre** (por ejemplo *Porcelanato 45 x 45*) y, en las tramas
de piezas (baldosa, junta), el **Tamaño de la pieza (cm)**: 45 = 45 x 45 cm en el modelo.

### Imágenes, tramas de imagen y texturas 3D (como en Archicad)

**La IMAGEN en el dibujo** (la "Figura" de Archicad) — una foto, un plano escaneado, un logotipo, un croquis:
1. Elija **Imagen** (tecla **⇧G**, en **Documentación**). Se abre la ventana de archivos de Windows: elija la
   imagen en **cualquier carpeta** de la computadora — **JPG, JPEG, PNG, WEBP, GIF, BMP o SVG**.
2. Haga clic en la **primera esquina** y después en el **ancho**: el alto sigue la **proporción** de la imagen.
3. Vale en la **planta**, el **corte**, la **fachada** y la **lámina** (cada una guarda las suyas).
4. Con ella **seleccionada**:
   - los grips de las **esquinas** cambian el **tamaño** (en proporción; la esquina opuesta queda fija);
   - los grips del **medio de los lados** hacen el **recorte** (el "clip"): tire hacia adentro y solo esa parte
     aparece; tire hacia afuera y vuelve;
   - el grip del **centro** mueve;
   - **Mover**, **Copiar**, **Rotar** y **Simetría** valen para ella como para cualquier elemento.
5. En el panel (en la Infobox y en **⚙ Definiciones…**, también con la imagen seleccionada en una **lámina**, donde
   entra derecha): **Ancho** y **Alto** (con *Mantener la proporción*), **Ángulo**, **Opacidad** (%), el **Recorte**
   en % de cada lado, **Espejada**, **Sin recorte** y **Cambiar la imagen…**.
6. **Ctrl+C** y **Ctrl+V**: seleccione la imagen donde esté (planta, corte, fachada o lámina), **Ctrl+C**, abra la
   otra vista o lámina y **Ctrl+V**: la copia entra seleccionada, lista para **Mover**.
7. La imagen queda **guardada dentro del proyecto**: el archivo abre en otra computadora sin la carpeta
   original. Las muy grandes se reducen (lado mayor 2400 px) para que el archivo no crezca.
8. Sale en la **lámina**, el **PDF** y el **SVG**. Consejo: el osnap toma las **esquinas** de la imagen — útil
   para alinear un plano escaneado con el dibujo.

**OK y Cancelar** (30/11/2026): abajo de la ventana. **OK** guarda lo hecho en ella (acabados y tramas nuevos, cambiados o
borrados) y cierra; **Cancelar** cierra sin guardar nada de lo hecho desde que se abrió. La ✕ del título cierra guardando.

**Dónde aparecen los acabados y las tramas:** en los **Ajustes** de muro, losa y cubierta, las listas de la **Sobreposición de
Superficies** y de la sección **Acabados** tienen solo dos grupos, con los nombres de esta ventana: **Acabados** y **Tramas de imagen**.
Lo que usted crea aquí aparece allí. Los materiales listos de antes (césped, asfalto, hormigón, teja…) están al final del grupo Acabados,
como acabados **del programa**: al elegir uno, entra en la biblioteca del proyecto y pasa a ser editable aquí (el nombre, el color en 3D,
la textura de imagen), o borrable. Lo que ya usaba un material antiguo sigue igual.

**Una sola ventana: Acabados y tramas de imagen** (26/11/2026) — la ventana de **Acabados** tiene dos pestañas, **Acabados** y
**Tramas de imagen**; En el menú **Opciones** es una sola entrada, **Acabados y Tramas de imagen…** (entre Anulación Gráfica… y Compuestos…); el botón **Tramas de imagen…** de la pestaña Acabados (y el del panel Proyecto) abre directo la segunda. Tiene el
mismo diseño: la **Biblioteca** a la izquierda (**Del proyecto** y **Del programa**, cada una con la muestra) y a la derecha **La trama**,
**Tamaño y rotación** y la **Carpeta de texturas**.

**Renombrar cualquier trama de imagen:** haga clic en ella en la lista, clic en **Renombrar** (o directo en el campo **Nombre**),
escriba y **Enter**. Las del proyecto cambian el nombre; las del programa guardan el nombre nuevo en el proyecto (el nombre vacío vuelve
al de fábrica), y su imagen, tamaño y rotación siguen de fábrica: para cambiarlos, **Nueva** hace una copia suya.

**Las TRAMAS DE IMAGEN** — la imagen que se **repite** en el relleno (madera, ladrillo, piedra, porcelanato...):
1. **Opciones ▸ Acabados y Tramas de imagen…** abre la biblioteca. Ya vienen 11 del programa (Madera listones, Tablas,
   Deck, Ladrillo visto, Piedra, Canto rodado, Mármol, Hormigón visto, Porcelanato 60 × 60, Cerámica 30 × 30,
   Césped).
2. Cada trama tiene la **imagen**, el **tamaño de una repetición** (ancho y alto, como los *2,000 × 5,316 m* de
   las Superficies de Archicad) y la **rotación**. La muestra enseña cómo queda.
3. Las del programa no cambian. Para tener la suya:
   - **Nueva a partir de esta** — una copia, para cambiar el nombre, el tamaño, la rotación o la imagen;
   - **Nueva con imagen de la computadora…** — cualquier imagen de cualquier carpeta (por ejemplo, una
     textura descargada de internet).
4. **Aplicar en muro, losa y cubierta (en planta y en corte):** seleccione el elemento; en el panel, en
   **Trama**, elija el patrón **Imagen (trama de imagen)** y, abajo, cuál trama. Vale también para la
   herramienta **Trama** (H).

**LA IMAGEN EN LA CARA — el camino más corto** (fachada, corte y 3D de una vez):
1. Seleccione el muro (o la losa, o la cubierta). En el panel, baje hasta **Acabados**.
2. En **Aplicar**, la lista tiene dos grupos: los **Acabados** (pintura, cerámica...) y, abajo, las **Texturas de
   imagen**. Elija la textura.
3. Haga clic en **Aplicar en esta cara** en la cara que quiera (externa, interna; piso o cielo raso). La primera
   vez, el programa crea solo el acabado **Textura – nombre** (con la imagen en el 3D y la trama en la fachada y el
   corte); las siguientes, usa el mismo.
4. En la **fachada** y en el **corte**, la textura respeta los **huecos** del muro — **recto o curvo** — y lo que
   está delante; en el muro curvo y en el muro con ventana sale entera, sin uniones entre los tramos.

> **Trama — planta y corte** × **Acabados**: la primera pinta el elemento **cortado** (el núcleo del muro en planta
> y en corte); los acabados pintan la **cara** (fachada, corte visto y 3D). Eligiendo **Imagen** en la trama del
> corte, el botón **Usar esta imagen en las caras ↓** ya deja la misma textura elegida en Acabados → Aplicar.

**La TEXTURA 3D** (las "Superficies" de Archicad) — el camino completo, por la biblioteca de acabados:
1. **Proyecto → Acabados…**: elija (o cree) el acabado y, en **Textura 3D (imagen)**, la trama de imagen.
   El tamaño y la rotación son los de ella.
2. Aplique el acabado en la **cara del muro**, arriba o abajo de la **losa** y de la **cubierta** (desde el
   panel de cada una, como los otros acabados).
3. Abra el **3D**: la imagen aparece en las caras, en el tamaño correcto.
4. **Usar también como trama en vista** pone la misma imagen como trama del acabado en planta y en corte.

**La CARPETA DE TEXTURAS — traer texturas de internet:**
1. Descargue la textura (JPG, PNG...) de un sitio de texturas y **guárdela en la carpeta `Documentos\ARKITETUS\TEXTURAS`**
   (el programa instalado la crea solo).
2. En **Opciones ▸ Acabados y Tramas de imagen…**, pestaña **Tramas de imagen**, la sección **Carpeta de texturas** muestra la galería con todo lo que
   hay allí. **Abrir la carpeta** la abre en el Explorador de Windows; **Actualizar** vuelve a leer después de
   guardar más.
3. Haga clic en una textura: en una trama suya, cambia la imagen; en una del programa, crea una trama nueva
   con ella.
4. La carpeta de texturas es del **programa instalado**. En el navegador, **De la computadora…** abre cualquier carpeta igual.

### Cantidades (mampostería, revoque, acabados, hormigón, aberturas, áreas)

![El panel de las cantidades: los números grandes, las barras y los ítems por etapa de obra.](manual/quantitativos.jpg?v=f4a41a9b)

En el panel **Proyecto**, **Cantidades…** abre la ventana con las tablas medidas del propio dibujo —
solo geometría (m, m², m³), sin precio ni consumo de material:

| Tabla | Qué mide |
|---|---|
| **Mampostería** | por espesor: largo de eje, área y volumen — sin los vanos y sin el pilar, la viga y la losa que ocupan el muro |
| **Salpicado y revoque** | las **caras exteriores** y las **interiores** separadas (área bruta, vanos y el **área a revestir**); las **mochetas** de los vanos, los **pilares aparentes** y los **cielos** bajo losa |
| **Acabados** | cada acabado sumado: en los muros exteriores, en los interiores, en las losas, en la cubierta y en pilares, vigas y aberturas; y lo que quedó **sin acabado** |
| **Hormigón** | pilares, vigas, losas, **dinteles y contradinteles**: cantidad y m³ |
| **Aberturas** | puertas y ventanas agrupadas por familia, medida y material: cantidad y área |
| **Áreas** | cada zona (área útil), la suma de las zonas, las losas de piso y de cielo raso, y la cubierta en planta e **inclinada** |
| **Acabados de los ambientes** | (con la leyenda de acabados de las zonas) cada zona: área, perímetro y el código del piso, pared, cielorraso, zócalo y umbral |
| **Leyenda de acabados** | cada código: el acabado y la cantidad — piso y cielorraso (m²), pared sin los vanos (m²), zócalo sin las puertas (m), umbrales (un) |
| **Pisos, cielos y zócalos de los ambientes** | cada zona, aun sin acabado aplicado: el **contrapiso** (m²), el **cielo** bajo losa (m²), el **zócalo** sin las puertas (m) y el perímetro |
| **Piezas lineales** | en metros: **dinteles**, **contradinteles**, **alféizares**, **umbrales** y **mochetas** (por espesor de muro); de la cubierta, **cumbreras**, **limatesas y limahoyas**, **canalones**, **babetas**, **remate del pretil** y **aleros**; y las **barandas** (por altura) |
| **Escaleras** y **Rampas** | la forma, las contrahuellas o la pendiente, las huellas (m²) y el hormigón (m³) |

**Cómo mide** (para que lo compruebe):

- **Qué es exterior y qué es interior.** La cara que da hacia fuera del contorno de los muros es
  exterior; la de dentro, interior. Muro en medio de la casa: las dos interiores. Cerco suelto: las dos
  exteriores.
- **La cara interior se detiene en el fondo de la losa** — es la altura libre. La exterior va hasta el
  tope (el borde de la losa también se revoca). El hastial sube inclinado hasta el agua del tejado, como
  en el corte.
- **Muro en T:** la cara termina donde toca el otro muro, y el pedazo común cuenta una sola vez.
- **Pilar, viga y losa** salen de la mampostería (la prioridad de material), y donde los tres se cruzan
  — en la esquina, en el tope — el pedazo cuenta **una vez**. La viga no cuenta el tramo dentro del
  pilar; la losa no cuenta el pilar ni la viga.
- **Acabados por franja:** la cerámica hasta 1,50 m cuenta solo hasta 1,50 m, recortada por la ventana
  que pasa por ella.
- **Mocheta:** los dos laterales y el tope de cada vano (puerta y ventana), en el espesor del muro — en
  metros en las piezas lineales y en m² en el revoque. Debajo de la ventana va el **alféizar**, pieza aparte.
- **Dintel y contradintel:** el ancho del vano más **30 cm de cada lado**. El dintel solo donde el vano no
  llega al tope del muro; el contradintel solo en las ventanas (con antepecho). El traslapo queda grabado
  en el proyecto (`quantitativos.transpasse`, en mm); el campo para cambiarlo en la ventana llega con la
  próxima ronda de la interfaz. Su **hormigón**: el largo × el espesor del muro × **10 cm** de alto (la altura
  queda en el proyecto: `quantitativos.alturaVerga` y `alturaContraverga`, en mm) — en la tabla de hormigón
  y en una columna de las piezas lineales.
- **Pilar aparente:** solo las caras del pilar que quedan **fuera** del muro (el pilar embutido, al ras de
  la cara, ya está en la cara del muro).
- **Cielo:** el área de la zona cuando hay **losa encima** — la de cielo raso del piso o la de piso del de
  arriba. Sin losa (cielo bajo el tejado), el cielo queda por cuenta del acabado de cielorraso.
- **Cubierta:** la **cumbrera** es la arista horizontal entre dos aguas; **limatesa y limahoya**, las
  inclinadas, en la medida real; la **babeta** corre donde la teja toca el pretil sin canalón; el **remate
  del pretil** y el **alero** por los lados del contorno.
- **Baranda:** el largo del camino — en la escalera, el inclinado.

**La regla de los vanos** (la casilla en la ventana): activada, el vano de **hasta 2 m² no se descuenta**
del área a revestir; por encima de eso, se descuenta solo lo que pasa de 2 m² (el criterio usual de las
tablas de composición: el mocheta compensa el vano pequeño). Desactivada, todo vano sale entero. La
elección queda grabada en el proyecto y vale para la ventana, para el CSV y para la tabla en el plano.

**Sumar:** el proyecto entero o un solo piso.

**CSV** descarga la planilla simple: abre directo en **Excel** en portugués (columnas separadas por
punto y coma, decimal con coma, tildes correctas).

#### El panel de las cantidades

**Documentación ▸ Cantidades…** abre en el **Panel**, que se rehace solo con cada cambio del proyecto:

1. Arriba, **Sumar**: el proyecto entero o un piso.
2. Los **números grandes**: área de los ambientes, hormigón, acero, mampostería, revoque de los muros, cubierta y aberturas.
3. Las **barras**: el hormigón y el acero por elemento, el acero por diámetro y el hormigón por piso. Con el mouse encima, el valor y el porcentaje.
4. **Ítems por etapa de obra**: elija la etapa (Cimentación, Estructura, Mampostería, Cubierta, Aberturas, Revestimientos, Pisos,
   Complementos) y vea los servicios, con el código, la cantidad y la unidad.
5. **Haga clic en una línea**: sus elementos quedan **seleccionados en la planta**, encuadrados, y la ventana se recoge a la barra del título.
   **Mostrar el panel** la trae de vuelta. Los de otro piso y los de una capa oculta o bloqueada solo se cuentan en el aviso.
6. La pestaña **Tablas** tiene las tablas de siempre, también separadas por etapa.
7. El **—** recoge la ventana; el **⛶** (o doble clic en la barra del título) la abre en pantalla completa.

#### La planilla de Excel, la planilla de presupuesto y el informe en PDF

1. (Opcional) **Logotipo…** elige la imagen de su empresa, que sale en la portada de la planilla y del informe. Queda guardada en este
   navegador; la **✕** al lado la quita.
2. **Planilla Excel** descarga la planilla con formato: la **portada** (el proyecto, los campos completados de *Información del Proyecto*, el
   resumen general y los enlaces de las hojas), el **resumen** por etapa, los **gráficos** y **una hoja por tabla**, numerada por la etapa, con el
   encabezado fijo, el filtro y el total en fórmula, que acompaña el filtro. Sale lista para imprimir en A4. El contenido está en portugués.
3. **Planilla de presupuesto** descarga **otra** planilla, con las columnas de las que usan el **SINAPI** (las tablas públicas de costos de
   Brasil): ítem, código, banco, descripción, unidad, cantidad, valor unitario, valor unitario con BDI, total y peso. Las cantidades vienen del
   dibujo. Complete las **celdas amarillas** (el **BDI** arriba y el **código**, el **banco** y el **valor unitario** de cada ítem): el total de cada
   etapa, el total general y el peso se calculan solos. El programa no trae códigos ni precios del SINAPI: cambian cada mes y por
   estado. El ladrillo no aparece porque ya es parte de la composición de la mampostería.
4. **Informe PDF** descarga el mismo panel en hojas A4: la portada con los números y las barras, el resumen por etapa y las tablas.
5. **CSV** sigue como antes.

Los tres valen para lo que está en **Sumar**. Los totales de Excel suman las líneas ya redondeadas: pueden diferir de la ventana en una unidad
en el último decimal.

#### Insumos y precios: el costo de la obra

El programa calcula **cuánto cemento, cal, arena y grava** gasta cada servicio, por las **dosificaciones**, y el **costo de los insumos**
(solo el material, con las pérdidas; sin la mano de obra y sin el BDI) por los precios que usted da. Los precios quedan **en el proyecto**.

**Los precios de los materiales:**

1. Abra **Opciones ▸ Insumos y Precios…** (o el botón **Insumos y Precios…** arriba en el panel de Cantidades).
2. En la pestaña **Materiales**, escriba el precio de compra de cada uno, en la unidad en que se compra: la **bolsa** de cemento y de cal, el
   **m³** de arena fina, media y gruesa y de grava, la **barra de 12 m** de cada diámetro de acero, el **millar** de cada ladrillo o bloque
   usado en los muros y el **m³** del hormigón premezclado. Al lado aparecen la cantidad del proyecto (ya con la pérdida) y el total.
3. En la pestaña **Ítems por unidad**, lo que se compra listo: la **teja por m²** de techo, la **canaleta** y la **babeta por metro** (el
   mercado cobra por metro, por el corte de la chapa: cada ancho de babeta es una línea), la cumbrera, la losa prefabricada por m², los
   acabados por m², el zócalo y el revestimiento de piso.
4. **OK** graba en el proyecto. **Cancelar** desiste. **Usar como predeterminado en este equipo** guarda los precios y las dosificaciones
   en el navegador: los proyectos que todavía no tienen los suyos pasan a usarlos.

**Las dosificaciones** (pestaña **Dosificaciones**): en volumen de material seco, como en la obra. De fábrica:

| Servicio | Dosificación | Por bolsa de cemento |
|---|---|---|
| Salpicado (5 mm) | 1 : 3 (cemento : arena gruesa) | 6 baldes de arena gruesa |
| Mortero de asiento | 1 : 2 : 8 (cemento : cal : arena media) | 4 baldes de cal, 16 de arena media |
| Revoque (capa única) | 1 : 2 : 8 (cemento : cal : arena fina) | 4 baldes de cal, 16 de arena fina |
| Contrapiso sobre el suelo | 1 : 4,5 : 4 (cemento : arena gruesa : grava) | 9 baldes de arena gruesa, 8 de grava |
| Regularización del piso | 1 : 3,5 (cemento : arena gruesa) | 7 baldes de arena gruesa |

El **factor** (1,25 en los morteros, 1,30 en los hormigones) es el volumen seco que da 1 m³ listo. Cambie cualquier número: la columna
**Por bolsa de cemento** (los baldes de 18 L) y el **cemento por m³** se rehacen. **Dosificaciones de fábrica** vuelve a estas (los precios
quedan).

**El hormigón por fck** (pestaña **Hormigón (fck)**): de 15 a 40 MPa. De fábrica, el de 20 MPa es 1 bolsa : 4 baldes de arena gruesa :
5 baldes de grava. De 30 MPa para arriba viene marcado **Premezclado** (comprado listo, por el precio del m³); desmárquelo para hacerlo en la
obra. La NBR 6118 acepta 20 MPa en el hormigón armado solo en ambiente rural o seco; en la ciudad pide 25 MPa.

**El fck de cada pieza:** en las **Definiciones** de la viga, del pilar, de la viga de fundación, del cabezal, del pilote, de la losa y del
dintel de la abertura, **Resistencia del hormigón (fck)**. De fábrica, **20 MPa**.

**Las pérdidas** (pestaña **Pérdidas y bolsas**): cemento y cal 10%, arenas 15%, grava 10%, acero 10%, ladrillos 5%, premezclado 5%; y el peso
de la bolsa de cemento (50 kg) y de cal (20 kg).

**La abertura:** en sus **Definiciones**, **Valor unitario (R$)**: el precio de una unidad, ya con todo lo que lleva para montar (vidrio,
herrajes, marco). **Todas de este tipo** pone el mismo valor en las otras del mismo tipo y medida.
Justo debajo, **Antepecho** (en la ventana) y **Umbral** (en la puerta y el portón), marcados de fábrica: desmarcado, la pieza
sale de las cantidades, del presupuesto y de la leyenda de acabados del ambiente (la ventana que ya trae el antepecho, la puerta
sin umbral). Con varias seleccionadas, vale para todas.

**El acabado:** en la ventana **Acabados y Tramas de imagen**, **Precio por m² (R$)** (el mismo de la pestaña Ítems por unidad).

**Lo que aparece:**

- **En el panel**: la tarjeta **Costo de los insumos**, las barras del costo por etapa, el precio unitario y el total de cada ítem, y el aviso
  **Faltan precios**, con el botón **Informar los precios…**. El ítem sin algún precio queda con **—** (o con * si solo parte tiene precio).
- **En las Tablas**, la etapa **09 Insumos y costos**: los **materiales de la obra** (la cantidad, la pérdida, la cantidad con pérdida, los
  baldes, el precio y el total), el **consumo por servicio** y el **costo por ítem**.
- **En la planilla de Excel**: la pestaña **Insumos**, justo después del Resumen, con la pérdida y el precio de cada material en las **celdas
  amarillas**; el Resumen gana el precio unitario y el total **por fórmula**: cambie un precio en Excel y el Resumen y el total se rehacen.
- **En la planilla de presupuesto**: la misma pestaña **Insumos**, y el **valor unitario** de cada ítem ya viene de ella (solo el material).
- **En el informe PDF**: la tarjeta del costo y el resumen con el precio unitario y el total. Sin ningún precio, el informe sale solo con las
  cantidades, y el aviso lo dice.

El muro sin el **ladrillo o bloque** elegido (Definiciones del muro) no tiene cómo contar los ladrillos ni el mortero de asiento: la ventana
avisa.

**Donde falta precio, en amarillo:**

- En la ventana **Insumos y Precios…**, cada pestaña muestra cuántos precios faltan (el número naranja junto al nombre) y las líneas que
  tienen cantidad en el proyecto y todavía no tienen precio quedan en amarillo. Escrito el precio, la línea sale del amarillo y el número
  baja. La abertura sin valor aparece en amarillo en la pestaña Ítems por unidad, con el recordatorio de que el valor está en sus Definiciones.
- En las **Definiciones** de cada elemento (muro, puerta, ventana, losa, techo, pilar, viga, viga de fundación, cabezal, pilote, escalera), la
  sección **Presupuesto** lista los precios que entran en su costo: el cemento, la cal, las arenas y la grava de las dosificaciones, el acero
  de los diámetros, el ladrillo, la teja, la canaleta, la babeta, el zócalo, el umbral, el alféizar, la losa prefabricada, los acabados.
  Faltando alguno, el título de la sección queda en amarillo con el sello **falta precio** y la sección ya abre desplegada. Los precios
  escritos ahí valen para todo el proyecto (los mismos de la ventana Insumos y Precios); el botón **Insumos y Precios…** abre la ventana.
- En el **panel**, la tarjeta del costo dice cuántos precios faltan y las celdas de los ítems sin precio quedan en amarillo; **Informar los
  precios…** abre la ventana directo en la pestaña del primero que falta.

**En el plano:** abra el plano y, en el **Mapa de vistas**, elija **Cantidades — Acabados** (u otra) e
**Insertar en la hoja**. La tabla entra como una vista: arrástrela para posicionarla, **Supr** la quita.
En el panel, elija el **piso** que suma y la **altura del texto**; crece junto. **Se rehace sola** cuando
el proyecto cambia (y cuando deshace), y sale en el PDF. Todas las tablas entran — también las piezas
lineales, los pisos y cielos, los acabados de los ambientes, la leyenda, las escaleras y las rampas.

## Organizar el dibujo

Capas, sobreposición gráfica y el grosor de las líneas por escala.

### Capas

**Alambre (como en Archicad):** marque **Alambre** en la capa: en 3D, lo que está en ella muestra solo sus aristas, y la puerta y la ventana van con el muro. Sirve, por ejemplo, para ver pilares, vigas y losas a través de los muros: ponga los muros en una capa, marque Alambre y haga clic en **Guardar como nueva** para guardarlo como una combinación (ej.: *03 - ESTRUCTURA*). La combinación guarda el Alambre; la planta, las secciones y los alzados no cambian. En 3D, el clic atraviesa lo que está en alambre.

Haga clic en **Capas**, arriba, al lado de la unidad. Se abre una ventana flotante — arrástrela por la
barra del título para quitarla de delante del dibujo, y ciérrela en la **✕**.

**Cada elemento está en una capa.** Los nuevos ya nacen en la capa de su tipo, como en Archicad:

| Elemento | Capa estándar |
|---|---|
| Muros | Muro |
| Cotas | Cotas |
| Textos | Textos |
| Tramas | Tramas |
| Líneas, polilíneas, rectángulos, círculos, elipses, arcos | Documentación (Dibujo 2D) |
| Líneas de corte | Cortes |
| Zonas | Zonas |
| Losas | Losas |
| Tejados | Tejados |
| Bloques sobre pilotes y brocas | Cimentación |

**Las puertas y ventanas quedan en la capa del muro** donde están. Para cambiar la capa de un elemento
que ya existe, selecciónelo y cambie el campo **Capa** arriba del panel derecho (vale para todos los
seleccionados). Para cambiar dónde nacen los **próximos** elementos, use *Capa de los elementos nuevos*,
al final de la ventana.

En la lista de capas:

- **Visible** desmarcado — la capa **desaparece** de la planta, los cortes, las fachadas y el **3D** (también de la referencia del
  SKETCH), como en Archicad; el elemento que corta a otro en una Operación de Elementos Sólidos sigue cortando aunque su capa esté
  oculta. No se
  selecciona y no atrae el osnap. El botón de arriba queda **Capas •** para recordar que hay algo
  oculto. Si dibuja algo que nace en una capa oculta, un aviso explica por qué no apareció.
- **Bloq.** marcado — la capa **aparece** y atrae el osnap, pero sus elementos **no se pueden
  seleccionar** (bueno para no tocarlos sin querer).
- El nombre se puede editar allí mismo. **Capa nueva** crea otra.
- **✕** borra la capa: sus elementos **no se borran**, pasan a la capa **General** (que no se borra).

**Las combinaciones de capas** guardan, con un nombre, qué capas están visibles y bloqueadas. Ya vienen
**Completa** (todo visible) y **Solo construcción** (muros y cortes). Elija la combinación en la lista de
arriba o en la ventana y las capas cambian de una vez. Si tocó una capa después de eso, la combinación
pasa a ser **Personalizada**; entonces:

- **Actualizar** graba el estado actual en la última combinación elegida;
- **Guardar como nueva** crea una combinación con el nombre que escriba;
- **Borrar** quita la combinación elegida (las capas no cambian).

Mostrar, ocultar, bloquear y cambiar de combinación entran en el **Ctrl+Z**, y todo se guarda junto con
el proyecto.

### Zoom: ver el dibujo entero o solo una parte

Los controles de zoom están en la **barra de abajo** y en **Vista ▸ Zoom**, como en Archicad. Valen en la planta, el corte, la fachada y la lámina. En el 3D y el SKETCH queda solo **Ajustar**.

| Botón | Comando | Qué hace |
|---|---|---|
| **−** y **+** | Reducir y Ampliar (teclas **−** y **+**) | aleja y acerca. La tecla actúa alrededor del cursor; el botón, alrededor del medio de la pantalla |
| **Ventana** | Zoom por Ventana | usted arrastra un rectángulo alrededor de lo que quiere ver |
| **Ajustar** | Ajustar a la Ventana | pone el dibujo entero en la pantalla, sin lo que quedó perdido lejos. **Dos clics en el botón del medio del mouse** hacen lo mismo |
| **‹** y **›** | Zoom Anterior y Zoom Siguiente | vuelven y avanzan entre los últimos 20 zooms de la vista abierta |

**Para ver un dibujo grande entero:**
1. Haga clic en **Ajustar**, en la barra de abajo.
2. Si algo perdido lejos no aparece, siga alejando con la rueda del mouse. Aleja hasta 1 píxel por cada 10 km.

**Para ampliar una parte del dibujo:**
1. Haga clic en **Ventana**. El botón se enciende y el cursor cambia.
2. Arrastre un rectángulo alrededor de lo que quiere ver y suelte. **Esc** desiste.
3. Para volver, haga clic en **‹** (Zoom Anterior).

**Dibujo grande.** Demasiado lejos para leer, el texto no se dibuja, y un bloque menor que un píxel se vuelve un punto. Esto vale solo en la pantalla: la lámina, el PDF, el DXF, el DWG y el SVG salen con todo.

### Sobreposición Gráfica (el dibujo con otros colores, tramas o sin algunos elementos)

Como la *Sobreposición Gráfica* de Archicad. Cambia **solo el dibujo** — el proyecto no cambia: el muro sigue
con su trama, el dibujo 2D sigue allí; la sobreposición solo decide **cómo salen** en la pantalla y en el plano.

**Dónde está:** en la **barra de abajo**, justo después de la posición del cursor — el botón **Sobreposición** (abre la ventana) y la lista
con la combinación que usa la pantalla (**Sin sobreposición**, al principio).

**Las piezas:**
- una **regla** dice *a quién* (el criterio) y *qué cambia* (el efecto);
- una **combinación** es una lista de reglas con nombre ("Projeto Legal", "Estrutura em destaque") — es la que
  se elige en la pantalla y en cada vista del plano.

Todo proyecto ya viene con cuatro combinaciones listas:

| Combinación | Qué hace |
|---|---|
| **Projeto Legal** | los muros cortados en negro sólido, en la planta y en el corte |
| **Estrutura em destaque** | pilares y vigas en rojo (trama y líneas) |
| **Fundação (pilares, baldrames, blocos e brocas)** | para la planta de la Cimentación: los pilares cortados con la trama de líneas a 45° en rojo, las vigas de cimentación en negro, los bloques y pilotes en gris (desde el 09/12/2026; los criterios Pilares, Vigas y Bloques y pilotes también sirven en sus reglas) |
| **Planta de forro** (planta de techo) | el mobiliario oculto, las molduras del techo en línea llena azul, las vigas en línea llena y los muros cortados en gris oscuro (desde 12/12/2026) |
| **Apresentação (sem cotas e sem 2D)** | oculta las cotas y el dibujo 2D |
| **Apresentação colorida** | el **estilo Presentación**: el piso de cada zona, la sombra de las paredes y el mobiliario en color, con las paredes en negro y sin cotas (vea abajo) |

**Estilo Presentación (sin IA, desde el 19/11/2026):** la planta de presentación en color hecha por el propio ARKITETUS, gratuita y
vectorial: nítida en cualquier escala, directo a la lámina, el PDF y el SVG. Ya conoce cada zona y cada mueble:
- **el piso de cada zona** por su nombre: tablas de madera en dormitorio, suite, escritorio y vestidor; porcelanato 60 × 60 en sala, hall
  y circulación; cerámica 30 × 30 en baño, toilette y lavadero; cerámica 45 × 45 en la cocina; deck en balcón y quincho; hormigón en el
  garaje; piedra en vereda y patio; césped en el jardín y el área permeable; agua en la piscina. La pieza y la tabla tienen el tamaño real
  (la tabla, 12 cm). Para elegir otro piso en una zona: seleccione la zona y, en su panel, cambie **Piso en la Presentación** (por defecto
  **Automático (por el nombre)**). Desde el 09/12/2026 la lista tiene también **todos los acabados** (los del proyecto y los del
  programa, que entran en la biblioteca del proyecto al elegirlos) y **todas las tramas de imagen** (las del proyecto, como las que usted
  creó en *Acabados y Tramas de imagen*, y las del programa): el piso sale con la trama o la imagen de ellos, en su tamaño;
- **los ambientes integrados** (desde el 19/11/2026): zonas que se tocan sin pared entre ellas (la sala y la cocina abiertas, la
  circulación) son un solo ambiente y reciben el **mismo piso**, el de la zona mayor (o el elegido en **Piso en la Presentación** en una
  de ellas). El despiece sigue de una zona a la otra, sin escalón en el límite;
- **la sombra de las paredes** en el piso, hacia abajo y a la derecha (la luz de arriba a la izquierda), y la sombra de cada mueble;
- **el mobiliario en color**, visto desde arriba: cada mueble con el color de sus materiales (madera, tela, loza, acero), con la luz por la
  inclinación de cada cara, y el trazo de siempre encima. Vale para el mobiliario de la biblioteca y para el objeto importado.

**Paso a paso — la planta de presentación:**
1. Dibuje las **zonas** (herramienta **Zona**) con los nombres de los ambientes, y ponga el mobiliario.
2. En la **barra de abajo**, en la lista de la Sobreposición Gráfica, elija **Apresentação colorida**. La planta se redibuja al instante.
3. En la lámina: en *Vistas en esta hoja*, elija **Sobreposición: Apresentação colorida** en la vista de la planta. Así la misma planta
   sale en color en una hoja y en blanco y negro en otra. El PDF sale igual, vectorial.
4. Para usar el estilo en una combinación suya: en la ventana **Sobreposición**, elija la combinación y marque **Estilo Presentación (piso
   por zona, sombras y mobiliario en color)**. Sus reglas siguen valiendo (por ejemplo, ocultar las cotas).

En el **DXF** van los pisos (como HATCH, con el patrón); la sombra y los colores de los muebles quedan solo en pantalla, lámina, PDF y SVG
(el CAD sigue con el símbolo de siempre). Diferencia con Archicad: allí el mismo efecto se arma con reglas de Sobreposición Gráfica por zona
y superficies; aquí es una sola casilla, y el piso sale del nombre de la zona.

**Paso a paso — usar una combinación en la pantalla:** en la barra de abajo, elija en la lista (por ejemplo
**Projeto Legal**). La planta, los cortes y las fachadas se redibujan al momento. **Sin sobreposición** vuelve a
lo normal. **Ctrl+Z** deshace el cambio.

**Paso a paso — crear una combinación suya** (por ejemplo, "Cercos en gris"):
1. Haga clic en **Sobreposición** (barra de abajo): se abre la ventana en **tres pasos numerados** — **1 Combinaciones**
   (la lista, a la izquierda), **2 Reglas de la combinación** (en orden, cada una con la muestra del color y de la trama;
   el clic en el nombre abre la regla) y, abajo, **3 Regla**: lo que **toma** (tipo, capa, nivel, ID) y lo que **hace**
   (esconder, el color de las líneas, las tramas). Arriba, la franja azul dice lo que está **en la pantalla ahora**, con
   **Usar en la pantalla** y **Pantalla sin sobreposición**; la explicación entera queda en **Cómo funciona**, al pie de la ventana.
2. **Nueva** (a la izquierda) crea la combinación; escriba su **Nombre**.
3. **Nueva regla** (abajo) crea una regla y ya la pone en la combinación. En el editor:
   - **Nombre de la regla**;
   - **Criterio** — la regla toma el elemento que tiene **todo** lo que esté lleno: **Tipo** (muros, losas,
     cubiertas, pilares y vigas, puertas y ventanas, zonas, tramas, dibujo 2D, textos, cotas — o cualquier
     elemento), **Capa**, **ID del elemento contiene** (el ID del panel del elemento; "Muro" toma "Muro de
     divisa") y **Piso**;
   - **Efecto** — cada línea tiene la casilla que la activa, la elección del patrón en el medio y el **color**
     siempre en la columna de la derecha: **Ocultar**; **Color de las líneas**; **Trama de corte** (patrón,
     color y, abajo, el **Fondo**); **Trama de superficie** (un **patrón** con color — por ejemplo *Líneas a 45°*
     en rojo — o la trama de un **acabado** de la biblioteca, como *Cerámica 30 x 30* o *Porcelanato 60 x 60*,
     que ya viene con el tamaño de la pieza y su color; el color al lado cambia solo el color).
4. Para poner en la combinación una regla que ya existe: elíjala en la lista debajo de las reglas y
   **Agregar**.
5. El **orden** importa: **la regla de arriba manda** — si dos reglas toman el mismo elemento y dicen cosas
   diferentes, vale la de arriba. Use **↑** y **↓**. La casilla de cada regla **la activa y desactiva** solo en
   esta combinación; la **✕** quita la regla de la combinación (sigue existiendo).
6. **Usar en la pantalla** activa la combinación en la pantalla; **Pantalla sin sobreposición** la desactiva.

**En el plano, cada vista con la suya:** en *Vistas en esta hoja*, cada vista tiene la lista **Sobreposición:
como en la pantalla / ninguna / (una combinación)**. Así la misma planta puede salir en dos vistas — una en
color, otra con los muros en negro para el municipio. Vale también en el PDF, el SVG y el DXF del plano.

**Qué alcanza cada efecto:**

| Efecto | Dónde aparece |
|---|---|
| Ocultar | el elemento desaparece de la planta, del corte y de la fachada (el muro oculto lleva sus puertas y ventanas). Las cotas sujetas a él siguen midiendo bien |
| Trama de corte | muros, losas, cubiertas, pilares y vigas — en la planta y en el corte; y las tramas 2D |
| Trama de superficie | la cara **vista**: la de la **losa** y la de la **cubierta** en la planta; la del **muro** en las fachadas y en la parte vista del corte (las dos caras, por encima de los acabados); y las tramas 2D |

**Ejemplo — un piso distinto en cada losa:** dé a las losas un **ID del elemento** ("Piso sala", "Piso quarto").
Cree dos reglas de **Tipo: Losas** — una con *ID del elemento contiene: sala* y **Trama de superficie: Cerámica
30 x 30**, otra con *quarto* y **Porcelanato 60 x 60** —, ponga las dos en una combinación y úsela en la
pantalla (o en una vista del plano).
| Color de las líneas | el contorno de muros, losas, pilares y vigas en la planta; en el corte, el contorno de lo que se cortó; el dibujo 2D, los textos y el nombre de las zonas |

Detalles:
- Las combinaciones y reglas quedan **en el proyecto** (se guardan con él). Borrar una combinación no borra las
  reglas; **Borrar** en el editor quita la regla de todas las combinaciones.
- La sobreposición no cambia el **3D** ni las **cantidades**.
- Diferente de las **Capas**: la capa oculta por grupo y vale también para seleccionar; la sobreposición cambia
  la **apariencia** por tipo, capa, ID y piso, sin tocar lo que se selecciona.

### Opciones de Visualización del Modelo (como en Archicad)

Las **Opciones de Visualización del Modelo** dicen **cómo algunos elementos aparecen en la planta**, sin cambiar el modelo: la puerta y la ventana **enteras** (con o sin el **marcador**, el sello), **solo el vano** u **ocultas**, y el **sello de la zona** (el nombre y el área). Quedan en **combinaciones** con nombre, y cada **vista guardada** puede tener la suya: el sello de las aberturas aparece en la vista del *02 Proyecto Legal* y no en la del *01 Estudio Preliminar*, cada una en su escala.

Combinaciones de fábrica: **ARKITETUS Estándar** (todo, como siempre), **01 Estudio Preliminar** (sin los sellos de las aberturas), **02 Proyecto Legal** (con los sellos) y **03 Implantación** (solo los vanos, sin el sello de la zona).

**Cambiar la de la ventana:**
- en la **barra de abajo**, entre la *Sobrescritura* y el *Calco*: la lista al lado del botón **Visualización**; o
- **Documentación ▸ Visualización del Modelo ▸** el nombre de la combinación (la actual tiene el ✓).

**Crear o cambiar una combinación:**
1. **Documentación ▸ Visualización del Modelo ▸ Opciones de Visualización del Modelo…** (o el botón **Visualización** de la barra de abajo).
2. A la izquierda, haga clic en la combinación. **Nueva** hace una copia de ella (dé el **Nombre**); **Borrar** quita la elegida; **Exportar…** graba un `.xml` e **Importar…** trae el `.xml` a otro proyecto.
3. A la derecha, para la **Puerta** y la **Ventana**: **Mostrar la Puerta/Ventana entera** (con **con Marcador** marcado, el sello aparece donde esté activado en la abertura), **Mostrar Solo el Vano** (la abertura en el muro, sin el símbolo y sin el sello) u **Ocultar en las Plantas** (el muro pasa entero; la abertura no se toma en la planta). En la **Zona**: **Mostrar Sello de la Zona**. En el **Detalle**: **Mostrar el Marcador del Detalle** (la región y el círculo con el nombre; vale también en cortes y fachadas: desmarcado en una combinación, la vista de 1:100 que la usa sale sin el marcador).
4. **Aceptar**: la combinación elegida pasa a valer en la ventana. **Cancelar** desiste. Ctrl+Z deshace.

**En una vista guardada:** Navegador ▸ Mapa de Vistas, la vista ▸ **Definiciones…** ▸ **Opciones Visualiz. Modelo:** elija la combinación. Abrir la vista aplica la suya en la ventana; en la **lámina**, la vista puesta a partir de ella usa siempre la suya (la de la ventana puede ser otra). En la lámina, la lista **Visualización** de cada vista (en el panel de la hoja) la cambia solo ahí.

Vale en la pantalla, en la lámina, en el PDF, en el SVG y en el DXF de la planta (el marcador del Detalle también en el corte y la fachada). El 3D y las cantidades no cambian. Las opciones de Archicad para pilar, viga, losa, escalera, barandilla y el nivel de detalle de las bibliotecas todavía no están aquí.

### Grosor de las líneas por escala

El dibujo generado usa **pluma de plano**: línea gruesa en lo que se cortó, fina en lo que se ve, más
fina aún en la trama. El grosor acompaña la escala elegida en **Proyecto ▸ Cortes y fachadas** — en
1:100 todo se afina, para que el dibujo no se cierre:

| Escala | Corte | Visto | Trama |
| --- | --- | --- | --- |
| hasta 1:25 | 0,70 mm | 0,30 mm | 0,15 mm |
| 1:50 | 0,60 mm | 0,25 mm | 0,13 mm |
| 1:75 | 0,40 mm | 0,18 mm | 0,10 mm |
| 1:100 | 0,30 mm | 0,14 mm | 0,08 mm |
| 1:200 o menor | 0,20 mm | 0,10 mm | 0,06 mm |

Basta cambiar la escala: el corte se redibuja con la pluma correcta, y el SVG y el PDF salen iguales.

**En el plano, cada vista usa la pluma de SU escala**: la planta en 1:50 sale con 0,60 mm de corte y la
que está en 1:100 al lado sale con 0,30 mm, en la misma hoja. En la pantalla la línea tiene siempre el
mismo grosor (para que el dibujo sea legible con cualquier zoom); lo que lo convierte en pluma de plano
es la hoja, el SVG y el PDF.

## Planos y entrega

El plano para la municipalidad, el PDF, la información del proyecto y el intercambio con AutoCAD.

### Planos (la entrega)

![El plano A2 municipal: la planta, los cortes, el cuadro de áreas, la leyenda y la carátula, listo para el PDF.](manual/prancha.jpg?v=c0e29e4f)

![El plano A3 solo con la planta, en el maestro vertical.](manual/prancha-a3.jpg?v=73bb020f)

![El plano A3 con los cortes A y C.](manual/prancha-cortes.jpg?v=946ff93d)

![El plano A3 con los cortes B, D y E y la fachada frontal.](manual/prancha-cortes-fachada.jpg?v=8c4996e9)

![El plano A1 del ejecutivo: la cimentación, la planta y el detalle, cada uno en su escala.](manual/prancha-executivo.jpg?v=fc203ea1)

![El plano de las perspectivas: las vistas 3D guardadas, en la hoja.](manual/prancha-perspectivas.jpg?v=497dde6d)

El plano es la hoja que va al municipio. **Apunta** a las vistas del proyecto — no guarda copia de
ningún dibujo. Cambió la planta, el plano ya viene correcto: nada de exportar y rearmar.

**Armar la primera hoja**

1. En el Navegador, en la pestaña **Libro de Diseños**, haga clic en **＋ Lámina**. Nace el *Plano 1*, en A2 horizontal, **en
   blanco** — sin marco y sin sello, para que arme la hoja a su manera (el sello lo dibuja, lo importa en
   DXF/DWG o lo toma de un plano maestro) —, y el panel derecho pasa a ser
   el del plano.
2. El tamaño viene del **Diseño Maestro**. Sin maestro, elíjalo en **Opciones…**, en el Navegador (vea *Libro de Diseños*, abajo).
3. En **Insertar vista**, elija en el **mapa de vistas** — "Planta — Planta baja", "Corte A-A",
   "Fachada sur", una línea para cada piso, cada corte y cada fachada — y la **escala**. Haga clic en
   **Insertar en la hoja**. La vista entra dibujada, en el tamaño que tendrá impresa.
4. **Arrastre la vista** en la hoja para posicionarla. La escala de cada una se cambia en la tabla
   *Vistas en esta hoja*; la **✕** la quita de la hoja.
5. Haga clic en **Información del Proyecto…** y llene los campos — propietario, calle, lote, manzana,
   áreas, proyectista… (vea *Información del Proyecto* justo abajo). Son del **proyecto**, no de la
   hoja: escríbalos una vez y todos los planos pasan a mostrarlos.
6. En **Opciones…**, dé el **nombre** y el **ID** de esta hoja. En el sello, los textos con campos automáticos se
   llenan solos: `{prancha}/{totalPranchas}` se vuelve "02/05", `{escalas}` las escalas usadas en ella,
   `{conteudo}` el nombre de la hoja y `{data}` la fecha de hoy (vea *Información del Proyecto*).
7. Para generar el archivo, abra el **Conjunto Publicador**, en el Navegador: **＋ Conjunto**, el formato **PDF (un archivo)** y **Publicar**. El PDF es **vectorial**, en el
   tamaño y la **orientación** de la hoja (un A2 horizontal sale horizontal), con texto de verdad dentro: se puede
   seleccionar, buscar y ampliar sin borrar. Las láminas salen en el orden del Libro de Diseños; los maestros no entran solos.

**DXF y DWG de la lámina:** salen por el **Conjunto Publicador** (la pestaña de la impresora, en el Navegador): haga clic en **＋ Conjunto**, elija el formato **DXF** o **DWG** y haga clic en **Publicar**.
- **DXF** — la hoja lista para AutoCAD, con el mismo dibujo del PDF, en **milímetros de papel
  (1:1)** y en el formato de **AutoCAD 2004** (AutoCAD, ZWCAD y BricsCAD lo abren). En el CAD, cada cosa
  **sigue siendo lo que era**:
  - la **trama** es un **sombreado** (HATCH) con el patrón del programa dentro del archivo — un clic
    selecciona el sombreado entero, no cientos de líneas;
  - la **cota** es una **cota** (DIMENSION): AutoCAD mide solo, en metros (el estilo *ARK_COTA_50* ya
    trae el factor de la escala de la vista), y estirar la cota en el CAD cambia el número;
  - el **párrafo** es **un MTEXT**, en el orden correcto y alineado (el CAD alinea las líneas con la letra real);
  - el **bloque** insertado es **bloque** (BLOCK + INSERT), con el nombre que tenía;
  - cada cosa va en la **capa del proyecto** (*Parede*, *Cotas*, *Textos*, *Tramas*, *Desenho 2D*…; en el
    corte, *Vista - seccionado*, *Vista - linhas vistas*, *Níveis*; en la hoja, *Prancha - moldura*,
    *Prancha - títulos* y *Selo*), con el **grosor de la pluma** en cada línea (active *Mostrar grosor*,
    el GLN, para verlo) y el color;
  - el discontinuo es un **tipo de línea** (la línea sigue siendo una sola);
  - círculo y arco salen como **CIRCLE** y **ARC**.
  Antes (hasta el 06/10) el DXF era el R12 antiguo: la trama y la cota salían descompuestas en líneas
  sueltas y el párrafo del sello salía línea por línea, desalineado y al revés.
- **DWG** — el mismo dibujo, en **DWG de AutoCAD 2018**, generado por el propio programa. No hay nada que instalar.
- **Abrir DWG**: en **Abrir** (el dibujo se vuelve proyecto) y en **Archivo ▸ Importar…** (el sello
  del plano, la biblioteca de bloques), también se acepta un archivo **.dwg**. Vea *DWG: abrir y generar, sin instalar nada*.

### Por qué no usar "Imprimir" para hacer el PDF

El comando **Archivo ▸ Imprimir la lámina abierta** manda la hoja a la impresión del navegador, y sirve para imprimir de verdad. Si
usted elige allí la impresora **Microsoft Print to PDF**, Windows **rasteriza** el plano (se vuelve una
imagen: se borra al ampliar, el texto deja de ser texto) y usa el **papel de la impresora** — por eso
el A2 horizontal salía vertical. Para PDF use siempre el **Conjunto Publicador**.

**El grosor de las líneas (pluma) sigue la escala de cada vista**, como en un plano de verdad: el muro
seccionado sale con 0,60 mm en 1:50 y 0,30 mm en 1:100; lo que se ve y la trama se afinan junto. Dos
vistas en la misma hoja en escalas diferentes salen cada una con su pluma.

**Zoom:** la **rueda del ratón** hace zoom en la hoja, centrado en el ratón. Va de la hoja entera hasta
el detalle de una letra — lo bastante para leer las cotas y los nombres de los ambientes de una planta
en 1:100 tan de cerca como en la planta del proyecto. **Encuadrar** (o *Encuadrar la hoja*, en el panel)
vuelve a poner la hoja entera en la ventana.

**Mover, Copiar, Rotar y Espejar en la hoja** funcionan en vivo, como en la planta: después del punto
base, el texto o el dibujo 2D **acompaña al ratón** — en Copiar el original queda y la copia se mueve
junto; en Rotar gira mientras usted mueve — y solo queda de verdad en el clic final (**Esc** desiste).
Imprimir o exportar en medio del comando sale con el dibujo como está, sin la vista previa.

**Las vistas tienen fondo transparente**, como en Archicad: se puede apoyar una en la otra y la de
arriba no tapa la de abajo.

**La hoja es la misma pantalla de dibujo del proyecto.** Abrir un plano no abre un visor: abre la hoja
en el lienzo, con todo lo que ya usa en la planta:

- **Zoom y desplazamiento**: rueda del ratón, **espacio** o botón central para arrastrar, y *Encuadrar
  la hoja* en el panel;
- las herramientas de **Dibujo 2D** (Línea, Polilínea, Rectángulo, Círculo, Elipse, Arco) y **Texto**
  dibujan en **milímetros de papel**;
- **osnap** (extremos, medios, centro, perpendicular, nearest), **ortogonal**, **polar**, **líneas guía**
  y **medida escrita** — dibujar el cuadro del sello con 180 × 44 mm es escribir 180 y 44;
- **selección** por clic, Shift y ventana; **grips** para estirar; **Mover, Copiar, Rotar, Espejar**,
  **Trim**, **Extend**, **Fillet**; **Supr** borra; **Ctrl+Z** deshace;
- hacer clic en un dibujo muestra sus **propiedades** en el panel derecho, como en la planta.

Lo que dibuja en la hoja queda **en la hoja** (no va al proyecto), y lo que está en el proyecto aparece
en las vistas. Cambiar de pestaña guarda todo solo.

Detalles de la hoja que vale la pena saber:

- el **cursor** es la misma cruz de la planta, y el pie muestra la posición **en milímetros de papel**;
- al abrir la hoja, la herramienta vuelve a **Seleccionar** — muro, abertura, losa y tejado son del
  proyecto: elegir uno de ellos lo lleva de vuelta a la planta;
- **Cota** y **Trama** también funcionan en la hoja (la trama dentro de un rectángulo dibujado, por
  ejemplo);
- si seleccionó una línea, texto o cota de la hoja, el panel derecho muestra **sus propiedades**; sin
  nada seleccionado (Esc), vuelve el panel del plano;
- **Vista ▸ Encuadrar** encuadra la hoja entera; para llevar la hoja afuera, el **Conjunto Publicador** (PDF, DXF, DWG o SVG);
- cambiar de piso, **Abrir** o **Nuevo** cierran la hoja y vuelven a la planta — sin mezclar nada.

**Insertar vistas sin apilar:** cada vista nueva va al **primer lugar libre** de la hoja — de arriba
abajo, de izquierda a derecha, sin tocar las otras vistas (con su título) ni la estampilla importada. Si
no cabe sin quedar encima de otra, entra en la esquina y el programa **avisa**: arrastre, reduzca la
escala o elija una hoja mayor.

**Las vistas en la hoja** se dibujan del modelo a cada apertura, con fondo transparente — una no tapa a
la otra. **Haga clic en una vista** (en un área sin dibujo 2D encima) para seleccionarla y **arrastre**
para posicionarla; con ella seleccionada, el panel muestra **X e Y** para escribir la posición exacta.
La escala se cambia en la tabla *Vistas en esta hoja*; **Supr** (o la ✕) quita la vista de la hoja y
**Ctrl+Z** la trae de vuelta.

**Mover varias vistas a la vez, con la distancia exacta (y apoyar un punto de ellas en la línea guía):**
1. Seleccione las vistas: haga clic en una y **Shift**+clic en las otras, o pase la **ventana de selección**
   alrededor de ellas (la ventana toma las vistas por el marco).
2. Pulse **M** (Mover). Haga clic en el **punto base** — el osnap toma **cualquier punto del dibujo de la
   vista**: la esquina de un muro cortado, la línea del piso, una línea de la fachada, una esquina de la planta.
   En la planta, **todo lo que ella dibuja** atrae: pilares, vigas de fundación, bloques y estacas, la retícula
   (las líneas y el centro de las burbujas), cotas, puertas y ventanas, líneas 2D — por eso la planta de
   **Fundación** (sin muros) también se toma por la esquina de un pilar. La propia vista seleccionada atrae en el
   punto base; después de él, anda con el cursor y ya no atrae. Las **líneas guía** de la hoja también se
   alinean en cualquier línea recta del dibujo de las vistas.
3. Haga clic en el destino — cerca de una **línea guía** se pega a ella — o **escriba la distancia**: en la hoja
   es en **mm de papel** (`25` Enter = 25 mm en la dirección del ratón; con el **ortogonal** activado, solo en x o
   solo en y; **Tab** pasa al ángulo).
4. Las vistas se mueven juntas, con todo lo documentado en ellas. **Ctrl+Z** deshace.

Arrastrar con el ratón también lleva **todas** las vistas seleccionadas. En la hoja, todo lo que se escribe es en
**mm de papel** (el cursor, en el pie, también muestra mm).

**Dos plantas del mismo piso, cada una con sus capas** (por ejemplo, una completa y otra sin cotas),
como los mapas de vista de Archicad:

1. En la ventana **Capas**, oculte la capa *Cotas* y grabe una **combinación** nueva, por ejemplo "Sin
   cotas". Vuelva a la combinación *Completa* en la pantalla si quiere.
2. En el plano, inserte la **Planta — Planta baja** dos veces (o seleccione la vista y haga clic en
   **Duplicar la vista**).
3. En *Vistas en esta hoja*, cada vista tiene dos líneas:
   - su **nombre** en la hoja — escriba, por ejemplo, "Planta Baja Completa" en una y "Planta Sin Cotas"
     en la otra (borrando el nombre, vuelve el del mapa de vistas);
   - la **escala** y la **combinación de capas** con que se dibuja: elija *Capas: Sin cotas* en la
     segunda. *Capas: como en la pantalla* sigue lo que la pantalla muestra en el momento.

La combinación vale **solo para esa vista**: la pantalla y las otras vistas no cambian. La vista nueva
ya nace con la combinación que esté activa en la pantalla — ocultar una capa después, trabajando en la
planta, no la toca. Vale también para cortes y fachadas.

**Marco (el discontinuo de la vista):** con la vista seleccionada aparecen **cuadraditos azules** en las
esquinas y en el medio de los lados. **Arrastre un cuadradito para recortar** la vista — para mostrar
solo parte de la planta o quitar las marcas de corte que ensanchan el marco. La **escala no cambia** y
el dibujo **queda en su lugar**: solo la ventana por donde aparece crece o encoge. El recorte queda
sujeto al dibujo, así que sigue mostrando el mismo pedazo cuando el proyecto cambia. En el panel de la
vista seleccionada:

- **Ancho** y **Alto del marco** (mm de papel) para escribir;
- **Marco en el dibujo entero** deshace el recorte;
- **Imprimir el marco** pone una línea fina alrededor de la vista (sin ella, el discontinuo solo aparece
  en pantalla).

El recorte vale también en el **PDF**.

**Título de la vista (nombre y escala):**

- **arrastre el título** con el ratón adonde quiera — solo él se mueve, la vista queda;
- en el panel: **Altura del nombre** y **Altura de la escala** (mm impresos), **Fuente del nombre** y **Fuente de la escala** (cada una con su fuente; el primer clic en el campo trae las fuentes de su sistema, **⌕** las lee de nuevo; vacío = la fuente del proyecto, *Opciones ▸ Fuente de los textos…*; el nombre y la escala siempre alineados a la izquierda), **X** e **Y** del título a
  partir de la esquina inferior del marco, **Mostrar el título**, **Mostrar la escala debajo** y
  **Nombre en mayúsculas**;
- **Título en el lugar estándar** trae el título de vuelta debajo del marco, manteniendo los tamaños.

**Dibujar en el borde de la hoja:** los **bordes del papel** (y el marco estándar, cuando
está activado) atraen el osnap como cualquier arista — esquina, medio del lado y cualquier punto de la
línea. Con esto, una línea dibujada junto al borde sale **exactamente** sobre él. Para tener el borde
marcado en pantalla, ponga una **línea guía** en él (vea *Líneas guía*).

**Marco estándar:** la hoja nueva viene en blanco. Si quiere el marco simple, marque **Mostrar el marco en los márgenes**
en **Opciones…**. Sigue los márgenes del maestro; sin margen, queda a 10 mm del borde.

**Sin sello estándar (03/10):** el programa ya no dibuja un sello propio, ni tiene la opción *Mostrar el
sello estándar* o los campos *Contenido de la hoja* y *Fecha de esta hoja*. El sello de la municipalidad
es **suyo**: dibújelo en la hoja, **importe el DXF/DWG** o haga un **Diseño Maestro** y úselo en todas las
hojas. Los textos del sello con `#Proprietário 1`, `{prancha}`, `{escalas}`, `{conteudo}` (el nombre de
la hoja) y `{data}` (la fecha de hoy) se siguen llenando solos.

### Información del Proyecto (los campos que muestran los textos)

Como la *Información del Proyecto* de Archicad: una lista de campos que vale para el **proyecto
entero**, y un texto que muestra el valor del campo en cualquier plano.

**Abrir:** el botón **Información del Proyecto…** en el panel del plano (o en **Proyecto**, al final del
panel derecho) abre la **ventana flotante** — se arrastra por la barra del título. Cada línea tiene el
**nombre del campo** y, delante, el **valor**. Los campos que el proyecto nuevo ya trae (sus nombres son
datos del proyecto, así que mantienen los nombres brasileños; desde el 30/11/2026, la lista del `INFORMAÇÕES_DO_PROJETO.xml` del usuario): Proprietário 1, CPF 1, Proprietário 2, CPF 2, Rua, Lote, Quadra, Bairro, Inscrição Cadastral, Zona, Área do Terreno, Área Fechada, Área Aberta, TXT Área Aberta, Área Total, Área Permeável, Taxa Permeável, Taxa de Ocupação, Alvará Numero, Endereço Numero, Projetista, Esquina, SEI Numero, Alvará Ano, % Livre Terreno, Área Impermeável y Área Livre Terreno. Los proyectos anteriores siguen con su lista. Renómbrelos como quiera.

**Usarlo en un texto (el ejemplo del Área do Terreno):**

1. En el plano, con la herramienta **Texto**, escriba `Área del terreno:` — es la etiqueta, queda como está.
2. Delante de ella, otro texto: `#Área do Terreno` — el **#** y el nombre del campo.
3. Abra **Información del Proyecto…**, escriba el valor delante de *Área do Terreno* (por ejemplo
   `50,00 m²`) y haga clic en **OK**.
4. El texto `#Área do Terreno` pasa a mostrar **50,00 m²** — en pantalla, en el PDF y en todos los
   planos que tengan ese texto. Cambió el valor en la ventana, cambian todos.

Detalles: mayúsculas y minúsculas no importan (`#área do terreno` también vale); el texto puede tener más
cosas alrededor (`Área: #Área do Terreno m²`); mientras el campo está **vacío**, el texto sigue
mostrando `#Área do Terreno`, para que vea lo que falta llenar. Vale también para textos de la
**planta**. En la hoja, además de los campos, valen **{prancha}**, **{totalPranchas}**, **{conteudo}**,
**{escalas}** y **{data}** (número del plano, total de planos, nombre de la hoja, escalas y fecha de hoy), que salen de
la propia hoja — y los textos antiguos con `{rua}`, `{obra}`… siguen funcionando.

**El Texto Automático de la hoja** (como el de Archicad): en un texto de la lámina o del Layout Maestro, `#Escala` muestra las escalas
de los dibujos de la hoja (`1:75, 1:100`, sin repetir, de la menor a la mayor; la tabla y la vista 3D no cuentan), `#Número de Leiaute`
la posición de la hoja en el Libro de Layouts y `#Número de Leiautes` cuántas hay, `#ID de Leiaute` su ID, `#Nome do Leiaute`,
`#Data (Curta)`, `#Data (Longa)`, `#Ano (longo)`, `#Mês (nome)`, `#Nome do arquivo`. En un texto del **maestro**, cada layout muestra su
valor. Sin valor (la hoja sin dibujos) el campo desaparece. **Para insertar sin escribir:** seleccione el texto y, en sus Definiciones,
elija el campo en **Insertar Texto Automático**: va al final del texto (la lista trae también los campos de la Información del Proyecto).

**En la ventana:**

- **Agregar** crea un campo nuevo ("Campo nuevo"): cambie el nombre y escriba el valor. El nombre de
  cualquier campo se puede corregir allí mismo.
- **Quitar** borra el campo de la línea elegida (haga clic en la línea antes).
- **Exportar .xml** graba los campos en un archivo `.xml` **en el formato de Archicad**; **Importar .xml**
  carga un `.xml` exportado de aquí o de la *Información del Proyecto* de Archicad y, **como en Archicad, la
  lista pasa a ser la del archivo**: los mismos campos, con los nombres, el orden y los valores de allá (el campo
  borrado no vuelve, el renombrado viene con el nombre nuevo, el vacío también viene). Del `.xml` del propio
  Archicad, los campos estándar vacíos quedan fuera (exporta decenas), y grafías como "n. pav." y "Caixa dgaua"
  caen en los campos del proyecto. Ejemplo: en un documento, borre y renombre campos, **Exportar .xml**; abra
  otro documento, **Importar .xml** y **OK**: la lista queda igual a la exportada.
- **OK** aplica todo de una vez (un **Ctrl+Z** deshace); **Cancelar**, la **✕** o **Esc** cierran sin
  cambiar nada. **Enter** pasa al valor de la línea de abajo.

Un proyecto anterior, con el cuadro *Datos de la obra* lleno, abre con los valores ya pasados a los
campos nuevos (lo que no tiene campo correspondiente, como Obra o CREA/CAU, se vuelve un campo con el
mismo nombre).

**Importar el sello de AutoCAD (.DXF):** con la lámina abierta, **Archivo ▸ Importar…** ▸ **En la lámina abierta (el sello)** trae un plano listo dentro de
la hoja. En AutoCAD, guarde como **DXF ASCII** (no el binario). También se acepta un **.dwg** (vea *Planos*).

Se abre una **ventana** con lo que vino en el archivo (tamaño, piezas, capas) y cuatro elecciones:

| | |
|---|---|
| **Tamaño** | **1:1 — el tamaño del archivo** (el estándar: un sello de A2 entra midiendo el A2 entero), *Ajustar a la hoja*, mitad o doble |
| **Dónde** | **En las coordenadas del archivo** (el estándar cuando cabe: el sello cae casado con los bordes, como estaba en AutoCAD), en la esquina inferior derecha, o en el centro |
| **Explotar** | activado por defecto: cada línea, arco, texto y trama se vuelve un **dibujo de la hoja**, que se selecciona, mueve, edita y borra uno por uno. Desactivado, entra como **un grupo** (con escala, pluma y posición en el panel) |
| **Capas** | **todas** las capas del archivo se vuelven capas del proyecto, con el color y el estado (la apagada viene oculta); la capa 0 recibe el nombre del archivo |

Lo que el lector entiende: **línea, polilínea (con tramo curvo), polilínea antigua, círculo, arco,
elipse, spline, sombreado (con el patrón del archivo), texto (del tamaño del CAD), MTEXT, cota, directriz,
sólido (relleno) y bloques (INSERT)**, con giro, escala, espejo y repetición, y el color de cada objeto. El **círculo entra como círculo** y el arco como arco (no como una poligonal). El
texto del MTEXT viene **limpio** y **cortado en el ancho correcto**, con las tildes en su lugar (los
archivos de AutoCAD vienen en windows-1252, no en UTF-8). Lo que no sepa leer se cuenta en el aviso ("no
entendí 2 MESH"), sin romper la importación.

Combínelo con la **Información del Proyecto**: escriba un texto encima del sello importado con
`#Proprietário 1`, `#Rua/Av`, `{prancha}` y el llenado sigue siendo automático.

**Libro de Diseños: láminas, maestros y carpetas** (como en Archicad)

Abra el Navegador en la pestaña **Libro de Diseños**. En el árbol están las carpetas, las láminas (cada una con el ID delante y las vistas dentro) y la carpeta **Maestros**. Abajo están los botones y el panel **Propiedades**.

El documento nuevo ya trae seis maestros en blanco: A4, A3 y A2 (NBR), en Vertical y Horizontal. El **A2 (NBR) Horizontal** es el predeterminado. Para poner su sello, haga doble clic en el maestro y dibuje en él. Los proyectos guardados y las plantillas conservan los maestros que tienen.

| Botón | Qué hace |
|---|---|
| **＋ Lámina** | crea un diseño, con el maestro predeterminado |
| **＋ Maestro** | crea un Diseño Maestro y abre sus opciones |
| **＋ Carpeta** | crea una carpeta para organizar las láminas |
| **⚙** u **Opciones…** | abre las opciones del elemento seleccionado |
| **✕** | borra el elemento seleccionado; sin selección, la lámina abierta |

**Crear un maestro con el sello:**

1. Haga clic en **＋ Maestro**. Se abre la ventana **Opciones de Diseño Maestro**.
2. En **Nombre y Tamaño**, escriba el nombre (*A2 MUNICIPIO*), elija el **Tamaño** y la orientación (**Vertical** u **Horizontal**). Al escribir una medida, el tamaño pasa a **Personalizado**.
3. Escriba los **Márgenes**. **Área de impresión** muestra lo que queda. En pantalla, el margen es gris y el área de impresión tiene una línea azul; el margen no recorta lo que se publica.
4. Elija el **Punto de Inserción**: si el tamaño cambia después, el sello queda en el mismo lugar respecto a ese punto. Para un sello en la esquina inferior derecha, elija esa esquina.
5. En **Ver Diseño Maestro**, elija **Debajo del Diseño** (lo normal) o **Encima del Diseño**.
6. En **Colocación de Dibujos**, elija **Ordenar automáticamente los nuevos Dibujos** o **Alinear y asignar Dibujos a una Retícula**. **Configuración de la Disposición…** muestra la dirección y las distancias, o las columnas y filas de la retícula.
7. Marque **Definir como predeterminado para Nuevos Diseños** para que las láminas nuevas nazcan con él. El maestro predeterminado queda subrayado en el árbol.
8. Haga clic en **OK** y dibuje el sello en la hoja: líneas, textos e imágenes, o **Archivo ▸ Importar…** ▸ **En la lámina abierta (el sello)**.

Para que los textos del sello muestren los datos de cada hoja, use `#ID do Leiaute`, `#Nome do Leiaute`, `#Leiaute Mestre`, `#Estado`, `#Código de Estado`, `#Comentário`, `#Modificado por`, `#Verificado por`, `#Aprovado por`, `#Revisão`, `#Descrição da Revisão` y `#Data da Revisão`, además de los campos de la **Información del Proyecto**. Un campo de hoja en blanco no imprime nada.

**Usar el maestro en una lámina.** Elija uno de estos caminos:

- seleccione la lámina y elija el maestro en la lista del panel **Propiedades**;
- arrastre la lámina sobre el maestro, o el maestro sobre la lámina;
- abra **Opciones…** y elíjalo en **Diseño Maestro**.

Todo lo dibujado en el maestro aparece en sus láminas: líneas, textos, bloques, **imágenes** (el logotipo), tramas y cotas. El tamaño de la hoja viene del maestro. Si cambia el tamaño en el maestro, cambian sus láminas. Para editar el sello, abra el maestro: doble clic en el árbol, **Abrir el Diseño Maestro** en el panel de la hoja, o **Documentación ▸ Libro de Diseños ▸ Abrir el Diseño Maestro asignado**.

**Opciones de Diseño** (seleccione la lámina y haga clic en **Opciones…**):

- **Identificación y Formato:** el ID automático sigue el orden del libro; **Personalizar ID** permite escribirlo; **No incluir este Diseño en la Secuencia de ID** saca la hoja de la cuenta. Aquí están también el **Nombre del Diseño** y el **Diseño Maestro**. Sin maestro, la propia hoja elige el tamaño.
- **ID de Dibujos en este Diseño:** prefijo, estilo (1, 01, 001, A, a) y **Empezar en**, o **Continuar** la secuencia de la hoja anterior. El ID aparece en el árbol. Para verlo en el título de la vista, seleccione la vista y marque **Mostrar el ID del dibujo**.
- **Historial de Revisión:** **Nuevo Cambio** añade una línea con el ID y la fecha de hoy; **Añadir Cambio** trae uno que ya existe en otra hoja.
- **Información del Diseño:** Estado, Código de Estado, Comentario, Modificado por, Verificado por y Aprobado por.

**Organizar:** arrastre la lámina sobre una carpeta para ponerla ahí, sobre la mitad superior o inferior de otra lámina para cambiar el orden, y sobre el nombre del proyecto para sacarla de la carpeta. La numeración automática acompaña. Borrar la carpeta no borra las láminas. El doble clic abre.

> [!NOTA]
> Diferencias con Archicad: la lámina puede quedar sin maestro (los proyectos antiguos siguen así); el Historial de Revisión es una lista simple en cada hoja, sin las Emisiones; la carpeta no cambia la numeración (en Archicad, el Subconjunto puede entrar en el ID); la Retícula solo coloca los dibujos, no da el ID por celda; y no se mueve un Dibujo entre diseños por el árbol.

**Qué se actualiza solo:** todo. La vista se recalcula del modelo cada vez que se abre el plano, así que
mover un muro, cambiar una abertura, renombrar una zona o cambiar la pendiente del tejado ya aparece en
la hoja — incluso en los cortes y fachadas, que también se generan del modelo. Lo que el plano guarda de
cada vista es solo **qué vista, dónde en la hoja y en qué escala**.

Los planos quedan dentro del archivo del proyecto (`.ark`): abrir el archivo mañana trae las hojas
armadas, redibujadas del modelo como esté. **Ctrl+Z** deshace lo que se hace en el plano, como en todo
lo demás.

### Exportar el modelo en IFC (BIM): los traductores, para Archicad y Revit

**Archivo ▸ IFC (BIM) ▸ Guardar como IFC…** (o **Archivo ▸ Exportar ▸ El modelo en IFC (IFC4 / IFC2x3)…**) graba el proyecto entero en
**IFC**. Como en Archicad, la ventana pide el **Traductor**: **IFC4 — Archicad y Revit (elementos editables)** (por defecto: muros,
losas, pilares y vigas como **extrusiones**, que Archicad y Revit convierten en **Muro, Losa, Pilar y Viga** nativos; puertas y
ventanas en una **abertura** que agujerea el muro, con su geometría real), **IFC2x3 — Coordination View 2.0** o **IFC4 — Reference
View** (solo malla, para revisar). **Mapeo de Tipo**: **Por Clasificación** o **Por Tipo de Elemento**. **Elementos**: todos o solo los
de capas visibles. Van también los niveles en su cota, las capas, las propiedades, los materiales, la clasificación, las fundaciones,
los objetos y los espacios.

### Importar modelos IFC externos (estructura, hidráulica, eléctrica) y verlos dentro del proyecto

**Archivo ▸ IFC (BIM) ▸ Importar Modelo IFC…** (o **Archivo ▸ Importar…** con un .ifc) trae el modelo de otro programa como **modelo de
referencia**: aparece en 3D y en la planta con los colores de las disciplinas, separado de sus elementos. 1. Elija el archivo.
2. **Disciplinas**: desmarque lo que no quiere (p. ej. solo la estructura). 3. **Filtro de Modelo**: una fila por clase y disciplina.
4. **Niveles del archivo**. 5. **Posición**. 6. **Dejar el proyecto transparente en 3D**. 7. **Importar**. **Archivo ▸ Abrir** con un
.ifc crea un proyecto nuevo con los niveles del archivo. **En 3D**, haga clic en un elemento externo: la tarjeta muestra sus datos y
propiedades, con **Ocultar este elemento**, **Ocultar la clase** y **Solo esta disciplina**. **Archivo ▸ IFC (BIM) ▸ Modelos IFC en el
Proyecto…** gestiona cada modelo (mostrar, opacidad, colores, aristas, planta, posición, disciplinas, clases, niveles, capas, **Recargar…**,
**Borrar**). La combinación de **Sobreposición Gráfica** **Disciplinas del IFC (colores)** pinta cada disciplina. El modelo va comprimido
dentro del archivo del proyecto. Todavía no aparece en cortes, alzados y láminas.

### Clasificación de los elementos (Gestor de Clasificación)

Como en Archicad, cada elemento tiene una **Clasificación** de un **Sistema de Clasificación** (el de fábrica es la **Clasificación
ARKITETUS**), que define su **Tipo de IFC** en la exportación. **Asignar:** seleccione el elemento → Definiciones → **Clasificación y
Propiedades**. **Opciones ▸ Gestor de Clasificación…**: el árbol con **Buscar**, **Nuevo…**, **Duplicar**, **Borrar**, y en cada ítem la
ID, el Nombre, la Descripción y el **mapeo para el IFC**: Tipo de IFC, **Por Padre**, Tipo Predefinido y Tipo Definido por el Usuario.

### Exportar el dibujo (SVG)

Los botones de SVG salieron (de arriba el 01/10; del panel de los cortes y fachadas el 03/10): la entrega es
el **plano**, en **PDF**, **DXF** o **DWG**.

El archivo es **vectorial y en milímetros de papel**: abriéndolo en el navegador, en Inkscape, en
Illustrator o importándolo en AutoCAD, el dibujo ya viene en el tamaño impreso correcto.

Lo que es marca de trabajo **no va al papel**: selección azul, grips, piso de abajo en gris, cotas
provisionales y la cruz del cursor. La marca de corte, que en pantalla es roja, sale en la tinta del
dibujo.


**El SKETCH es solo para modelar** (desde el 18/11/2026): el modelo de un archivo (.skp, OBJ, STL, GLB) ya no entra en él; se vuelve
un **Objeto** (vea **Traer un modelo 3D**). Lo que ya estaba en el SKETCH de los proyectos antiguos sigue allí.

**Tomar el mobiliario fuera del SKETCH** (desde el 18/11/2026): cada grupo o componente del SKETCH también se selecciona en el **3D**, en
el **corte** y en la **fachada**: haga clic en él (queda azul). En el panel quedan **Editar en el SKETCH** (abre la pestaña SKETCH con
él seleccionado, para mover, girar, copiar o cambiar el material) y **Borrar** (o la tecla **Supr**).

### SKETCH: ventana de selección

Con **Seleccionar**, arrastre en el SKETCH, como en la planta:

- **hacia la derecha** (borde azul continuo): toma lo que queda **entero dentro**;
- **hacia la izquierda** (borde verde discontinuo): toma lo que la ventana **toque**, incluida la cara dentro de la que cae.

En la malla de afuera, el grupo y el componente entran enteros. Con un grupo abierto (doble clic), entran sus caras y aristas. **Shift** suma; en una pieza ya seleccionada, la quita. Si el arrastre empieza encima de lo que ya está seleccionado, sigue siendo el Mover.

### Abrir y guardar en .skp (SketchUp)

**Guardar como .skp:** en **Guardar como**, elija el tipo **SketchUp** (o dé el nombre terminado en `.skp`). Sale un
archivo que **SketchUp abre normalmente** — la casa como geometría, separada en **etiquetas** (Muros, Losas, Cubierta,
Aberturas, Estructura...), con los triángulos del mismo plano unidos en caras limpias; el **mobiliario** del SKETCH con los
componentes, los grupos, los colores y las texturas — y, guardado dentro, el **proyecto ARKITETUS entero** (en una imagen
de 1 píxel, material de una cara escondida en la etiqueta *ARKITETUS (dados)*; no la borre en SketchUp).

**Abrir un .skp** (en **Abrir**):
- el que **ARKITETUS grabó** y nadie tocó: vuelve **exactamente** el proyecto — muros editables, cotas, láminas, todo. El
  siguiente **Guardar** graba de vuelta en el mismo .skp;
- el que fue **modificado en SketchUp** después: el programa pregunta — **Aceptar** abre el proyecto como estaba en
  ARKITETUS (los cambios de SketchUp quedan fuera; Guardar pregunta dónde grabar, para no borrar la versión de SketchUp);
  **Cancelar** trae la versión de SketchUp como modelo 3D en el SKETCH, en un proyecto nuevo;
- un .skp **cualquiera** (del 3D Warehouse, de un colega): un proyecto nuevo con el modelo en el SKETCH. Su archivo nunca se
  sobrescribe — Guardar pregunta dónde grabar.

Lo que se cambia en SketchUp no vuelve como muro: ARKITETUS no transforma geometría en muros y losas. Use el .skp para
**intercambiar** con quien usa SketchUp; el formato de trabajo sigue siendo el `.ark`. El archivo sale en el formato de
SketchUp 2013–2020, que las versiones actuales abren (y convierten al guardar). Un "Purgar no usados" en SketchUp puede
llevarse los datos del proyecto: entonces el .skp vuelve a abrir como modelo 3D.

### Abrir un dibujo de AutoCAD o de ZWCAD (DXF y DWG)

**Abrir** abre también el archivo de AutoCAD, de ZWCAD o de BricsCAD — un proyecto antiguo, un
levantamiento, una planta de otra oficina. Se vuelve un **proyecto nuevo** de ARKITETUS, con el dibujo en
la Planta baja.

**Paso a paso:**
1. Haga clic en **Abrir** (arriba). En la ventana de archivos, elija el **.dxf** o el **.dwg** (la lista
   muestra *Proyecto ARKITETUS o dibujo de AutoCAD*).
2. El dibujo abre en la pantalla, encuadrado. El aviso de abajo dice lo que entró: cuántos dibujos,
   bloques, textos, sombreados, cotas y capas — y la unidad, si el archivo estaba en metros o centímetros
   (el programa convierte a milímetros solo).
3. Revise las **Capas** (arriba): están todas, con los nombres del archivo.
4. **Guardar como** graba el proyecto de ARKITETUS (`.ark`). El archivo de AutoCAD no se toca.

**Lo que viene del archivo, y cómo queda:**

| En AutoCAD | En ARKITETUS |
|---|---|
| **Capas** | **todas** se vuelven capas del proyecto, con el **nombre** y el **color**; la apagada o congelada viene **oculta**, la bloqueada viene **bloqueada**; su tipo de línea vale para los dibujos de la capa |
| Línea, polilínea (con tramo curvo), círculo, arco, elipse, spline | **dibujo 2D**, con su **color** propio (o el de la capa, *PorCapa*) y el **trazo** (continuo, discontinuo, trazo-punto) |
| **Bloques** (mesa, sofá, sanitarios…) | el bloque va a la **biblioteca** del proyecto (y de la computadora) y cada inserción queda como **bloque insertado**, con giro, escala y espejo — **no se descompone**. Use *Descomponer* en el panel cuando quiera las piezas sueltas |
| **Cota** lineal (horizontal, vertical, alineada) | **cota del programa**: mide sola, se edita, se estira. Las otras (angular, de radio) entran dibujadas |
| **Sombreado** | **trama** con el **patrón exacto del archivo** (ANSI31, AR-CONC, ladrillo…: las líneas del patrón vienen dentro del DXF) y su color. Cambiar el patrón, la escala o el ángulo en el panel pasa a los patrones del programa |
| Sólido (SOLID) | área **rellena** |
| Texto y MTEXT | **texto**, del **tamaño que tenía en AutoCAD** (allá la altura es la de la mayúscula), con el párrafo cortado y espaciado como en el CAD |
| Espacio papel (presentación) | queda fuera: abre el **espacio modelo**. (Un archivo que solo tiene la presentación, como un sello, abre la presentación) |

**La unidad del dibujo (metros, centímetros o milímetros) se reconoce sola.** Muchos archivos de AutoCAD
se dibujan en **metros** (1 unidad = 1 m) y dicen "milímetros" (o nada) en la configuración — abierta al pie
de la letra, una casa de 12 m se volvía 12 mm, un puntito en la pantalla. El programa verifica lo que el
dibujo **mide**:
- la **altura de los textos**: en un dibujo de arquitectura la letra tiene de 4 a 150 cm en el modelo — en
  metros vale cerca de 0,2; en centímetros, 20; en milímetros, 200;
- el **tamaño del dibujo**: de 1 m a 3 km;
y usa la unidad que deja las dos medidas correctas. El aviso dice cuál fue y por qué, por ejemplo *dibujo en
metros (reconocido por la altura de los textos — el archivo decía milímetros), convertido a milímetros*.
- Una **hoja** dibujada en milímetros de papel (un plano, un sello: letra de 1,2 a 15 mm en una hoja de
  hasta A0) abre en **escala 1:1** — el texto y la cota del programa quedan del tamaño del papel. La cota de
  la hoja que mide con factor de escala (la del plano a 1:100) entra **dibujada**, con su número.
- El **objeto perdido lejos** (la línea olvidada a kilómetros, común en archivos antiguos) ya no arruina el
  encuadre: la pantalla muestra el dibujo principal, y **Encuadrar** también. El objeto sigue en el proyecto.

**Bloques dinámicos de AutoCAD (estados de visibilidad).** El bloque dinámico guarda **todos** sus
estados — el auto de varios colores, la mesa de 4, 6 y 8 lugares, la puerta abierta y cerrada — y muestra
solo el elegido. ARKITETUS hace lo mismo: lo que AutoCAD deja oculto no aparece, y el bloque dinámico entra
como **bloque**, con el nombre de origen ("PORTAS_GERAL (1)", "MESAS QUADRADAS E RETANGULARES (1)" — el
número separa los estados diferentes que usa el dibujo).

**Cambiar el estado de visibilidad (como la flechita del bloque en AutoCAD):**
1. Haga clic en el bloque (con **Esc** antes, si hay un comando en curso).
2. En el panel derecho, abra la lista **Estado de visibilidad**.
3. Elija el estado — la lista trae **todos los estados del bloque, con los nombres de AutoCAD** (en la puerta:
   *PORTA DE 70*, *80*, *90*, *100*, *PORTA PNE*, *PORTA PIVOTANTE*; en la cama: *CAMA SOLTEIRO OPÇÃO 01*…
   *CAMA KING SIZE*), en el orden de AutoCAD. El dibujo cambia en el mismo lugar, con el mismo giro y escala.
   **Ctrl+Z** deshace.
Con varios bloques de la misma familia seleccionados, todos cambian juntos.

> El bloque que en el dibujo también fue estirado o reflejado por los otros parámetros del bloque dinámico
> aparece además como *"PORTA DE 70 (como no desenho)"* — la copia exacta de ese bloque. Los otros parámetros
> (estirar, girar, reflejar por la flechita) el programa no los rehace: cambie el estado y use la Escala, el
> Ángulo y el Reflejado del panel.

**Dibujo pesado, pantalla liviana.** Al pasar el ratón, el programa redibuja solo el cursor, el osnap y la
vista previa — el resto de la pantalla queda guardado como imagen, como hace ZWCAD —, y los movimientos del
ratón se juntan en uno por cuadro de pantalla. Con el dibujo de un proyecto de AutoCAD abierto, el ratón
corre a 60 cuadros por segundo, también al arrastrar la pantalla, al hacer zoom y al dibujar.

El **DWG** se abre de la misma forma, sin instalar nada: vea *DWG: abrir y generar, sin instalar nada*, abajo.

**Consejos:**
- El texto del programa es **de papel** (como el texto anotativo de AutoCAD): su altura se calcula por la
  escala de la planta del proyecto (*Pisos*). En el plano, en la escala de la planta, sale del tamaño del CAD.
- Para traer **solo los bloques** a la biblioteca, sin abrir un proyecto, use **Archivo ▸ Importar…** y elija
  **Bloques en la biblioteca** (vea *Importar*, abajo).
- Para poner un **sello** listo en una hoja, abra la lámina y use **Archivo ▸ Importar…** ▸ **En la lámina abierta (el sello)** (vea *Plano*).

### Arrastrar un DWG hacia adentro

Arrastre un archivo **.dwg** o **.dxf** de una carpeta del ordenador a la pantalla del programa:

- **en la planta, una hoja de trabajo, un detalle, un corte o un alzado**: el dibujo entra con su centro en el punto donde se soltó, y ya queda seleccionado (**M** mueve);
- **en la lámina**: se abre la ventana del sello, la misma de **Archivo ▸ Importar… ▸ En la lámina abierta (el sello)**;
- **en el 3D y en el SKETCH**: el aviso dice dónde soltar.

**La unidad se comprueba antes de entrar**, como en Abrir: el programa lee la unidad del archivo, la comprueba por el tamaño del dibujo y de las letras, y la convierte a milímetros. Una casa de 10 × 8 m dibujada en metros, centímetros o milímetros entra siempre con 10 × 8 m. El aviso dice la unidad encontrada.

### DWG: abrir y generar, sin instalar nada

El **DWG** es el formato de AutoCAD. ARKITETUS abre y genera DWG solo, con un convertidor que ya viene dentro del programa y funciona sin internet.

**Para generar un DWG:**
1. Abra el plano.
2. En el Navegador, abra el **Conjunto Publicador**, cree un conjunto y elija el formato **DWG (uno por plano)**.
3. Haga clic en **Publicar**. Los archivos van a la carpeta de descargas, con los mismos sombreados, cotas, textos, bloques y capas del DXF.

El archivo sale en la versión de **AutoCAD 2018**, que AutoCAD 2018 o más nuevo abre directo.

**Para abrir un DWG:**
1. Use **Archivo ▸ Abrir** para que el dibujo se vuelva proyecto, o **Archivo ▸ Importar…** para elegir el destino (bloques en la biblioteca, hoja de trabajo o proyecto nuevo).
2. Elija el archivo **.dwg**. Se aceptan las versiones de AutoCAD R12, R14, 2000, 2004, 2007, 2010, 2013 y 2018 en adelante.

**Archivo dañado:**
- Si no se puede leer nada, el programa muestra el error y el proyecto abierto queda como estaba.
- Si solo una parte no se puede leer, dice cuántos objetos se perdieron y pregunta si abre el resto. Haga clic en **Cancelar** para no abrir.

**El ODA File Converter ya no es necesario.** Si está instalado en la computadora, el programa solo lo llama cuando su propio convertidor no puede con un archivo.

El convertidor está hecho con **acadrust** (código abierto, licencia MPL-2.0). Las licencias están en `app/vendor/LICENCAS.txt`.

**La verificación del archivo.** Todo DWG o DXF, de cualquier programa, se revisa al abrir, al importar y al arrastrar, parecido al AUDIT de
AutoCAD. El programa corrige solo:

1. **Sombreados deformados:** el contorno con arcos que se cerraba por el lado equivocado y se volvía un círculo gigante sobre el dibujo.
2. **Objetos sin dibujo:** salen las líneas sin longitud, los círculos sin radio y los sombreados sin área.
3. **Coordenadas inválidas:** sale el objeto perdido que estiraba el dibujo entero.

Si algo se corrigió, el aviso al abrir dice cuánto, por ejemplo *archivo verificado: 138 sombreado(s) corregido(s)*. El archivo original en su
computadora no cambia.

**La barra de carga.** Al abrir, importar o arrastrar un DWG, un DXF o un PDF, aparece en la esquina inferior izquierda una barra con el porcentaje y el nombre del archivo, como en ZWCAD. El archivo se lee en segundo plano, así que la pantalla sigue respondiendo mientras carga. Al final la barra desaparece sola. Los archivos grandes (cientos de MB, incluso sin PURGE) también abren; cuanto mayor el archivo, más tiempo queda la barra.

### Importar un PDF como dibujo 2D (como PDFIMPORT)

Un PDF de dibujo (una lámina ploteada por AutoCAD, ZWCAD, Archicad, Revit) entra en ARKITETUS como **dibujo 2D editable**: líneas, polilíneas, arcos, círculos, sombreados sólidos y textos de verdad, cada uno en la capa que tenía en el programa de origen. Es el **PDFIMPORT** de AutoCAD y ZWCAD; en Archicad, es **Descomponer** un Dibujo cuya fuente es un PDF.

1. **Archivo ▸ Importar…** y elija el archivo **.pdf**.
2. En la ventana **Importar**, elija el destino:
   - **En el dibujo abierto (en el centro de la pantalla, seleccionado)**: el dibujo entra en la planta (o vista) abierta, ya seleccionado, para moverlo con **M**;
   - **En la lámina abierta (el cajetín)**, si hay una lámina abierta;
   - **En una hoja de trabajo nueva**, **Como un proyecto nuevo** o **Bloques en la biblioteca**, como con el DWG.
3. En **Dibujo del PDF**:
   - **Página**: en un PDF con varias páginas, elija cuál entra (el tamaño de cada una está en la lista);
   - **Escala del dibujo 1:**: el PDF es papel. En **1:50**, 1 mm de la hoja se vuelve 50 mm en el dibujo, y las medidas de la planta quedan reales. Viene con la escala de la planta; en la lámina, viene **1:1** (mm de papel);
   - **Capas**: **Usar las capas del PDF** (AutoCAD guarda las capas del dibujo dentro del PDF: se vuelven capas del proyecto, las apagadas ocultas), **Crear capas por tipo de objeto** (PDF_Geometria, PDF_Tramas y PDF_Textos) o **Todo en una sola capa (PDF)**;
   - **Textos (como texto editable)** y **Rellenos (como sombreado sólido)**: desmárquelos para traer solo la geometría.
4. Haga clic en **Importar**. La barra de carga muestra el avance.

**Qué cambia respecto al PDF:**
- Los arcos y círculos vuelven a ser **arco** y **círculo** (en el PDF son curvas), y las líneas encadenadas vuelven a ser **polilíneas**.
- Los textos son de verdad, con acentos, incluso en las fuentes que AutoCAD incrusta sin la tabla de letras (el programa lee la tabla de la propia fuente).
- Las **imágenes** dentro del PDF (logotipos en foto, fondos rasterizados) **no entran**: el aviso del final dice cuántas quedaron fuera. El trazo y el relleno blanco del papel también quedan fuera.
- El texto dibujado con líneas en el PDF (las fuentes SHX de AutoCAD ploteadas como trazos) entra como líneas, no como texto.

También se puede **arrastrar** el PDF a la pantalla (entra en la escala de la planta, página 1) o usar **Archivo ▸ Abrir** (el PDF se vuelve un proyecto nuevo).

### Tipos de puertas, ventanas y portones

Los tipos siguen los **Tipos de Apertura** de la Ayuda de Archicad. Cada uno tiene la planta, la fachada, el corte, el 3D y las cantidades.

**Puertas:** pivotante, plegable de 4 hojas, vaivén, con montante y luz lateral, y corredera empotrada en el muro.

**Portones** (lista propia): basculante de 2,50, 3,00 y 5,00 m, basculante con puerta de paso, seccional, enrollable, corredizo por fuera del muro, batiente de 2 hojas y pivotante. Todos abren en las **Definiciones** con la pestaña **Editor de Puerta/Ventana**, como las puertas y ventanas (el portón entra en el Editor con su material, hierro).

**Ventanas:** guillotina, batiente de 1 y 2 hojas, corredera de 3 hojas, corredera con persiana y vidrio, oscilobatiente y proyectante.

1. Elija la herramienta **Abertura** (**E**). En la lista **Tipo**, los portones están en el grupo **Portones**.
2. Haga clic en el muro para colocar la abertura.
3. En la pivotante, vaivén, plegable, empotrada, portón corredizo, basculante, seccional y oscilobatiente, mueva el mouse y haga clic de nuevo. El lado del muro dice hacia dónde abre (el basculante y el seccional suben hacia ese lado), y la mitad del vano dice de qué lado queda la bisagra o el pivote. En la empotrada, esa mitad elige el lado del muro en que la hoja desaparece.
4. Para verla abierta en 3D, selecciónela, haga clic en **Definiciones…** y, en la pestaña **Editor de Puerta/Ventana**, escriba la **Apertura en 3D**. Los tipos que giran abren en grados (el basculante y el seccional, hasta 90°). Los que corren, suben o se pliegan abren en % (corredera, guillotina, empotrada, portón corredizo, enrollable, plegable). Cambiar un tipo de fábrica crea un tipo del proyecto, como en cualquier abertura.

**Cómo aparece cada uno en la planta** (cortada a 1,20 m del piso):
- **Pivotante:** la hoja abierta a 90° cruza el eje del muro. La parte larga va al lado elegido y la corta al otro, cada una con su arco.
- **Vaivén:** la hoja y los arcos hacia los dos lados.
- **Plegable:** las hojas en zigzag.
- **Empotrada:** la hoja cerrada y, en trazos, dentro del muro.
- **Portón corredizo:** la hoja por fuera del muro, cerrada y, en trazos, abierta.
- **Basculante:** la proyección en trazos de la mitad que queda adentro, con la X.
- **Seccional:** las secciones acostadas bajo el techo, por dentro.
- **Guillotina:** las dos hojas, cada una en su riel.

**En la fachada:** la V de batiente, la de abatir en la oscilobatiente, la de proyectante en la proyectante y en el basculante, la X en la pivotante, una V en cada hoja de la plegable y las lamas del portón enrollable (una cada 10 cm). En el Editor, el relleno **Lamas** también sirve para cualquier parte, y entra en las cantidades (Partes de las aberturas).

> [!NOTA]
> Diferencias con Archicad: los tipos son de ARKITETUS, calculados por las medidas, y no las piezas de la biblioteca de Archicad. La proyectante abre como la de tipo maxim-ar (sujeta arriba). En 3D, el basculante gira en el medio y sube; el seccional se acuesta entero, sin plegar sección por sección; el enrollable no tiene la caja del rollo.

### Editor de Puertas y Ventanas (como las Definiciones Personalizadas de Archicad)

El Editor crea un **tipo** de puerta o ventana calculado por sus medidas: el marco y la hoja **no se deforman** en ningún vano, y solo las partes crecen o se encogen. Al guardar, todas las aberturas de ese tipo acompañan. La medida que cambió en una abertura colocada sigue siendo suya.

**Paso a paso**
1. **Para crear una nueva:** **Modelado ▸ Editor de Puertas y Ventanas…** (o **Nueva Puerta o Ventana…** en el Gestor de Biblioteca). **Para editar una que ya está en el proyecto:** vea justo abajo.
2. En la página **Puerta/Ventana y Apertura**: nombre, categoría, tipo de apertura (abatible, corredera, fija, proyectante), ancho, altura, antepecho y número de hojas.
3. En la página **Marco y Hoja**: ancho y profundidad del marco, ancho de la hoja y del montante.
4. **En el dibujo, haga clic en una hoja.** Queda marcada y aparece la paleta: **dividir en vertical**, **dividir en horizontal** o **unir**. Solo cambia esa parte. Haga clic en una de las partes nuevas para dividir de nuevo.
5. **Arrastre un montante** para cambiar la proporción, o escriba el **Ancho de la parte** y la **Altura de la parte** en la página **Tipo de Hoja**. Esa página también tiene **Dividir en** (cuántas partes), la **Cuadrícula** (columnas y filas de una vez) y **Hojas Uniformes** (todas iguales).
6. **Guardar tipo** graba en la Biblioteca Interna. **Guardar y colocar** abre la herramienta Abertura: haga clic en el muro. **Cancelar** descarta lo hecho.

El tipo aparece en la lista **Abertura** con "(tipo)" en el nombre. La planta usa el símbolo del tipo de apertura, con el arco en la puerta abatible; la sección, el alzado, el 3D, la lámina, el PDF, el DXF y el SVG muestran las divisiones.

**Cada parte tiene su relleno, material y modo de apertura.** Haga clic en la parte y, en la página **Tipo de Hoja**:
- **Relleno:** Hoja llena, Vidrio, Lamas o Vacío. Al dividir, las partes nuevas empiezan iguales a la dividida.
- **Material:** Madera, Aluminio, Hierro, PVC o **Vidrio** (la hoja de vidrio). La carpintería de la hoja sigue su material. Los acabados del proyecto (cerámica, pintura) no van en la hoja. El material del marco está en la página **Marco y Hoja**.
- **Modo de apertura:** Como la abertura, Fija, Abatible (bisagra a la izquierda o a la derecha), Proyectante, Abatible hacia dentro o Pivotante. El alzado y la sección muestran la V discontinua de cada parte.

Ejemplo, la puerta con montante superior y luz lateral: cree una puerta **Fija**, divida en vertical y deje una parte de vidrio. En la otra, divida en horizontal, deje la de arriba de vidrio y la de abajo en **Hoja llena**, **Abatible**.

**En planta**, la abertura se corta a 1,20 m del suelo: la parte abatible a esa altura recibe el arco en su ancho, y el montante superior no aparece. La parte **Vacía** deja ver lo que hay detrás, en el alzado, la sección y el 3D. **Invertir bisagra** refleja toda la abertura: las partes cambian de lado. **Invertir lado** cambia hacia qué lado abre. Las **Cantidades** tienen la tabla **Partes de las aberturas**, con el área por relleno y material. **Por ahora** el tipo no entra en el IFC.

**Abrir en 3D:** en la página **Puerta/Ventana y Apertura**, el **Ángulo de Apertura en 3D** abre toda la hoja (en la corredera es **Apertura en 3D**, en %). En la parte con modo propio, use su **Ángulo en 3D**. La planta, el alzado y la sección siguen con el símbolo de siempre.

**Editar una abertura que ya está en el proyecto**
1. Seleccione la puerta o la ventana y abra las **Definiciones** (el botón de la Infobox, o **Abrir en el Editor…** en el panel).
2. Haga clic en la pestaña **Editor de Puerta/Ventana**: es el mismo Editor, con las medidas de esta abertura.
3. Haga los cambios y clic en **OK**. **Cancelar** lo descarta todo.

Como en Archicad, el cambio vale para la abertura seleccionada. Si otras usan el mismo tipo, aparece **Aplicar a:** **Solo esta abertura** (recibe un tipo propio) o **Las N de este tipo**. Una abertura de fábrica se vuelve un tipo nuevo. Todas las puertas, ventanas y portones de fábrica se abren en el Editor (la **puerta corredera de 1 hoja**, desde el 19/11/2026, como **Corredera por fuera**, con 1 hoja); solo el vano libre y el modelo guardado con **Guardar Selección como** no. **Diferencia con Archicad:** allí las puertas y ventanas son objetos GDL, con muchas más páginas; aquí están las páginas que importan para lo que dibuja el programa, y se divide haciendo clic en la hoja (idea del programa Lapin, licencia MIT, código escrito aquí). **Guardar Selección como ▸ Puerta** sigue igual, para formas libres, y estira el modelo en el vano.

### Bibliotecas y Objetos: guardar lo que usted dibujó (como en Archicad)

Todo lo que guarda queda en un solo lugar: la **Biblioteca**, en **Archivo ▸ Bibliotecas y Objetos**. Los objetos 3D, los bloques 2D y las puertas y ventanas personalizadas viven juntos; cada uno puede ir en una carpeta.

**Guardar un Objeto (2D o 3D):**

1. Seleccione los elementos: muros, losas, pilares, vigas, techos, escaleras, o dibujos 2D, textos y tramas. Puede mezclarlos.
2. **Archivo ▸ Bibliotecas y Objetos ▸ Guardar Selección como ▸ Objeto…**
3. Escriba el **Nombre**. En **Carpeta**, queda en la *Biblioteca Incrustada* (va en el archivo del proyecto) o escriba una **Carpeta Nueva**. Marque **También guardar en este equipo** para verlo en los próximos proyectos.
4. **Guardar**. La selección queda donde estaba, como en Archicad: el original no se convierte en otra cosa.

La vista superior de los elementos 3D se convierte en el símbolo de la planta. Si también seleccionó dibujos 2D, ellos son el símbolo: dibuje el símbolo que quiera y guárdelo junto con el volumen.

**Colocar:** herramienta **Objeto** (<kbd>⇧B</kbd>, en el grupo *Modelado*), elija el elemento en la lista, ajuste **Escala**, **Ángulo** y **Reflejar**, y haga clic en la planta. Seleccionado, se mueve, copia, gira y refleja como cualquier dibujo, y aparece en **3D, cortes, alzados y en la lámina**. En **Configuración**, la **Elevación de la base respecto al piso** sube el objeto (un armario alto, una lámpara). Alargar por escala distorsiona el modelo, como en Archicad.

**Guardar una Puerta o una Ventana personalizada:**

1. Modélela con los elementos normales. La Ayuda de Archicad recomienda dibujarla **tumbada en el plano XY**, con el ancho en X y el alto en Y.
2. Seleccione las piezas y use **Archivo ▸ Bibliotecas y Objetos ▸ Guardar Selección como ▸ Puerta…** (o **Ventana…**).
3. En **Plano del muro anfitrión**, elija **Horizontal** (dibujada tumbada) o **Vertical** (dibujada de pie).
4. **Guardar**. Entra en la lista **Abertura a insertar** de la herramienta **Abertura**, con "(biblioteca)" en el nombre. Colóquela como cualquier abertura: el programa abre el vano y **estira el modelo al ancho y al alto del vano**.

Borrar de la biblioteca una puerta o ventana ya colocada no deja un hueco perdido: el vano sigue, con una abertura de fábrica.

**Gestor de Biblioteca** (**Archivo ▸ Bibliotecas y Objetos ▸ Gestor de Biblioteca…**, o el botón en el panel de la herramienta Objeto). Como en Archicad, tiene dos pestañas:

- **Bibliotecas en el Proyecto:** la **Biblioteca Incrustada** (queda en el archivo del proyecto y va con él a cualquier ordenador) y **En Este Ordenador** (queda en este navegador y aparece en todos los proyectos), con la ubicación, la cantidad de elementos y el tamaño. Doble clic abre el contenido.
- **El contenido de la biblioteca:** a la izquierda, la **búsqueda** y el **árbol de carpetas**, con **+ Nueva Carpeta**. En el medio, los elementos en **Iconos** o en **Lista**, con los filtros **Todos, Objetos, Bloques 2D, Puertas, Ventanas**. A la derecha, la información del elemento.

**Para usar un elemento:**

1. Haga clic en él. A la derecha aparece la **vista previa**, en **3D** o **Planta**, con el tamaño y las **instancias colocadas** en el proyecto.
2. Haga clic en **Colocar en el proyecto** (o doble clic en el elemento). Se abre la herramienta correcta: **Objeto**, o **Carpintería** para puerta y ventana.
3. Haga clic en la planta (o en el muro, si es carpintería).

**Para organizar:** cambie el **Nombre** y la **Carpeta** a la derecha (cambiar la carpeta **mueve** el elemento). En la **barra de herramientas**, a la derecha, están **Duplicar**, **Exportar** (solo este elemento) y **Borrar**, para el elemento elegido. **Guardar también en este ordenador** lleva el elemento a los próximos proyectos; **Traer al proyecto** hace lo contrario.

En la **barra de herramientas**, a la izquierda, están **Importar archivo…**, **Bloques de DXF/DWG…**, **Guardar Selección como
Objeto…** y **Nueva Puerta o Ventana…**. En el **pie**, junto a **Cerrar**, están **Exportar biblioteca…**, **Importar biblioteca…** y **Limpiar biblioteca…**. Con un objeto colocado seleccionado, **Archivo ▸ Bibliotecas y Objetos ▸ Mostrar en el Gestor de Biblioteca** abre directamente en él.

### Mobiliario paramétrico: camas, sofás, sillas, mesas, baño y cocina

Desde el 17/11/2026, el Gestor de Biblioteca tiene una tercera biblioteca, **Mobiliario**, que viene con el programa. Los muebles se
calculan por las medidas, como los objetos de la biblioteca de Archicad: cambiar el ancho **rehace** el mueble (la pata conserva el
mismo grosor) en vez de estirar el dibujo. Cada uno tiene el **símbolo de planta** (para la lámina, el PDF y el DXF) y el **modelo 3D**,
con la madera y la tela elegidas.

Los elementos listos, en carpetas: **Dormitorio** (Cama individual 0,88 × 1,88, de matrimonio 1,38 × 1,88, queen 1,58 × 1,98 y king
1,93 × 2,03), **Sala** (Sofá de 2 y de 3 plazas, Sillón), **Comedor** (Silla, Mesa, Mesa de comedor con 4, 6 u 8 sillas, Mesa redonda
con 4 sillas), **Baño** (Inodoro con tanque, con válvula de descarga, suspendido y accesible con barras de la NBR 9050, Lavabo con mueble, Mampara
con ducha, Bañera) y **Cocina** (Fregadero con mueble, Fregadero
de doble seno, Cocina de 4 y de 5 hornallas, Refrigerador de dos puertas). El frente de cada pieza queda abajo en la planta; la pared
(el tanque del inodoro, la grifería, la ducha), arriba.

**Para colocar un mueble:**

1. Abra el **Gestor de Biblioteca** (**Archivo ▸ Bibliotecas y Objetos ▸ Gestor de Biblioteca…**, o el botón del panel de la
   herramienta Objeto). En la pestaña **Bibliotecas en el Proyecto**, haga **doble clic** en **Mobiliario**.
2. Haga clic en el mueble y en **Colocar en el proyecto**. Se abre la herramienta **Objeto** con él. (Otro camino: en la herramienta
   **Objeto**, elija el mueble en el grupo **Mobiliario** de la lista **Objeto**.)
3. En el panel, en **Ajustes Personalizados**, ajuste las medidas y los materiales. Valen para los próximos que coloque.
4. Haga clic en la planta: el punto es la **esquina de abajo** del mueble (en la mesa, la esquina de abajo del conjunto con las
   sillas). **Ángulo** y **Espejar** están en el mismo panel.

**Girar antes de colocar (desde el 20/11/2026):** con la herramienta Objeto, el mueble sigue al cursor; apriete **Tab** para girarlo de 90°
en 90° (**Shift+Tab** vuelve) y haga clic donde quiera. El **Ángulo** del panel muestra el giro.

**Estirar en la planta (desde el 20/11/2026):** seleccione el mueble; en el medio de cada lado aparece un **punto caliente**. Haga clic en
él, mueva el mouse y haga clic de nuevo (o escriba la distancia): la medida de ese lado cambia y el lado opuesto queda quieto. El mueble se
**rehace por las medidas** (nunca se estira), dentro del rango de cada campo. Vale para: **Baño** (mampara con ducha, bañera y lavabo con
mueble; el inodoro no), **Cocina** (todos), **Comedor** (solo la mesa; la redonda, por el diámetro), **Dormitorio** (todos: la cama por el
largo) y **Sala** (todos; en el sofá en L, el frente estira el largo de la L). El paisajismo sigue por la Configuración.

**Para cambiar un mueble que ya está en la planta:**

1. Selecciónelo y abra los **Ajustes** (Ctrl+T, o el botón de la Caja de Información).
2. En **Ajustes Personalizados**, cambie lo que quiera y haga clic en **OK**. El mueble se rehace en su lugar. Con varios muebles del
   mismo tipo seleccionados, el campo cambiado vale para todos y cada uno conserva sus otros valores.

Lo que se cambia en cada uno:

| Mueble | Ajustes Personalizados |
|---|---|
| **Cama** | ancho y largo del colchón, altura del colchón, cabecero (sí o no) y su altura, almohadas (1 a 3), madera, color de la colcha |
| **Ropero** | **Forma**: **Recto**, **En L (de esquina)** o **En U (vestidor)**; en la L y la U, el **Largo de los laterales** (y, en la L, el **Lado de la L**: a la derecha o a la izquierda), con el módulo de esquina cerrado y las puertas hacia adentro del cuarto; ancho, altura, profundidad, **Puertas** batientes o correderas, **Número de puertas** (batientes, 1 a 8, en pares con la bisagra afuera; correderas, 2 a 4 hojas en dos rieles), **Cajones** abajo y **Altillo** arriba (batientes), **Apertura de las puertas en planta** (la hoja a 90° y el arco), madera, **Tirador** (cromado, negro o sin: uñero) |
| **Sofá** | **Forma** (recto, con chaise o esquinero, en L), plazas (2 a 5), ancho, profundidad, **Largo de la L** y **Lado de la L** (a la derecha o a la izquierda), altura, altura del asiento, brazos, color de la tela, madera de las patas |
| **Sillón** | ancho, profundidad, altura, altura del asiento, brazos, color de la tela, madera de las patas |
| **Silla** | ancho, profundidad, altura, altura del asiento, asiento tapizado, madera, color del tapizado |
| **Inodoro** | modelo (con tanque acoplado, con válvula de descarga o suspendido, con el tanque empotrado en la pared), ancho, profundidad, altura del asiento, altura del tanque, barras de apoyo (la lateral y la del fondo, de 0,80 m, a 0,75 m del piso; confirme la posición en la NBR 9050 de su caso) y el lado de la barra lateral |
| **Lavabo** | ancho, profundidad, altura, mueble (sí o no), tablero (granito negro, mármol blanco, acero inoxidable, laca blanca), madera del mueble. La cubeta de encastrar es real (desde 04/12/2026): la encimera perforada, el borde de loza y la pila que baja 15 cm, con la válvula en el fondo |
| **Mampara con ducha** | ancho, profundidad, altura del vidrio; **Vidrio**: al frente, al frente y en el lado izquierdo, o al frente y en el lado derecho (visto de frente); **Ducha en la pared**: del fondo (frente al vidrio), izquierda o derecha, con el brazo y la ducha en la planta; **Altura de la ducha** |
| **Bañera** | ancho, profundidad, altura |
| **Fregadero** | **Modelo**: contra la pared o **Isla**; ancho, profundidad (hasta 1,40 m), altura, **Barra para taburetes** (en la isla: el tablero avanza detrás del mueble), senos (0, 1 o 2; con 0, solo la mesada), **Anafe** (sin, 4 o 5 hornallas, en el tablero), **Posición del anafe** (en el extremo derecho, en el izquierdo o en el medio; los senos van al mayor tramo libre), **Frontis** (sin, al fondo, al fondo y en un lado o en los dos, en la piedra del tablero, solo contra la pared) y la **Altura del frontis**, mueble, **Frente** y **Fondo del mueble** (puertas, panel liso o abierto, con el estante: la isla con puertas de los dos lados), **Tirador** (sin, uñero, cromado, negro, perfil de aluminio), **Tablero bajando por los lados** (izquierdo, derecho o los dos, hasta el piso, en el espesor del tablero), tablero, madera del mueble |
| **Alacena** | ancho, altura, profundidad, **Altura del fondo de la alacena** (desde el piso), **Puertas** batientes, rebatibles (abren hacia arriba), correderas o sin puertas (nicho), **Número de puertas**, **Puertas de** madera, vidrio con marco o laca blanca, **Tirador** (sin, uñero, cromado, negro, perfil de aluminio; abajo de la puerta), estantes, madera. En planta, punteada (encima del plano de corte) |
| **Cocina** | 4, 5 o 6 hornallas, ancho, profundidad, altura, acabado (acero inoxidable, blanco, negro) |
| **Refrigerador** | ancho, profundidad, altura, dos puertas (congelador arriba), acabado |
| **Parrilla** (carpeta **Área gourmet**, desde 04/12/2026) | **Modelo**: **de mampostería** (la base hasta el piso, con el nicho de la leña) o **suspendida** (fijada a la pared, sin base); **Abertura lateral (chimenea en voladizo)**: la boca se abre también en el lado izquierdo, en el derecho o **en los dos lados**, sin el pilar de la esquina, y el cuerpo de arriba queda en voladizo sobre ella (la parrilla **flotante**); **Revestimiento del brasero** (ladrillo refractario, granito negro, o granito con el fondo refractario: con granito, el marco de granito bajo el dintel); ancho, profundidad, **Altura del brasero** (desde el piso), **Altura de la boca**, **Campana** (en tronco de pirámide o recta) y su altura, **Parte de arriba** (con chimenea, o **cerrada recta hasta el tope**, sin chimenea: todo el cuerpo sube), **Parte de abajo** (abierta: el nicho, o libre en la suspendida; **cerrada hasta el piso**, o cerrada **con la portezuela** de la leña), **Tope de la chimenea o del cierre** (desde el piso: hasta el cielorraso o por encima del techo), **Revestimiento** (ladrillo visto, revoque pintado, piedra, hormigón visto, porcelanato símil madera, porcelanato blanco símil mármol, granito negro), **Parrilla (rejilla)**, **Mesada al lado** (sin, a la izquierda, a la derecha o a los dos lados) con el ancho de cada una y el tablero. El brasero va revestido de ladrillo refractario. En planta: el contorno, el brasero, la rejilla, y la campana y la chimenea a trazos (sobre el corte) |
| **Mesa** | rectangular o redonda, ancho (el diámetro en la redonda), profundidad, altura, sillas (0 a 10, alrededor y mirando a la mesa), tablero de madera, vidrio o laca blanca, madera, color del tapizado de las sillas |

Las maderas son las mismas de las puertas y ventanas, cada una con su veta. En el archivo del proyecto van **solo las medidas**: el
dibujo se rehace al abrir y el archivo sigue liviano. **Tomar el mueble** (desde el 18/11/2026): se selecciona en la planta, en el corte, en la fachada y en el 3D, y el osnap toma las
esquinas, los puntos medios, el centro de los círculos y las aristas de cada pieza de su dibujo. Diferencia con Archicad: los muebles son dibujos de ARKITETUS (ningún modelo de
fuera) y no tienen puntos calientes para estirar; las medidas se escriben.


**Nuevos el 30/11/2026:** en la carpeta **Dormitorio**, el **Ropero de esquina (en L)** y el **Ropero en U (vestidor)**. Paso a paso: en el
Gestor de Biblioteca, carpeta **Dormitorio**, elija uno y **Colocar en el proyecto**; en las **Definiciones Personalizadas**, la **Forma** (Recto,
En L, En U), el **Largo de los laterales** y el **Lado de la L**; haga clic en la planta en la esquina de abajo a la izquierda del conjunto (el
**Tab** lo gira 90° antes del clic). El punto caliente del frente estira los laterales. En la **U** (desde 04/12/2026), cada punta tiene su punto caliente: tire de la izquierda o de la derecha, y la otra queda (en las Definiciones, **Longitud del lateral izquierdo (U)**; vacío = la misma de la derecha). Cualquier ropero pasa a L o U por la Forma, y vuelve. En la
esquina, el módulo queda cerrado (la X en planta), y la hoja junto a él tiene la bisagra lejos de la esquina, para que las puertas de las dos
paredes no choquen.

**Nuevos el 19/11/2026:** en la carpeta **Dormitorio**, cuatro **roperos** (de 2 y 4 puertas batientes, este con cajones, y de 2 y 3
puertas correderas), todos configurables; en la carpeta **Cocina**, la **Isla de cocina con seno y anafe** (es el Fregadero con el Modelo
**Isla**: cualquier fregadero se vuelve isla, y al revés, en los Ajustes Personalizados, como los objetos paramétricos de Archicad). En la
**Mampara con ducha** se eligen el vidrio y la pared de la ducha: con el vidrio hacia el baño, la ducha puede ir en la pared lateral y no en
la de la ventana.

**Para poner una isla frente al fregadero:**
1. En el Gestor de Biblioteca, en **Mobiliario ▸ Cocina**, haga clic en **Isla de cocina con seno y anafe** y en **Colocar en el proyecto**.
2. En **Ajustes Personalizados**, ajuste el ancho, la profundidad, la **Barra para taburetes** (0 la quita), los **Senos** (0 deja solo
   la mesada) y el **Anafe**.
3. Haga clic en la planta. El frente de la isla (las puertas del mueble) queda abajo en la planta; la barra, arriba. Gírela con el
   **Ángulo** o **Rotar** (R).

**Para cambiar el lado de la ducha:** seleccione la mampara, abra la **Configuración** y, en **Ajustes Personalizados**, elija el
**Vidrio** (al frente; al frente y en el lado izquierdo; al frente y en el lado derecho) y la **Ducha en la pared** (del fondo, izquierda
o derecha). El lado es el de quien mira la mampara de frente, por el vidrio.

**Espejar un mueble** (corregido el 19/11/2026): el mueble espejado cae en el reflejo exacto del original por el eje, con la mochila del
inodoro, la grifería y la ducha del lado correcto, en planta, 3D, corte y DXF. El mismo error afectaba a todo objeto de la biblioteca (y al
pilar girado y al cabezal de 3 pilotes): todos corregidos.


**Nuevos el 19/11/2026 (2ª lista):** en la carpeta **Cocina**, cuatro **alacenas** (de 2 puertas batientes, rebatible, con puertas de
vidrio y de puertas correderas); en el **Fregadero** (y la isla), el **Frente** y el **Fondo del mueble** (puertas, panel liso o abierto),
el **Tirador** y el **Tablero bajando por los lados**. **Todo mueble nace en la capa Mobiliario** (el paramétrico y el objeto con modelo 3D;
el bloque 2D de AutoCAD sigue en Dibujo 2D); en el proyecto anterior la capa se crea al abrir y los muebles que estaban en Dibujo 2D pasan
a ella. En **Capas**, la fila **Mobiliario** de la lista de dónde nace cada tipo lo cambia.

**Para poner una alacena en la pared:**
1. En el Gestor de Biblioteca, en **Mobiliario ▸ Cocina**, haga clic en la alacena y en **Colocar en el proyecto**.
2. En **Ajustes Personalizados**, ajuste las medidas, la **Altura del fondo de la alacena** (1,50 m por defecto; la rebatible, 1,80 m),
   las **Puertas**, el **Tirador** y el acabado de las puertas.
3. Haga clic en la planta con el frente hacia el ambiente (el fondo, arriba en la planta, contra la pared). En planta sale punteada, con
   las diagonales; en 3D, corte y fachada, a la altura correcta.

### Paisajismo: árboles, palmeras, arbustos y setos (solo 2D)

Desde el 19/11/2026, el Gestor de Biblioteca tiene la biblioteca **Paisajismo**, que viene con el programa, junto al Mobiliario. Son piezas
dibujadas aquí, paramétricas como los muebles, **solo en 2D**: aparecen en la **planta**, la **fachada** y el **corte**, y salen iguales en
la lámina, el PDF y el SVG (vectoriales, nítidas en cualquier escala). **No aparecen en 3D**, y el archivo del proyecto guarda solo los
valores de cada pieza (pocos bytes; el dibujo se rehace al abrir).

Los ítems listos, en carpetas:
- **Árboles**: de copa redondeada, con las ramas a la vista, de copa en matas, el pequeño ornamental y el **ciprés**;
- **Palmeras**: la palmera, la pequeña (tipo areca), el **cocotero** (el tronco curvo, las palmas caídas) y el **bananero** (las hojas anchas);
- **Arbustos y cubresuelos**: el arbusto, el florido, el cubresuelo, la gramínea ornamental y el **seto** (del largo que quiera).

Las personas y los autos salieron de la biblioteca el 30/11/2026 (pedido del usuario); los que ya estaban en un proyecto siguen dibujados.

**Dos elecciones en cada pieza** (en los Ajustes Personalizados):
- **Dibujo**: **A mano** (la copa en nube, el trazo suelto, como el croquis de un paisajista) o **Geométrico** (círculos y rectas limpios, de
  trazo uniforme);
- **Color**: **En color** (los colores, la luz y la sombra en el suelo) o **Blanco y negro** (solo el trazo, para el proyecto municipal).

**Para colocar una pieza:**
1. Abra el **Gestor de Biblioteca** y, en **Bibliotecas en el Proyecto**, haga **doble clic** en **Paisajismo** (o, en la herramienta
   **Objeto**, elija la pieza en el grupo **Paisajismo** de la lista).
2. Haga clic en la pieza y en **Colocar en el proyecto**.
3. En **Ajustes Personalizados**, elija el **Modelo**, el **Dibujo**, el **Color**, las medidas, el color de la copa (de la ropa, del auto)
   y la **Variación** (cada número cambia el sorteo del dibujo: dos piezas iguales no salen idénticas).
4. Haga clic en la planta: el punto clicado es el **centro** (el tronco, la persona, el medio del auto). Gírela con el **Ángulo** o **Rotar**
   (R): el auto y el seto corren a lo largo del ángulo.

**Para cambiar el estilo de muchas a la vez:** seleccione las piezas (o todas, con la Selección Rápida), abra la **Configuración**, cambie el
**Dibujo** o el **Color** y haga clic en **OK**: cada pieza guarda su tamaño y su variación.

**En la fachada y el corte** sale la **silueta** de frente, de pie en el lugar de la pieza y a su altura, con el mismo dibujo y el mismo color.
Tapa lo que está detrás (el árbol delante de la casa esconde las líneas de la pared) y la tapa lo que está delante (el árbol detrás del muro
muestra solo la copa por encima). El **auto** y el **seto** aparecen **de costado** cuando corren a lo largo de la vista y **de frente** cuando
apuntan a quien mira. En el corte, solo aparece la pieza que está dentro de la profundidad del corte.

Las piezas nacen en la capa **Paisajismo**. Diferencia con Archicad: allí la vegetación y las personas son objetos GDL con el símbolo 2D y el
modelo 3D; aquí son solo dibujo (pedido del usuario: el 3D limpio y el archivo liviano), y la fachada la dibuja el programa, no la proyección
de un modelo.

### El croquis de AutoCAD se vuelve la planta

Dibuje el croquis en AutoCAD (o ZWCAD) con las capas de abajo, guárdelo en DWG o DXF, y ARKITETUS dibuja la planta solo en el nivel abierto.
El dibujo puede estar en metros, centímetros o milímetros: la unidad sale de la distancia entre las caras de los muros.

| Capa | Qué dibujar | En qué se vuelve |
|---|---|---|
| **PAREDE15**, **PAREDE20** | las **dos caras** de cada muro (líneas o polilíneas paralelas), a 15 o 20 cm una de la otra | muros **Básicos** (una trama) de 15 y 20 cm. El muro dibujado con otro espesor entra con la medida del dibujo, y el aviso dice cuál |
| **PORTA** | después de abrir el vano con el **TRIM** en las dos caras, una línea en el vano, con el **ancho de la puerta** | 80 y 90 cm: la puerta de madera; 100 cm: la corrediza de 1 hoja con 1,00 m; mayor: la corrediza de vidrio de 2 hojas. Abre hacia el ambiente con menos puertas, con la bisagra del lado de la esquina |
| **JANELA** | las **dos líneas que atraviesan el muro** y **una línea en el eje** que las une; las caras del muro siguen enteras | la ventana corrediza (de 4 hojas desde 2,00 m) de 1,20 con antepecho de 1,10; en el baño, la proyectante (0,60 de alto, antepecho 1,50) |
| **TXT_AMBIENTE** | el **nombre** de cada ambiente, dentro de él | una **Zona** con el nombre y un **piso** (losa) por ambiente. Dos nombres en el mismo ambiente dividen la zona; el piso queda uno solo |
| **LINHA_PISO** | las **líneas que cierran el lado abierto** de un ambiente sin muro (garaje, porche, lavandería) | el lado que falta del contorno; la línea no queda en el dibujo |
| **PISO** (o LINHA_PISO) | una **polilínea cerrada** alrededor de todo el piso del ambiente abierto | el **contorno exacto** del piso y de la zona (gana a los muros) |
| **TERRENO** | el contorno del terreno | el **Lote (Límite del Terreno)** |

Paso a paso:
1. Abra el nivel donde entra la planta.
2. **Archivo ▸ Importar…**, elija el archivo y marque **Croquis → planta**. Haga clic en **Importar**.
3. La planta aparece encuadrada; el aviso cuenta los muros, puertas, ventanas, zonas, pisos y el lote, y dice lo que no entendió.
4. Todo entra como **un solo paso**: el **Ctrl+Z** deshace la importación entera.

### Importar: un solo lugar para todos los archivos

**Archivo ▸ Importar…** acepta **DXF, DWG, OBJ, STL, GLB, glTF y SKP**. Elija el archivo y el programa pregunta el destino, según el tipo:

| Archivo | Destinos |
|---|---|
| **DXF, DWG** | **Bloques en la biblioteca**, **En una hoja de trabajo nueva** (referencia) o **Como un proyecto nuevo** |
| **OBJ, STL, GLB, glTF** | **Objeto de la biblioteca** (el símbolo de la planta sale de la vista superior) o **En SKETCH** (para modelar encima) |
| **SKP** | **En SKETCH** |

Después de importar a la biblioteca, la herramienta Objeto ya queda lista: basta hacer clic en la planta. **Abrir** sigue abriendo proyectos y dibujos de AutoCAD como siempre.


**El proyecto siempre lo más pequeño posible** (17/12/2026, como el PURGE de AutoCAD, solo): el DWG trae las definiciones de todos sus bloques,
incluso los que el dibujo no usa. Al **Guardar**, el archivo `.ark` lleva solo los bloques que siguen en el dibujo (los borrados y los nunca usados
quedan fuera; los de la biblioteca, las puertas y ventanas y el mobiliario siempre quedan). Un proyecto antiguo se reduce al abrirlo y guardarlo de nuevo.
### Bloque: su biblioteca de AutoCAD dentro del proyecto

La herramienta **Objeto** (**⇧B**, en el grupo *Modelado*) inserta en la planta los bloques de
mobiliario que usted tiene en AutoCAD — sin perder la biblioteca de años.

1. **Archivo ▸ Importar…** (destino *Bloques en la biblioteca*), o **Importar Bloques desde DXF/DWG…** en el Gestor de Biblioteca, lee el archivo y guarda el dibujo en la biblioteca:
   - el archivo que **define bloques** (lo normal en una biblioteca de mobiliario) trae cada bloque con
     su nombre;
   - el archivo en que el mueble se **dibujó suelto** (sin volverse bloque en el CAD) entra entero, con
     el nombre del archivo. Es el caso más común de quien dibuja el mueble y lo guarda en DXF;
   - los **bloques internos del CAD** — `_DotSmall`, `_Oblique`, `*Model_Space` y parientes, que todo
     archivo trae para extremos de cota y estilos de punto — quedan fuera.
   - los **bloques dinámicos** entran con **todos sus estados de visibilidad**, con los nombres de AutoCAD —
     en el panel del bloque insertado, la lista **Estado de visibilidad** cambia el estado (vea *Abrir un
     dibujo de AutoCAD*).
   El aviso dice el **tamaño** de cada bloque que entró. El archivo hecho en **metros** y marcado como
   milímetros se reconoce por la altura de los textos y entra en tamaño real; si el archivo no tiene texto y
   el bloque viene en 1 × 1 mm, ponga **1000** en *Escala* al insertar, o guarde el DXF en mm. El DWG también
   entra.
2. Elija el bloque en la lista, ajuste **Escala**, **Ángulo** y **Espejar**, y **haga clic en la
   planta**: acompaña al ratón en azul y queda en el clic.
3. El bloque insertado es **un solo objeto**: se selecciona con un clic, **se mueve, copia, rota y
   espeja** como cualquier dibujo 2D, y se borra con **Supr**. Para tocar sus líneas, selecciónelo y
   haga clic en **Explotar** — entonces se vuelve líneas, arcos, tramas y textos sueltos.

**Dónde queda guardado el bloque (los dos estantes):**

- **En esta computadora** — todo bloque importado queda en el navegador y aparece en la lista de
  **todos los próximos proyectos**, en la parte *Guardados en la computadora*. Es su biblioteca.
- **En el proyecto** — cuando usted inserta el bloque, su dibujo entra también en el archivo del
  proyecto. Así el plano nunca depende de la biblioteca de la máquina: el archivo abierto en otra
  computadora dibuja igual.

**Exportar biblioteca…** graba todo en un archivo `.json` e **Importar biblioteca…** lo trae de vuelta —
es como llevar la biblioteca a otra computadora o guardar una copia de seguridad. Los estados de los bloques
dinámicos van juntos.

**En el plano:** la herramienta Objeto funciona igual. El
bloque de la biblioteca está dibujado en milímetros reales — un sofá tiene 3.000 mm —, y en la hoja la medida
es de papel: con la *Escala* en 1, el bloque **mayor que media hoja** entra en la **escala de la planta** del
proyecto (1:50 = 0,02), y el pequeño (un símbolo, una pieza del sello) en 1:1. Para otra escala, cambie la
*Escala* antes de hacer clic, o en el panel del bloque insertado. **Borrar** quita también las
inserciones de la hoja.

### Crear un bloque de lo que usted dibujó

¿Dibujó un mueble en la planta (o trajo un DXF y lo explotó para ajustarlo)? Seleccione las piezas —
dibujos 2D, textos y tramas — y use **Archivo ▸ Bibliotecas y Objetos ▸ Guardar Selección como ▸ Objeto…**.
El dibujo entra en la biblioteca y el original queda como está, como en Archicad. El punto de inserción es la
esquina inferior izquierda de lo que se seleccionó. Dando el nombre de un elemento que ya existe, se **redefine**. **Ctrl+Z** deshace.

### Limpiar la biblioteca (el "purge")

**Abrir un DWG o DXF ya no llena la biblioteca de este ordenador** (desde el 17/11/2026): los bloques del archivo quedan solo en el
proyecto. En **Archivo ▸ Importar**, la casilla **Guardar también en la biblioteca de bloques** viene desmarcada. Los bloques 2D que
los archivos abiertos antes habían dejado en la biblioteca de este ordenador salieron una vez, solos, al abrir el programa (las puertas,
ventanas y objetos guardados quedaron).

**Limpiar biblioteca…**, en el Gestor de Biblioteca, abre la ventana con **todos** los bloques: el nombre, **dónde está** (solo en
este proyecto, solo en la computadora, o en los dos), el tamaño, cuántas piezas tiene y **cuántas
inserciones** existen en el proyecto. Marque los que ya no quiere (o haga clic en **Marcar todos**) y haga clic en **Borrar los
marcados**; **Marcar los no usados** hace la marcación solo, para limpiar de una vez lo que sobró de
importaciones antiguas (así se quita el `_DotSmall` y compañía que los archivos de CAD antiguos dejaron
en la lista).

Borrar quita el bloque **de los dos lugares** — del proyecto y de esta computadora. Si está insertado, el
programa avisa cuántas inserciones van junto. El **Ctrl+Z** devuelve lo que salió del proyecto (la
biblioteca de la computadora no vuelve por el deshacer).

**Dónde quedan guardados:** en el almacenamiento del propio navegador (la clave `arkitetus:blocos`),
por computadora y por navegador — por eso un bloque importado en otro proyecto sigue apareciendo en un
proyecto nuevo, y por eso no va junto cuando usted lleva el archivo del proyecto a otra máquina (para
eso use **Exportar biblioteca…**).

**Borrar** (en el Gestor) quita solo el bloque elegido en la lista, también de los dos
lugares.

## Preparar el proyecto para el cálculo estructural

El proyecto va al cálculo estructural (VigaWeb Pro, u otro programa por IFC) con lo que **sostiene** y con lo que **solo pesa**. Aquí está cómo decírselo a cada elemento, verificarlo por color y exportar.

### Qué es la Función Estructural

Todo pilar, viga, losa, fundación, escalera y muro tiene la **Función Estructural**, como en Archicad:

- **Elemento Estructural**: sostiene y va al cálculo como estructura. Ejemplos: el pilar, la viga, la viga de fundación, el cabezal, el pilotín, la losa de piso de los niveles de arriba y la losa de techo.
- **Elemento No Estructural**: no sostiene. Ejemplos: el muro de cerramiento, la moldura de yeso, el parasol y el contrapiso (la losa de piso sobre el suelo).

Lo que no sostiene puede **pesar**: el muro de cerramiento y la cubierta no son estructura, pero su peso va a las vigas y losas. El contrapiso y la moldura quedan fuera del cálculo.

**Para cambiarlo:**

1. Seleccione el elemento (o varios).
2. Abra las **Definiciones** y la sección **Clasificación y Propiedades**.
3. En **Función Estructural**, elija **Automática**, **Elemento Estructural** o **Elemento No Estructural**.
4. En el muro y la cubierta, la casilla **Contar el peso en el cálculo estructural** dice si su peso va al cálculo.
5. **OK**. **Ctrl+Z** lo deshace.

> [!IMPORTANTE]
> Un elemento marcado mal lleva una carga equivocada al cálculo, tanto en el IFC como en el archivo de VigaWeb Pro. Verifíquelo por color antes de exportar.

### Lo que la Automática decide sola

Con **Automática** (la predeterminada), el programa decide por el tipo del elemento. Al lado, muestra el resultado, por ejemplo *Automática: Elemento No Estructural (contrapiso)*.

| Elemento | La Automática |
|---|---|
| Pilar, viga, viga de fundación, cabezal, pilotín, escalera | Elemento Estructural |
| Viga o pilar con perfil de moldura, cornisa o parasol | Elemento No Estructural (fuera del cálculo) |
| Losa de piso en la planta baja (la más baja, sin contar la Fundación) | Elemento No Estructural: contrapiso (fuera del cálculo) |
| Losa de piso de los otros niveles y losa de techo | Elemento Estructural |
| Muro | No Estructural, pero el peso cuenta; clasificado como *EST.PAR Muro estructural*, Elemento Estructural |
| Cubierta | No es estructura, pero el peso cuenta |
| Pilar, viga o losa clasificados fuera de los *Elementos estructurales* | Elemento No Estructural |

**Cuándo cambiarlo a mano:** la viga solo decorativa (No Estructural), el pilar solo de adorno (No Estructural) y, en el terreno en desnivel, la losa de un nivel de arriba que también se apoya en el suelo (No Estructural: es contrapiso). La elección hecha a mano siempre gana a la Automática.

### Verificar por color

1. En la barra de abajo, en **Sobreposición**, elija **Função Estrutural (conferir pela cor)**.
2. En la planta, lo que sostiene queda **rojo**, lo que solo pesa queda **azul** y lo que queda fuera del cálculo queda **gris**.
3. Abra el **3D**: sale pintado con los mismos colores, y se ve de una vez el pilar, la viga o la losa marcados mal.
4. Para volver al dibujo de siempre, elija **Sin sobreposición**.

> [!CONSEJO]
> El criterio **Función Estructural** también está en el editor de reglas de la Sobreposición Gráfica (*Opciones ▸ Sobreposición Gráfica…*), para crear sus propios colores.

### El ladrillo, el revoque y el peso de la cubierta

El peso de cada muro depende del **bloque** y del **revoque** (NBR 6120). En las **Definiciones** del muro, elija el **Ladrillo** (el tipo, de pie o acostado). Lo que sobra del espesor del muro es el revoque, la mitad de cada lado. En el muro compuesto, el bloque es la capa de mampostería. Sin ladrillo elegido, el peso va en blanco, para informarlo en VigaWeb Pro; el programa no adivina un valor.

El peso de la cubierta está en sus **Definiciones**, en **Peso de la cubierta (kN/m²)**, por metro cuadrado en planta y con la estructura del techo. Vacío, vale el de la teja por la NBR 6120 (Tabla 6):

| Teja | Peso (kN/m²) |
|---|---|
| Cerámica | 0,85 (la germánica y la colonial; las demás, 0,70) |
| Fibrocemento | 0,40 |
| Metálica | 0,30 |
| Hormigón, shingle, vidrio | la norma no lo trae: informe el peso |

La carga variable de la cubierta (0,25 a 0,50 kN/m²) no entra aquí: VigaWeb Pro la suma.

### Exportar a VigaWeb Pro

1. **Archivo ▸ Exportar ▸ Para VigaWeb Pro…**
2. La ventana muestra **lo que va**, con las cantidades: pilares, vigas de fundación, vigas, losas, muros y cubiertas (el peso), fundaciones y escaleras.
3. Muestra también **lo que queda fuera** y por qué. Por ejemplo: "11 × Losa: contrapiso".
4. En **Para verificar** están los problemas encontrados, cada uno con el botón **Seleccionar**, que muestra el elemento en la planta. Los problemas son:
   - viga o muro de menos de 10 cm (un resto de dibujo: queda fuera);
   - extremo de viga que no llega a un pilar ni a otra viga;
   - muro sin viga debajo;
   - losa con menos de dos lados sobre viga;
   - pilar sin fundación ni otro pilar debajo;
   - fundación sin pilar;
   - muro cuyo espesor no combina con el bloque;
   - cubierta sin el peso de la teja;
   - dos elementos iguales en el mismo lugar.
5. Las casillas **Llevar las fundaciones**, **Llevar el peso de los muros** y **Llevar el peso de la cubierta** vienen marcadas. Con las fundaciones, VigaWeb Pro puede verificar si el cabezal y los pilotes dibujados aguantan la carga, o dimensionar todo de nuevo.
6. **Guardar .vigaweb**. Los avisos no impiden la exportación.

> [!NOTA]
> Lo que no está en el dibujo se carga en VigaWeb Pro: la carga del **depósito de agua**, las cargas de uso, el viento y las demás cargas.

Los nombres de las piezas son los mismos de las cantidades (P1, V1, VB1, L1, B1, BR1), para encontrar la misma viga en los dos programas.

### Exportar en IFC para el cálculo

Para otro programa de cálculo, use el IFC:

1. **Archivo ▸ Exportar ▸ El modelo en IFC (IFC4 / IFC2x3)…**
2. En **Elementos**, elija **Solo la estructura y las cargas (para el cálculo)**. Va lo mismo que lleva Para VigaWeb Pro; las puertas y ventanas quedan solo como el vano en el muro.
3. **Guardar**.

En cualquiera de las opciones, cada elemento sale con el **LoadBearing** por la Función Estructural. El contrapiso sale como losa de base (*BASESLAB*) y la moldura como revestimiento (*IfcCovering*). El nombre de la pieza es el mismo de las cantidades, y el sistema de la losa queda en su tipo (por ejemplo, "Treliçada H12 (EPS)"). Todo eso va en un conjunto de propiedades propio, **ARKITETUS_Calculo** (la función, el peso, el bloque y el revoque, el sistema de la losa).

**Cuál usar:** **Para VigaWeb Pro** para VigaWeb Pro; el **IFC** para cualquier otro programa.

## Sobre el programa

Quién hace ARKITETUS, la versión y el contacto.

### Sobre ARKITETUS

Proyecto arquitectónico: planta, cortes, alzados, 3D, cantidades y los planos para el ayuntamiento.

| Información | ARKITETUS |
|---|---|
| **Versión** | 1.3 |
| **Creado el** | 11 de septiembre de 2026 |
| **Creador** | Anisio Goulart, Ingeniero Civil |
| **E-mail** | contato@arkitetus.com.br |
| **Sitio** | https://www.arkitetus.com.br |

**♥ Apoyar ARKITETUS:** ARKITETUS es gratuito. Si le ayuda en su trabajo, una donación mantiene el desarrollo: https://www.arkitetus.com.br/doar

La misma información está en el programa, en **Ayuda ▸ Acerca de ARKITETUS**.
