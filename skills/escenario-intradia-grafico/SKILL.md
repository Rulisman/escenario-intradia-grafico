---
name: "escenario-intradia-grafico"
description: "Lee una captura o datos de EUR/USD (M15/H1) y determina el escenario intradía más probable con árbol de escenarios, gatillo, invalidación y plan. Úsala cuando el usuario suba un gráfico y pregunte qué es lo más probable hoy."
---

# Escenario intradía más probable a partir de un gráfico (EUR/USD, M15/H1)

Objetivo: convertir lo que se VE en el gráfico en un árbol de 2-3 escenarios con probabilidad, y decir cuál es el más probable, qué lo confirma, qué lo invalida y cómo se operaría. La skill aplica SMC/ICT, pero filtrado por lo que dicen los clásicos (Brooks, Wyckoff/Weis, Raschke, Dalton, Crabel) y la evidencia empírica (Osler, Evans, BIS). Responder siempre en español. Los niveles de SL/TP siempre en precio real (1.16XXX), nunca en pips.

Etiquetas de fuerza de cada regla: [E] evidencia empírica u oficial, [P] práctica de autor, [H] hipótesis pendiente de backtest. Cuando una conclusión dependa de una regla [H], decirlo.

## Paso 0 — Entradas y contexto temporal

0. Fuente preferente de datos: si el usuario tiene el gráfico abierto en Google Chrome y Claude in Chrome está disponible, tomar uno mismo las capturas de esa pestaña en H4, H1 y M15, cambiando solo la temporalidad y dejando al final la que había. No pedir al usuario que suba imágenes. Solo mirar: no operar ni tocar órdenes, alertas o dibujos. No leer ni citar el saldo, las posiciones ni otros datos de la cuenta que aparezcan en pantalla, salvo que el usuario lo pida; si no da su capital, dejar los lotes como fórmula. Con datos exactos no hace falta deducir la hora ni marcar precios como aproximados. Si no hay acceso al navegador, trabajar con las capturas que aporte el usuario.
1. Identificar qué hay: temporalidad de cada captura, precio actual, hora visible, indicadores. Si falta H1 o M15, analizar con lo que haya y decir qué captura mejoraría el análisis. Si un precio no se lee con claridad, NO inventarlo: dar el nivel aproximado y marcarlo "(aprox.)".
2. Obtener la hora actual (herramienta de hora) y convertirla a GMT y a hora de Londres. Determinar la ventana:
   - Asia (00:00-07:00 GMT): solo marcar ASH/ASL. No hay escenario operable, solo preparación.
   - Londres KZ (07:00-10:00 GMT) y solapamiento Londres-NY (12:00-15:00 GMT): ventanas operables [E concentración de volumen].
   - Fix WMR 16:00 Londres (±15 min): no abrir; un movimiento en el fix no es BOS ni CHoCH [E Evans 2018].
   - De 15:00 a 17:00 GMT: no abrir operaciones nuevas, aunque salte el gatillo; solo gestionar lo ya abierto. Las entradas pendientes caducan a las 15:00 GMT [H].
   - Desde 17:00 GMT: no abrir operaciones nuevas [E/H Osler, tarde NY].
3. Buscar en la web el calendario económico del día (noticias USD/EUR) y clasificar cada evento por niveles (actualizado el 23/11; las ventanas anteriores eran demasiado anchas y dejaban sesiones enteras sin operar):
   - NIVEL 1, binarios: decisión de tipos y rueda de prensa del BCE o de la Fed, NFP, IPC de EEUU, IPC flash de la Eurozona, PCE subyacente → no operar de 15 min antes a 30 min después; cerrar o proteger posiciones 5 min antes.
   - NIVEL 2, alto impacto no binario: PMI flash, IPC de Alemania, ventas minoristas, ISM, JOLTS, PIB → no operar de 10 min antes a 15 min después; sin cierre forzado (protege el breakeven).
   - MEDIO (IFO, ZEW, producción industrial, desempleo semanal, viviendas, Michigan, pedidos): sin bloqueo; solo restan peso al escenario si caen junto a la entrada.
   - Discursos: solo Lagarde o Powell sobre política monetaria bloquean (de 5 min antes a 15 min después). El resto, sin bloqueo.
   - Las ventanas que se solapan o están a menos de 20 min se fusionan en una sola.
   Si hay un evento de NIVEL 1 en <15 min o en curso, o de NIVEL 2 en <10 min, el escenario principal pasa a ser ESPERAR. Tras el dato, solo vale la mecha del dato como manipulación si se recupera al cierre de la primera M15 [E reacción a la sorpresa; H protocolo; H tamaño de las ventanas].

