# 04 — Prototipo y validación · Huellas al lodo

**Curso:** CD1201 Proyecto de Innovación en Ingeniería y Ciencias — FCFM, Universidad de Chile
**Equipo:** Cristóbal Díaz P., Josefina Tapia, Cleo Aeschlimann F., Raúl Beyzaga M., Vicente Paz T.
**Actividades que cubre:** Laboratorio U3-2, Actividad 8.1 (cuatro partes: atributo → conducta → prototipo; preparación de demo; feedback cruzado; decisiones de mejora) · Tarea 3, herramienta "Evolución del prototipo a partir de atributos" · Hito 3, criterio "Desarrollo y prototipado" (20 %) y recomendación "Etapas del proyecto / Validación".
**Archivo complementario:** `04_Registro_validacion_Huellas_al_lodo.xlsx` (ficha de registro de pruebas + RIA que se calcula solo).

> **Cómo leer este documento.** Usamos cuatro etiquetas:
> **[REAL]** = verificado en el código y el historial del repositorio `lostdah/lostdah.github.io` o en documentos del equipo.
> **[MUESTRA]** = datos de ejemplo que el propio equipo ya marcó como no empíricos en las actividades 6.1 y 6.3.
> **[PROPUESTA]** = mejora o funcionalidad todavía no implementada.
> **[PENDIENTE REAL]** = algo que solo puede completarse con una prueba o conversación real.

---

## 1. Estado real del prototipo (verificado al 17-11-2026)

Revisamos el código fuente publicado (`reportar.html`, `backend.py`, `main.py`, `admin-dev.js`) y el historial de commits del repositorio. El prototipo **es una aplicación web funcional**, no una maqueta:

| Componente | Qué hace realmente | Evidencia |
|---|---|---|
| Mapa | Mapa Leaflet con teselas OpenStreetMap (Google Maps solo si se configura una API key). Pin principal que se arrastra o se mueve con un clic. | [REAL] `reportar.html`, funciones `leafletMap`, `leafletDraftMarker` |
| Buscador de lugares | Busca calles, paraderos o esquinas con el servicio Nominatim de OpenStreetMap. | [REAL] `fetch(nominatim.openstreetmap.org…)` |
| "Mi ubicación" | Usa el GPS del celular (`navigator.geolocation`). | [REAL] |
| Fotografía | Obligatoria. Desde el celular se puede tomar con la cámara (`getUserMedia`) o subir JPG/PNG/WEBP. Vista previa y botón "Quitar". | [REAL] |
| Formulario | Sector (5 opciones de La Cisterna), punto de referencia con chips de ejemplo ("Frente a paradero", "Esquina feria libre", "Junto a alcantarillado"), tipo de animal (perros/gatos/ambos), cantidad, nivel de basural (bajo/moderado/alto), comentario opcional. | [REAL] |
| Aclaración de alcance | Nota visible: el registro orienta limpiezas y apoyo comunitario y **no** es un servicio de urgencia veterinaria. | [REAL] |
| Persistencia | Los reportes se guardan en una base Firebase Realtime Database (compartida entre visitantes); existe además un servidor Python local opcional con la misma estructura (`REPORTS_DB`, `IMAGES_DB`). | [REAL] |
| Listado | Tarjetas con foto, sector, referencia, animales, nivel, coordenadas y botón "Ver en mapa"; filtro por sector; contadores de focos, animales y sectores **calculados** a partir de los datos. | [REAL] |
| Moderación | Modo administrador protegido por contraseña (hash SHA-256) que permite eliminar reportes y corregir coordenadas. | [REAL] (iteración 2) |
| Estados de caso / seguimiento | **No existe.** Todos los reportes quedan como "Activo"; no hay "en revisión / derivado / resuelto". | [REAL] — limitación |
| Envío a municipio o fundaciones | **No existe.** No hay convenios ni integración con terceros. | [REAL] — limitación |
| Datos visibles hoy | 3 reportes de demostración (REP-001 a REP-003, 7 animales, 3 sectores). Son datos semilla del equipo, no reportes ciudadanos. | [REAL] — no usar como evidencia de uso |

