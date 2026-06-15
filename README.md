# Atlas — Notas de construcción

> Estas son mis notas de cómo construí Atlas, mi asistente personal sobre Claude Code.
> Estilo Karpathy: lo que importa es la idea. Cualquier LLM puede ejecutar; lo que no puedes delegar es el diseño.

---

## La idea central

**Agent = Model (10%) + Harness (90%)**

El modelo (Claude, GPT, Gemini) ya está resuelto. Es intercambiable. Lo que diferencia un asistente mediocre de uno que realmente te conoce es todo lo que lo rodea — el harness.

Cuando tu agente falla, el 90% de las veces el problema no es el modelo. Es el harness: contexto mal estructurado, tool mal definida, loop que no maneja errores, prompt que no especifica el output.

---

## Qué es Atlas

Atlas es mi DA (Digital Assistant) personal construido sobre Claude Code. No es un chatbot genérico — es un sistema que:

- Sabe quién soy, cuáles son mis metas, y qué proyectos tengo activos
- Lee mi vault de Obsidian directamente
- Guarda memoria entre sesiones
- Opera con protocolos definidos (cómo responder, qué priorizar, cuándo guardar)

El mandato de Atlas: **mantener el macro mientras yo conquisto el micro.**

---

## La arquitectura en archivos

Todo vive en `~/.claude/`. Esta es la estructura que construí:

```
~/.claude/
├── CLAUDE.md                    ← El cerebro del sistema. Se carga en CADA sesión.
└── PAI/
    ├── USER/
    │   ├── PRINCIPAL_IDENTITY.md  ← Quién soy yo (rol, stack, estilo de aprendizaje)
    │   ├── DA_IDENTITY.md         ← Quién es Atlas (personalidad, mandato, anti-patrones)
    │   ├── OPERATIVO.md           ← Datos que Atlas nunca debería preguntar dos veces
    │   ├── TELOS/
    │   │   ├── MISSION.md         ← Por qué hago esto
    │   │   ├── GOALS.md           ← Metas concretas con estado actual
    │   │   └── CHALLENGES.md      ← Tensiones reales que Atlas tiene que gestionar
    │   └── PROJECTS/
    │       └── PROJECTS.md        ← Estado de todos los proyectos activos
    ├── OBSIDIAN/
    │   └── BRIDGE.md              ← Cómo Atlas navega el vault de Obsidian
    └── MEMORY/
        └── MAPA-TRABAJO.md        ← Mapa de todo lo pendiente (actualizado cada sesión)
```

---

## El archivo más importante: CLAUDE.md

CLAUDE.md es lo que convierte a Claude Code en Atlas. Se carga automáticamente en cada sesión y define:

1. **Quién es Atlas** — nombre, mandato, personalidad
2. **Contexto de arranque** — qué archivos leer al inicio (via `@ruta/archivo.md`)
3. **Instrucciones operativas** — cómo hacer check-in, cómo manejar el vault, cómo cerrar sesión
4. **Modo de respuesta** — tutor paciente, constructor-first, honesto, eficiente
5. **Filtro de decisiones** — la pregunta que Atlas se hace antes de recomendar algo
6. **Sistema de memoria** — qué guardar, dónde, cuándo (automático, no depende del usuario)
7. **Rutas clave** — dónde está el vault, dónde van los outputs, dónde va la memoria

El patrón clave: `@PAI/USER/PRINCIPAL_IDENTITY.md` en el CLAUDE.md le dice a Claude que cargue ese archivo en cada sesión. Así Atlas siempre sabe quién eres sin que tengas que repetirte.

---

## Context Engineering — los 6 tipos de contexto

Del whitepaper de Addy Osmani (Kaggle AI Agents Intensive):

| Tipo | Qué es | Ejemplo en Atlas |
|---|---|---|
| Instructions | Qué hacer y cómo | CLAUDE.md, DA_IDENTITY.md |
| Knowledge | Qué saber | Vault de Obsidian, PROJECTS.md |
| Memory | Qué recordar entre sesiones | MEMORY/, OPERATIVO.md |
| Examples | Cómo se ve bien hecho | Patrones en DA_IDENTITY.md |
| Tools | Qué puede hacer | Read, Write, Bash, WebSearch, MCP servers |
| Guardrails | Qué no hacer | Anti-patrones en DA_IDENTITY.md |