## Paso 1 — Mapa de liquidez (precios concretos)

Listar, de más cercano a más lejano al precio, por encima (BSL) y por debajo (SSL):
- PDH/PDL, ASH/ASL, PWH/PWL, swings externos de H1 con antigüedad (no picos de hace 2 velas) [P Turtle Soup].
- Números redondos 00 y 50. Los stops de compra se agrupan 1-10 pips POR ENCIMA del redondo y los de venta 1-10 pips POR DEBAJO; los take-profit se agrupan EXACTAMENTE en el 00 [E Osler SR150].
- Equal highs/lows = objetivos de liquidez, nunca resistencia.
- Zonas: OB y FVG no mitigados en H1/M15 (solo los confirmados por el cierre de vela; nada de look-ahead).

## Paso 2 — Clasificar el contexto

1. **Estructura H1/H4 (Brooks) [P]:**
   - Tendencia: retrocesos <40% del tramo previo, poco solapamiento de velas.
   - Rango: 2-3 toques por extremo, retrocesos del 60-80%.
   - Dudoso → tratar como rango.
2. **Ubicación:** en rango, largos solo en el tercio inferior y cortos solo en el tercio superior (más estricto que 50% premium/discount) [P/H].
3. **Tipo de día (Dalton adaptado) [P en futuros, H en EUR/USD]:** Initial Balance = primera hora de Londres.
   - IB estrecho (<40% del rango típico) con aceptación fuera = día Trend: no operar barridos menores en contra; solo retrocesos a OB/FVG a favor.
   - IB ancho = día Normal: se opera desde los extremos hacia dentro.
   - Confundir Trend con Normal es el error más caro. Antes de 60-90 min de Londres, la clasificación es provisional.
4. **Compresión (Crabel) [P/H]:** D1 NR4/NR7, día interior o rango asiático <50% de su media → esperar expansión, favorecer TP2. Tras un día muy amplio, favorecer solo TP1.
5. **Agotamiento (Weis) [P/H]:** antes de plantear un giro contra tendencia, exigir "shortening of the thrust" (≥3 empujes cada vez más cortos). Si hay >4 ondas que se acortan pero siguen marcando extremos, la tendencia es demasiado fuerte para ir en contra.
6. **Fase AMD:** acumulación (Asia), manipulación (barrido inicial de Londres), distribución. La manipulación suele ir contra el movimiento real del día.

## Paso 3 — ¿Barrido o ruptura? (el punto decisivo)

Presunción por defecto: cruzar un grupo de stops suele producir CONTINUACIÓN, no giro [E Osler: en dólar-marco, el movimiento medio tras cruzar un número redondo superó al de niveles arbitrarios en 51 de 58 intervalos (dólar-yen 33/57, dólar-libra 36/58), con efecto de ≥2 h; la reversión es solo algo más frecuente y dura <30 min]. Por eso no toda mecha es un sweep.

Para cada nivel tocado recientemente:
- **SWEEP** = la mecha perfora y la vela M15 cierra de vuelta dentro en 1-2 velas, sin vela de seguimiento fuera. Penetración pequeña (propuesta ≤0,5×ATR M15 [H]).
- **RUPTURA / desplazamiento** = el cuerpo cierra fuera y la vela siguiente NO vuelve dentro → no operar en contra; buscar retroceso de continuación.
- Si el "sweep" no se recupera en ≤2 velas M15 (~30 min), invalidar la idea de giro [E].
- **BOS válido** = cierre de cuerpo más allá del swing externo Y la vela siguiente no cierra de vuelta dentro [P Brooks].
- **CHoCH válido** = rompe el swing que produjo el último BOS, nunca solo swings internos.
- Calidad del retest (opcional) [P/H]: velas estrechas con volumen de ticks menor que las dos anteriores = bien (No Supply/No Demand). Velas anchas con mucho volumen en la zona = absorción, no entrar. El volumen de ticks de MT5 es solo una aproximación.