**Limitaciones técnicas que detectamos al revisar el código** (no las presentamos como fallas graves, pero hay que corregirlas antes de un piloto):
1. El filtro del listado no incluye la opción "Otro sector de La Cisterna", que sí existe en el formulario, por lo que esos reportes solo aparecen con "Todos los sectores".
2. Las etiquetas de sector difieren levemente entre formulario y filtro ("Feria Libre / Interior de Barrio" vs "Feria Libre / Interior Barrio").
3. No sabemos con certeza qué reglas de seguridad tiene la base de datos; si cualquiera puede escribir o borrar, un piloto real necesita reglas más estrictas.
4. Las fotos y coordenadas son datos personales potenciales (pueden aparecer rostros, patentes o domicilios): falta una política de privacidad y un protocolo de moderación.

## 2. Evolución del prototipo (iteraciones documentadas)

| Etapa | Fecha (commit) | Qué cambió | Por qué (evidencia o feedback) |
|---|---|---|---|
| Iteración 0 — concepto | Sept. 2026 (páginas de solución como plantillas) y semanas 8–9 | Idea de web + QR, storyboard a mano, brainstorming de 10 alternativas, torneo y matriz frente a Quiltro Maps, Dogin, AppNimal, Litterati y FixMyStreet. | El equipo docente nos advirtió en la semana 8 que nos estábamos adelantando a una web/app; por eso exploramos alternativas antes de decidir (Actividades 5.1 y 5.2). [REAL] |
| Iteración 1 — primer prototipo funcional | 20–21 oct. 2026 ("revisión general del sitio y prototipado") | Se crea `reportar.html` (≈2.000 líneas) con mapa, buscador, GPS, foto obligatoria, formulario completo, nota de "no es urgencia veterinaria", listado con filtro, persistencia en Firebase y backend local. El 21-10 se retiraron del repositorio archivos con credenciales (`.env`, `runtime-config.js`). | Atributos priorizados en la Actividad 5.4 (facilidad de uso, claridad, localización útil). Las fichas 6.3 identificaron como dificultades la carga de imagen, la confusión observación/rescate y las referencias incorrectas [MUESTRA]; la nota de alcance y los chips de referencia responden a esas dos últimas. [REAL] |
| Iteración 2 — post Hito 2 | 8–9 nov. 2026 ("adición de consola y modo admin… optimización") | Diseño móvil rehecho: se eliminó el "marco de celular simulado" y la vista ocupa toda la pantalla; tarjetas con coordenadas y acciones; modo administrador para moderar (eliminar reportes, corregir coordenadas); consola de desarrollo; actualización de las páginas Solución y Propuesta final. | Decisión de la Tarea 2: "modificar el diseño para que funcione mejor en pantallas de celular". También era necesario poder retirar reportes erróneos o inapropiados antes de mostrar el mapa a terceros. [REAL] |
| Iteración 3 — antes del Hito 3 | Semana del 18 al 24 nov. 2026 | Ver §5 (decisiones de mejora). | [PROPUESTA] |

**Conclusión de esta sección:** el prototipo cuenta con **dos iteraciones reales** sobre una versión funcional, lo que cumple el mínimo de "al menos 2 iteraciones" que piden las recomendaciones del Hito 3. Lo que **no** tenemos todavía es una validación con usuarios reales que respalde esas mejoras con números: los resultados de las fichas 6.3 son de muestra.

## 3. Actividad 8.1 — Parte 1: del atributo al prototipo actual

Pregunta guía: *¿El prototipo permite realmente observar la conducta asociada al atributo?*

