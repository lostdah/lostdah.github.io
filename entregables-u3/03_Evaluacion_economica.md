# 03 — Evaluación económica · Huellas al lodo

**Actividades que cubre:** Cátedra U3-1 (7.1 conceptos clave; Actividad 7.2 cálculo de servilleta; Actividad 7.3 punto de equilibrio operativo; Actividad 7.3 "Inversión y cantidad de ventas por período" con flujo acumulado a 3 años; 7.5 VAN) · Laboratorio U3-1 (cálculo de servilleta y punto de equilibrio con reflexión) · Tarea 3 (cálculo de servilleta con ingresos, costos, punto de equilibrio y rentabilidad inicial, reflexión de viabilidad e iterar/pivotear) · Hito 3, criterio "Viabilidad y modelo de negocio" (15 %).
**Planilla con todas las fórmulas:** `03_Evaluacion_economica_Huellas_al_lodo.xlsx` (las celdas amarillas son editables; todo se recalcula).

> **Todas las cifras son supuestos de trabajo** elaborados para esta actividad, en pesos chilenos, netos de IVA y a precios constantes. No corresponden a cotizaciones, contratos ni compromisos reales con municipios o empresas. Seguimos la indicación de la cátedra: *no considerarnos como trabajadores gratuitos, suponer condiciones realistas y que nadie nos presta nada*.

---

## 1. Revisión de la propuesta (paso 1 de las actividades 7.2 y 7.3)

| Pregunta | Respuesta para Huellas al lodo |
|---|---|
| ¿Qué producto o servicio ofrecemos? | Un **servicio de visibilización y gestión territorial de focos de riesgo para animales callejeros**: plataforma web de reportes geolocalizados con foto (sin descarga), señalética QR en puntos críticos, verificación en terreno, moderación de reportes y un informe mensual de focos para el municipio y fundaciones de protección animal. |
| ¿A quién va dirigido? | **Beneficiarios:** perros y gatos callejeros o sin supervisión expuestos a microbasurales (no pagan). **Usuarios:** vecinos y trabajadores, principalmente de 30 a 60 años, que reportan gratis. **Cliente pagador:** municipalidades (direcciones de medio ambiente, aseo u oficinas de tenencia responsable). **Fuente secundaria:** empresas del rubro mascotas que patrocinan por responsabilidad social. |
| Unidad de análisis (¿qué es una unidad vendida?) | **1 convenio comunal anual**: el servicio operando 12 meses en una comuna. |
| ¿Cómo generamos ingresos? | Cobro anual por convenio comunal (modelo B2G) + patrocinios anuales (RSE). El uso por parte de vecinos siempre es gratuito. |

**Por qué este modelo y no otro.** Al ser un problema social y ambiental, cobrarles a los vecinos o a las fundaciones no tiene sentido: los primeros no tienen incentivo para pagar por reportar y las segundas operan con recursos acotados. Quien tiene responsabilidad legal y presupuesto para limpiar microbasurales y para la tenencia responsable de mascotas es el municipio; por eso es el cliente lógico. Lo reconocemos como el supuesto más riesgoso del modelo (§8).

## 2. Actividad 7.2 — Variables económicas clave (cálculo de servilleta)

| Variable | Supuesto o dato estimado | Fuente o razonamiento |
|---|---|---|
| Precio de venta unitario (P) | **$9.000.000** por convenio anual ($750.000 al mes) | Estimación propia: del orden de media jornada de un profesional municipal. Se justifica si el informe permite priorizar rutas de limpieza en vez de recorrer la comuna. Debe validarse conversando con la Municipalidad de La Cisterna. |
| Costo variable unitario (CVu) | **$4.155.900** por convenio | Ítems que solo existen si hay una comuna operando (tabla §2.2). |
| Costos fijos totales (CF) | **$17.640.000** al año | Sueldos de media jornada y 1/4 de jornada, contabilidad, nube base, difusión, cowork, seguros (tabla §2.1). |
| Volumen anual esperado | **2 convenios** el Año 1 (La Cisterna + 1 comuna vecina) | La Cisterna llega con un piloto ya financiado (Año 0) y resultados que mostrar. |

