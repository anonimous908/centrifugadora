---
name: centrifugadora-goal
description: "Orquestador del ciclo completo de mejora iterativa de Centrifugadora (/goal, goal loop, sigue mejorando, iterar hasta). Úsala cuando el usuario quiera mejorar un artefacto mediante ciclos acotados de hipótesis, cambio aislado, evaluación y auditoría. No usar para ediciones puntuales de un solo paso, preguntas teóricas ni tareas sin criterio de comparación."
license: LicenseRef-MITNC-1.0
metadata:
  author: "anonimous908"
---

# Ciclo completo de Centrifugadora

Orquesta las 5 fases siguiendo `AGENTS.md`. Carga cada skill solo cuando toque ejecutarla y prioriza la calidad real de cada iteración sobre trámites de formato.

## Flujo del autobucle

1. **Inicio**: lee `AGENTS.md` (y `personalidad/personalidad.md` si existe).
2. **Plan** (`centrifugadora-plan`): acuerda `contrato.md` (objetivo, alcance, restricciones, cómo se evalúa y presupuesto en `variantes_evaluadas`) y mide la línea base antes de editar.
3. **Build** (`centrifugadora-build`): elige el mejor padre según el estado del ciclo, diseña una hipótesis concreta atacando el cuello de botella real y aplica el cambio en copia aislada (`git worktree` o carpeta temporal).
4. **Evaluate** (`centrifugadora-evaluate`): ejecuta las comprobaciones reales, compara honestamente frente a `campeona` y extrae en 3 líneas **qué causó el resultado** y **cuál es el cuello de botella dominante actual**.
5. **Inspect** (`centrifugadora-inspect`): actualiza `bitacora.md` (élites útiles, aprendizajes breves e ideas descartadas) y decide si **continuar**, **cambiar de padre**, **reiniciar enfoque**, **auditar** o **parar**. No pidas permiso entre iteraciones rutinarias dentro del presupuesto.
6. **Cierre conjunto — Audit + Inspect** (`centrifugadora-audit` y `centrifugadora-inspect`): al alcanzar el objetivo, agotar el presupuesto, estancarte o detectar un bloqueo, audita la ganadora (en subagente frío si existe) y entrega **en el mismo mensaje** el resultado de auditoría, el resumen final y el diff exacto. Tras aprobación explícita, registra primero el punto de *rollback* y luego aplica los cambios.

## Referencias

- Reglas esenciales: `AGENTS.md`
- Perfil opcional: `personalidad/personalidad.md`
- Skills: `centrifugadora-plan`, `centrifugadora-build`, `centrifugadora-evaluate`, `centrifugadora-audit`, `centrifugadora-inspect`
