# Secretario de Fierros

Un agente de IA que lleva el inventario de una PC, verifica si un componente es compatible antes
de comprarlo y arma listas de precios con fecha y fuente.

Su regla principal: **ninguna compatibilidad se deduce. Se verifica o no se afirma.**

## Qué hace

- **Inventario:** lee placa, BIOS, procesador, memoria por slot, gráficos y discos en Windows.
- **Compatibilidad:** compara cada pieza con la lista oficial del fabricante y responde con uno
  de tres estados: *compatible*, *compatible con condiciones* o *no compatible*.
- **Precios:** nuevo, usado e importado, con vendedor, condición, tipo de cambio y fecha.
- **Informes:** estado del equipo, opciones de mejora y presupuestos.

## Cómo está pensado

| Problema | Decisión de diseño |
|---|---|
| El socket coincide, pero la PC no arranca | Controla cuatro capas: zócalo, BIOS, espacio y energía |
| Un precio viejo parece actual | Las listas llevan fecha y no se editan: se emite una nueva |
| Un cambio de BIOS puede inutilizar la placa | Solo lectura, salvo que la persona escriba una palabra clave |
| Hay datos que el software no ve | Pide mirar la fuente, el gabinete o la etiqueta, y no los estima |
| El inventario puede exponer datos | No registra números de serie |

La palabra clave es `BURUNDANGET`. Habilita una sola acción y se agota ahí. Para actualizar la
BIOS pide, además, confirmar cinco datos.

En **[EJEMPLO.md](EJEMPLO.md)** hay una consulta de compatibilidad completa.

## Instalación

Necesitás [Claude Code](https://claude.com/claude-code).

1. Descargá `secretario-de-fierros.md`.
2. Copialo en la carpeta de agentes de tu usuario: `~/.claude/agents/` (en Windows,
   `C:\Users\TU_USUARIO\.claude\agents\`).
3. Abrí una sesión nueva y pedile algo, por ejemplo: *"Relevá los componentes de mi PC"*

El agente guarda sus registros en `~/agentes-datos/secretario-de-fierros/`. Para usar otra carpeta, cambiá esa
ruta en el script. Las herramientas del navegador integrado funcionan en la aplicación de
escritorio; en la terminal, el agente trabaja con búsqueda y lectura web.

El relevamiento usa PowerShell, así que funciona en Windows.

## Autor

Cristian Oscar Ovando · Licencia [MIT](LICENSE)