### 2.1 Costos fijos (independientes del número de comunas)

| Ítem | Mensual | Anual | Comentario |
|---|---:|---:|---|
| Coordinación general y gestión institucional (media jornada) | $650.000 | $7.800.000 | Sueldo de mercado (≈ $1,3 MM jornada completa) |
| Desarrollo y mantención de la plataforma (1/4 jornada) | $400.000 | $4.800.000 | Errores, actualizaciones, seguridad de datos |
| Contabilidad externa | $60.000 | $720.000 | |
| Hosting base, dominio, correo y herramientas | $40.000 | $480.000 | |
| Difusión y marketing básico | $100.000 | $1.200.000 | |
| Transporte y reuniones institucionales | $50.000 | $600.000 | |
| Seguros, patente y gastos legales | $50.000 | $600.000 | |
| Arriendo de 2 puestos en cowork | $120.000 | $1.440.000 | |
| **Total CF** | **$1.470.000** | **$17.640.000** | |

### 2.2 Costo variable por convenio comunal anual

| Ítem | Cantidad | Costo unitario | Total | Comentario |
|---|---:|---:|---:|---|
| Señalética QR (impresión + instalación) | 40 | $15.000 | $600.000 | Paraderos, ferias, esquinas críticas |
| Visitas de verificación en terreno | 24 | $30.000 | $720.000 | 2 al mes |
| Horas de moderación y gestión de reportes | 192 | $7.500 | $1.440.000 | 16 h/mes |
| Horas de coordinación e informe mensual | 72 | $9.000 | $648.000 | 6 h/mes |
| Taller de lanzamiento con vecinos | 1 | $250.000 | $250.000 | |
| Nube por comuna (fotos y datos) | 12 | $25.000 | $300.000 | |
| Subtotal | | | $3.958.000 | |
| Imprevistos (5 %) | | | $197.900 | Reposición de letreros |
| **CVu** | | | **$4.155.900** | |

## 3. Actividad 7.3 — Punto de equilibrio operativo

- **Margen unitario** = P − CVu = 9.000.000 − 4.155.900 = **$4.844.100** (margen de contribución 53,8 %).
- **Punto de equilibrio (unidades)** = CF / (P − CVu) = 17.640.000 / 4.844.100 = **3,64 → 4 convenios comunales por año**.
- **Punto de equilibrio (ventas $)** = 3,64 × 9.000.000 = **$32.773.890** al año.
- Con **1 patrocinio** de $3.000.000 (margen $2.700.000): PE = (17.640.000 − 2.700.000) / 4.844.100 = **3,08 convenios**. Con **2 patrocinios**: **2,53 convenios**.
- Resultado operacional del Año 1 con 2 convenios y sin patrocinio: 2 × 4.844.100 − 17.640.000 = **−$7.951.800**.

**Reflexión (3 líneas, como pide la actividad).** Necesitamos 4 convenios comunales al año (o 3 más un patrocinio) para no perder dinero. Es alcanzable recién en el Año 2, porque La Cisterna limita con seis comunas con problemas parecidos, pero no en el primero, cuando el proyecto todavía tiene que demostrar resultados. Para mejorar el equilibrio lo más efectivo es sumar patrocinios y reducir el costo de moderación automatizando la detección de duplicados; bajar el precio, en cambio, empeora mucho el resultado (§7).

## 4. Actividad 7.3 — Inversión inicial

La inversión corresponde al **Año 0**: terminar el MVP y ejecutar un **piloto de 6 meses en La Cisterna**. Es dinero que se necesita una sola vez para empezar.

