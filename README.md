# Listas

Listas de chequeo personales de Andrés: mercado, herramientas para llevar, compras, cosas por hacer. Se pueden compartir para trabajarlas con otra persona.

- App: https://handeress.github.io/Listas-/ (código público, sin datos). Prueba sin datos: `?demo`.
- Datos propios: repo privado `handeress/Bitacora-datos`, carpeta `listas-personales/` (un archivo por lista). Usa la misma llave de la Bitácora; si no la encuentra, se pega en Ajustes (punto de arriba a la derecha).
- Listas compartidas: repo privado `handeress/Listas-compartidas`, carpeta `c/`, **cifradas** (AES-GCM). La clave de cada lista va solo en el enlace que se comparte, así quien recibe una lista no puede abrir las demás.

## Uso

- Inicio: listas, buscar y **+** para crear. Mantener presionada una lista → borrar.
- Fila: círculo de selección · categoría (ícono; toca para elegir) · texto · ✓ hecho · ✕ cancelado · **+** nota (texto, enlaces, imágenes; se ve en color si tiene algo).
- Flechas de arriba: ordenan por hecho o cancelado (otra vez = al revés). Con «Filtrar grupos» encendido ordenan dentro de cada grupo.
- Debajo de la búsqueda, en letra tenue: «Guardando…», «Guardado» y luego la fecha y hora del último guardado en GitHub (sin señal: «En el aparato · sin señal»).
- Grupos (listas, no tableros): botón de capas → nombre y ✓; ahí se renombran, se cambia el color (tocar el punto) y se borran. Con tareas seleccionadas sale arriba el desplegable de grupo. «Filtrar grupos»: organiza por grupos con título (contador, plegable, + para agregar ahí; toque largo selecciona el grupo); al apagarlo vuelve al orden de creación. Ojo: pinta cada tarea con el color de su grupo sin cambiar el orden. Filtrar y ojo se guardan solo en ese aparato.
- Botones con selección: borrar (con deshacer), marcar hecho, marcar cancelado, mover a otra lista.
- **+10** agrega espacios. Compartir: «Trabajar juntos» (enlace sincronizado), «Enviar solo una copia» (texto), «Dejar de compartir».

## Tableros (segundo tipo)

Se crean con el **+ cuadrado** del inicio (el redondo crea listas). Tienen secciones con título editable y plegable, y tarjetas en 2 columnas (más en el PC): círculo de selección, + de nota, ícono grande, nombre, detalle corto, ✓ y ✕. Hay «+ tarjeta» al final de cada sección y «+ sección» al final. Mover sirve para cambiar de sección o pasar a otra lista o tablero. La flecha ↑↓ ordena cada sección. Una sección sin tarjetas llenas se puede quitar con la ✕ roja.

En el archivo: `"tipo":"tablero"`, `"secs":{"<id>":{"id","nombre","o","t"}}` y cada ítem lleva `"sec"` y `"sub"` (detalle). Claude puede mandar un tablero por el buzón: `{"tipo":"tablero","nombre":"…","secciones":[{"nombre":"…","items":[{"txt":"…","cat":"🔦","sub":"…"}]}]}`.

En el archivo, grupos: `"grupos":{"<id>":{"id","nombre","c","o","t"}}` (c = color 0–7) y cada ítem lleva `"g"`.

## Formato de una lista (`listas-personales/<id>.json`, lo escribe la app)

```json
{"id":"…","nombre":"Mercado","t":1764000000000,"items":{
  "<idItem>":{"id":"…","txt":"Leche","cat":"🛒","est":"hecho|cancelado|","nota":{"txt":"…","imgs":["data:image/jpeg;base64,…"]},"o":0,"t":1764000000000}},
 "quit":{"<idItemBorrado>":1764000000000},"borrada":false}
```

Cada ítem lleva su hora de cambio (`t`); al sincronizar gana el cambio más reciente de cada ítem. `quit` son los ítems borrados.

