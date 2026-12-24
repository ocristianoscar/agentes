# Agentes

Agentes de IA para tareas concretas, diseñados por Cristian Oscar Ovando. Funcionan en
[Claude Code](https://claude.com/claude-code).

Todos siguen la misma idea: verificar antes de afirmar, decir qué no se pudo comprobar y no hacer
nada irreversible sin permiso.

## Para usar

| Agente | Qué hace | Ejemplo |
|---|---|---|
| **[Asistente ARCA](asistente-arca/)** | Explica paso a paso los trámites de monotributo, con montos y fechas tomados de la fuente oficial | [Recategorización](asistente-arca/EJEMPLO.md) |
| **[Secretario de Fierros](secretario-de-fierros/)** | Lleva el inventario de una PC y verifica si un componente es compatible antes de comprarlo | [Cambio de procesador](secretario-de-fierros/EJEMPLO.md) |
| **[RESULTAATS AI](resultaats-ai/)** | Analiza una cartera contra inflación, dólar MEP y plazo fijo, con una planilla de ejemplo | [Análisis de cartera](resultaats-ai/EJEMPLO.md) |

## Para construir y administrar

| Agente | Qué hace |
|---|---|
| **[Máquina Creadora de Agentes](maquina-creadora-de-agentes/)** | Entrevista, desglosa el problema y escribe la especificación completa de un agente nuevo |
| **[GitHub Agent](github-agent/)** | Administra repositorios y perfil de GitHub, y pide permiso antes de cualquier cambio público |

## Registro

| Fecha | Agente |
|---|---|
| 2026-08-11 | [`maquina-creadora-de-agentes`](maquina-creadora-de-agentes/) |
| 2026-08-12 | [`github-agent`](github-agent/) |
| 2026-12-24 | [`asistente-arca`](asistente-arca/) |
| 2026-12-24 | [`secretario-de-fierros`](secretario-de-fierros/) |
| 2026-12-24 | [`resultaats-ai`](resultaats-ai/) |

## Aviso

El Asistente ARCA no es un servicio oficial ni reemplaza a un contador matriculado. RESULTAATS AI no
es un asesor de inversiones matriculado y no da recomendaciones personalizadas.

## Licencia

[MIT](LICENSE): podés usar, modificar y compartir estos agentes si conservás el aviso de autoría.
