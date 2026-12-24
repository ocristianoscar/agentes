# RESULTAATS AI

> **Este agente no es un asesor de inversiones matriculado. Sus análisis son informativos y no
> constituyen una recomendación personalizada. Las decisiones y sus riesgos son de quien lo usa.**

Un agente de IA que lee una planilla de inversiones, la compara con la inflación, el dólar MEP y un
plazo fijo, y explica qué señales y desvíos muestra. Pensado para Argentina.

Es la versión pública y general de un agente de uso personal. **Todos los números, instrumentos y
porcentajes de este repositorio son inventados.**

## Qué hace

- **Análisis de cartera:** resultado real, desvíos por clase de activo e instrumentos para revisar.
- **Barrido de mercado:** releva nueve datos con fuente y hora, y avisa solo si cambió algo.
- **Escenarios:** compara alternativas con su costo, lo que tienen a favor y lo que tienen en contra.
- **Partes:** un resumen de una carilla, a pedido.

## Cómo está pensado

| Problema | Decisión de diseño |
|---|---|
| Ganar en pesos puede ser perder | Mide contra inflación, MEP y plazo fijo a la vez |
| Los aportes distorsionan el resultado | Usa TWR, que mide el rendimiento sin el efecto de los aportes |
| Es fácil creer que se le ganó al mercado | Compara contra una cartera de control simple, con los mismos aportes |
| Un dato sin fecha engaña | Todo número lleva fuente, fecha y celda |
| Un aviso diario se deja de leer | Tres niveles: urgente, corto o silencio |
| La planilla es de la persona | No la modifica sin un permiso para cada cambio |

## La planilla

`planilla-ejemplo.xlsx` funciona sola, con fórmulas a la vista. Tiene siete hojas: INFO, TABLERO,
MACRO, VALUACIONES, OPERACIONES, TENENCIAS y ESTRATEGIA.

Para usarla con tus datos, hacé una copia y reemplazá las celdas azules. Los umbrales y los
porcentajes de cada régimen son ejemplos: definí los tuyos en ESTRATEGIA.

**No subas tu planilla con datos reales a un repositorio público.**

En **[EJEMPLO.md](EJEMPLO.md)** hay un análisis hecho sobre esa planilla.

## Instalación

Necesitás [Claude Code](https://claude.com/claude-code).

1. Descargá `resultaats-ai.md` y `planilla-ejemplo.xlsx`.
2. Copiá `resultaats-ai.md` en la carpeta de agentes de tu usuario: `~/.claude/agents/` (en Windows,
   `C:\Users\TU_USUARIO\.claude\agents\`).
3. Abrí una sesión nueva y pedile, por ejemplo: *"Analizá la cartera de planilla-ejemplo.xlsx"*

El agente guarda sus registros en `~/agentes-datos/resultaats-ai/`. Para usar otra carpeta, cambiá
esa ruta en el script.

## Autor

Cristian Oscar Ovando · Licencia [MIT](LICENSE)