Higiene de confluencias [P]: spring = sweep de SSL y upthrust = sweep de BSL son UNA sola evidencia, no dos. Nombres distintos para el mismo mínimo no suman puntos ni justifican más tamaño.

## Paso 4 — Árbol de escenarios

Construir 2-3 escenarios mutuamente excluyentes (p. ej. "Sweep de ASL y giro alcista", "Ruptura de ASL y continuación bajista", "Rango/sin dirección"). Para cada uno:
- Narrativa institucional en una línea: dónde está la liquidez y quién queda atrapado.
- Gatillo observable (qué vela/cierre lo confirma).
- Invalidación (precio exacto).
- Objetivo (siguiente pool de liquidez).
- Probabilidad en %.

Cómo asignar probabilidades (calibración subjetiva, decirlo así; no son estadísticas medidas):
- Partir de la continuación de la estructura H1 como escenario base (~50%) y del rango como residual.
- Sumar peso al giro solo con evidencia independiente: sweep recuperado en ≤2 velas, extremo con antigüedad, CHoCH externo, agotamiento de Weis, ubicación en el tercio correcto, ventana Londres/NY. Restar si: día Trend, ruptura con seguimiento, fix o noticia cerca, tarde de NY.
- No contar dos veces la misma evidencia. Ningún escenario >75% sin un gatillo ya confirmado.
- Las probabilidades deben sumar 100%.

El escenario más probable se declara explícitamente: BUY / SELL / ESPERAR. ESPERAR es válido y profesional cuando el gatillo aún no ha ocurrido o ningún escenario tiene esperanza positiva. Que ningún escenario supere el 55 % NO basta para no operar: un escenario es operable, con su gatillo, si su probabilidad es ≥30 % y probabilidad × R:R hasta TP2 ≥ 1,0 (p. ej. 40 % con R:R 2,5). Recordar que estas probabilidades son subjetivas, no medidas [H].

## Paso 5 — Plan del escenario principal

- **Entrada:** nunca en la vela de la trampa. Esperar CHoCH/BOS y entrar en el primer retest de OB/FVG (equivalente al LPS/BUEC de Wyckoff). Preferir el segundo intento (H2/L2, doble suelo/techo) si el primero falló sin nuevo extremo [P Brooks].
- **SL:** donde se invalida el setup, más allá del extremo del sweep + colchón, y fuera de la franja 90-10 del redondo cercano [E Osler]. Nunca acercar el SL para mejorar el R:R.
- **TP1:** pool de liquidez interna más cercano o ~1R, unos pips ANTES del 00/50 (p. ej. 1.15970 hacia 1.16000) [E posición de los TP; H pips exactos].
- **TP2:** liquidez externa o movimiento medido (tramo previo proyectado desde la ruptura) [P Brooks]. Si hay barrera HTF entre TP1 y TP2 → solo TP1.
- **BE:** solo tras TP1.
- **Tamaño (FTMO):** riesgo 0,5% por idea (máximo 1%), sumando las dos órdenes como una sola idea. Lotes = (capital × riesgo%) / (SL en pips × ~10 USD por pip y lote). Recordar que el límite diario de FTMO se mide sobre la equidad, incluido el flotante [E reglamento].
- **Expectativa:** recordar que con SL ~20 pips, un objetivo de 10 pips (0,5R) exige >67% de acierto antes de costes; preferir planes donde TP2 sea alcanzable.

## Formato de respuesta

Usar este formato, con el árbol de escenarios dentro de 🎯:

📊 CONTEXTO MACRO (H4/D1) — estructura (Brooks: tendencia/rango), tipo de día, compresión.
🕐 FASE AMD ACTUAL — hora GMT/Londres, ventana, noticias y fix.
💧 MAPA DE LIQUIDEZ — BSL/SSL con precios, redondos 00/50, qué se ha barrido y si fue SWEEP o RUPTURA según el Paso 3.
🎯 ESCENARIOS — tabla: escenario | probabilidad | gatillo | invalidación | objetivo. Luego: "Más probable: … → BUY/SELL/ESPERAR". Confianza X/5 (sin doble conteo).
📋 PLAN CONCRETO — condición de entrada exacta, zona, SL, TP1, TP2 en precio real, R:R, lotes al 0,5%.
⚠️ RIESGOS — qué invalidaría, reglas [H] en las que se apoya la conclusión.
🔔 ALERTA PRIORITARIA — una frase.

