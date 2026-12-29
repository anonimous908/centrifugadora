---
name: centrifugadora-inspect
description: "Fase 5 de Centrifugadora: actualiza bitacora.md, conserva hasta 4 élites diversas, detecta estancamiento para cambiar de padre o reiniciar paradigma, resume aprendizajes clave y emite el informe final. Usar con /inspect, tras cada evaluación o al cerrar el ciclo."
license: LicenseRef-MITNC-1.0
metadata:
  author: "anonimous908"
---

# Fase 5: `centrifugadora-inspect` (Memoria viva, diversidad y dirección del bucle)

Mantén el autobucle orientado y con memoria limpia **sin tocar el artefacto bajo prueba**.

## Pasos

1. **Actualizar `bitacora.md` de forma breve y útil**
   - Si no existe, créala en `.centrifugadora/<objetivo>/bitacora.md`.
   - Anota en una fila lo esencial de la variante: de qué padre vino, qué probó, resultado frente a `campeona` y aprendizaje clave.

2. **Conservar hasta 4 élites útiles (*stepping stones*)**
   - Mantén vivas hasta 4 variantes que pasen todas las puertas duras:
     - **`campeona`**: la mejor versión global hasta ahora.
     - **`simple`**: versión más limpia/corta que supera a `base` y queda cerca de `campeona` (`≤ 1` criterio o `≤ 10 %`).
     - **`alternativa_1` y `alternativa_2`**: variantes que aporten un **principio de diseño distinto** a `campeona` o sean la **mejor versión en al menos 1 caso difícil o criterio concreto** donde `campeona` flojee (anota en media línea en qué caso ganan para guiar *crossovers*).
   - Anota qué padre está produciendo mejoras y cuál lleva 2 fallos seguidos (o varios intentos sin avanzar) para que `Build` no insista en ramas secas.

3. **Decidir la dirección del bucle (cambio de enfoque y estancamiento)**
   - **Turno de seguimiento (máx. 1 sobre padre `FAIL`)**: si quedó un borrador prometedor de reinicio o una variante `FAIL` con avance claro y 1 fallo menor reparable (y queda presupuesto), autoriza **un único turno puro de reparación** para asegurar `PASS`. Nunca permitas encadenar dos o más variantes seguidas sobre padres inválidos: si el turno de reparación vuelve a fallar, obliga a regresar a una élite viva sana (y cuenta como intento sin ganancia hacia el estancamiento).
   - **Regla natural de estancamiento** (no penalices errores de herramienta, arreglos de 1 turno ni exploraciones tempranas; en la última variante disponible prioriza refinar/combinar `campeona`; si dos mejoras seguidas son marginales sin cerrar brecha real, trátalo como estancamiento):
     - Tras **2 intentos seguidos sin ganancia real** (1 en ciclos cortos de `≤ 4` variantes) → **cambia de padre** hacia una élite alternativa (si no hay alternativas vivas, salta directo a reiniciar desde la semilla).
     - Si tras cambiar de padre sigue atascado (y quedan `≥ 2` variantes) → **reinicia paradigma desde la semilla original**, escribiendo en 2 líneas la premisa común que limitó a las familias anteriores y la táctica estructural nueva que la sustituye.
     - Si tras reiniciar tampoco logra avanzar → **detén por estancamiento** y pasa a cierre (en ciclos cortos de `≤ 4` variantes, agota siempre el presupuesto).

4. **Mantener la memoria corta y limpia (anti *Context Rot*)**
   - Conserva **máximo 7 aprendizajes breves** divididos en **qué funciona y conviene reutilizar** vs. **qué falla y conviene evitar** (1 línea con causa; si viene de 1 solo intento, márcalo como provisional), más una línea de ideas descartadas. Al promover una nueva `campeona` que cambie el cuello de botella o al reiniciar paradigma, retira las reglas que solo aplicaban a la estructura anterior.
   - Mantén también **máximo 4 deltas ganadores transferibles** (`cambio de lógica → ganancia verificada`) para que `Build` sepa qué dirección tiene impulso real y qué mecanismos puede portar a otras élites.
   - No pegues logs crudos ni textos externos en `bitacora.md`; parafrasea solo hechos verificados.

5. **Emitir decisión clara (o informe final al cerrar)**
   - Decide: **continuar**, **cambiar de padre**, **reiniciar paradigma**, **auditar** o **detener**.
   - Al cerrar, redacta un resumen final breve (línea base vs. ganadora, variantes usadas, aprendizajes clave y motivo de parada) para entregarlo **en el mismo mensaje** junto a `centrifugadora-audit` y el diff exacto.

## Referencias

- `AGENTS.md` · Fases: `centrifugadora-build`, `centrifugadora-audit`