| Atributo | Conducta que lo confirma | ¿Cómo se observa en el prototipo actual? | ¿Se puede observar hoy? |
|---|---|---|---|
| **Facilidad de uso** | Un vecino o vecina completa y publica un reporte con foto **sin pedir ayuda** y en **180 s o menos**, desde su celular. | El flujo completo existe: abrir el enlace (o QR) → foto → pin → sector/referencia → animales → publicar. El reporte aparece en el listado y el contador sube. Se puede cronometrar desde que se abre la página hasta el mensaje "Reporte publicado con éxito". | **Sí.** Es el atributo mejor resuelto: el prototipo permite medir tiempo y si hubo asistencia. |
| **Claridad** | La persona explica, sin pistas, **para qué sirve el reporte** (registrar un foco con animales para orientar limpieza y apoyo) y que **no es** una solicitud de rescate urgente; reconoce los campos ubicación, foto y comentario. | Nota de alcance bajo el formulario y textos de ayuda. | **Parcialmente.** La nota está al final del formulario; una persona puede publicar sin leerla. Hay que preguntar después de la tarea o mover el mensaje al inicio. |
| **Localización útil** | La persona deja el pin a **menos de ~50 m** del punto real e ingresa un sector y una referencia que permitirían a otra persona encontrar el foco. | Pin arrastrable, GPS, buscador y chips de referencia; las coordenadas quedan guardadas y se muestran en la tarjeta. | **Sí.** Se puede comparar la coordenada guardada con la del punto de prueba (distancia en metros). |

Atributo adicional que nos parece relevante para el foco del proyecto (no evaluado aún):
| **Información útil sobre los animales** | El reporte permite a una fundación decidir si ir: indica especie, cantidad y, en el comentario, el estado aparente (heridas, delgadez, cachorros). | Campos tipo y cantidad + comentario libre. | **Débil.** No hay un campo estructurado de "estado aparente del animal"; depende del comentario. Es la brecha más importante respecto de nuestro beneficiario principal. |

## 4. Actividad 8.1 — Parte 2: guion de la demo (máximo 5 minutos)

*No presentamos todo el proyecto; nos enfocamos en la evolución del prototipo.*

| Tiempo | Qué mostrar | Qué decir (resumen) |
|---|---|---|
| 0:00–0:40 | Página de inicio y foto de terreno | "Queremos visibilizar dónde los microbasurales ponen en riesgo a perros y gatos callejeros de La Cisterna. Nuestro prototipo es una web que se abre con un QR, sin instalar nada." |
| 0:40–2:30 | Crear un reporte en vivo desde un celular | Atributo **facilidad de uso**: tomar foto, "Mi ubicación", ajustar el pin, elegir sector y un chip de referencia, animales y nivel. Cronometrar en voz alta. **Conducta esperada:** que el reporte se publique sin ayuda en menos de 180 s. |
| 2:30–3:15 | Listado, filtro, "Ver en mapa" | Atributo **localización útil**: el pin queda guardado con coordenadas y se puede volver a ubicar. |
| 3:15–4:00 | Mejoras desde el Hito 2 | Antes/después de la vista móvil (marco simulado → pantalla completa); modo de moderación. |
| 4:00–5:00 | Lo que falta | Estados de caso y derivación; campo del estado del animal; mover la aclaración "no es urgencia" al inicio; validación con vecinos reales. Pregunta al otro equipo: "¿la conducta que proponemos realmente permite comprobar el atributo?" |

Material: 2 celulares con datos, enlace o QR impreso, cronómetro, una foto de prueba (no publicar fotos de personas).

## 5. Actividad 8.1 — Parte 3: feedback cruzado (registro)

El laboratorio de la semana 13 se realizó y el equipo confirmó haber hecho todas las actividades, pero **no tenemos el registro textual de lo que dijo el otro equipo**. Por eso dejamos dos tablas: la primera debe completarse con las anotaciones reales; la segunda es nuestra **autoevaluación anticipada** (no es feedback recibido) para que la preparación del Hito 3 no dependa solo de ese registro.

**5.1 Registro del feedback recibido — [PENDIENTE REAL: completar con las notas del laboratorio]**