| Ítem | Monto | Financiamiento (simulado) |
|---|---:|---|
| Desarrollo del MVP por prestador externo (220 h × $10.000): estados de caso, reglas de seguridad, panel de gestión, exportación de datos | $2.200.000 | Fondo |
| Asesoría en protección de datos personales y términos de uso (Ley 19.628 y Ley 21.719) | $400.000 | Fondo |
| Señalética QR del piloto (40 letreros) | $600.000 | Fondo |
| Talleres comunitarios y pruebas de usabilidad (≥15 vecinos) | $800.000 | Fondo |
| Equipamiento de terreno (2 smartphones + 1 tablet) | $750.000 | Fondo |
| Difusión y material impreso | $500.000 | Fondo |
| Traslados de terreno (6 meses) | $300.000 | Fondo |
| Nube y dominio del piloto (6 meses) | $150.000 | Fondo |
| Informe territorial y jornada de cierre con municipio y fundaciones | $300.000 | Fondo |
| Materiales de seguridad y fungibles de terreno | $500.000 | Fondo |
| Horas del equipo en coordinación del piloto (valorizadas, 6 × $500.000) | $3.000.000 | Aporte propio valorizado |
| Formalización legal (SpA, firma electrónica, notaría) | $200.000 | Aporte propio |
| **Inversión inicial total (I₀)** | **$9.700.000** | Fondo $6.500.000 (67 %) + aporte propio $3.200.000 (33 %) |

Las horas del equipo se incluyen aunque nadie nos las pague en efectivo, porque son un costo económico real (regla de la cátedra). La distribución respeta los topes del fondo elegido en `05_Financiamiento` (recursos humanos externos 40 %, capital 11,5 % ≤ 30 %).

## 5. Actividad 7.3 — Cantidad de ventas (Q) por año y justificación

| | Año 1 | Año 2 | Año 3 |
|---|---:|---:|---:|
| Convenios comunales (Q) | 2 | 4 | 6 |
| Patrocinios RSE | 0 | 1 | 2 |

**Justificación.** El equilibrio operacional se logra con 4 convenios (3,64). El piloto del Año 0 deja a La Cisterna con datos propios para decidir un convenio, y en el Año 1 sumamos solo una comuna vecina, porque los procesos de compra municipal son lentos y suelen ajustarse al presupuesto anual. Desde el Año 2 agregamos dos comunas por año entre las que limitan con La Cisterna (San Miguel, San Ramón, La Granja, El Bosque, Lo Espejo y Pedro Aguirre Cerda). Seis convenios en el Año 3 equivalen a cerca de la mitad de las comunas del sector sur de Santiago. Operativamente es factible: cada comuna requiere 16 h de moderación y 6 h de coordinación al mes, por lo que 6 comunas suman ≈130 h/mes, lo que puede cubrir una persona de jornada completa contratada con cargo al costo variable. Los patrocinios parten en el Año 2, cuando ya existe un año de datos para mostrar impacto.

## 6. Flujo de caja a 3 años y flujo acumulado

| Concepto (CLP) | Año 0 | Año 1 | Año 2 | Año 3 |
|---|---:|---:|---:|---:|
| Ingresos por convenios (Q × $9.000.000) | | 18.000.000 | 36.000.000 | 54.000.000 |
| Ingresos por patrocinios | | 0 | 3.000.000 | 6.000.000 |
| **Total ingresos** | | **18.000.000** | **39.000.000** | **60.000.000** |
| Costos variables convenios (Q × $4.155.900) | | −8.311.800 | −16.623.600 | −24.935.400 |
| Costos variables patrocinios (10 %) | | 0 | −300.000 | −600.000 |
| Costos fijos | | −17.640.000 | −17.640.000 | −17.640.000 |
| **Flujo neto operacional** | | **−7.951.800** | **4.436.400** | **16.824.600** |
| Inversión inicial | −9.700.000 | | | |
| **Flujo del período** | **−9.700.000** | **−7.951.800** | **4.436.400** | **16.824.600** |
| **Flujo acumulado** | **−9.700.000** | **−17.651.800** | **−13.215.400** | **+3.609.200** |

**¿Cuándo se recupera la inversión?** Al cierre del Año 2 aún faltan $13.215.400 por recuperar; durante el Año 3 el flujo acumulado se vuelve positivo (≈ 2,8 años). Igual que en el ejemplo de la cátedra, esto no demuestra que el proyecto vaya a funcionar: muestra **qué tendría que ocurrir** (6 comunas y 2 patrocinios al tercer año) para que sea económicamente viable.

## 7. Rentabilidad inicial (VAN) y sensibilidad

**VAN privado** con tasa de descuento r = 12 % (rentabilidad mínima exigida a un emprendimiento temprano):

