---
name: centrifugadora-evaluate
description: "Fase 3 de Centrifugadora: verifica la variante sobre el artefacto real, mide sin ruido o juzga a ciegas (K7/M4) y extrae diagnóstico causal para guiar la siguiente iteración. Usar tras centrifugadora-build. No usar para tests puntuales fuera de un experimento ni para auditoría final (usar centrifugadora-audit)."
license: LicenseRef-MITNC-1.0
metadata:
  author: "anonimous908"
---

# Fase 3: `centrifugadora-evaluate` (Prueba honesta y diagnóstico causal)

Evalúa la variante con rigor sobre el artefacto real y entrega **feedback causal claro** para que la próxima iteración sea más inteligente.

## Pasos

1. **Comprobaciones duras (sin trampa ni regresión)**
   - Verifica que no se modificaron archivos congelados, tests ni texto fuera de `EVOLVE-BLOCK`, y que no hay atajos tramposos (*hardcoding* de pruebas, excepciones silenciadas o sabotaje del evaluador; si sospechas trampa, escala a `centrifugadora-audit`).
   - **Pruebas públicas**: ejecútalas sin ensuciar el árbol original (`python -B` / `PYTHONDONTWRITEBYTECODE=1`).
     - **Si la línea base ya tenía pruebas fallando**: las pruebas que sí pasaban en la línea base son puerta dura obligatoria (cero regresiones), y arreglar las pruebas rotas cuenta como progreso real hasta llegar al 100 %.
     - **Equivalencia diferencial al promover**: cuando una candidata que cambia lógica o contratos internos vaya a convertirse en `campeona`, compárala contra `base` en 2–3 entradas límite sintéticas para cazar bugs de borde antes de que se hereden a futuras iteraciones.
   - **Holdout privado (si existe)**: ejecútalo **solo antes de promover a `campeona`** y en `centrifugadora-audit` (sin leerlo y suprimiendo `stdout`/`stderr`). Si falla, descarta la variante sin inspeccionar trazas.
   - Si falta una herramienta para probar o inspeccionar, declara bloqueo de herramienta (no consume presupuesto ni finge evaluación).

2. **Comparación justa contra `campeona`**
   - **Métrica medible (rendimiento, tamaño, precisión)**: haz 1–2 calentamientos y mide **intercalando `campeona` y candidata (`A-B-A-B`, ~5 pares)** para neutralizar ruido del entorno (si una llamada dura `< 10 ms`, agrupa varias por muestra hasta ~10–20 ms y guarda un script `A-B-A-B` reutilizable en `.centrifugadora/<objetivo>/` desde la primera comparación). Promueve solo si la mejora mediana supera el ruido (`epsilon`) de forma consistente sin ocultar una regresión fuerte en el peor caso (si las pruebas públicas pasan al 100 % y el avance se aplana, suma 1 caso límite más exigente permitido por el contrato). **Excepción de simplicidad**: si empata en rendimiento dentro del ruido (sin caer bajo la línea base) pero reduce claramente la complejidad, también puede promoverse.
   - **Cualitativo (UI, prompts, texto, arquitectura)** o **desempate en mixto**:
     - **Aislamiento real (sin teatro)**: si el cliente tiene subagentes en frío y evalúas un prompt sin ejecutor, genera primero las salidas reales en un subagente frío y juzga a ciegas (`K7`/`M4`) en otro juez frío anotando en 2 líneas el comportamiento ideal **antes de leerlas** (*commit-first*). Si todo corre en una sola sesión (donde ya sabes qué escribiste), omite el teatro de anonimización y haz **crítica adversarial obligatoria**: enumera 2 fallos concretos de tu candidata frente a `campeona` antes de votar.
     - Evalúa todos los criterios del contrato a la vez (`PASA`/`FALLA`) citando evidencia concreta (diff, salidas reales o artefacto renderizado). Descarta si empeora cualquier criterio protegido.
     - **Cuando `campeona` ya logra 100 % `PASA` (o hay empate)**: primero busca **1 caso adversarial más exigente** dentro del contrato donde `campeona` aún falle o se degrade y súmalo a las pruebas activas para recuperar señal real. Solo si no aparece un fallo claro, trata `PASA`/`FALLA` como piso mínimo y compara cara a cara en ambos órdenes (`K7→M4` y `M4→K7`) sobre 2–3 dimensiones graduables del objetivo sin premiar texto más largo; promueve solo si gana en ambos órdenes.
     - En **dominio mixto**: la métrica primaria manda; ningún criterio protegido puede empeorar, y en empate de métrica decide la calidad/simplicidad sin permitir deriva bajo `base`.
     - Cada 2–3 rondas o antes de promover una nueva `campeona` en tareas cualitativas, incluye **1 entrada de reserva** además de las fijas; si la mejora desaparece en ella, trátalo como sobreajuste y no promuevas.

3. **Clasificar resultado y extraer diagnóstico causal (lo más valioso del bucle)**
   - Clasifica la variante en uno de 4 resultados claros:
     - **Nueva campeona**: supera de forma verificada a `campeona` (y pasa holdout si existe).
     - **Alternativa útil (*stepping stone*)**: pasa las pruebas, no vence a `campeona`, pero destaca en simplicidad o abre un enfoque distinto mejor en algún aspecto (o es un borrador cercano tras reiniciar enfoque que merece 1 turno de refinamiento).
     - **Prometedora con fallo reparable o paso puente (1 turno)**: falla por una **causa única localizable** de cableado/borde con el mecanismo central intacto, o pasa pruebas y deja listo un desbloqueo estructural para el turno siguiente; retén máx. 1 para darle 1 turno en Build.
     - **Descartada** (fallo fuerte o empate sin novedad útil). *(Si las restricciones hacen imposible mejorar, declara cierre honesto por inviabilidad.)*
   - **Diagnóstico causal en 3 líneas (desde evidencia real, no desde tu hipótesis)**:
     1. **Contraste de evidencia**: compara el comportamiento o diff de esta variante frente a `campeona` (o una hermana del mismo padre con resultado opuesto) sobre la traza o caso mínimo que explicó la diferencia, señalando qué supuesto resultó falso.
     2. **Causa raíz y pieza exacta en `campeona`**: el cuello de botella más profundo y el bloque, función, regla o componente exacto donde se originó el fallo o la divergencia en la traza.
     3. **Para la próxima variante**: distingue si falló el **mecanismo** (cerrar camino) o solo su **implementación** (reparable, no vetar la idea), e indica qué conservar o escalar.

## Referencias

- `AGENTS.md` · Siguiente fase: `centrifugadora-inspect`
