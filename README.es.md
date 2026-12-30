# SafeCopy · Copia y verifica tus tarjetas

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md) · **Español**

**Gratis y sin registro** · [Mac · versión estable](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.2) · [Windows · versión beta](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.1-win-beta.1)

## Mac · versión estable

Solo para Mac con chip de Apple · App notarizada por Apple · [Notas de la versión](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.2)

| Tu Mac | Versión recomendada | Descarga |
| --- | --- | --- |
| **macOS 26 o posterior** | **1.1.2 (compilación 12)** | [**DMG**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.2/SafeCopy-1.1.2-arm64.dmg) · [ZIP](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.2/SafeCopy-1.1.2-arm64.zip) |
| macOS 12–15 | 1.1.0 (compilación 10) | [**DMG**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.dmg) · [ZIP](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.zip) |

Las opciones «Copia», «Biblioteca», «Informes», «En serie» y «En paralelo» se resaltan en naranja tanto en el tema claro como en el oscuro. Los controles conservan el aspecto nativo de macOS.

Usa **Visualización → Acercar** para leer los nombres de archivo y ver el progreso. La barra de navegación conserva su tamaño. Los controles «En serie», «En paralelo» y el selector del algoritmo se amplían con el contenido y mantienen el aspecto nativo de macOS.

## Windows · versión beta · 1.1.1 Beta 1

**Windows 10 / 11 · x64 (Intel / AMD)**

[**Instalador EXE**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.1-win-beta.1/SafeCopy-1.1.1-win-x64-beta-Setup.exe) · [**ZIP portátil**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.1-win-beta.1/SafeCopy-1.1.1-win-x64-beta-portable.zip) · [Notas de la beta](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.1-win-beta.1)

> La versión para Windows no está firmada. Se ha probado en Wine y falta validarla en un PC con Windows. Usa material que ya tenga otra copia de seguridad y conserva la tarjeta original.

<details>
<summary>Ver la interfaz de Windows</summary>

![Ver la interfaz de Windows](images/windows/1.1.1-beta.1/workspace.png)

</details>

_Las capturas de las funciones que aparecen a continuación corresponden a la versión estable para Mac._

## ¿Ya puedo formatear esta tarjeta?

Se acaba el rodaje. Los archivos aparecen en los dos discos y ocupan lo mismo. ¿Cómo compruebas que ambas copias coinciden con los originales? Después de todo un día grabando, ¿quién tiene tiempo para ver cada toma dos veces?

Por eso hice SafeCopy. **Fíjate en la primera fila. La copia, en azul, ya va por el 100 %. La verificación, en verde, aún va por el 58 %. Yo guardaría la tarjeta un rato más.**

![Dos tarjetas, dos discos y cuatro tareas en paralelo. La primera copia sigue en verificación.](images/1.1.0/es-ES/copy.png)

SafeCopy lee cada original y cada copia y compara sus sumas de verificación. La tarjeta A003 también se está copiando al SSD. Antes de reutilizarla, comprueba el resultado de **cada destino**.

<details>
<summary><b>Ver el progreso de cada archivo</b></summary>

A003C0048.MXF ya pasó la verificación. SafeCopy está verificando el 0049 y acaba de copiar el 0050.

![Detalle de los archivos de origen y destino con su progreso de copia y verificación](images/1.1.0/es-ES/verify.png)

</details>

## Las tarjetas a la izquierda, los discos a la derecha

Suelo grabar en tarjetas SD. A menudo, una sola tarjeta se lee mucho más despacio de lo que el SSD puede escribir. Con SafeCopy puedo copiar varias a la vez y verificar cada copia. En cuanto elijo los orígenes y destinos, las tareas aparecen en el centro.

| Qué necesitas | Tarjetas | Discos | Tareas |
| --- | --- | --- | --- |
| Reunir el material de tres cámaras | 3 | 1 | 3 |
| Llevarte una copia y dejar otra en el estudio | 1 | 2 | 2 |
| Hacer dos copias de cada cámara | 2 | 2 | 4 |
| Una combinación que he probado | 8 | 2 | **16** |

Elige **En paralelo** si los lectores, los puertos y los discos aún tienen margen. Si varias tarjetas comparten un concentrador saturado o el disco ya escribe a su máxima velocidad, prueba **En serie**. El número de tareas indica cuántas copias se harán. La velocidad depende del equipo.