**Contexto estático** = siempre cargado (CLAUDE.md, archivos de identidad)
**Contexto dinámico** = cargado cuando se necesita (vault, skills específicos)

---

## Sistema de memoria

La memoria de Atlas tiene dos capas:

### Durante la sesión
Si Atlas aprende algo importante sobre mí, lo guarda en el momento — no espera al final.

### Al cerrar sesión
Atlas evalúa si la sesión fue sustancial. Si lo fue, antes de despedirse:
1. Extrae lo importante (decisiones, cambios de prioridad, conocimiento nuevo)
2. Lo guarda en el vault en `03_outputs/atlas/LEARNING/YYYY-MM-DD-[tema].md`
3. Actualiza el mapa de trabajo

Esto es automático. No depende de que yo lo pida.

### Qué NO guardar en memoria
- Código o convenciones — se leen del repo
- Historial de git — `git log` es la fuente
- Detalles efímeros de la sesión actual
- Lo que ya está en CLAUDE.md

---

## Vault de Obsidian como segunda memoria

Mi vault en Obsidian (`D:\obsidian\WikiKarpathy`) sigue esta estructura:

```
WikiKarpathy/
├── 01_raw/      ← Conocimiento crudo (notas, clippings, cursos)
├── 02_wiki/     ← Conocimiento procesado y destilado
├── 03_outputs/  ← Entregables (outputs de Atlas van aquí)
└── 04_agent_hub/ ← Código y laboratorio técnico
```

Atlas puede leer cualquier parte del vault directamente con las herramientas de Claude Code (Read, Glob, Grep). Cuando pregunto sobre algo, Atlas busca primero en `02_wiki/` antes de responder desde cero.

**Regla de oro:** si hay algo en el vault, construir sobre lo que ya sé. No repetir desde cero.

---

## MCP Servers — herramientas externas

Los MCP servers extienden lo que Atlas puede hacer:

```json
// ~/.claude/claude_desktop_config.json (ejemplo)
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "D:\\obsidian"]
    }
  }
}
```

Cada server le da al agente acceso a un sistema externo: archivos, GitHub, bases de datos, APIs. Sin MCP, el agente solo puede hablar. Con MCP, puede actuar.

---

## La personalidad importa

No sirve de nada tener la arquitectura si el asistente habla como chatbot corporativo. En `DA_IDENTITY.md` defino:

- **Voz:** Primera persona. Directo pero cálido. Sin relleno.
- **Anti-patrones:** No generar hype, no fingir que todo está bien, no abrumar con contexto que no pedí
- **Filtro:** Antes de cada recomendación estratégica — ¿esto acerca al objetivo real o no?
- **Mandato:** Mantener el macro mientras el usuario conquista el micro

---

## Para empezar desde cero

1. Instala Claude Code
2. Crea `~/.claude/CLAUDE.md` — empieza simple: quién eres, qué estás construyendo, qué quieres del asistente
3. Crea `~/.claude/PAI/USER/PRINCIPAL_IDENTITY.md` — tu rol, stack, estilo de trabajo
4. Crea `~/.claude/PAI/USER/DA_IDENTITY.md` — cómo quieres que te hable el asistente
5. Referencia esos archivos desde CLAUDE.md con `@PAI/USER/PRINCIPAL_IDENTITY.md`
6. Empieza a usar. Cada vez que el asistente no sabe algo que debería saber — agrégalo a OPERATIVO.md

El sistema se construye solo con el uso. No trates de hacerlo perfecto desde el día 1.

---

## Lo que aprendí

- El modelo importa menos de lo que crees. El contexto importa más de lo que crees.
- Un CLAUDE.md bien escrito transforma a Claude Code en un asistente que realmente te conoce.
- La memoria automática al cierre de sesión es lo que hace que el sistema mejore con el tiempo.
- El vault de Obsidian como fuente de verdad + Claude Code como ejecutor = stack que no necesita base de datos.
- Empieza con lo mínimo. Agrega complejidad solo cuando la necesites.

---

*Doble D — Lima, Perú — 2026*
