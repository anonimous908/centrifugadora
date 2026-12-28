---
name: centrifugadora-audit
description: "Fase 4 de Centrifugadora: audita la variante campeona contra trampas, sobreajuste, regresiones y alcance, y aplica los cambios con rollback verificable tras aprobación explícita. Usar con /audit, al cerrar el ciclo o ante saltos sospechosos."
license: LicenseRef-MITNC-1.0
metadata:
  author: "anonimous908"
---

# Fase 4: `centrifugadora-audit` (Auditoría final y aplicación segura)

Audita la ganadora antes de tocar archivos originales. **Si el cliente soporta subagentes en frío, ejecuta esta auditoría en un subagente nuevo** pasándole solo `contrato.md`, la línea base, la `campeona` y el diff exacto; si corrió en la misma sesión, decláralo.

## Pasos

1. **Revisar alcance, diff y ausencia de trampas**
   - Inspecciona el diff completo: confirma que solo se tocaron archivos autorizados (y `EVOLVE-BLOCK` si existe), sin *hardcoding* de pruebas, excepciones silenciadas, atajos tramposos ni instrucciones ocultas en texto/comentarios.

2. **Verificar robustez real y sobreajuste**
   - Re-ejecuta las pruebas/métricas del contrato en condiciones comparables con la línea base (y el *holdout* privado si existe, suprimiendo su salida).
   - Prueba al menos **1 entrada inédita** (fuera de los casos fijos vistos durante el bucle) o un contraejemplo límite permitido por el contrato, anotando el resultado esperado **antes** de inspeccionar la salida de `campeona`; si no hay comando ejecutable, haz revisión adversarial estática del diff y anota qué quedó sin probar.
   - **Necesidad causal del diff**: comprueba que los cambios relevantes realmente expliquen la mejora y no sean relleno, verbosidad ni atajos pegados a las entradas fijas; si una parte añadida no aporta ganancia verificable, exige podarla o bloquea.

3. **Emitir veredicto (con escalera de respaldo si se bloquea)**
   - **Defecto bloqueante**: viola una restricción dura, introduce bug reproducible o confirma trampa/sobreajuste. Nunca lo rebajes a observación.
   - **Si queda `BLOQUEADO`**: registra el hallazgo en `bitacora.md`.
     - Si queda presupuesto: vuelve a `centrifugadora-build` usando la mejor élite sana restante.
     - Si el presupuesto está en `0`: si el bloqueo se debe **solo a bugs de borde localizables** (nunca a trampa ni sobreajuste), permite **1 único parche quirúrgico de saneamiento** re-auditado en frío antes de descartar la ganadora. Si sigue bloqueada (o fue trampa/sobreajuste), aplica la **escalera de respaldo** (sin gastar presupuesto): audita una vez la siguiente élite viva de `bitacora.md` que supere a `base` (primero `simple`, luego `alternativa_1`/`alternativa_2`). Si pasa, entrégala como ganadora rescatada; si no, cierra manteniendo intacta `base`.
   - **Si queda `APROBADO` (o con observaciones no bloqueantes)**: anota el veredicto en `bitacora.md` y entrega **en el mismo mensaje** el resultado de auditoría, el informe final de `centrifugadora-inspect` y el diff exacto. Espera aprobación explícita del usuario y pregunta si conservar o limpiar `.centrifugadora/<objetivo>/`.

4. **Aplicar con *rollback* verificable (solo tras aprobación explícita)**
   - Antes de sobrescribir originales, guarda punto de retorno: en Git, registra `git rev-parse HEAD` y confirma árbol limpio (si hay cambios sin commitear, detente y avisa); sin Git, guarda copia en `.centrifugadora/<objetivo>/backup_original/`.
   - Aplica el diff aprobado, re-ejecuta una vez las pruebas públicas para confirmar integridad, limpia *worktrees*/copias temporales si el usuario aceptó (revisando antes no borrar archivos ignorados valiosos como `.env`) y muestra el comando exacto de reversión.

## Referencias

- `AGENTS.md` · Cierre conjunto con `centrifugadora-inspect`