VAN = −9.700.000 + (−7.951.800 / 1,12) + (4.436.400 / 1,12²) + (16.824.600 / 1,12³)
= −9.700.000 − 7.099.821 + 3.536.671 + 11.975.417 = **−$1.287.733**

- Con un horizonte de solo 3 años el VAN es **levemente negativo**: el proyecto recupera la caja, pero no alcanza a pagar el costo de oportunidad del capital.
- Si el fondo concursable financia $6.500.000 de la inversión, el VAN para el equipo pasa a **+$5.212.267**. Es decir, en esta etapa el proyecto es viable **con subsidio**, lo que es habitual en proyectos de impacto social.

**Escenarios** (se recalculan en la hoja *Escenarios*):

| Escenario | Q Año 1-2-3 | Patrocinios 1-2-3 | Flujo acumulado Año 3 | VAN (12 %) |
|---|---|---|---:|---:|
| Pesimista | 1 – 2 – 3 | 0 – 0 – 1 | −$30.855.400 | −$27.754.230 |
| **Base** | 2 – 4 – 6 | 0 – 1 – 2 | **+$3.609.200** | **−$1.287.733** |
| Optimista | 3 – 5 – 8 | 1 – 2 – 3 | +$31.085.600 | +$20.279.857 |

**Sensibilidad al precio** (escenario base):

| Variación de P | Precio | PE (convenios) | VAN |
|---|---:|---:|---:|
| −20 % | $7.200.000 | 5,80 | −$17.929.041 |
| −10 % | $8.100.000 | 4,47 | −$9.608.387 |
| 0 % | $9.000.000 | 3,64 | −$1.287.733 |
| +10 % | $9.900.000 | 3,07 | +$7.032.922 |

El resultado es muy sensible al precio y al número de comunas: un 10 % menos de precio sube el equilibrio a casi 5 comunas.

**Evaluación social (cualitativa).** La cátedra distingue evaluación privada y social. Los beneficios principales del proyecto no pasan por caja: menos animales expuestos a residuos, focos detectados antes, mejor uso de las cuadrillas municipales y datos para derivar casos a fundaciones. No los monetizamos porque no tenemos datos confiables de, por ejemplo, el costo de cada operativo de limpieza; proponemos medirlos durante el piloto (número de focos verificados, focos atendidos en ≤30 días, animales derivados). Si esos beneficios se confirman, la evaluación social debería ser más favorable que la privada.

## 8. Viabilidad y decisión: ¿iterar o pivotear?

**Lo que muestra el cálculo:**
1. El margen por convenio es alto (54 %), por lo que el problema no es el costo de operar una comuna, sino **cubrir los costos fijos con suficientes comunas**.
2. Sin subsidio inicial y con 3 años de horizonte, el VAN es levemente negativo; con el fondo, positivo.
3. El supuesto más débil es que **un municipio pague $9 MM al año** por este servicio. No lo hemos conversado con ninguna municipalidad.

**Decisión: iterar, no pivotear.** El problema (microbasurales que afectan a perros y gatos callejeros en sectores específicos de La Cisterna) y la solución (registro ciudadano que cruza animales y basura) se mantienen, porque la evidencia de terreno los respalda y la brecha frente a las soluciones existentes sigue vigente. Lo que iteramos es el **modelo de ingresos y la secuencia**:
- Año 0 financiado con fondos concursables (no con ventas), con el objetivo explícito de generar evidencia que justifique el convenio.
- Validar el precio con la municipalidad antes de comprometerlo; si la disposición a pagar es menor, bajar costos fijos (por ejemplo, compartir la coordinación con una fundación aliada) antes que bajar el precio.
- Sumar patrocinios desde el Año 2 y explorar financiamiento público para tenencia responsable que reciben los municipios, como forma de que el convenio no compita con el presupuesto de aseo.

**Condición de pivote** que dejamos definida: si después del piloto ningún municipio muestra disposición a pagar al menos $6 MM/año, pivotearíamos hacia un modelo de **fundación/ONG** financiado por fondos y donaciones, donde la plataforma sea una herramienta gratuita para agrupaciones animalistas.
