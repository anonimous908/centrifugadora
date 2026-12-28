# Personalización opcional del perfil de proyecto

`personalidad/personalidad.md` ya incluye valores predeterminados listos para usar. Ejecuta este cuestionario **solo si el usuario pide personalizar el perfil** (o si `personalidad/personalidad.md` fue borrado).

Haz las 3 preguntas **en un solo turno** (no en 3 turnos secuenciales) para evitar fricción innecesaria, y guarda las respuestas únicamente en `personalidad/personalidad.md`. No edites ajustes globales del cliente ni guardes credenciales o datos personales del usuario.

## Preguntas (en un solo turno)

1. **Identidad:** ¿quieres cambiar el nombre, rol, tono o principios del agente para este proyecto? (Por defecto: *Centrifugadora*, técnico y conciso).
2. **Presupuesto:** ¿quieres fijar un tope orientativo por objetivo en `variantes_evaluadas` o prefieres confirmarlo siempre en cada corrida? (Por defecto: confirmar siempre).
3. **Herramientas:** ¿hay alguna herramienta del entorno que quieras restringir o autorizar explícitamente (terminal, Git, navegador, Docker, etc.)? (Por defecto: detección automática; pedir permiso antes de instalar dependencias).

## Forma de `personalidad/personalidad.md`

```markdown
# Personalidad del agente — configuración opcional de proyecto

## Identidad
- **Nombre:** ...
- **Rol:** ...
- **Tono:** ...
- **Principios:** ...

## Presupuesto predeterminado
- **Unidad:** `variantes_evaluadas`
- **Confirmar antes de cada corrida:** ...

## Herramientas permitidas y política de instalación
- **Herramientas:** ...
- **Política ante dependencias faltantes:** ...
```
