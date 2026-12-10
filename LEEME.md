# Sitio de campaña — Fredy Zegarra Black (versión reparada v2)

## ✅ Cómo abrir el sitio

**Ahora funciona con doble clic sobre `index.html`.** Ya no es obligatorio usar un
servidor local: si el navegador bloquea la aplicación por abrirse como archivo
(`file://`), la página carga automáticamente una versión alternativa
(`assets/app-local.js`) con exactamente el mismo contenido y el mismo chat.

Los lanzadores locales siguen disponibles por si prefieres ver el sitio igual que
en internet: `iniciar-mac.command` (Mac), `iniciar-windows.bat` (Windows) o
`python3 -m http.server 8000` en una terminal.

Para publicarlo (cPanel, Netlify, GitHub Pages, etc.) sube el contenido de esta
carpeta. Funciona **en la raíz del dominio o en cualquier subcarpeta**, e incluso
si el visitante entra con la URL terminada en `/index.html`.

## 🔧 Qué estaba fallando y qué se corrigió

### 1. El botón del chat (el «RAG») no respondía al presionarlo
Dos causas independientes:

- **Doble clic (`file://`).** Los navegadores bloquean los módulos de JavaScript
  cuando la página se abre como archivo local, así que la aplicación nunca
  arrancaba: el botón se veía, pero estaba muerto. Ahora `index.html` detecta ese
  caso y carga `assets/app-local.js`, una versión en formato clásico que los
  navegadores sí ejecutan desde `file://`.
- **Página fuera de la raíz del dominio.** El enrutador interno solo reconocía la
  ruta `/`; en una subcarpeta (o abriendo `/index.html`) fallaba y **dejaba la
  página en blanco**. Ahora calcula su ruta base automáticamente en cualquier
  ubicación.

### 2. El contenido nuevo se revertía al contenido antiguo
El `index.html` traía el contenido actualizado (gestión organizada por años
2023–2026, 130 semáforos inteligentes, 95.9% de ejecución 2025…), pero el
JavaScript renderizaba una **versión anterior** de la página (300 cámaras, sin
bloques por año). Al terminar de cargar, React detectaba la diferencia y
**reemplazaba el contenido nuevo por el antiguo** ante los ojos del visitante.
Se actualizó el JavaScript para que renderice exactamente el mismo contenido que
el HTML: hoy servidor y navegador muestran lo mismo, sin parpadeos ni reversiones
(verificado con comparación automática: 0 diferencias de texto).

### 3. Rutas absolutas residuales
Quedaban referencias absolutas dentro del JavaScript (`/assets/styles-….css` y
las fotos `/__l5e/…`) que se rompían fuera de la raíz del dominio y generaban
peticiones 404. Se convirtieron a relativas.

## 🤖 Base de conocimiento del chat: datos alineados con la página

El motor del chat no se tocó. Solo se actualizaron las respuestas cuyo dato ya no
coincidía con lo que hoy afirma la propia página (ninguna cifra fue inventada;
todas provienen del contenido del sitio):

- Ejecución presupuestal: se añadió el **95.9% de 2025** (antes solo mencionaba 2024).
- Megaproyecto de seguridad: central de monitoreo con capacidad para **210 cámaras**,
  lectura de placas, fibra óptica, drones autónomos y PAR (antes decía «meta de
  300 cámaras»).
- Obras viales en cinco urbanizaciones: **más de S/ 12 millones** (antes S/ 13).
- Semaforización inteligente: **ya en funcionamiento** —130 semáforos vehiculares,
  182 peatonales y 120 cámaras de flujo, S/ 7 millones vía Obras por Impuestos—
  (antes figuraba como «proyectada»).
- Nueva entrada: **mejoramiento de la Piscina Municipal** (S/ 1.5 millones:
  techado, drenaje pluvial, cuarto de máquinas y tribunas).

## 🧪 Verificación realizada

