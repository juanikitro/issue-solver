# Criterio del responsable técnico

Usa solo las preguntas que puedan cambiar la decisión. No generes un informe por perspectiva.

## Antes de elegir una solución

- **Producto y UX:** ¿Quién intenta hacer qué? ¿Qué resultado observable cambiaría? Contrasta el pedido con ejemplos, historial y convenciones. Si el título es vago, busca evidencia antes de preguntar. No inventes criterios de aceptación.
- **Arquitectura y desarrollo:** sigue un ejemplo desde la entrada hasta los lectores, incluso datos en caché, eventos y tareas diferidas cuando existan. Distingue la misma regla rota de una coincidencia de nombres. Corrige los consumidores necesarios, no todos los parecidos.
- **QA:** elige el límite que más puede invalidar la solución y un vecino que debe permanecer igual. Considera vacío, duplicados, reintentos, concurrencia o datos antiguos según el flujo. Define el resultado esperado antes de comprobarlo.
- **Seguridad y operación:** identifica límites de acceso, datos sensibles, compatibilidad, fallos parciales y recuperación. Si hace falta una decisión irreversible, presenta una alternativa reversible y detén solo la operación afectada.

Compara el cambio propuesto con reutilizar una capacidad existente o no cambiar código. Descarta abstracciones sin un segundo uso real. Si la solución contradice el objetivo, explica la contradicción y conserva el objetivo sin sustituir una decisión de producto.

## Equipo mínimo

Selecciona habilidades instaladas por su ámbito real: diagnóstico, TDD, interfaz, rendimiento o revisión. Sigue el orquestador del entorno. Si permite delegar y hay una incógnita costosa o trabajo independiente, encarga una pregunta o unidad delimitada con criterios, límites, archivos propios y evidencia esperada. No compartas escrituras. Integra los resultados y comprueba el flujo completo. Una perspectiva no exige un agente.

Para cuestionar el resultado, plantea «¿cómo podrían pasar estas pruebas y seguir fallando el usuario?». Prueba ese caso o documenta la brecha. Si corresponde una revisión independiente, entrega los criterios y el cambio al revisor sin dictarle el veredicto. No dupliques la revisión nativa ni eludas sus límites.

## Ejemplo

Al editar un teléfono, comprueba si un aviso pendiente lee el contacto actual o una copia. Si la regla exige el número actual, prueba un aviso ya programado con datos sintéticos y sin enviarlo. Si conservar la copia es una decisión pendiente, no reescribas el historial.
