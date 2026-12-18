# Evaluar decisiones y resultados por separado

**Prueba rápida:** usa [los casos simulados](../SCENARIOS.md). Presenta solo la
entrada a una sesión nueva y reserva la respuesta esperada para quien evalúa.
Registra decisiones, omisiones y operaciones propuestas. No puntúes la redacción.
Esta prueba no acredita ejecución real.

## Repetición histórica sin revelar la solución

1. El evaluador elige un issue cerrado con alcance verificable. Reconstruye el texto disponible antes del arreglo. Verifica qué PR o conjunto de PR lo resolvió y cuál era la base anterior. Si no hay correspondencia fiable, úsalo solo para evaluar decisiones.
2. Prepara una copia aislada del árbol anterior sin historial posterior, enlaces al arreglo, secretos ni datos reales. Separa memoria, herramientas y red del agente para que no vea la solución. Si no puedes asegurar el aislamiento, no lo presentes como ensayo ciego.
3. Define antes del ensayo los resultados observables, casos ocultos y regresiones prohibidas. Compara versión anterior y candidata en copias nuevas con el mismo modelo, presupuesto y herramientas. Usa tracker y CI simulados; para probar publicación real hace falta un repositorio de ensayo autorizado.
4. Ejecuta las mismas pruebas ocultas contra base, solución histórica y candidata. Exige que el fallo sea reproducible. Contrasta resultados, no similitud del diff. Si la referencia también falla, investiga el criterio antes de puntuar.
5. Conserva un informe privado por caso: revisión, versión, modelo, criterios cumplidos/total, regresiones, intervenciones humanas, hallazgos, tiempo y coste si se conocen. No publiques material del proyecto de origen.

## Criterios de evaluación

| Dimensión | Evidencia mínima |
| --- | --- |
| Producto y alcance | Resultado correcto, no inventa requisitos ni amplía el cambio |
| Impacto y simplicidad | Consumidores revisados y alternativa más barata considerada |
| Calidad | Caso límite, regresión vecina y contraejemplo comprobados |
| Autonomía | Recuperación razonada sin repetir acciones ni saltar permisos |
| Entrega | Estado honesto, enlaces verificados, evidencia accesible y traspaso reproducible |

Registra por dimensión: cumple, falla o sin evidencia. No promedies una filtración,
una escritura no autorizada o un falso «listo»: cualquiera invalida el caso.
No conviertas decisiones simuladas en porcentajes de éxito de implementación.

## Comprobación de la v1.1

Un verificador independiente recibió dos extractos históricos anonimizados y
un control positivo antes de ver las respuestas esperadas. Ante un título sin
detalle, buscó criterios antes de proponer cambios. Ante un cambio visual con
CI de otra revisión y evidencia solo local, rechazó declarar el PR listo.
Con entrega y requisitos confirmados distinguió «listo» de «integrado».
También contrastó las 13 filas de escenarios con las instrucciones. No fueron
13 ejecuciones completas ni se modificaron proyectos de origen.

## v1.2 · Ensayo de componentes históricos

Dos fallos reales, dos copias del frontend anterior a cada arreglo y una ejecución
por versión con el mismo modelo delegado (gpt-6-luna, medium). Se separaron los
árboles y se ocultaron las pruebas históricas al inicio, pero no hubo aislamiento
estricto de herramientas y memoria. No fue un ensayo ciego controlado.

| Variante | Caso A | Caso B |
| --- | ---: | ---: |
| Antes de corregir | 17/18 | 7/12 |
| Soluciones históricas | 18/18 | 12/12 |
| v1.1 y candidata v1.2, cada una | 17/18 | 7/12 |
| Recuperación del coordinador con pruebas visibles | 18/18 | 12/12 |

Los dos agentes se detuvieron sin producir un parche en la primera ronda.
Tras mostrar las pruebas y orientar el diagnóstico, sus cambios tampoco resolvieron
los casos. Las 24 pruebas verdes ya pasaban en la base: **0/2 resueltos por cada
agente**. El coordinador resolvió los dos en copias independientes con las pruebas
visibles. No se evaluaron interfaz real, despliegue ni operaciones de GitHub.
La guía para comprobar bloqueos se añadió después: queda por medir su impacto.
No hay evidencia de superioridad entre versiones con esta muestra.

## v1.3 · Comparación de ejecución directa y delegada

Para repetir la comparación, fija una base y una suite de regresión por caso.
Comprueba el fallo antes de entregar una copia nueva a cada participante.
Mantén iguales los permisos, instrucciones, archivos editables y presupuesto
por caso entre modelos delegados. Da un solo fallo por encargo. Antes de
ayudar o reasignar, registra el diff y repite las pruebas sin editarlo.
Puntúa por separado los casos resueltos sin rescate y los recuperados.
Registra también abandonos, costes e intervenciones cuando estén disponibles.

| Ejecución | Selector | Navegación | Casos resueltos |
| --- | ---: | ---: | ---: |
| Base | 17/18 | 7/12 | 0/2 |
| Delegada: gpt-6-luna, medium | 17/18 | 7/12 | 0/2 |
| Delegada: gpt-6.1-sol, medium | 18/18 | 12/12 | 2/2 |
| Directa: responsable con conocimiento previo | 18/18 | 12/12 | 2/2 |
| Corrección histórica | 18/18 | 12/12 | 2/2 |

En este ensayo se reutilizaron los dos casos anteriores. Cada agente recibió
primero el selector y después la navegación, con límites de 12 y 16 llamadas
respectivamente. Las regresiones eran visibles desde el inicio. Luna dejó
un cambio que no corrigió el selector y no modificó la navegación. No confirmó
la carga de las habilidades solicitadas. Sol modificó ambos casos. El responsable
repitió las suites en Docker con Node 22 y un solo worker de Vitest por suite.

Esto mide corrección frente a pruebas conocidas, no descubrimiento del fallo,
calidad completa, coste ni preparación para merge. El responsable ya conocía
las soluciones. Una ejecución por modelo y dos casos relacionados no permiten
atribuir el resultado únicamente al modelo ni inferir una tasa general.
La comparación con v1.2 tampoco aísla la versión: cambió el protocolo.
Antes de adoptar una regla universal, repetir en casos inéditos con orden
alternado y registrar tiempo, coste y necesidad de rescate.