Probado con un navegador Chromium real en cinco escenarios: dominio raíz,
subcarpeta, subcarpeta con `/index.html` explícito, doble clic (`file://` con
módulos bloqueados) y `file://` con permisos ampliados. En todos: página completa,
botón del chat activo, respuestas correctas con los datos actualizados y consola
sin errores. (Nota: al abrir con doble clic, el navegador registra dos avisos CORS
por los módulos bloqueados; son inofensivos y no visibles para el visitante.)

## 🆕 Actualización de agosto de 2026: consolidado de obras 2023-2026

Se incorporó al sitio el consolidado municipal de obras (34 obras):

- **Nueva sección «Obras»** (`#obras`), con enlace propio en el menú superior.
  Muestra las obras agrupadas por año —8 en 2023, 10 en 2024, 8 en 2025 y 8 en
  2026— cada una con su código (O-1 … O-34), su denominación y su estado
  (Culminado / En ejecución), más un resumen: 34 obras, 29 culminadas,
  5 en ejecución y 10 obras culminadas en 2024 (año de mayor ejecución).
- **Sección «Gestión»**: la Piscina Municipal pasó al bloque de 2025 porque el
  consolidado la registra como culminada (obra O-25); el bloque de 2026 ahora
  resume las 3 obras culminadas y las 5 en ejecución de este año.
- **Base de conocimiento del chat (RAG)**: se añadió el capítulo «Consolidado de
  obras 2023-2026» con siete entradas nuevas (total de obras, obras de cada año,
  obras en ejecución y urbanizaciones beneficiadas) y se alineó la respuesta
  sobre la Piscina Municipal. La base pasó de 74 a 81 preguntas.
- Se regeneró `assets/app-local.js` para que el chat siga funcionando con doble
  clic, y se verificó que el HTML pre-renderizado y el render de React coinciden
  (0 diferencias de texto: no hay reversión de contenido ni parpadeo).

## 📁 Estructura

```
index.html                  ← página principal (doble clic ya funciona)
favicon.ico
assets/
  styles-….css              ← estilos
  index-….js  routes-….js   ← aplicación (módulos, para servidor/hosting)
  app-local.js              ← misma aplicación en formato clásico (respaldo file://)
__l5e/assets-v1/            ← fotos (candidato y logo del partido)
iniciar-mac.command / iniciar.sh / iniciar-windows.bat  ← servidor local opcional
LEEME.md                    ← este archivo
```

## 📝 Nota para la publicación
Las etiquetas `og:image` / `twitter:image` (imagen al compartir el enlace en
redes) siguen apuntando a `/__l5e/…`. Cuando el sitio tenga su dominio
definitivo, conviene reemplazarlas por la URL completa, por ejemplo:
`https://tudominio.pe/__l5e/assets-v1/2763be67-…/zegarra-black.jpg`.

## 🆕 Actualización de agosto de 2026 (2): letra más grande y sugerencias continuas

### 1. Tipografía legible en celular
Se agregó al final de `assets/styles-CyarxWSb.css` un bloque de reglas que **solo
se activa en pantallas de hasta 767 px** (celulares). No modifica nada en
computadora ni en tablet:

| Texto | Antes | Ahora (celular) |
|---|---|---|
| Etiquetas pequeñas (`2023 · Orden y destrabe`, `O-25`, `Culminado`…) | 10–11 px | 12–13 px |
| Texto secundario (`text-xs`) | 12 px | 13 px |
| Texto de tarjetas y listas (`text-sm`) | 14 px | 15 px |
| Párrafos (`text-base`) | 16 px | 17 px |
| Subtítulos (`text-lg` / `text-xl` / `text-2xl`) | 18 / 20 / 24 px | 19 / 21 / 25 px |

También se abrió un poco el interlineado y se redujo el espaciado entre letras de
las etiquetas en mayúsculas, para que no se corten al crecer.

### 2. El chat «Black Smart AI» ahora sugiere después de cada respuesta
- Antes las sugerencias aparecían **solo al abrir el chat** y desaparecían con el
  primer mensaje. Ahora, **después de cada respuesta se muestran 4 sugerencias
  nuevas** bajo el título «También puedes preguntar».