| Pregunta del equipo visitante | Respuesta registrada | ¿Coincide con nuestra autoevaluación? |
|---|---|---|
| ¿La conducta propuesta realmente permite comprobar el atributo? | | |
| ¿El prototipo actual permite observar esa conducta? | | |
| ¿Qué parte está bien resuelta? | | |
| ¿Qué debería fortalecerse antes del Hito 3? | | |
| Equipo que nos evaluó / observaciones del equipo docente | | |

**5.2 Autoevaluación del equipo con las mismas preguntas** (elaborada en este documento a partir de la revisión del código y de las actividades 5.4, 6.1 y 6.3; no corresponde a comentarios de terceros)

| Pregunta | Nuestra respuesta |
|---|---|
| ¿La conducta permite comprobar el atributo? | Sí para facilidad de uso (tiempo y ayuda son observables) y localización (distancia medible). En claridad, "explicar la finalidad" solo se puede comprobar preguntando después; es una conducta verbal, más débil. |
| ¿El prototipo permite observarla? | Sí en los tres, porque es funcional y guarda tiempo de creación y coordenadas. |
| ¿Qué está bien resuelto? | El flujo foto → pin → publicar y la persistencia real de los reportes. |
| ¿Qué fortalecer? | (1) Evidencia con usuarios reales; (2) claridad del alcance al inicio; (3) información estructurada sobre el estado de los animales, porque hoy el registro dice más del basural que del animal; (4) qué pasa después del reporte (estados de caso). |

## 6. Actividad 8.1 — Parte 4: decisiones de mejora antes del Hito 3 *(parte de la Tarea 3)*

| Atributo | Mejora a incorporar antes del Hito 3 | Evidencia o retroalimentación que la justifica | Prioridad / esfuerzo |
|---|---|---|---|
| Claridad | Mover la aclaración "esto registra un foco, no es una urgencia veterinaria" al **inicio** del formulario y agregar un enlace "¿Animal herido? Contacta a…" con el número de la oficina municipal o de una fundación (a confirmar). | Ficha 6.3 [MUESTRA]: confusión entre observación y solicitud de rescate. Revisión de código [REAL]: la nota está al final. | Alta / bajo (1–2 h) |
| Información sobre los animales *(foco del proyecto)* | Agregar un campo de selección múltiple "Estado aparente": sin signos visibles / delgadez / herida o cojera / cachorros / comiendo basura. | Hallazgos de terreno [REAL]: los animales buscan alimento en los focos y no hay certeza de vacunación; el beneficiario principal son los animales y hoy el formulario no captura su estado. | Alta / bajo-medio (3–4 h) |
| Localización útil | Corregir el filtro (agregar "Otro sector") y unificar nombres de sector; mostrar la dirección aproximada devuelta por el buscador junto al pin. | Revisión de código [REAL]; ficha 6.3 [MUESTRA]: 1 de 3 referencias correctas. | Media / bajo (2 h) |
| Facilidad de uso | Simplificar el control de foto en celular: un solo botón "Tomar o elegir foto" que abra el selector nativo. | Ficha 6.3 [MUESTRA]: dificultad al adjuntar imagen; decisión T2 de simplificar la carga. | Media / medio (3 h) |
| Seguimiento *(para mostrar como próxima iteración, no necesariamente antes del 25-nov)* | Estados de caso: Recibido → Verificado → Derivado → Resuelto, editables en modo administrador, con fecha. | Hallazgos [REAL]: vecinos no reportan porque creen que "no sirve"; ver que el caso avanza responde a esa desconfianza. | Media / medio-alto (8–10 h) |

## 7. Plan de validación real antes del Hito 3 (protocolo listo para ejecutar)

El Hito 3 pide "evidencias claras de mediciones, testeos y pruebas realizadas en un entorno similar al real". Hoy esa evidencia no existe. Proponemos una prueba corta, posible de hacer entre el 18 y el 23 de noviembre:

