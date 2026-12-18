# Entrega, evidencia y Definition of Done

Usa el estilo de modo-tdah si está disponible: resultado primero, frases cortas, hasta cinco elementos por lista. Escribe en español por defecto. Respeta las plantillas y las reglas del proyecto. No copies un diario de ejecución en cada lugar.

## Una historia, tres destinos

1. **Issue:** al confirmar el alcance y ante avances relevantes, actualiza una sola nota de seguimiento con estado, criterios, bloqueos y enlace al PR. Identifica tu nota por ID, autor y contexto; no sobrescribas aportes ajenos. Si una escritura da un resultado incierto, vuelve a leer antes de reintentar. No dupliques ni publiques sin permiso.
2. **Repositorio:** versiona el cambio y sus pruebas con referencia al issue. Actualiza la documentación temática con motivo, comportamiento, verificación reproducible y límites. Reutiliza el registro de tarea cuando baste. Para cambios triviales usa el commit y la prueba pertinente, sin crear un documento ceremonial.
3. **PR:** confirma repositorio, rama base y destino. Con autorización, publica la rama y crea o actualiza el PR correcto. Enlaza el issue sin provocar cierres no autorizados. Describe qué revisar primero, decisiones, pruebas, evidencia, riesgos y reversión cuando corresponda. Conserva el texto del equipo. Comprueba enlaces y contenido publicados en ambos sentidos.

El objetivo de entrega no concede permisos. Si falta alguno, prepara el texto o cambio exacto, completa lo demás y señala qué operación falta. Borrador local no equivale a publicación. No uses datos privados, registros sin filtrar ni enlaces internos en material público.

## Evidencia que se pueda abrir sin instalar nada

- Para cambios visuales relevantes, recorre el flujo con datos sintéticos. Usa el navegador integrado de Orca cuando corresponda. Comprueba teclado y tamaños pertinentes. Captura cada pantalla modificada en PNG de escritorio y también móvil si cambia la disposición. Para transiciones, añade una secuencia o una comprobación de tiempos; una imagen fija no prueba interacción.
- Revisa cada captura antes de compartirla. Adjunta evidencia mediante un canal autorizado con la misma audiencia o más restringida y acceso para quien revisa. Incluye en el PR enlaces comprobados y una frase por estado; enlaza desde el issue cuando sea seguro. Si caduca, indica vigencia y cómo regenerarla. Una ruta local no es evidencia remota. Si no puedes compartir, entrega las rutas completas en privado y marca el pendiente.
- Para cambios no visuales, muestra una entrada y salida saneadas, una prueba de regresión o una métrica comparable. Identifica la revisión probada. No exijas capturas sin valor.

## Antes de decir «Listo para mergear»

Comprueba las cinco condiciones. Solo acepta «no aplica» con motivo; desconocido no significa aprobado.

1. Cada criterio tiene evidencia y se conservan los comportamientos vecinos pertinentes.
2. Pasan las comprobaciones exigidas sobre el cambio final. Los defectos bloqueantes están resueltos y verificados. Distingue revisión propia, independiente y aprobaciones humanas.
3. Issue, documentación versionada y PR están actualizados y enlazados. La evidencia es accesible para la revisión.
4. El PR existe, no es borrador, tiene la base prevista y su HEAD coincide con la revisión verificada. Confirma en el proveedor que no hay conflictos, conversaciones bloqueantes, cambios solicitados ni restricciones pendientes.
5. La CI requerida para esa revisión está verde y las aprobaciones exigidas están vigentes. Si cambia la base o la rama, revalida lo afectado. No confundas una lista vacía de checks con ausencia confirmada de requisitos.

Investiga fallos de CI, corrige los atribuibles y vuelve a verificar. Usa notificaciones disponibles para comprobaciones en curso; evita sondeos indefinidos. Si queda una aprobación, informa «Pendiente de aprobación», no «Listo». No actives auto-merge.

## Traspaso breve

Mantén el registro existente al interrumpir o terminar. Ejemplo de campos, no plantilla obligatoria:

- **Estado y objetivo:** resultado para el usuario · issue ↔ PR · rama y revisión.
- **Cambio:** decisión y motivo · documentación versionada · límites.
- **Prueba:** criterio → resultado → enlace · CI y revisión.
- **Pendiente:** riesgo · responsable · siguiente acción exacta · cómo reproducir o revertir si procede.

Al retomar, verifica los efectos remotos y los cambios locales antes de repetir una acción. Distingue listo, integrado, desplegado y aceptado.

## Estado del issue en GitHub Projects

Con permiso para editar el proyecto, identifica la tarjeta del **issue**, el campo de estado y las opciones reales del proyecto aplicable. Usa las convenciones del equipo y los identificadores observados, no nombres fijos ni el estado abierto/cerrado de GitHub. Si hay varios proyectos, resuelve cuál gobierna el trabajo antes de escribir. No crees tarjetas, campos ni opciones por tu cuenta.

| Hecho comprobado | Destino semántico |
| --- | --- |
| Solo investigación o planificación | Sin cambio |
| Alcance entendido e inicio de implementación | En progreso / In progress / Doing |
| PR de la solución creado o localizado, aún abierto | En revisión / In review / Code review; si no existe, mantener En progreso |
| Merge confirmado del PR que completa la solución | Por probar / Ready for QA / Pendiente de pruebas; no equivale a probado ni terminado |

Al retomar, aplica solo el último hito verificado. Un PR cerrado sin merge o un merge parcial no habilita QA. Si una automatización ya realizó el cambio, no lo repitas. No retrocedas tarjetas avanzadas ni sobrescribas cambios humanos incompatibles. Si falta permiso, tarjeta, destino inequívoco o equivalente de QA, conserva el estado y documenta el pendiente; continúa lo independiente. Verifica por lectura cada escritura, también tras un timeout. Incluye estado observado y pendientes en el traspaso.

No hagas merge para mover la tarjeta. Si el PR sigue abierto, deja la transición a QA como acción posterior al merge; no bloquea por sí sola la preparación del PR. Usa eventos disponibles o reconcilia al retomar. Sin un agente activo o automatización existente, no prometas una transición futura automática.