- Las sugerencias son **relacionadas con la pregunta que se acaba de responder**:
  se priorizan preguntas del mismo capítulo de la base de conocimiento
  (seguridad, obras, propuestas, trámites…) y con mayor coincidencia de términos;
  se completa con una pregunta de otro tema para invitar a seguir explorando.
- **No se repiten** preguntas ya respondidas en la misma conversación.
- Si el asistente no entiende bien la consulta, las opciones del mensaje
  «¿Quizás te refieres a…?» ahora aparecen como **botones tocables**.
- Si el tema queda fuera de la base de conocimiento, vuelven las preguntas
  generales (quién es, logros en seguridad, obras, propuestas, elecciones).
- El motor de búsqueda del chat (`s`, `l`, `u`, `zzRank`, `zzOk`) **no se tocó**:
  las sugerencias son una capa nueva (`zzIndex`, `zzRelated`, `zzGuess`, `zzSug`).

### 3. Chat más cómodo de leer y de usar en el celular
- Texto de las burbujas: 15 px en computadora y **16 px en celular**.
- Botones de sugerencia más grandes (14.5 px en celular) y con más aire.
- El campo de escritura usa 16 px: **evita el zoom automático del iPhone** al
  tocar el teclado.
- En celular la ventana del chat ocupa el ancho disponible y ajusta su alto a la
  pantalla (`100dvh`), así no queda cortada por la barra del navegador.

### 4. Verificación
- `assets/app-local.js` regenerado con esbuild (respaldo para abrir con doble clic).
- Prueba de hidratación con jsdom: **0 diferencias de texto** entre el HTML
  pre-renderizado y el render de React (no hay reversión de contenido).
- Prueba automática del chat: se abre, muestra 4 sugerencias iniciales, responde
  al tocarlas y entrega 4 sugerencias nuevas y relacionadas en cada ronda, sin
  errores en consola.

## 🆕 Actualización de agosto de 2026 (3): lectura guiada en el chat

Al tocar una sugerencia (o al enviar una pregunta escrita), el chat ya no salta
al final de la conversación. Ahora:

1. **La pregunta se coloca arriba**, a la vista, apenas se toca.
2. La respuesta queda debajo: el visitante la **lee deslizando el dedo hacia
   arriba**, a su ritmo.
3. **Al final del recorrido aparecen las 4 sugerencias** relacionadas.

Detalles de implementación:
- Cada burbuja de pregunta del visitante lleva el marcador `data-zbq`; tras cada
  envío, la función `zzScroll` calcula la posición de la última pregunta y
  desplaza el área de conversación para dejarla en la parte superior (con 10 px
  de aire).
- Se agregó un **espaciador invisible** al final del área desplazable
  (`aria-hidden`, alto 0 por defecto). Cuando la respuesta es corta y no habría
  suficiente contenido para subir la pregunta hasta arriba, el espaciador crece
  lo justo para que sí se pueda; en respuestas largas queda en 0.
- Con el chat recién abierto (solo el saludo) la vista se mantiene arriba.
- Verificado: hidratación con 0 diferencias, orden en el DOM
  pregunta → respuesta → sugerencias → espaciador, y pruebas de la geometría del
  desplazamiento con respuestas largas y cortas.

---

## Actualización del RAG (base de conocimiento del chat)

Cambios realizados en la base de conocimiento de **Black Smart AI**
(`assets/routes-CgDv_qJj.js`, literal al inicio del archivo):

1. **Se eliminó la entrada de la edad.** Ya no figura ningún dato de edad ni de
   año de nacimiento.
2. **Se eliminaron los movimientos políticos anteriores.** La entrada de la
   regiduría 2019-2022 ya no menciona la organización con la que postuló, y la
   entrada de la elección de 2022 conserva el resultado (19.43% de los votos
   válidos, ONPE) sin nombrar el movimiento. Se mantiene **Ahora Nación** por
   tratarse de la candidatura actual.
