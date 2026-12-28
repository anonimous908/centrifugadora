<p align="center">
  <img src="assets/icon.jpg" alt="Logo de Centrifugadora" width="220" />
</p>

# Centrifugadora

Imagina que quieres mejorar algo poco a poco. Pruebas una idea, miras si quedó mejor y guardas la mejor versión. Centrifugadora ayuda a una inteligencia artificial a hacer eso con un proyecto, usando solo instrucciones en Markdown y las herramientas que ya tienes.

## ¿Cómo funciona?

1. Le cuentas a la IA qué quieres mejorar, qué reglas no puede romper y cuántas `variantes_evaluadas` autorizas.
2. La IA mide la línea base y prueba cambios pequeños en copias aisladas (sin tocar tus archivos originales).
3. Evalúa cada variante, audita la ganadora y te muestra el diff exacto para que tú decidas si aplicarlo.

## ¿Cómo lo uso?

1. Abre esta carpeta (o tu proyecto con esta carpeta dentro) en un agente compatible con `AGENTS.md` / `SKILL.md` (por ejemplo Antigravity, GitHub Copilot, Codex u otros clientes agénticos).
2. Pídele algo como:

> «Usa Centrifugadora sobre `buscador.py`. Objetivo: reducir la mediana de tiempo en `python -B bench.py` al menos 20 % sin aumentar complejidad. Restricción: debe pasar `python -B -m unittest` sin cambiar firmas públicas. Presupuesto: 6 `variantes_evaluadas`.»

3. La IA confirmará el contrato en `.centrifugadora/<objetivo>/contrato.md`, medirá la línea base y ejecutará el autobucle hasta uno de los **4 cierres inequívocos**: objetivo verificado y auditado, presupuesto agotado, estancamiento tras cambiar de enfoque y reiniciar desde la semilla, o inviabilidad bajo las restricciones.

## ¿Qué hay aquí?

| Carpeta / archivo | Qué es |
|---|---|
| `AGENTS.md` | Reglas centrales, seguridad operativa y mapa de fases. |
| `skills/centrifugadora-goal/SKILL.md` | Orquestador del ciclo completo (`/goal`). |
| `skills/centrifugadora-plan` … `-inspect` | Las 5 fases en Markdown puro: planear, construir, evaluar, auditar e inspeccionar (sin carpetas `templates/`). |
| `personalidad/` | Perfil opcional del agente con valores por defecto listos para usar. |

## Compatibilidad y licencia

- **Portabilidad:** 100 % Markdown, sin motor ni dependencias obligatorias; compatible con clientes `AGENTS.md` / `SKILL.md` (tanto en `skills/` como en `.agents/skills/`).
- **Licencia:** [LICENSE](./LICENSE) (`MITNC-1.0` — MIT + cláusula *No Claude*; revisa sus términos antes de usar este repositorio con modelos o clientes de Anthropic/Claude).
- **Control humano:** la IA puede equivocarse, así que nunca sobrescribe tus archivos originales sin mostrarte el diff y recibir tu aprobación explícita.
