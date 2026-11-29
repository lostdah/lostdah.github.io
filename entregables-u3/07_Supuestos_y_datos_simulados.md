# 07 — Registro de supuestos, datos simulados y elementos por validar · Huellas al lodo

Este registro existe para que ningún otro chat (financiamiento, póster) ni ninguna entrega confunda información real con información creada para completar las actividades.

## 1. Información REAL y verificada (se puede afirmar)

| Dato | Fuente |
|---|---|
| Problema central y beneficiarios (perros y gatos callejeros; vecinos como usuarios) | Contexto del proyecto; decisión tras Hito 1 |
| Salida a terreno el 2-sept-2026: 5 puntos (2 tramos Av. Elías Fernández Albano, Av. José Miguel Carrera, calle Argentina, sector "El Comilón"); focos en ferias, obras y mobiliario urbano; ninguna junta de vecinos con el tema en agenda; testimonios (Carolina, Karen, vecino de Elías Fernández Albano, vecina de El Comilón) | `hallazgos.html` del sitio |
| Conversación con el académico Felipe Díaz (DIQB, U. de Chile) | `problema.html` |
| 4.049.277 perros y gatos sin supervisión (PUC para Subdere, 2022); 3.735 sitios ilegales en Chile, 934 en la RM | Bibliografía del sitio (fuentes oficiales) |
| Brainstorming de 10 alternativas, torneo, matriz frente a 5 soluciones, atributos y conductas | PDFs Actividades 5.1, 5.2, 5.4 |
| Prototipo funcional (mapa Leaflet/OSM, buscador, GPS, foto, formulario, aviso de alcance, Firebase, listado, moderación) | Código de `reportar.html`, `backend.py`, `admin-dev.js` |
| Iteración 1 (20–21 oct. 2026) e iteración 2 (8–9 nov. 2026) | Historial de commits del repositorio |
| Fondo Valentín Letelier 2026: hasta $7 MM, 7 proyectos, 12–18 meses, topes 40 % RR.HH. externos y 30 % capital, equipo triestamental, no paga al equipo | Resolución convocatoria 2026 (uchile.cl) |
| El equipo realizó todas las actividades del laboratorio de la semana 13 | Confirmación del usuario (sin contenido detallado) |

## 2. Datos de MUESTRA que NO son evidencia

| Dato | Dónde aparece | Regla |
|---|---|---|
| Fichas 6.3 y RIA 6.1: 2/3 (66,7 %), 2/3 (66,7 %), 1/3 (33,3 %); tiempos 145 s, 165 s, 220 s | PDFs 6.1 y 6.3, `solucion.html`, `propuesta-final.html` | **No usar como resultados** en Hito 3, póster, pitch ni T3. Solo pueden citarse como "dificultades anticipadas". |
| 3 reportes del mapa (REP-001 a REP-003, 7 animales) | Datos semilla del prototipo | Datos de demostración, no reportes ciudadanos |
| Afirmación del sitio "En las pruebas, el mapa… funcionaron bien" (sección 2.3 de Solución) | `solucion.html` | No hay registro de esas pruebas; no repetirla sin evidencia |
| "Referencias adicionales" del sitio (Ibarra & Silva, 2021; Morales & Valdivia, 2023; MMA 2025) | `bibliografia.html` | **No pudimos verificar que existan.** No las usamos; recomendamos revisarlas o retirarlas del sitio. |

## 3. Supuestos económicos (estimaciones del equipo para las actividades)

| Supuesto | Valor | Usado en | Validación necesaria |
|---|---|---|---|
| Unidad vendida | Convenio comunal anual | 03, 05, T3, póster, pitch | Conversar con municipio |
| Precio (P) | $9.000.000/año | Todos | **Disposición a pagar de la Municipalidad de La Cisterna** (supuesto más crítico) |
| Costo variable unitario | $4.155.900 (40 QR × $15.000; 24 visitas × $30.000; 192 h × $7.500; 72 h × $9.000; taller $250.000; nube $300.000; +5 %) | Todos | Cotizar letreros e instalación; medir horas reales de moderación en el piloto |
| Costos fijos | $17.640.000/año (½ jornada $650.000, ¼ jornada $400.000, otros) | Todos | Referencias salariales actuales |
| Patrocinio RSE | $3.000.000/año; costo 10 % | 03, 05 | Contacto con empresas |
| Q | 2 / 4 / 6 convenios; 0 / 1 / 2 patrocinios | 03, T3, póster | — |
| Inversión inicial | $9.700.000 (fondo $6.500.000 + propio $3.200.000) | 03, 05, T3 | Cotizaciones; bases FVL 2027 |
| Tasa de descuento | 12 % (referencia social 6 %) | 03 | — |
| Resultados derivados | PE 3,64 → 4 convenios; flujo acumulado −9,7 / −17,7 / −13,2 / +3,6 MM; VAN −$1.287.733; con fondo +$5.212.267 | 03, T3, póster, pitch | Se recalculan solos en el xlsx si cambian los supuestos |

## 4. Metas propuestas (no resultados)
Piloto de 12 meses: ≥180 reportes válidos, ≥40 focos verificados, ≥150 registros de animales con estado, ≥20 casos derivados, ≥50 % de focos atendidos en ≤30 días, ≥80 vecinos que reportan (≥25 recurrentes), ≥75 % reporta sin ayuda, 3 talleres. Umbral de validación 75 % (definido por el equipo en la Act. 6.1) y pin ≤50 m (propuesto aquí).

## 5. Propuestas aún no implementadas
Campo de estado aparente del animal · aviso "no es urgencia" al inicio con contacto de emergencia · filtro "Otro sector" · botón único de foto · estados de caso · informe mensual exportable · reglas de privacidad y moderación previa · convenios con municipio/fundaciones · formalización como SpA.

## 6. Alianzas mencionadas que NO existen todavía
Municipalidad de La Cisterna, fundaciones de protección animal, juntas de vecinos/ferias, académico responsable (p. ej., Felipe Díaz) y Facultad de Ciencias Veterinarias y Pecuarias como segunda unidad académica, patrocinadores RSE. Todas son **propuestas a gestionar**.

## 7. Lo que requiere evidencia real (lista de verificación)
1. Prueba con ≥8 vecinos (protocolo `04` §7; planilla `04_Registro_validacion…xlsx`).
2. Registro textual del feedback cruzado del laboratorio de la semana 13.
3. Conversación con la municipalidad sobre interés y disposición a pagar.
4. Cartas de compromiso para una postulación real.
5. Herramientas reales usadas para crear el póster (para la esquina inferior derecha).
6. Rúbrica T3 oficial (imagen no legible en los archivos cargados).