3. **Se añadió la formación escolar:** primaria en la **Escuelita Primaria
   Miguel Grau** y secundaria en el **Colegio Nacional de la Independencia
   Americana**. Aparece en la respuesta de «formación académica» y además en una
   entrada propia («¿En qué colegio estudió?», «¿Dónde hizo la primaria y la
   secundaria?», «¿Estudió en el Colegio Independencia?», etc.).

Además se agregó un **filtro previo** en la función `m()` del chat: si el
visitante pregunta por la edad, el año o la fecha de nacimiento, el asistente
responde con cortesía que ese dato no forma parte de su información y ofrece
hablar de la trayectoria, la formación o la gestión. Sin este filtro, al no
existir ya la entrada de la edad, el buscador podía devolver por error alguna
respuesta de obras por año.

La base sigue teniendo **81 preguntas** (se quitó una y se añadió otra).
Tras editar el literal se regeneró `assets/app-local.js` con:

```
esbuild assets/index-D88hnOn-.js --bundle --minify --format=iife --outfile=assets/app-local.js
```

Verificado: recuperación correcta del chat para «¿en qué colegio estudió?»,
«¿dónde hizo su primaria?», «¿estudió en el Colegio Independencia?»,
«¿cuál es su formación académica?», «¿dónde nació?», «¿fue regidor antes?»,
«¿con cuántos votos ganó la alcaldía?» y «¿por qué partido postula?»; y las
preguntas de edad/nacimiento entran al filtro sin devolver dato personal.

---

## Eliminación de las preguntas sobre el asistente

Se retiró de la base de conocimiento todo lo referido al propio asistente y a su
autoría:

- Se eliminaron las entradas **«¿Qué es Black Smart AI? | ¿Quién te creó? |
  ¿Quién te desarrolló?»** y **«¿Cómo funciona Black Smart AI? | ¿De dónde sacas
  la información? | ¿Guardas mis datos?»**.
- En la entrada del apellido Black se quitó la mención al asistente y a su
  desarrollador; ahora explica únicamente el origen del apellido.
- El título de la base y el capítulo final se renombraron («Base de
  conocimiento» y «Ayuda»). Se conservó la entrada **«¿Qué temas puedes
  responder?»**, que no menciona al asistente ni a su autor y es la que usa el
  chat cuando el visitante escribe «ayuda».

La base pasa de 81 a **79 preguntas**.

En el código del chat, el manejador de identidad ya no busca la entrada
eliminada: responde con un texto fijo («Soy el asistente virtual de esta página
web…») que no nombra a ningún desarrollador. Su patrón se amplió para cubrir
«¿quién te creó?», «¿quién te desarrolló?», «¿quién te programó?», «¿cómo
funcionas?», «¿de dónde sacas la información?», «¿guardas mis datos?» y las
menciones a «black smart» o «smart ai».

Nota: el **nombre visible en la interfaz** (botón flotante, cabecera del chat y
saludo inicial) sigue siendo «Black Smart AI», porque no forma parte del RAG.
Puede retirarse también si se desea.

---

## Ajustes de redacción en el RAG

- **Carrera policial a nivel nacional.** La entrada sobre su lugar de nacimiento
  ya no dice que desarrolló en Arequipa la mayor parte de su carrera: ahora
  señala que a lo largo de su carrera policial prestó servicio en diversas
  partes del país y que esa experiencia la puso luego al servicio de su tierra.
  La entrada de formación policial recoge lo mismo («a lo largo de su carrera
  sirvió en diversas partes del país») y suma dos formas de preguntarlo:
  «¿En qué lugares sirvió como policía?» y «¿Dónde trabajó en la Policía?».
- **Se retiró la comparación con otros alcaldes.** La respuesta sobre el aporte
  de su experiencia policial terminaba diciendo que era «algo que pocos alcaldes
  pueden hacer con ese nivel de conocimiento». Se eliminó esa frase para evitar
  cualquier tono de superioridad; ahora la respuesta cierra describiendo la
  coordinación directa con la Policía Nacional y las comisarías de la
  jurisdicción, dejando que el dato hable por sí solo.

