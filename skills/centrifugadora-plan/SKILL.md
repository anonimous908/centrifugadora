---
name: centrifugadora-plan
description: "Fase 1 de Centrifugadora: define contrato.md (objetivo, alcance, restricciones, cómo evaluar, presupuesto y línea base) antes de iterar. Usar al iniciar un experimento o al pedir «planificar experimento», «definir contrato» o «medir línea base». No usar para planificación general de sprints ni cuando ya existen contrato y línea base."
license: LicenseRef-MITNC-1.0
metadata:
  author: "anonimous908"
---

# Fase 1: `centrifugadora-plan` (Contrato y línea base)

Prepara un experimento claro y medible **antes** de hacer el primer cambio, siguiendo `AGENTS.md`.

## Pasos

1. **Aclarar lo mínimo indispensable**
   - Comprueba las herramientas reales del cliente. Si falta un dato crítico (objetivo, restricciones, semilla o presupuesto en `variantes_evaluadas`), pregúntalo directo; nunca inventes límites.

2. **Fijar alcance y seguridad básica**
   - Declara en `contrato.md` qué archivos se pueden tocar, qué queda congelado (tests, interfaces públicas, `EVOLVE-BLOCK` si existe), los comandos de prueba/medición y si hay *holdout* privado (solo ejecución, sin leerlo).
   - Elige aislamiento: `git worktree` (preferido en repos Git con terminal) o copia en `.centrifugadora/<objetivo>/variantes/`.

3. **Definir cómo se sabrá si algo realmente mejoró**
   - **Métrica medible** (velocidad, tamaño, precisión): define la métrica primaria, su dirección y el margen mínimo para no confundir ruido con mejora (`epsilon`).
   - **Cualitativo** (UI, redacción, prompts, arquitectura): define 3–5 criterios **atómicos** (una sola conducta verificable por criterio, sin mezclar dos ejes ni premiar longitud) anclados a debilidades reales de la semilla, marcando cuáles no pueden empeorar (protegidos). Si es un prompt o documento sin ejecutor, fija **2–3 entradas fijas** (1 típica + 1 borde) y **2 entradas de reserva** del mismo dominio para comprobar generalización durante el ciclo.
   - **Mixto**: métrica primaria (o chequeo objetivo reutilizable en UI cuando haya navegador/vista previa: desbordamiento, recorte, legibilidad y capturas en los tamaños del contrato) + criterios protegidos que no pueden empeorar.
   - **Prueba de cordura del evaluador**: con ejecutor, comprueba una vez que una versión rota/vacía falla; sin ejecutor, confirma que la rúbrica detecta al menos 1 debilidad real de la semilla sobre las entradas fijas.

4. **Fijar presupuesto y ejes de exploración**
   - Confirma `variantes_evaluadas` (`N`) y nombra **2 principios de diseño distintos** (no variaciones del mismo enfoque) para evitar encerrarte en un solo molde desde el inicio.

5. **Medir y diagnosticar la línea base con evidencia**
   - Evalúa la semilla sin cambios y registra en `.centrifugadora/<objetivo>/contrato.md` el contrato compacto (objetivo, alcance, restricciones, cómo se evalúa, presupuesto, los 2 principios de diseño) junto con el resultado de la línea base y el cuello de botella inicial **anclado a evidencia observada** (traza/perfilado en código, fallo concreto en entradas fijas o defecto visible en UI).

## Referencias

- `AGENTS.md` · Siguiente fase: `centrifugadora-build`