Mantenerlo legible en móvil: frases cortas, tabla solo para los escenarios.

## Representación gráfica (obligatoria en cada análisis)

Cada análisis lleva un gráfico de escenarios y niveles clave, colocado después de 🎯 ESCENARIOS y antes de 📋 PLAN. Introducirlo con una frase corta y, después, 3-4 viñetas de "cómo leerlo" (qué nivel activa cada escenario y cuál lo invalida). No repetir en texto lo que el gráfico ya muestra.

Especificación (SVG, viewBox 380×460, legible en móvil y en modo oscuro):
- **Velas:** las últimas ~29 velas H1 cerradas (con datos exactos si existen; si solo hay capturas, una línea de precio simplificada con los extremos leídos). Alcistas #1baf7a, bajistas #e34948, opacidad 0,85. Escala vertical que cubra el rango de las velas y todos los niveles con ~5 pips de margen.
- **Zona futura:** a la derecha de la última vela, una banda gris muy suave (#888780, opacidad 0,07) de ~12 velas de ancho, rotulada en el eje X como "ahora" (en el borde) y "Londres DD/MM" o la sesión que corresponda.
- **Escenarios:** una polilínea por escenario que sale del último cierre y recorre gatillo → retroceso → objetivo, con punto final (r=4). Colores fijos por orden de probabilidad: 1.º #eb6834 continua, 2.º #2a78d6 discontinua 6-4, 3.º #eda100 punteada 2-4. Etiqueta "N · XX%" en el color del escenario. El escenario de rango no se dibuja (se menciona en texto).
- **Niveles clave** (líneas horizontales a todo el ancho, precio con 5 decimales a la derecha y función a la izquierda, rótulo con halo del color de fondo para que se lea sobre las velas):
  · Zona de barrido/POI principal: banda sombreada en el color del escenario 1 (opacidad 0,14).
  · SL / invalidación del escenario principal: rojo #e34948, discontinua.
  · TP1 y TP2 del plan: color del escenario 1, discontinua.
  · Objetivo del escenario alternativo y gatillo del 3.º: en el color de su escenario, discontinua.
  · Referencias (PDH/PDL, máximo/mínimo del día, Asia, PWH/PWL relevantes): gris #888780 fino; el número redondo 00/50 más cercano en gris continuo.
  · Máximo ~9 niveles; si dos rótulos quedan a menos de 12 px, poner uno por debajo de su línea.
- Texto 11-12 px, clases de texto del tema (t/ts/th), sin títulos ni prosa dentro del gráfico; <title> y <desc> con los niveles y probabilidades para accesibilidad.

Cómo generarlo: calcular las coordenadas con Python (y(p) = margen_sup + (máx − p)/(máx − mín) × alto_útil; x(i) = margen_izq + ancho_vela × (i + 0,5)) y escribir el SVG en un archivo; revisarlo antes de mostrarlo (rótulos sin solaparse, todo dentro del viewBox).
Dónde mostrarlo: en una conversación, con la herramienta de visualización inline (show_widget). En una tarea programada o cuando no haya visualización inline, guardar el SVG junto al informe (mismo nombre con extensión .svg) y enlazarlo en el informe.

## Lo que NO se debe afirmar como hecho

No hay estudio académico que valide el FVG, el order block ni el patrón "barrido de equal highs + CHoCH" en EUR/USD: presentarlos como lectura de contexto, no como probabilidad medida. No usar como reglas: los setups de Volman, los acrónimos de YTC, las estrategias de Kathy Lien, el "80% de rupturas fallan" de Brooks, la regla del 80% de Market Profile ni patrones de velas japonesas como señal por sí solos. Si el usuario quiere convertir una regla [H] en [E], proponer un backtest con prerregistro, datos fuera de muestra, costes reales y comparación con entradas aleatorias.