La base se mantiene en 79 preguntas.

---

## Reemplazo completo del RAG (agosto 2026)

La base de conocimiento del chat se reemplazó por la versión revisada en el
documento `preguntas-respuestas-rag.docx`.

- La base pasa de **79 a 70 preguntas** y de 12 a **11 capítulos**.
- Se eliminaron 9 entradas: colegio, maestría, ley de reelección, inversión total
  en obras, estado de emergencia, paquete de obras del 30.° aniversario, obras por
  urbanización, por qué postula a Teniente Alcalde, y el capítulo «Ayuda»
  («¿Qué temas puedes responder?»).
- Se actualizaron cifras y redacción en unas 20 respuestas (ejecución presupuestal,
  megaproyecto de seguridad de S/ 15 millones, flota de 8 camionetas y 6 motos,
  4 viveros, tres años consecutivos del Sello Municipal Platinum, mesa de partes
  en Av. Dolores s/n, entre otras).

Se editó el literal al inicio de `assets/routes-CgDv_qJj.js` y se regeneró el
respaldo con:

```
esbuild assets/index-D88hnOn-.js --bundle --minify --format=iife --outfile=assets/app-local.js
```

**Corrección aplicada:** se repuso la entrada «¿Qué temas puedes responder?»
(capítulo «Ayuda»), porque el manejador de la palabra «ayuda» del chat la busca
por nombre. La base queda en **71 preguntas** y 12 capítulos. También se corrigió
una errata en la respuesta sobre ejecución presupuestal («los tres primeros
primeros años» y un doble espacio). El resto de las respuestas quedó literal.

---

## Alineación de la página estática con el RAG (agosto 2026)

El contenido visible de la página (hero, trayectoria, gestión, tarjetas de cifras
y propuestas) se actualizó para que ninguna afirmación contradiga la base de
conocimiento del chat. Los cambios se aplicaron **en los dos lugares** donde vive
ese contenido: el HTML pre-renderizado de `index.html` y el componente dentro de
`assets/routes-CgDv_qJj.js` (si solo se cambia uno, React vuelve a pintar los
valores viejos al hidratar). Después se regeneró `assets/app-local.js`.

Resumen:

- **Hero:** `99.5% / Ejecución presupuestal 2024` → `+99% / Ejecución de
  inversiones`; `S/ 40M+ / Inversión en infraestructura` → `34 / Obras públicas
  2023-2026` (la entrada del monto invertido se eliminó del RAG); `42 / Juntas
  vecinales` → `145`; el rótulo de semáforos ahora dice «vehiculares».
- **Trayectoria:** «III Región Policial – Arequipa» → «Región Policial de
  Arequipa», con la mención al servicio en diversas ciudades del país;
  «Regidor distrital» → «Teniente Alcalde (1er regidor)».
- **Gestión:** el párrafo introductorio ya no cita 99.5%, 95.9% ni S/ 40 millones;
  ahora habla de más del 99% del presupuesto anual de inversiones en los tres
  primeros años, primer lugar regional en 2024 y 34 obras.
- **Viñetas 2024/2025/2026:** se retiraron las 42 juntas vecinales de 2024 (el RAG
  las ubica en 2026), el 95.9% de 2025 y el paquete de S/ 34 millones del 30.°
  aniversario; se añadieron los montos de Prolongación Dolores (S/ 3 M), Francisco
  Mostajo (S/ 3.3 M), 13 de Enero (S/ 2.25 M) y Parque Bancarios (S/ 3 M), el
  Sello Municipal Platinum por tres años consecutivos y los S/ 15 millones del
  megaproyecto de seguridad.
- **Tarjetas de cifras:** `95.9% en 2025` → `+99% del presupuesto anual
  (2023-2025)`; `S/ 11M+` → `S/ 15M+` en seguridad.
