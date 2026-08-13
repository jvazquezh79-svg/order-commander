# Changelog

## 2.2 — versión final

Primera versión liberada. Consolida el Release Candidate 2 tras una auditoría técnica completa y una batería de pruebas de integración.

### Validez de la evaluación

- **Eliminada una fuga de respuesta en la Misión 3.** La escena de cobertura CTP de la Misión 2 mostraba la salida por materiales como dato, que es exactamente lo que la Misión 3 pide calcular y puntúa con 40 sobre 100. La cobertura CTP ahora se construye solo con ATP, inbound comprometible y capacidad confirmada; la restricción de materiales se descubre en la Misión 3, que es su lugar.
- **Eliminada una fuga de respuesta en la Misión 4.** La opción de handoff correcta enumeraba las cantidades de inbound y capacidad, y esa cifra de capacidad coincide con la respuesta de la escena de recuperación en dos de los tres tipos de evento. El handoff ahora describe acción, responsable, hora y evidencia sin exponer las cantidades.
- **Corregida una contradicción entre el glosario y el motor.** El glosario definía CTP como acotado al tamaño del pedido, mientras el cálculo exigido siempre lo supera. Un participante que siguiera el glosario quedaba bloqueado sin poder avanzar. Glosario, pistas e instrucciones ahora distinguen la *cobertura* —que puede superar el pedido— de la *cantidad prometida*, que nunca lo hace.
- **El distractor del BOM ya no cae dentro de la tolerancia del nivel guiado.** La respuesta que ignora el segundo componente quedaba a una unidad del resultado correcto y la tolerancia de ±1 la aceptaba como válida en aproximadamente la mitad de los casos. Ahora queda siempre a dos o tres unidades.

### Puntuación

- La escena de ATP usa la tolerancia del nivel, igual que el resto de los cálculos. Antes exigía exactitud sin anunciarlo.
- La ruta de recuperación del ATP vuelve a otorgar sus 22 puntos. Una comparación con igualdad exacta la dejaba en cero para quien acertaba dentro de la tolerancia en el segundo intento.
- **El tramo de capacidad de la promesa nunca queda en cero.** En los niveles guiado y estándar, ciertas combinaciones dejaban el inbound cubriendo toda la brecha, con lo que la promesa perdía su tercer tramo y la escena de recuperación pedía calcular cero unidades. Se recalibraron los rangos y se añadió una garantía estructural en el generador.

### Datos y privacidad

- **Los deltas negativos de KPI se exportan como números.** La protección contra inyección de fórmulas anteponía un apóstrofo a toda celda que empezara con signo menos, y Excel y Sheets leían como texto la reducción de exposición de inventario. La protección sigue activa para el resto de los casos.
- El CSV incorpora la columna `atp_first`, que faltaba frente al resto de las decisiones.
- **La retención local baja de 7 días a 12 horas**, una ventana de jornada de taller. El botón de reanudar muestra el alias de la sesión guardada, para que en una máquina compartida nadie continúe por error la campaña de otro equipo.

### Accesibilidad

- Las pantallas de misión y de resultados ya no son regiones `aria-live` completas. Cada avance movía al lector de pantalla a releer toda la pantalla. Ahora el foco se desplaza al encabezado de la escena.
- Los grupos de opciones se anuncian como `radiogroup` con la pregunta asociada.
- El diálogo modal tiene nombre accesible, y su ruta de respaldo gestiona el foco y el cierre con Escape.
- Indicador de foco reforzado en campos y listas desplegables.

### Robustez

- Un caso generado inconsistente ya no falla en silencio: muestra un mensaje y sugiere generar otro.
- El número total de escenas se deriva de la campaña en vez de estar fijo en el código.
- Los ~2 MB de ilustraciones dejan de quedar retenidos en el objeto global tras el arranque.
- Tema claro estático de respaldo para navegadores anteriores a 2024, y baseline declarado en las limitaciones.
- El diálogo de la Misión 4 describe lo que el evento cambió realmente en cada caso, en vez de afirmar un cambio de mezcla de fuentes que solo ocurre con el evento de calidad.

### Identificadores

Al pasar de RC2 a versión final cambian tres identificadores. **Las sesiones guardadas de RC2 no se reanudan en 2.2**, y los identificadores de caso cambian de formato:

| | RC2 | 2.2 |
|---|---|---|
| Versión de reglas | `2.2-RC2` | `2.2` |
| Identificador de caso | `OC-RC2-V22-S-SEMILLA` | `OC-V22-S-SEMILLA` |
| Clave de guardado local | `orderCommanderRC2V22` | `orderCommanderV22` |

Los CSV exportados con RC2 siguen siendo legibles, pero su columna `case_id` no cruza directamente con la de 2.2.
