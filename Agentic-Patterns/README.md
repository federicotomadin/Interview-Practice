# Agentic Patterns

Patrones de diseño para construir agentes con LLMs (de *Building Effective Agents*).

## 1. Prompt Chaining
- Secuencia de pasos donde la salida de uno es la entrada del siguiente.
- Para tareas que se descomponen en etapas fijas y predecibles.
- Cada paso se puede validar/medir de forma aislada.

## 2. Routing
- Clasificar la entrada y dirigirla al flujo/prompt más especializado.
- Para tareas heterogéneas con categorías claras y distintas.
- Evita contaminar un único prompt con instrucciones de muchos casos.

## 3. Parallelization
- Dividir en subtareas independientes y ejecutarlas a la vez.
- Dos variantes:
  - **Seccionamiento (sectioning)**: cada agente trabaja una parte.
  - **Voting**: varios agentes resuelven lo mismo y se consensúa.
- Para ganar velocidad o robustez.

## 4. Orchestrator–Workers
- Un agente central descompone el problema y delega a sub-agentes, luego sintetiza resultados.
- Para tareas complejas donde las subtareas no se pueden predecir de antemano.
- El orchestrator decide dinámicamente qué workers lanzar.

## 5. Evaluator–Optimizer
- Un agente genera una solución, otro la evalúa y da feedback, en un loop.
- Se itera hasta cumplir un criterio de calidad definido.
- Para mejorar la calidad de una salida de forma iterativa.

## 6. Autonomous Agent
- Agente con tools que planifica y ejecuta con feedback del entorno hasta terminar.
- Para tareas abiertas, de muchos pasos, con pocas restricciones conocidas.
- Requiere guardrails: límites de pasos, permisos, supervisión.

## 7. ReAct (Reason + Act)
- Intercala razonamiento (thought) con acciones (tool calls) y observaciones del entorno.
- El agente piensa un paso, actúa, observa el resultado y repite.
- Base de la mayoría de los agentes modernos con tools.

## 8. Reflection (Reflexion)
- El agente critica y evalúa su propia salida para mejorarla en la siguiente iteración.
- Guarda el feedback en memoria (verbal) para no repetir errores.
- Útil para tareas de calidad abierta (código, escritura, investigación).

## 9. Plan-and-Execute
- Primero genera un plan completo (lista de pasos), después ejecuta cada paso.
- Separa la planificación de la ejecución; permite re-planificar si algo falla.
- Útil para tareas largas donde conviene ver el camino completo antes de actuar.

## 10. Tool Use / Function Calling
- El modelo decide cuándo llamar a herramientas externas (APIs, búsqueda, código, DB).
- Cada tool tiene un esquema/signature que el modelo usa para emitir la llamada.
- Es el mecanismo que habilita a los demás patrones a interactuar con el mundo.

## 11. Memory / RAG
- Aumentar el agente con memoria de largo plazo o conocimiento externo.
- **RAG**: recuperar contexto relevante y pasarlo al prompt.
- Permite personalización y acceso a datos frescos sin re-entrenar.

## 12. Human-in-the-loop
- Insertar aprobación o input humano en pasos críticos o irreversibles.
- Reduce riesgos en acciones con impacto (pagos, deploys, envíos).
- Patrón de guardrail, no de generación.

## 13. Multi-agent Collaboration
- Varios agentes con roles distintos conversan o se pasan tareas (ej. debate, manager-employee).
- Cada agente tiene su propio prompt, tools y responsabilidad.
- Útil para simular equipos o revisar con perspectivas distintas.

## Regla general
- Sumar complejidad solo si agrega valor medible.
- Cada paso agrega latencia y costo: empezar simple y escalar según necesidad.