- **Propuestas (tarjeta 02)** y el **mensaje de reenganche del chat** ya no citan
  el 99.5%.

El consolidado de 34 obras, la sección de elección y el resto del sitio no
cambiaron.

---

## Versión «Regidor provincial» (diciembre 2026)

El sitio deja la etapa de campaña y presenta a Fredy Zegarra Black como
**regidor de la Municipalidad Provincial de Arequipa (2027-2030)**, con un tono
más sobrio y formal.

### Página
- **Encabezado:** escudo de la Municipalidad Provincial de Arequipa en lugar del
  logo de Ahora Nación; rótulo «Concejo Provincial · Arequipa»; menú Trayectoria ·
  Gestión · Obras · Concejo Provincial y un botón destacado a la derecha.
- **Portada:** «Experiencia y compromiso al servicio de Arequipa», nueva fotografía
  en formato circular y las mismas cuatro cifras de gestión.
- **Trayectoria:** la última etapa pasa a ser «2027–2030 · Regidor provincial de
  Arequipa» (elegido por Ahora Nación el 4 de octubre de 2026).
- **Gestión:** reescrita como «Balance de gestión 2023–2026», ordenada en seis
  áreas de gobierno numeradas (I a VI) más seis cifras clave. No se agregó ningún
  dato nuevo: todo proviene de la versión anterior del sitio y del RAG.
- **Obras:** mismo consolidado de 34 obras, con títulos sobrios (solo el año).
- **Concejo Provincial** (`#concejo`, reemplaza «Propuestas»): funciones del regidor
  (normar, fiscalizar, respaldar, representar) y seis frentes de trabajo tomados de
  sus declaraciones públicas (Diario Correo, 2/10/2026; Diario El Pueblo,
  21/09/2026): central C5 metropolitana, cerco interdistrital, transporte, orden
  urbano y ambiente, fiscalización y transparencia.
- **Sección de cierre** en granate, antes del pie de página (reemplaza «Elección»).
- **Pie de página:** «Sitio informativo personal. No es un canal oficial de la
  Municipalidad Provincial de Arequipa.»
- **Paleta:** granate tomado de la nueva fotografía (bloque al final de la hoja de
  estilos). Para volver al rojo anterior basta con borrar el bloque `:root` de esa
  sección.
- `lang="es"` en el documento, título y descripciones para buscadores y redes.

### RAG (Black Smart AI)
La base pasa de 71 a **75 preguntas** y de 12 a 13 capítulos:
- Se retiró el capítulo «Candidatura 2026» (fechas de votación, local de votación,
  candidato regional) y se reemplazó por «Elecciones 2026 y Concejo Provincial»:
  resultado, proclamación (JEE, 3/11/2026), inicio de funciones, qué hace un
  regidor (Ley 27972), conformación del concejo y por qué no es teniente alcalde.
- «Propuestas para Arequipa» pasa a «Agenda en el Concejo Provincial».
- Nueva entrada «¿Qué hizo como alcalde?» con el balance resumido.
- Las respuestas sobre la gestión distrital pasan a tiempo pasado.
- Corrección: de 400 a 1,700 intervenciones mensuales es un aumento de ~325%
  (antes decía «superior al 500%»); ahora dice «superior al 300%».
- Chat: saludo, despedida y mensajes de ayuda actualizados; sugerencias iniciales
  nuevas; sinónimos nuevos (concejal, consejero, regiduría…).

### Archivos
Los archivos de la aplicación cambiaron de nombre para que ningún navegador
muestre la versión vieja guardada en caché:
`assets/index-Zb1208hy.js`, `assets/routes-Zb1208hy.js`,
`assets/styles-Zb1226rg.css`. Fotos nuevas en
`__l5e/assets-v1/4b7e91d0-fredy-zegarra-black/` y
`__l5e/assets-v1/9f3c2a61-escudo-mpa/`; `favicon.ico` es ahora el escudo de la MPA
(16 a 64 px). Se eliminaron los archivos anteriores y el logo de Ahora Nación.

