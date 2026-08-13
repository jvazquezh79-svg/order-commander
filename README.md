# Order Commander · The Promise Under Pressure

**Versión 2.2** · Simulador educativo de torre de control para cadena de suministro
© 2026 Jesús Vázquez Hernández, Ph.D. — Todos los derechos reservados.

Una campaña de cinco misiones en la que el participante convierte una señal de demanda bajo presión en una promesa ejecutable y una recuperación controlada. Todo el simulador —lógica, narrativa, ilustraciones y evaluación— vive en **un solo archivo HTML que funciona sin conexión**.

## ▶ Jugar ahora

### **https://jvazquezh79-svg.github.io/order-commander/**

Se abre directo en el navegador. No hay que descargar ni instalar nada.

---

## Cómo usarlo

**En línea:** entra al [enlace de arriba](https://jvazquezh79-svg.github.io/order-commander/) y empieza.

**Sin conexión**, para aulas sin internet o para conservar una copia:

1. Descarga [`index.html`](index.html) (botón **Raw** → guardar como). Asegúrate de guardarlo con extensión `.html`.
2. Ábrelo con doble clic en cualquier navegador.

En ambos casos: escribe un alias de equipo, elige nivel y pulsa **Iniciar campaña**. No hay nada que configurar. El archivo pesa ~2.3 MB porque las ilustraciones vienen incrustadas; una vez cargado, funciona sin red.

### Requisitos

Navegador de 2024 o posterior: Chrome 123+, Edge 123+, Firefox 121+ o Safari 17.5+. En versiones anteriores el contenido sigue siendo legible, pero el tema visual y algunos estilos se degradan.

---

## Qué se practica

| Misión | Nombre | Competencia |
|---|---|---|
| 1 | Signal Checkpoint | Separar forecast de pedido confirmado; validación O2C |
| 2 | Defendable Promise | Calcular ATP y cobertura CTP; construir una promesa escalonada y su handoff |
| 3 | Allocation Under Constraint | Disponibilidad por BOM; asignar sin consumir protección; control de cambios |
| 4 | War Room Escalation | Recalcular la brecha tras el evento; comunicar con evidencia; hitos verificables |
| 5 | Control Tower Recovery | Interpretar KPI, elegir contramedida y estandarizar la rutina de control |

Son 22 escenas encadenadas, unos 55–60 minutos. Cada caso incluye un evento disruptivo (retraso de inbound, bloqueo de calidad o pérdida de capacidad) que obliga a replanificar.

### Fórmulas del modelo

```
ATP              = inventario físico − bloqueado − asignado − stock de seguridad
Cobertura CTP    = ATP + inbound comprometible + capacidad confirmada
Salida por BOM   = menor de [ piso(material libre ÷ uso por unidad) ] entre componentes
Variación de KPI = resultado final − línea base
```

La **cobertura** mide la capacidad de cubrir y puede superar el pedido; la **cantidad prometida** al cliente nunca lo excede. Esa distinción es uno de los aprendizajes centrales de la Misión 2.

---

## Niveles

| Nivel | Datos | Tolerancia | Costo de pista |
|---|---|---|---|
| Guiada | Fórmulas visibles, cifras redondas | ±1 unidad | 0 puntos |
| Estándar | Análisis aplicado | exacta | 2 puntos |
| Experta | Restricciones ampliadas, márgenes estrechos | exacta | 3 puntos |

El nivel cambia los datos, las ayudas y el costo de las pistas. **No cambia las competencias evaluadas.**

---

## Evaluación

Puntaje de 0 a 100, ponderado por misión (20 / 25 / 20 / 20 / 15 %), y desglosado en dos ejes: **resultado operativo** (misiones 2, 3 y 5) y **evidencia de competencia** (misiones 1 y 4). El reporte final indica además el nivel cognitivo demostrado según taxonomía de Bloom (Aplicar / Analizar / Evaluar).

Se registra tanto la **primera decisión** como la **respuesta final**, de modo que corregir tras el feedback suma, pero no equivale a haber acertado de entrada.

### Topes de dominio

Ciertas decisiones limitan el puntaje máximo con independencia del resto:

| Decisión | Tope |
|---|---|
| Sobreprometer, o consumir inventario asignado y de seguridad | 59 |
| Tranquilizar al cliente sin evidencia | 69 |
| Cerrar sin control de cambios o sin rutina estándar | 79 |
| Haber necesitado corregir alguna respuesta | 89 |

### Rangos

`Order Commander` ≥ 90 · `Flow Strategist` ≥ 80 · `Promise Navigator` ≥ 70 · `Requiere refuerzo` ≥ 60 · `Brecha crítica` < 60

---

## Casos reproducibles

Cada caso se genera a partir de una **semilla** de 1 a 12 caracteres (letras, números, guion o guion bajo). La misma semilla con el mismo nivel produce siempre el mismo escenario, lo que permite comparar equipos sobre datos idénticos.

El identificador del caso tiene la forma `OC-V22-<NIVEL>-<SEMILLA>`, por ejemplo `OC-V22-S-AULA01`. Aparece en pantalla y en el CSV.

> Para una sesión de aula: reparte la misma semilla a todos los equipos y compara los reportes al cierre.

---

## Uso en taller de 60 minutos

El propio simulador incluye una guía de facilitación (botón **Ver guía de facilitación**) con este ritmo:

| Tiempo | Bloque |
|---|---|
| 0–5 | Formar equipos, asignar portavoz, explicar que la primera decisión queda registrada |
| 5–15 | Misión 1 · señal, pedido y validación O2C |
| 15–27 | Misión 2 · ATP/CTP, promesa y handoff |
| 27–38 | Misión 3 · evento, asignación y control de cambios |
| 38–49 | Misión 4 · War Room, cliente e hitos |
| 49–56 | Misión 5 · KPI, contramedida y estándar |
| 56–60 | Comparar reportes, debrief y descargar CSV |

---

## Resultados y exportación

Al cerrar la campaña, el reporte muestra puntaje por misión, impacto en KPI (OTIF, precisión de promesa, precisión de forecast y exposición de inventario), traza de decisiones, epílogo narrativo y preguntas de debrief.

**Descargar resultado CSV** genera un archivo de 74 columnas con el detalle completo: identificación del caso, puntajes, KPI iniciales y finales, y la primera respuesta y la respuesta final de cada decisión. El instructor puede consolidar los CSV de todos los equipos en una sola hoja.

El archivo se genera con BOM UTF‑8 y celdas entrecomilladas, y abre correctamente en Excel y Google Sheets. Los valores negativos —como la reducción de exposición de inventario— se exportan como números, no como texto.

---

## Privacidad

- **Nada se transmite.** El archivo no hace ninguna petición de red: su política de seguridad de contenido bloquea toda conexión saliente, y las ilustraciones van incrustadas.
- El alias y las decisiones se guardan **solo en el navegador local**, y se eliminan tras 12 horas sin uso o al pulsar **Borrar progreso**.
- El CSV se crea únicamente cuando se solicita, y se guarda donde el usuario indique.

> En equipos compartidos (aulas, laboratorios), indica a los participantes que pulsen **Borrar progreso** al terminar. El botón de reanudar muestra el alias de la sesión guardada para que nadie continúe la de otro equipo por error.

---

## Alcance y limitaciones

Este material es una herramienta de aprendizaje, no un sistema de planeación.

- Usa datos sintéticos y relaciones ATP/CTP, BOM, O2C, asignación, KPI y capacidad simplificadas.
- Supone que el inventario bloqueado, el asignado y el stock de seguridad no se traslapan.
- La disponibilidad de materiales usa un BOM educativo de dos componentes y **no sustituye un MRP**.
- No modela todas las reglas comerciales, fiscales, técnicas, de calidad, seguridad, costo o integración.
- **No es una certificación oficial** y no sustituye a un ERP, CRM o WMS, ni a las políticas, la autoridad o las decisiones operativas de una organización real.
- Los KPI finales son consecuencias educativas del modelo, no predicciones.

Las ilustraciones se generaron con tecnología de OpenAI y fueron curadas para esta experiencia; **no representan personas reales**.

---

## Licencia y condiciones de uso

© 2026 Jesús Vázquez Hernández, Ph.D. Todos los derechos reservados.

Concepto, diseño pedagógico, arquitectura de aprendizaje, narrativa y contenido desarrollados por el autor.

El acceso a este repositorio **no concede autorización** para reproducir, modificar, adaptar, distribuir, publicar, sublicenciar ni comercializar esta experiencia sin autorización expresa y por escrito del autor.

Para solicitar uso institucional o docente, contacta al autor.

---

<details>
<summary><b>English summary</b></summary>

**Play now: https://jvazquezh79-svg.github.io/order-commander/**

**Order Commander · The Promise Under Pressure**, version 2.2, is a single-file, offline supply-chain control-tower simulator. Five missions, 22 scenes, roughly 55–60 minutes.

Participants separate forecast signals from confirmed demand, compute ATP and time-phased CTP coverage, build a defensible phased promise, allocate under a BOM constraint without consuming protected inventory, run a War Room after a disruptive event, and close with KPI interpretation and a control routine.

Open the link above, or download `index.html` and run it in any 2024-or-newer browser. Nothing is installed and nothing is transmitted. Progress stays in local storage for 12 hours or until **Erase progress** is pressed. Results export to a 74-column CSV.

The interface, scenes, glossary, and report are fully bilingual — switch with the **EN/ES** button in the top bar.

All rights reserved. Access does not grant permission to reproduce, modify, adapt, distribute, publish, sublicense, or commercialize this experience without the author's written authorization.

</details>
