---
name: centrifugadora-build
description: "Fase 2 de Centrifugadora: diagnostica el cuello de botella actual y genera la siguiente variante aislada (mejora dirigida, combinación, exploración, simplificación o corrección). Usar tras centrifugadora-plan o durante un ciclo /goal. No usar para compilaciones generales del proyecto ni ediciones únicas sin experimento."
license: LicenseRef-MITNC-1.0
metadata:
  author: "anonimous908"
---

# Fase 2: `centrifugadora-build` (Hipótesis y mutación aislada)

Tu trabajo aquí es **pensar bien y producir una variante con alto potencial de mejora real**, no llenar burocracia.

## Pasos

1. **Leer el estado real y elegir el mejor padre**
   - Revisa `contrato.md`. En la primera variante, parte de la semilla y ataca la debilidad principal de la línea base.
   - En iteraciones posteriores, lee de `bitacora.md` las élites vigentes, los **deltas ganadores transferibles**, los aprendizajes/descartes y el **último diagnóstico causal** (si el historial es largo, lee solo las últimas 4 filas).
   - **Candidato pendiente de 1 turno (sin encadenar fallos)**: si quedó un borrador prometedor de reinicio o una variante `FAIL` con avance claro y 1 fallo menor reparable, dedícale **como máximo 1 turno puro de reparación** (leyendo su archivo completo y el diagnóstico) **sin mezclar mejoras nuevas**, solo para asegurar un checkpoint `PASS`. Si tras ese turno sigue en `FAIL`, **prohibido seguir mutando padres inválidos**: descarta esa rama y vuelve a una élite viva sana o reinicia desde la semilla.
   - **Elige el padre por potencial real, no por inercia**: parte de `campeona` solo si es la mejor base para el cuello de botella actual. Si otra élite viva ya resuelve el caso/criterio donde `campeona` falla, tiene menos intentos con margen claro o `campeona` falló 2 veces seguidas, muta esa élite leyendo su archivo completo antes de editar.
   - **Si toca reiniciar enfoque (paradigma nuevo)**: ignora los diffs anteriores y las familias ya probadas; relee solo `contrato.md`, los aprendizajes generales y la **semilla original** para atacar el problema desde cero con una arquitectura distinta.

2. **Elegir 1 modo de mutación y filtrar antes de editar**
   - **Explotar / Refinar** (por defecto y en las últimas 1–2 variantes): esboza 3 ideas distintas sobre la causa raíz (1 directa, 1 que invierta el supuesto central y 1 alternativa; considera dividir en sub-metas o **simplificar/quitar** piezas si se resiste) y elige la de mayor impacto.
   - **Explorar sin anclaje** (si falta alternativa viva o toca cambiar de enfoque/paradigma): diseña la solución (pudiendo reescribir limpio el bloque editable) mirando solo `contrato.md`, aprendizajes y evidencia del fallo, **antes** de leer el código de `campeona`.
   - **Combinar (*crossover*)**: empareja dos élites con cobertura complementaria y define antes de editar qué mecanismo heredas de cada una y cómo resuelves su fricción.
   - **Filtro único previo a editar**: descarta la idea si repite un mecanismo fallido reciente sin causa nueva, o si en 1 línea de pre-mortem rompe un criterio protegido sin mitigación simple.

3. **Aislar la variante sin ensuciar originales**
   - **Con Git (preferido)**: asegura `.centrifugadora/` en `.git/info/exclude`. Para métricas temporales `A-B-A-B`, usa **2 slots de *worktree* vivos (`campeona` + `candidata`)** en `.centrifugadora/<objetivo>/variantes/` y borra siempre el perdedor tras evaluar (conservando su rama si es élite). Para UI, prompts o artefactos estáticos, basta **1 solo *worktree* reutilizable** (o copias en `variantes/`) comparando salidas/capturas guardadas.
   - **Sin Git**: copia el árbol mínimo ejecutable en `.centrifugadora/<objetivo>/variantes/` (excluyendo `.centrifugadora/` y cachés pesados; máx. 2 copias temporales de trabajo activas — guarda aparte las hasta 4 élites vivas en `.centrifugadora/<objetivo>/elites/` y, si el cliente no puede borrar carpetas, márcalas como descartadas en `bitacora.md`).

4. **Aplicar un cambio limpio y coherente**
   - Prefiere ediciones acotadas (`SEARCH/REPLACE` o reescritura de bloque corto) respetando `EVOLVE-BLOCK` si existe y preservando el salto de línea final.
   - Si una sola hipótesis requiere coordinar 2–3 archivos autorizados, aplícalo todo junto antes de probar; nunca mezcles dos hipótesis independientes en la misma variante. En prompts o texto, corrige el **principio general** detrás del fallo, nunca parches pegados a la frase literal de un caso de prueba.
   - Si el parche falla por sintaxis/formato antes de probar, corrígelo una vez (máx. 1 reintento mecánico gratuito).

5. **Entregar a evaluación**
   - Anota en 1 línea dentro de `bitacora.md` qué cambia y por qué debería mejorar (sin crear archivos de ficha aparte).
   - Si corres pruebas rápidas y fallan, **entrégalo igual a `centrifugadora-evaluate`** para extraer la causa real y no perder aprendizaje (nunca iteres gratis ni descartes en silencio). Pasa a Evaluate solo la variante y el diff, sin venderle la hipótesis.

## Referencias

- `AGENTS.md` · Siguiente fase: `centrifugadora-evaluate`
