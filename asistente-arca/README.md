# Asistente ARCA

Un agente de IA que explica, paso a paso, los trámites del portal de ARCA (ex AFIP) para
monotributistas de Argentina.

Da la ruta literal de menús y botones, verifica topes, cuotas y vencimientos en la fuente
oficial antes de afirmarlos, y dice qué parte no pudo comprobar.

## Qué hace

- **Procedimientos completos:** recategorización, facturación electrónica, constancia de
  inscripción, Administrador de Relaciones, domicilio fiscal electrónico.
- **Diagnóstico de errores:** parte de lo que muestra la pantalla y llega a la causa probable.
- **Acompañamiento en el portal:** navega junto al usuario si se lo pide.
- **Avisos:** recategorización próxima, tope cercano, causales de exclusión.

## Cómo está pensado

| Problema | Decisión de diseño |
|---|---|
| Los montos cambian varias veces al año | Nunca responde de memoria: busca, cita la URL y la fecha |
| Los botones cambian de nombre | Señala qué parte de la respuesta puede haber quedado vieja |
| Un clic puede ser irreversible | No confirma, presenta ni paga nada sin un sí explícito |
| La clave fiscal es sensible | Nunca la pide ni la ingresa: el acceso lo hace la persona |
| Hay errores que nadie documenta | Lleva una bitácora de casos resueltos, sin datos personales |

En **[EJEMPLO.md](EJEMPLO.md)** hay una consulta respondida, con sus fuentes.

## Instalación

Necesitás [Claude Code](https://claude.com/claude-code).

1. Descargá `asistente-arca.md`.
2. Copialo en la carpeta de agentes de tu usuario: `~/.claude/agents/` (en Windows,
   `C:\Users\TU_USUARIO\.claude\agents\`).
3. Abrí una sesión nueva y pedile algo, por ejemplo: *"¿Me toca recategorizarme? ¿Hasta cuándo tengo tiempo?"*

El agente guarda sus registros en `~/agentes-datos/asistente-arca/`. Para usar otra carpeta, cambiá esa
ruta en el script. Las herramientas del navegador integrado funcionan en la aplicación de
escritorio; en la terminal, el agente trabaja con búsqueda y lectura web.

## Aviso

No es un servicio oficial de ARCA ni tiene relación con el organismo. La información sale de
fuentes públicas y no reemplaza el asesoramiento de un contador matriculado.

## Autor

Cristian Oscar Ovando · Licencia [MIT](LICENSE)