## Lo que manda Claude: `listas-personales/buzon/<id>.json`

```json
{"nombre":"Compras despiece cocina","items":["Tornillos 1 1/2\"",{"txt":"Cola D3","cat":"🔩","nota":"Galón"}]}
```

La app la crea una sola vez como lista `claude-<id>`. Claude no escribe en los archivos de las listas.

## Versiones

Subir `VERSION` en index.html y `CACHE` en sw.js en cada cambio. Para actualizar en el celular: cerrar y abrir dos veces con internet.

- 1.45 (25/12/2026): si pasa 1 minuto sin tocar la app, las listas compartidas se revisan cada minuto en vez de cada 5 s (con la ventana quieta en el PC hacía más de 2.700 consultas en 2 horas); al tocarla vuelve de una a cada 5 s.
- 1.44 (25/12/2026): el botón **+10** pasa a ser **+** y agrega una sola fila, lista para escribir (también para quien recibe). **+ grupo** al pie: crea el grupo escribiendo su nombre, sin tareas. Tocar el **nombre** del grupo lo edita ahí mismo (Enter o tocar por fuera guarda); la flecha o el espacio libre lo pliegan. **Mantener tocado** el título selecciona el grupo (tocar otros los suma, aunque estén vacíos): borrar con sus tareas (con Deshacer), mover a otra lista con su nombre, ✓, ✕, compartir, subir y bajar. **Compartir solo unos grupos**: enlace aparte; quien recibe ve una lista normal con esos grupos y nada más (sirve con versiones anteriores de la app). Los grupos compartidos llevan ícono en el título y se administran también desde Compartir. En el archivo: `l.parc[id]={id,key,tok,gs,nombre,tn,creada,parts,regL,fuera,revocada,t}`; en `Listas-compartidas/c/<id>.json` van solo las tareas de esos grupos, cifradas. El grupo y el puesto de cada tarea los decide el dueño; lo que sale del grupo se quita para los demás con su hora en `fuera` y nunca borra la del dueño; una tarea sin grupo que cree quien recibe entra al primer grupo compartido. Primero suben las listas propias y después lo compartido. Prueba: `Bitacora-datos/herramientas/pruebas/grupos_listas.py`.
- 1.43 (23/12/2026): mover una fila desde cualquier punto: mantenerla tocada y arrastrar (si se suelta ahí mismo, queda seleccionada; con el mouse se arrastra de una desde los íconos). Con grupos a la vista, arrastrarla a otro grupo la cambia de grupo (aviso con Deshacer; sirve en grupos vacíos o cerrados). Con varias seleccionadas se mueven todas. Botón Dividir en cada fila (reemplaza los puntos de arrastre): título en negrita y líneas debajo; con el cursor en medio del texto parte ahí. Ya dividida, el botón o Enter agregan otra línea; la × la quita. En el archivo las líneas van en el ítem: `"lin":[{"id","txt"}]`. Quien recibe puede dividir pero no mover. Prueba: `Bitacora-datos/herramientas/pruebas/mover_dividir_listas.py`.
- 1.42 (22/12/2026): **Novedades** (campana con número rojo en el inicio y junto al nombre de cada lista compartida): el dueño ve lo que hacen los demás (tareas nuevas, ✓/✕, notas, fotos, textos, encargado, nombre de la lista); quien recibe ve solo las tareas nuevas. Aviso con «Ver» si la app está abierta; no llega con la app cerrada. Sale del registro de cada tarea (`it.reg`, ahora también con `nuevo|texto|nota|foto|enc|desh`) y de `l.regL` (nombre y secciones); lo leído queda por aparato (`M.av`). El dueño puede borrar la nota de otra persona (caneca al lado del nombre, con Deshacer) y la nota principal («Borrar nota»); la nota borrada queda vacía con su fecha para que no vuelva al sincronizar. Prueba: `Bitacora-datos/herramientas/pruebas/novedades_listas.py`.
- 1.0 (24/11/2026): listas con selección, categoría, hecho, cancelado y nota; ordenar, mover, +10, buscar, compartir cifrado, sin señal, buzón de Claude.
- 1.1 (24/11/2026): engranaje para Ajustes (naranja = por enviar, rojo = error), ✓ guardar y ✕ descartar los cambios desde que se abrió la lista, línea bajo cada texto, filas más juntas, fondo verde en las hechas.
- 1.14 (27/11/2026): número centrado; quien recibe: sin categoría ni barra de botones, flechas de ordenar más grandes, botón + agrega 5 filas.
- 1.13 (27/11/2026): sin ✓ y ✕ en la barra (se marca en cada fila); quien recibe la lista no tiene caneca ni mover.
- 1.12 (27/11/2026): quien recibe una lista compartida ve el título arriba (sin atrás, buscar ni ajustes); atrás cierra la app.
- 1.11 (27/11/2026): en los hechos todo queda en gris claro (texto, íconos en gris, botones opacos); el ✓ queda verde suave.
- 1.10 (27/11/2026): fondo de los hechos más claro que el fondo de la app (#fcfaf6), en listas y tableros.
- 1.9 (26/11/2026): sin aviso de instalar (botón en Ajustes); compartidas: lectura sin caché, reintento inmediato si chocan, revisión cada 8 s y estado visible junto a «compartida».
- 1.8 (25/11/2026): copiar con ítems seleccionados copia solo esos.
- 1.7 (24/11/2026): botón copiar (abajo, junto a compartir): solo los textos con «- » para viñetas de WhatsApp, sin las canceladas.
- 1.6 (24/11/2026): tarjetas cuadradas al estilo de la referencia (taupe y gris claro alternados, nombre arriba a la izquierda, ícono grande, detalle subrayado abajo).
- 1.5 (24/11/2026): número fijo por ítem a la izquierda (flecha para volver a ese orden) y puntos a la derecha para arrastrar y reordenar.
- 1.4 (24/11/2026): botón embudo (a la derecha de la barra): pendientes arriba, hechas y canceladas al final, automático mientras esté encendido; también en tableros.
- 1.3 (24/11/2026): tableros de tarjetas por secciones; 40 íconos.
- 1.2 (24/11/2026): hechas en taupe claro; al abrir la app entra a la última lista usada.

- 1.15 (28-nov-2026): tono taupe medio por defecto (el claro queda en Ajustes → Tono de la app); filas y tarjetas hechas con fondo hundido, texto e íconos en taupe tenue y ✓ verde apagado.

## 1.17 (30-nov-2026) · Subidas agrupadas
Los cambios ya no suben uno por uno (2,5 s después de cada toque): se juntan y suben a lo sumo cada 20 s mientras se edita (6 s si la lista es compartida), y de una al tocar Guardar, al salir de la app o al ocultarla. La espera no se alarga con más cambios. Si llega un cambio mientras se está subiendo, se vuelve a subir 3 s después. Probado: 10 cambios en 12 s → 1 subida (antes ~10).
- 1.41 (21/12/2026): filtro de encargado (persona + flecha) en la fila de las flechas de ✓ y ✕, sobre la columna de encargado; el + de cada grupo queda a la izquierda, debajo del círculo de selección.
- 1.40 (21/12/2026): + pequeño al final de cada grupo (fila nueva en ese grupo, con teclado). Quien recibe: abre organizada por grupos, sin ojo, sin «Mostrar grupos» y sin arrastrar; botón para filtrar por encargado; arriba deshacer paso a paso (en vez de la ✕), actualizar y guardar con disquete (en vez del ✓). Aviso «Guardado» debajo del botón, más grande. Sincronización: cada 5 s pregunta a GitHub si cambió la compartida (ETag, 304 no gasta cupo); en la lista del dueño se une sola, a quien recibe le sale un punto rojo en Actualizar (al abrir o volver a la app se une sola). Quien recibe sube al guardar, al salir o cada 20 s.
- 1.39 (19/12/2026): botón de encargado en cada tarea (a la derecha de los puntos): se escribe el nombre y queda en la fila; al tocarlo se edita o se quita, y abajo salen los nombres ya usados en cualquier lista. Botón para contraer o abrir todos los grupos (junto a «Mostrar grupos»). En el PC: Tab pasa del título a las tareas, una por una; Enter y ↓ bajan, ↑ sube; los botones quedan para el mouse. En el PC abre el inicio (en el celular, la última lista; al recargar con F5 se queda donde estaba). En el archivo, el encargado va en el ítem como `"enc"`.
- 1.38 (17/12/2026): aviso rojo fijo arriba si no sube: de una si la llave no sirve o venció (401), y después de 1 hora si es otra falla; tocarlo abre Ajustes. uso.js 2.1: cuenta los botones por nombre (aria-label, nunca el texto de las tareas) para saber qué funciones se usan.
- 1.37 (16/12/2026): corregido: ventanas que se cerraban solas (dos repintadas seguidas pedían dos retrocesos al navegador; ahora solo uno a la vez). La ventana de grupos no se cierra al tocar por fuera y conserva lo escrito si la app sincroniza; la lista unida al sincronizar sigue siendo el mismo objeto. «Grupo» muestra solo los grupos de la lista (sin «Grupo…», «Sin grupo» ni «+ Nuevo grupo»); si la tarea ya está en el grupo, tocarlo la saca.
- 1.36 (16/12/2026): el ojo esconde los grupos con sus tareas (quedan las que no tienen grupo, con un aviso de cuántas hay escondidas; la búsqueda sí las encuentra y la escoba no las toca). Reemplaza los colores por fila y el nombre pequeño de grupo de la 1.25 y la 1.30. «Filtrar grupos» pasa a llamarse «Mostrar grupos».
- 1.35 (16/12/2026): las filas salen sin número; botón «123» en la barra de la lista para numerarlas cuando haga falta (de corrido, en el orden que se ve; se recuerda por lista en cada aparato).
- 1.34 (16/12/2026): con tareas seleccionadas, botón + junto a «Grupo…» para crear un grupo y meterlas de una; la barra de selección queda fija debajo de la búsqueda al bajar.
- 1.33 (16/12/2026): corregido: al seleccionar o tocar una tarea que ya tenía texto, si había filas vacías antes, se iba al final de la lista. Ahora solo se acomoda una fila recién escrita (con grupos, dentro de su grupo), y al seleccionar la fila queda en el mismo punto de la pantalla.
- 1.32 (16/12/2026): al salir de la lista con atrás, la casita o el +, lo cambiado se guarda y sube de una, con aviso «Guardado» (solo si hubo cambios). El ✕ sigue descartando.
- 1.31 (16/12/2026): el ✓ guarda y se queda en la lista (aviso «Guardado» y el botón se hunde al tocarlo); botón + entre el ✓ y Ajustes para crear una lista nueva sin ir al inicio; mantener tocado cualquier punto de la fila selecciona y, con selección activa, un toque en cualquier parte de otra fila (también íconos y puntos de arrastre) la suma o la quita.
- 1.30 (15/12/2026): con el ojo encendido, el nombre del grupo sale en letra pequeña encima de la primera tarea de cada tramo (si el grupo está repartido, se repite en cada tramo).
- 1.29 (14/12/2026): borrar una lista (papelera o «Borrar la lista») ya no pide confirmación; queda Deshacer en el aviso.
- 1.28 (14/12/2026): flecha del ✓: primer toque 1.º sin marcar, 2.º ✓, 3.º ✕; segundo toque 1.º ✓, 2.º sin marcar, 3.º ✕. Las tachadas (✕) con el mismo fondo hundido que las hechas.
- 1.27 (14/12/2026): papelera en cada fila de la página principal para eliminar la lista o tablero (primer toque muestra «¿Borrar?», el segundo borra; aviso con Deshacer).
- 1.26 (14/12/2026): escoba en la barra de la lista (quita de una todas las hechas y canceladas) y botón Deshacer entre la escoba y «Filtrar grupos» (devuelve lo último quitado con la escoba o con borrar en bloque, en su orden; hasta 20 pasos, solo en esa sesión).
- 1.25 (12/12/2026): línea de guardado bajo la búsqueda; grupos por lista (crear, renombrar, color, borrar; asignar con el desplegable al seleccionar); «Filtrar grupos» en texto reemplaza el embudo en listas (se quitó «pendientes arriba»; queda en tableros); ojo de colores por grupo; se quitaron de la fila de flechas el orden por número, seleccionar todo y el orden por nombre; arrastrar solo dentro del grupo; copiar lleva títulos de grupo.
- 1.24 (04/12/2026): botón Instalar (flecha abajo) arriba a la derecha para quien recibe una lista: en Chrome/Vivaldi abre el instalador; en iPhone, Firefox o Samsung muestra los pasos. Así la abre siempre, aun sin señal, y se pone al día cuando vuelve internet. Guarda en el aparato de una al ocultar, recargar o cerrar (antes se podía perder el último cuarto de segundo). En la app instalada sin listas sale un campo para pegar el enlace compartido (el iPhone guarda la app instalada aparte de Safari).
- 1.23 (04/12/2026): la nota sube encima del teclado (Firefox y otros navegadores tapaban lo escrito); listas sin emojis de categoría (los tableros conservan su ícono; los datos no se borran); quien solo recibe listas ve el tema claro por defecto (se puede cambiar en Ajustes).
- 1.22 (04/12/2026): mantener tocada una tarea o tarjeta la selecciona; con selección, arriba junto al filtro: cuenta (toca para salir), borrar, mover, ✓ y ✕ en bloque (quien recibe: solo ✓ y ✕); el círculo hace lo mismo; atrás quita la selección. Listas compartidas: cada persona que abre el enlace queda como Usuario 1, 2… (parts: {id: hora de entrada}); desde la tercera, el nombre de las tareas queda bloqueado para todos los que la recibieron (no para el dueño); pueden agregar tareas (salen con U#, solo las edita quien las creó), marcar ✓/✕ y escribir su propia parte de la nota (it.notas[id]); el dueño ve en la nota el registro de quién marcó (it.reg). Compartidas suben 2 s después de cada cambio; envío con keepalive al cerrar; tareas que cambian desde otro aparato parpadean; "Copiar el enlace" en Compartir; aviso si se abre dentro del navegador de Facebook/Instagram/TikTok.
- 1.21 (04/12/2026): al compartir se envía solo el enlace (antes iba «Lista …: » delante y al copiarlo y pegarlo en el navegador no abría); aviso si abres el enlace de una lista tuya; aviso visible si quien recibe no puede cargar la lista.
- 1.20 (04/12/2026): botón de cámara junto al ⊕ en cada fila y tarjeta (abre la cámara y la foto queda en la nota de esa tarea); flechas ‹ › en la nota para pasar a la tarea anterior o siguiente sin cerrarla (guarda al pasar).
- 1.19 (03/12/2026): los ítems con nota o fotos muestran el botón de nota como círculo naranja lleno con líneas, con el número de fotos encima; se ve igual en filas hechas (antes el ⊕ quedaba apagado y no se notaba que había nota).
- 1.18 (03/12/2026): el ‹ de arriba pasa a ser botón Inicio (casita) en listas y Ajustes: va directo al inicio sin depender del historial del navegador (en el PC se salía de la página). El ✓ guarda y lleva al inicio; el ✕ descarta y lleva al inicio. El atrás del celular sigue igual.