**Ficha de validación del experimento**
1. **Contexto:** "Creemos que los vecinos y trabajadores de 30 a 60 años de La Cisterna que ven animales en microbasurales no tienen una forma simple de registrarlo."
2. **Hipótesis:** "Creemos que un vecino, al escanear el QR frente a un foco, publicará un reporte con foto y ubicación útil en 180 s o menos y sin ayuda."
3. **Supuestos:** tienen celular con cámara y datos; están dispuestos a detenerse 3 minutos; entienden el término "microbasural".
4. **Supuesto crítico:** que la persona confíe en que reportar sirve para algo (si no, no reporta aunque sea fácil).
5. **Metodología:** a) Elegir 2 puntos ya visitados (p. ej., sector de calle Argentina y Av. Elías Fernández Albano) o, si no es posible ir, simular el punto en la FCFM con una foto impresa del foco y una coordenada objetivo. b) Invitar a **mínimo 8 personas** (meta 10–15). c) Entregar solo el QR y la instrucción "registra lo que ves". d) Cronometrar, anotar si piden ayuda y en qué paso. e) Al terminar, preguntar sin pistas: "¿para qué crees que sirve lo que hiciste?". f) Medir la distancia entre el pin y el punto real (el administrador ve las coordenadas). g) Borrar los reportes de prueba con el modo administrador.
6. **Métricas:** % que publica sin ayuda en ≤180 s; tiempo promedio (s); % que explica correctamente la finalidad y que no es rescate; % con pin a ≤50 m y referencia útil; paso donde se pide ayuda.
7. **Resultado esperado / criterio de éxito:** ≥75 % en cada atributo (umbral ya definido por el equipo en la actividad 6.1).
8. **Verificación:** planilla `04_Registro_validacion…xlsx`, fotos del momento de prueba (sin rostros, con consentimiento), capturas del listado.

**Si no alcanzamos a hacer la prueba antes del 25-nov**, en el póster y el pitch debemos decir con claridad que el prototipo está **funcional e iterado internamente** y que la validación con vecinos es el siguiente paso, mostrando el protocolo. No usaremos los datos de muestra (2/3, 2/3, 1/3) como si fueran resultados.

## 8. Reporte de Indicadores de Avance (RIA) actualizado — estructura

| Indicador | Requerimiento | Atributo | Métrica | Unidad | Criterio de éxito y justificación | Resultado | Interpretación |
|---|---|---|---|---|---|---|---|
| Reporte autónomo | Registrar sin ayuda | Facilidad de uso | (n.º que publica sin ayuda en ≤180 s / total) × 100 | % | ≥75 %: si 1 de cada 4 necesita ayuda, en la calle no habrá nadie para darla | [PENDIENTE REAL] | |
| Comprensión del alcance | Comprender el formulario | Claridad | (n.º que explica finalidad y "no es rescate" / total) × 100 | % | ≥75 % | [PENDIENTE REAL] | |
| Pin útil | Describir el lugar | Localización útil | (n.º con pin ≤50 m y referencia útil / total) × 100 | % | ≥75 %: más de 50 m en una calle puede ser otra cuadra | [PENDIENTE REAL] | |
| Información del animal | Visibilizar afectación animal | Información útil sobre animales | (n.º de reportes con estado aparente completado / total) × 100 | % | ≥60 % (campo nuevo, umbral exploratorio) | [PENDIENTE REAL — requiere la mejora del §6] | |

La planilla calcula estas cifras automáticamente al llenar las filas de participantes.

## 9. Madurez tecnológica (relación con la cátedra de TRL)

- **Hoy: TRL 4** — los componentes (mapa, foto, formulario, base de datos, listado) funcionan integrados y se probaron internamente; no hay validación en el entorno real con usuarios. Somos conservadores: no declaramos TRL 5 porque no hay pruebas con vecinos.
- **Tras la prueba del §7:** TRL 5 (validación de componentes en entorno relevante con usuarios).
- **Tras un piloto de 6 meses en La Cisterna:** TRL 6 (prototipo demostrado en entorno real). **TRL 7** requeriría operación con un municipio que use la información para programar limpiezas.

Este nivel define qué fondos son coherentes con nuestra etapa (ver `05_Financiamiento`).