**Puedes elegir qué copiar en cada tarea.** Para archivar la tarjeta completa, elige «Todos los archivos». Así conservas las carpetas de la cámara y los archivos auxiliares. Para montaje puedes enviar solo vídeo y audio a otro disco. Esa selección parcial no sustituye a la copia completa.

## ¿En qué disco quedó aquella toma del amanecer?

Abre la **Biblioteca** y busca la nota «Amanecer en la costa». En la imagen, A002C0001.MXF está en **D12** y hay otra copia en D11. Añade las tomas que necesitas a «Pendientes». Ahora ya sabes qué disco conectar para recuperarlas y verificarlas.

![La Biblioteca muestra la ubicación de una toma y su segunda copia con los discos desconectados](images/1.1.0/es-ES/library.png)

También funciona con proyectos anteriores. Escanea las carpetas una vez o importa informes JSON de SafeCopy. Aunque desconectes los discos, podrás buscar por nombre de archivo, modelo de cámara, ruta, etiqueta del disco o nota.

## ¿Y si se suelta el cable a mitad de la copia?

Vuelve a conectar la tarjeta y el disco originales y pulsa «Comprobar y reanudar». SafeCopy conserva los archivos que coinciden, vuelve a copiar desde el principio los que quedaron a medias y al final verifica todos los archivos.

SafeCopy registra los archivos temporales que crea al reanudar la copia. Si la app vuelve a cerrarse inesperadamente, puede identificar y eliminar con mayor fiabilidad los archivos vacíos que creó. Conserva los archivos cuyo origen no puede confirmar.

![Al abrir SafeCopy puedes revisar y reanudar las cuatro tareas interrumpidas](images/1.1.0/es-ES/recovery.png)

**Puedes comprobar la copia meses después.** Si el informe local conserva todas las sumas de verificación, basta con conectar el disco de destino y elegir «Volver a verificar la copia». Si falta un archivo o se ha dañado, conecta el original. Cuando sea posible, «Reparar archivo» te permitirá copiar solo ese archivo y conservar aparte la copia dañada.

<details>
<summary><b>Qué puedes entregar junto con el disco</b></summary>

Busca las tareas por fecha y exporta un informe en HTML o JSON. Quien reciba el disco podrá consultar las rutas y los resultados de la verificación.

![Selección de tareas por fecha y exportación de informes en el tema claro](images/1.1.0/es-ES/reports.png)

Puedes sincronizar los informes con iCloud y guardar por separado una copia del catálogo de la Biblioteca. Ninguna opción incluye el material original.

</details>

## ¿Qué algoritmo elijo?

Para empezar o archivar material, deja **SHA-256**, la opción predeterminada. Si ya tienes sumas **XXH64**, usa el mismo algoritmo para poder compararlas. En un proyecto nuevo también puedes probar **XXH3-64**, una variante más reciente de xxHash. Las sumas de ambas variantes no son intercambiables. Si el límite está en el lector o el disco, cambiar de algoritmo quizá no acelere la tarea.

Pulsa el nombre del algoritmo en «Copia». SafeCopy recuerda tu elección para las tareas nuevas y conserva el algoritmo original al volver a verificar las anteriores.

## Pruébalo sin conectar una tarjeta

1. **Mac** — Abre el DMG correspondiente y arrastra SafeCopy a Aplicaciones. **Windows** — Ejecuta el instalador o descomprime todo el ZIP y abre SafeCopy.exe.
2. Abre «Guía de copia» y practica con el material de ejemplo. La guía no lee ni modifica tus archivos.
3. Busca una toma en «Biblioteca» y consulta en «Informes» dónde se guardó.

**Actualizar en Mac** Espera a que terminen la copia y la verificación, cierra SafeCopy y sustituye la app con la del DMG correspondiente. Si usas macOS 12–15, puedes seguir con la versión 1.1.0 (compilación 10). Si la instalaste desde el [Mac App Store](https://apps.apple.com/app/id6834344181), actualízala desde la tienda. Las dos ediciones pueden guardar el historial local por separado.

[Ayuda](https://citizenlau.github.io/safecopy-support/support/) · [Comunicar un problema](https://github.com/citizenLAU/safecopy-support/issues) · [Privacidad](https://citizenlau.github.io/safecopy-support/privacy/)

Las capturas usan material de ejemplo y las velocidades son ilustrativas. En este repositorio se publican los instaladores y las notas de cada versión. Para recibir avisos, elige **Watch → Custom → Releases**.
