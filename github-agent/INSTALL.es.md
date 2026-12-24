> 🌐 [English](INSTALL.md) · **Español**

# Instalación de github-agent

Unos 10 minutos la primera vez.

---

## 1. Requisitos

| Necesitás | Para qué | Cómo verificar |
|---|---|---|
| **Git** | Operar repositorios en local | `git --version` |
| **Una cuenta de GitHub** | Obvio | github.com |
| **Un runtime de agentes** | Ejecutar el script | Claude Code, o cualquier LLM al que puedas pasarle el script |
| **GitHub CLI** *(opcional, recomendado)* | Conectarse sin tokens en texto plano | `gh --version` |

Si `gh --version` te dice que el comando no existe, no pasa nada. El agente lo
detecta solo y te ofrece las alternativas.

---

## 2. Traer el agente

```bash
git clone https://github.com/<TU_USUARIO>/github-agent.git
```

O bajate el ZIP desde la web si todavía no sabés usar `git clone`. El agente te
enseña eso después.

---

## 3. Cómo se conecta

El agente prueba tres vías, de mejor a peor, y elige la más alta que tu máquina
permita. **No elijas vos — arrancá el agente y dejá que detecte.** Esta sección
está para que entiendas qué está haciendo, no para que decidas.

### Vía A — GitHub CLI (preferida)

Instalación:

```bash
winget install --id GitHub.cli
```

*(macOS: `brew install gh` · Linux: tu gestor de paquetes)*

Después, una sola vez:

```bash
gh auth login
```

Te abre el navegador, iniciás sesión, y el sistema operativo guarda la
credencial cifrada. **No queda ningún token en ningún archivo.** Es la vía más
segura y la que más capacidad le da al agente.

### Vía B — Token personal (PAT)

Solo si no podés instalar `gh`.

1. GitHub → Settings → Developer settings → Personal access tokens →
   Fine-grained tokens → Generate new token
2. Dale únicamente los permisos que el trabajo requiera. El agente te dice
   cuáles — nunca pide de más "por las dudas".
3. Copiá el token **una sola vez**. GitHub no te lo muestra de nuevo.
4. Pegalo en `credenciales.local.md`.

> ⚠️ Ese archivo ya está cubierto por `.gitignore`. No lo muevas, no lo
> renombres, no pegues el token en un chat. Un token filtrado en un repositorio
> público es una cuenta comprometida en minutos — hay bots barriendo commits
> nuevos buscando exactamente eso. Si llegara a pasar: **revocalo, no lo
> borres.** Borrar el commit lo deja igual en el historial.

### Vía C — Navegador guiado

Sin credenciales de por medio. El agente te dice exactamente dónde hacer clic.
Funciona siempre, pero el agente no puede accionar por sí mismo.

---

## 4. Configuración — esta parte no la hacés vos

**No llenes nada.** Arrancá el agente y respondé lo que te pregunte.

Lo que puede lo saca solo de la API — usuario, nombre, email, inventario de
repositorios — y pregunta únicamente lo que no puede deducir. Nada es
obligatorio salvo lo técnicamente necesario para conectarse: cualquier otra
respuesta mejora lo que produce, pero nunca lo bloquea. Si no contestás, escribe
`sin definir` y sigue sin comentarios.

Además difiere las preguntas al momento en que importan. Si nunca le pedís una
bio, nunca necesita saber tu rol objetivo, así que nunca te lo pregunta.

Cuando termina, escribe `config.md` él mismo. Si preferís no tener archivos,
decíselo: sostiene la configuración en la conversación y te avisa una sola vez
que eso se pierde al cerrar la sesión.

Si preferís llenarlo a mano, mirá el apéndice del final.

---

## 5. Arrancarlo

Abrí tu runtime de agentes en esta carpeta y pasale el contenido de
`GITHUB AGENT.md`.

En la primera corrida, el agente va a:

1. Verificar la fecha del sistema y escribir su propio `changelog.md` — la
   entrada que empieza con `HE NACIDO`. Ese es el momento en que nace.
2. Detectar `git`, `gh` y tu estado de autenticación.
3. Decirte qué vía de conexión eligió.
4. Leer `config.md`, o entrevistarte si está vacío.
5. Auditar tu GitHub y decirte **cuántos** señalamientos tiene — sin decirte
   cuáles son hasta que se los pidas.

---

## 6. Verificar

```bash
gh auth status
```

Tiene que decir `Logged in to github.com as <tu_usuario>`.

Y antes de cualquier primer push, siempre:

```bash
git status
```

Si ahí aparece `credenciales.local.md`, **frená.** El `.gitignore` no está
cumpliendo su función. Avisale al agente antes de tocar nada más.

---

## Problemas frecuentes

**`gh: command not found` justo después de instalarlo** — cerrá y reabrí la
terminal. El PATH no se actualiza en sesiones que ya estaban abiertas.

**`Permission denied (publickey)`** — estás usando SSH sin clave configurada.
Pedile al agente que te pase a HTTPS, o que te guíe para generar una.

**El agente dice que no encuentra `config.md`** — tu runtime no está parado en
la carpeta del repositorio.

**El agente rechaza tu token** — `.gitignore` no está cubriendo el archivo de
credenciales. Ese rechazo es deliberado: arreglá la cobertura en lugar de
esquivarlo.

---

## Apéndice — variables de `config.md`

Solo hace falta si lo llenás a mano. Las claves están en inglés porque son
identificadores que lee el agente; la conversación ocurre en tu idioma.

| Clave | Ejemplo | Qué hace el agente con eso |
|---|---|---|
| `github_user` | `gnosin` | Toda operación de API. El único campo indispensable |
| `full_name` | `Cristian Oscar` | Perfil y autoría de commits |
| `git_email` | `vos@ejemplo.com` | Autoría de commits |
| `target_role` | `Backend Developer` | Orienta bio, topics y qué repos destacar |
| `stack` | `Python, Node, SQL` | Topics y prioridad entre proyectos |
| `organization` | *(vacío)* | Si trabajás bajo una organización |
| `content_language` | `español` | Idioma de READMEs, descripciones y bio |
| `git_level` | `principiante` | Cuánto te explica antes de accionar |
| `connection_method` | *(lo completa el agente)* | Qué vía detectó |

`git_level` es la que más cambia la experiencia: en `principiante` el agente
explica cada comando antes de correrlo y te nombra en cuál de los cuatro
lugares de Git está operando; en `avanzado` ejecuta y calla. Sin definir, se
comporta como intermedio.