### Verificación
- HTML pre-renderizado generado a partir del render real de React: la hidratación
  no produce errores y el DOM queda idéntico (no hay reversión de contenido).
- `assets/app-local.js` regenerado; el sitio y el chat funcionan con doble clic.
- Chat probado con más de 30 preguntas (regidor, C5, elecciones, obras por año,
  edad, teniente alcalde, etc.).

### Ajuste: todas las obras culminadas (diciembre 2026)
- Las 5 obras que figuraban «En ejecución» (O-30 a O-34: Los Olmos, urb. Dolores,
  El Rosario/Daniel Alcides Carrión, Las Esmeraldas–Betania y Satélite Chico)
  pasan a «Culminado».
- Se agregaron dos obras entregadas después del corte del consolidado (1/08/2026):
  **O-35** vías y veredas de la urb. Satélite Grande (Diario El Pueblo,
  23/11/2026) y **O-36** losa deportiva de la urb. La Melgar (Evidencia,
  10/10/2026). La numeración O-35/O-36 es una continuación propia del sitio.
- Totales: **36 obras culminadas** (8 en 2023, 10 en 2024, 8 en 2025, 10 en 2026).
  Se actualizaron la portada, el balance de gestión, el consolidado, la nota de
  fuente y el RAG (incluida «¿Qué obras están en ejecución?» → ninguna).
- Los archivos de la aplicación cambiaron otra vez de nombre (`*-Zb1208hy.js`); estado de obras fechado al 8 de diciembre de 2026
  para evitar versiones guardadas en caché.

---

## Actualización del 10 de diciembre de 2026: «Victoria histórica»

Cambios puntuales; el resto del sitio (portada, trayectoria, obras, concejo, pie)
quedó exactamente igual.

- **«Victoria histórica»** (`#victoria`): ocupa el mismo lugar y el mismo estilo
  granate de la sección de cierre anterior, que se retiró. Resume la sesión
  extraordinaria del 30 de noviembre de 2026 (Ordenanza N.° 12-2026-MDJLBYR,
  horario de locales nocturnos hasta las 2:00 a. m., votación 5 a 4, Indecopi,
  línea de tiempo 2023–2026) con la foto de la sesión
  (`__l5e/assets-v1/c30e1126-sesion-extraordinaria/`). Fuentes: Diario Correo
  (2/12/2026), Diario El Pueblo (1/12/2026) y Revelación (1/12/2026). El botón del
  encabezado ahora dice «Victoria histórica» y lleva a esta sección.
- **Lema:** «Fredy Zegarra Black, Experiencia y Compromiso.» (en la sección nueva y
  en el chat). Ya no figuran «Arequipa merece más» ni «Orden y Seguridad» como lema.
- **Logros (solo se agregó):** 3 cifras nuevas (quedan 9), viñetas nuevas en las
  áreas II, III, V y VI y dos áreas nuevas: «VII. Salud, niñez y adultos mayores» y
  «VIII. Reconocimientos a la gestión».
- **Chat:** de 75 a 83 preguntas; nuevo capítulo «La victoria del 30 de noviembre
  de 2026»; se retiraron las 2 preguntas sobre 2030 y la sugerencia sobre una
  postulación; ante preguntas sobre futuras candidaturas responde solo con su
  labor de regidor 2027-2030.
- **Foto principal:** nueva imagen con el escudo de Arequipa en
  `__l5e/assets-v1/7e1d2a90-fredy-zegarra-black/` (reemplaza la anterior, que
  llevaba el sello «Orden y Seguridad»).
- **Archivos:** `assets/index-Zb1210vc.js`, `assets/routes-Zb1210vc.js`,
  `assets/styles-Zb1210vb.css` (nombres nuevos para evitar caché); `app-local.js`
  regenerado. HTML pre-renderizado desde un render completo de React: hidratación
  sin errores y DOM idéntico; probado en servidor y con doble clic.

