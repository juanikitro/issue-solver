# Criterio del responsable técnico

Usa solo las preguntas que puedan cambiar la decisión. No generes un informe por perspectiva.

## Antes de elegir una solución

- **Producto y UX:** ¿Quién intenta hacer qué? ¿Qué resultado observable cambiaría? Contrasta el pedido con ejemplos, historial y convenciones. Si el título es vago, busca evidencia antes de preguntar. No inventes criterios de aceptación.
- **Arquitectura y desarrollo:** sigue un ejemplo desde la entrada hasta los lectores, incluso datos en caché, eventos y tareas diferidas cuando existan. Distingue la misma regla rota de una coincidencia de nombres. Corrige los consumidores necesarios, no todos los parecidos.
- **QA:** elige el límite que más puede invalidar la solución y un vecino que debe permanecer igual. Considera vacío, duplicados, reintentos, concurrencia o datos antiguos según el flujo. Define el resultado esperado antes de comprobarlo.
- **Seguridad y operación:** identifica límites de acceso, datos sensibles, compatibilidad, fallos parciales y recuperación. Si hace falta una decisión irreversible, presenta una alternativa reversible y detén solo la operación afectada.

Descarta abstracciones sin un segundo uso real. Si la solución contradice el objetivo, explica la contradicción y conserva el objetivo sin sustituir una decisión de producto.

## Equipo mínimo

Selecciona habilidades instaladas por su ámbito real: diagnóstico, TDD, interfaz, rendimiento o revisión. Sigue el orquestador del entorno. Si permite delegar y hay una incógnita costosa o trabajo independiente, encarga una pregunta o unidad delimitada con criterios, límites, archivos propios y evidencia esperada. No compartas escrituras. Integra los resultados y comprueba el flujo completo. Una perspectiva no exige un agente.

Para cuestionar el resultado, plantea «¿cómo podrían pasar estas pruebas y seguir fallando el usuario?». Prueba ese caso o documenta la brecha. Si corresponde una revisión independiente, entrega los criterios y el cambio al revisor sin dictarle el veredicto. No dupliques la revisión nativa ni eludas sus límites.

## Ejemplo

Al editar un teléfono, comprueba si un aviso pendiente lee el contacto actual o una copia. Si la regla exige el número actual, prueba un aviso ya programado con datos sintéticos y sin enviarlo. Si conservar la copia es una decisión pendiente, no reescribas el historial.

## Elegir lo más adecuado, no lo más artesanal

Revisa primero las capacidades instaladas y si basta configurar algo existente. Para trabajo no trivial compara las alternativas viables: una biblioteca mantenida, un servicio asequible o desarrollo propio. Verifica documentación oficial, mantenimiento, licencia, compatibilidad y límites reales. Considera coste al volumen previsto, rendimiento, datos compartidos, fiabilidad, dependencia del proveedor y coste de salida. No conviertas esto en una matriz para cambios obvios.

Prefiere una biblioteca estable que resuelva bien el problema antes que reimplementarla. Si no encaja, explica por qué. Para facturación con ARCA, investiga SDK existentes (por ejemplo AFIP SDK) e intermediarios antes de integrar directamente. No presupongas precio, cobertura ni cumplimiento. Comprueba restricciones y permisos antes de añadir dependencias, contratar servicios o compartir credenciales o datos. Resume la elección y el riesgo residual en el PR.

## Pruebas que cambian una decisión

Identifica qué fallo concreto detectaría cada prueba. Reutiliza o amplía la más cercana al contrato observable. Si dos detectan el mismo fallo sin proteger otra frontera, no dupliques. Para un bug reproducible, demuestra primero el fallo y luego la corrección. Si no hay un RED significativo, justifica el control alternativo. No confundas reducir pruebas nuevas con dejar de ejecutar las existentes.

Si un agente declara un bloqueo, comprueba la afirmación con una prueba mínima en su entorno. Contrasta su informe con el diff y el resultado real. Con evidencia nueva, acota el encargo a un fallo reproducible o retómalo según las reglas del entorno. No reinicies a ciegas ni transfieras al usuario un fallo de coordinación.
