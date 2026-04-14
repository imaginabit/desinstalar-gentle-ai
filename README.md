# Desinstalar gentle-ai

Guía completa para salir del ecosistema **gentle-ai** (Gentleman-Programming) y quedarte solo con los componentes que te interesen.

> **¿Qué es gentle-ai?**  
> Una CLI que configura y sincroniza agentes de IA (Claude Code, OpenCode, Gemini CLI, Cursor, VS Code Copilot, Windsurf, etc.) instalando skills, MCP servers, bloques en el system prompt y permisos de manera centralizada.

---

## ¿Qué instala gentle-ai exactamente?

### 1. Skills (en `~/.claude/skills/`)

gentle-ai instala estas skills de forma oficial:

**SDD — Spec-Driven Development:**
- `sdd-init`, `sdd-explore`, `sdd-propose`, `sdd-spec`, `sdd-design`, `sdd-tasks`, `sdd-apply`, `sdd-verify`, `sdd-archive`, `sdd-onboard`

**Workflow:**
- `branch-pr` — flujo de creación de PRs
- `issue-creation` — creación de issues
- `judgment-day` — revisión adversarial paralela
- `skill-creator` — crear nuevos skills
- `skill-registry` — registro de skills del proyecto
- `go-testing` — patrones de testing en Go

### 2. Componentes que configura

| Componente | Qué hace | Dónde |
|-----------|---------|-------|
| **Engram** | Memoria persistente entre sesiones | Plugin en `settings.json` + MCP server |
| **SDD** | Workflow spec-driven | Skills + bloques en `CLAUDE.md` |
| **Skills** | Librería de skills (via plugin superpowers) | Plugin en `settings.json` |
| **Context7** | Docs actualizadas de librerías | Plugin en `settings.json` + MCP server |
| **Persona** | Comportamiento personalizado del agente | Bloque `<!-- gentle-ai:persona -->` en `CLAUDE.md` |
| **Permissions** | Permisos y guardrails de seguridad | `settings.json` → campo `permissions` |
| **GGA** | Guardian Angel — switcher de proveedores IA | `~/.config/gga/` |

### 3. Modificaciones en `~/.claude/settings.json`

Plugins que activa:
```json
{
  "enabledPlugins": {
    "claude-md-management@claude-plugins-official": true,
    "code-review@claude-plugins-official": true,
    "context7@claude-plugins-official": true,
    "engram@engram": true,
    "frontend-design@claude-code-plugins": true,
    "skill-creator@claude-plugins-official": true,
    "superpowers@claude-plugins-official": true,
    "typescript-lsp@claude-plugins-official": true
  },
  "extraKnownMarketplaces": {
    "engram": {
      "source": { "source": "github", "repo": "Gentleman-Programming/engram" }
    }
  }
}
```

Permisos que configura en `settings.json`:
- `defaultMode: "bypassPermissions"` — Claude no pregunta por permisos en cada acción
- Deny list para operaciones destructivas: `rm -rf /`, `rm -rf ~`, lectura/edición de `.env`

### 4. Modificaciones en `~/.claude/CLAUDE.md`

Añade bloques delimitados con comentarios:
- `<!-- gentle-ai:engram-protocol -->` — instrucciones de uso de Engram
- `<!-- gentle-ai:sdd-orchestrator -->` — instrucciones del orquestador SDD
- `<!-- gentle-ai:persona -->` — personalidad del agente
- `<!-- gentle-ai:strict-tdd-mode -->` — activación de TDD estricto

### 5. Hooks en `~/.claude/hooks/`

- `rtk-rewrite.sh` — reescribe comandos Bash via `rtk` (herramienta externa)

> Los hooks de `journal-reminder.sh` y `clock-reminder.sh` son configuraciones personales del usuario, no de gentle-ai.

### 6. MCP servers (en `~/.claude/mcp/`)

- **Engram** — servidor de memoria persistente
- **Context7** — servidor de documentación de librerías

### 7. Otros agentes configurados

gentle-ai también toca (si los tenías instalados):
- `~/.config/opencode/` — OpenCode
- `~/.config/gga/` — VS Code Copilot (GGA)

---

## Proceso de desinstalación

### Paso 1 — Desinstalar el binario

```bash
# Si lo instalaste con Homebrew (Linux/Mac)
brew uninstall gentle-ai

# Verificar que ya no está
which gentle-ai  # no debe devolver nada
```

### Paso 2 — Limpiar directorio de estado

```bash
rm -rf ~/.gentle-ai
```

### Paso 3 — Decidir qué conservar

Antes de borrar nada, decide qué quieres mantener:

#### ¿Conservar Engram? (recomendado: SÍ)

Engram es el sistema de memoria persistente entre sesiones de Claude Code. Si lo quieres conservar, no hagas nada — el plugin seguirá funcionando de forma completamente independiente a gentle-ai.

Si NO lo quieres:
1. Elimina `"engram@engram": true` de `enabledPlugins` en `~/.claude/settings.json`
2. Elimina el bloque `extraKnownMarketplaces.engram` del mismo archivo

#### ¿Conservar Superpowers? (recomendado: SÍ)

Superpowers proporciona un sistema completo de skills de workflow: TDD, debugging sistemático, brainstorming, escritura de planes, ejecución de planes, code review, y más. Es independiente de gentle-ai y mantenido por la misma comunidad. **Se recomienda conservarlo** — aporta mucho valor sin ninguna dependencia de gentle-ai.

- **SÍ quiero conservarlo**: no hagas nada, el plugin sigue activo sin gentle-ai.
- **NO lo quiero**: elimina `"superpowers@claude-plugins-official": true` de `enabledPlugins`.

#### ¿Conservar Context7? (recomendado: SÍ)

Context7 proporciona documentación actualizada de librerías (Laravel, Vue, React, etc.) que Claude puede consultar en tiempo real durante el desarrollo. **Se recomienda conservarlo** — evita que Claude use documentación desactualizada de su entrenamiento.

- **SÍ quiero conservarlo**: no hagas nada.
- **NO lo quiero**: elimina `"context7@claude-plugins-official": true` de `enabledPlugins`.

#### ¿Conservar claude-md-management? (recomendado: SÍ)

Permite crear, auditar y mejorar archivos `CLAUDE.md` desde Claude Code. Útil cuando configuras nuevos proyectos o actualizas instrucciones del equipo.

- **SÍ quiero conservarlo**: no hagas nada.
- **NO lo quiero**: elimina `"claude-md-management@claude-plugins-official": true` de `enabledPlugins`.

#### ¿Conservar code-review? (recomendado: SÍ)

Añade un skill de revisión de PRs con checklist estructurado. Aunque es puntual, es útil cada vez que abres un PR importante.

- **SÍ quiero conservarlo**: no hagas nada.
- **NO lo quiero**: elimina `"code-review@claude-plugins-official": true` de `enabledPlugins`.

#### ¿Conservar frontend-design? (recomendado: SÍ)

Proporciona skills de diseño UI/UX (adapt, animate, arrange, colorize, etc.) instalados como symlinks en `~/.claude/skills/` apuntando a `~/.agents/skills/`. Útil si trabajas con interfaces de usuario.

- **SÍ quiero conservarlo**: no hagas nada.
- **NO lo quiero**:
  1. Elimina `"frontend-design@claude-code-plugins": true` de `enabledPlugins`.
  2. Elimina los symlinks huérfanos que quedarían en `~/.claude/skills/`:
     ```bash
     find ~/.claude/skills -maxdepth 1 -type l | xargs rm
     ```

#### ¿Conservar skill-creator? (recomendado: SÍ)

Permite crear nuevos skills personalizados desde Claude Code. Si alguna vez quieres añadir un workflow propio al sistema, este plugin lo facilita.

- **SÍ quiero conservarlo**: no hagas nada.
- **NO lo quiero**: elimina `"skill-creator@claude-plugins-official": true` de `enabledPlugins`.

#### ¿Conservar typescript-lsp? (opcional)

Proporciona análisis estático de TypeScript en tiempo real. Útil en proyectos TypeScript puros. En proyectos PHP/Laravel con algo de Vue/JS puede ser prescindible.

- **SÍ quiero conservarlo**: no hagas nada.
- **NO lo quiero**: elimina `"typescript-lsp@claude-plugins-official": true` de `enabledPlugins`.

### Paso 4 — Limpiar plugins que no quieres

Edita `~/.claude/settings.json` y ajusta `enabledPlugins` a lo que quieras conservar.

**Configuración recomendada** (todo excepto typescript-lsp si no usas TypeScript):

```json
{
  "enabledPlugins": {
    "engram@engram": true,
    "superpowers@claude-plugins-official": true,
    "context7@claude-plugins-official": true,
    "claude-md-management@claude-plugins-official": true,
    "code-review@claude-plugins-official": true,
    "frontend-design@claude-code-plugins": true,
    "skill-creator@claude-plugins-official": true
  },
  "extraKnownMarketplaces": {
    "engram": {
      "source": { "source": "github", "repo": "Gentleman-Programming/engram" }
    }
  }
}
```

**Configuración mínima** (solo Engram):

```json
{
  "enabledPlugins": {
    "engram@engram": true
  },
  "extraKnownMarketplaces": {
    "engram": {
      "source": { "source": "github", "repo": "Gentleman-Programming/engram" }
    }
  }
}
```

### Paso 5 — Limpiar skills

Las skills de gentle-ai están en `~/.claude/skills/`. Puedes borrar las que no quieras:

```bash
# Skills SDD (si no usas Spec-Driven Development)
rm -rf ~/.claude/skills/sdd-{init,explore,propose,spec,design,tasks,apply,verify,archive,onboard}

# Skills de workflow de gentle-ai
rm -rf ~/.claude/skills/{branch-pr,issue-creation,judgment-day,skill-creator,skill-registry,go-testing}
```

> **Importante**: Antes de borrar, revisa si tienes skills propias. Las de gentle-ai son las listadas en el apartado "¿Qué instala gentle-ai?" de esta guía. Todo lo demás es tuyo.

### Paso 6 — Limpiar bloques en CLAUDE.md

Edita `~/.claude/CLAUDE.md` y elimina manualmente los bloques entre estos comentarios:

```
<!-- gentle-ai:engram-protocol --> ... <!-- /gentle-ai:engram-protocol -->
<!-- gentle-ai:sdd-orchestrator --> ... <!-- /gentle-ai:sdd-orchestrator -->
<!-- gentle-ai:sdd-model-assignments --> ... <!-- /gentle-ai:sdd-model-assignments -->
<!-- gentle-ai:persona --> ... <!-- /gentle-ai:persona -->
<!-- gentle-ai:strict-tdd-mode --> ... <!-- /gentle-ai:strict-tdd-mode -->
```

Si conservas Engram, puedes mantener el bloque `engram-protocol` — contiene las instrucciones de memoria que Claude necesita para usar Engram correctamente.

### Paso 7 — Revisar permisos en settings.json

gentle-ai configura `"defaultMode": "bypassPermissions"`. Decide si quieres mantenerlo:

| Modo | Comportamiento |
|------|---------------|
| `bypassPermissions` | Claude ejecuta todo sin preguntar. Conveniente pero menos seguro. |
| `acceptEdits` | Claude edita archivos sin preguntar, pero pide confirmación para comandos Bash. |
| `default` | Claude pide confirmación para cualquier acción sensible. Más seguro. |

Para cambiar el modo, edita `~/.claude/settings.json`:
```json
{
  "permissions": {
    "defaultMode": "default"
  }
}
```

**La deny list de operaciones destructivas es buena práctica conservarla siempre:**
```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf /)",
      "Bash(sudo rm -rf /)",
      "Bash(rm -rf ~)",
      "Bash(sudo rm -rf ~)",
      "Read(.env)",
      "Read(.env.*)",
      "Edit(.env)",
      "Edit(.env.*)"
    ]
  }
}
```

### Paso 8 — Limpiar el hook rtk (opcional)

Si no usas `rtk` (herramienta de reescritura de comandos de gentle-ai):

```bash
rm ~/.claude/hooks/rtk-rewrite.sh
rm ~/.claude/hooks/.rtk-hook.sha256
```

Y elimina la entrada `PreToolUse` correspondiente en `hooks` de `~/.claude/settings.json`.

### Paso 9 — Limpiar otros agentes (opcional)

```bash
# OpenCode — skills y system prompt instalados por gentle-ai
rm -rf ~/.config/opencode/skills
rm ~/.config/opencode/AGENTS.md

# VS Code Copilot — Guardian Angel
rm -rf ~/.config/gga
```

---

## Verificación post-desinstalación

Ejecuta estos comandos para confirmar que todo quedó limpio:

```bash
# Binario eliminado
which gentle-ai  # debe estar vacío

# Directorio de estado eliminado
ls ~/.gentle-ai 2>/dev/null || echo "OK — eliminado"

# Skills SDD eliminadas (si elegiste eliminarlas)
ls ~/.claude/skills/sdd-* 2>/dev/null || echo "OK — eliminadas"

# Hook rtk eliminado (si elegiste eliminarlo)
ls ~/.claude/hooks/rtk-rewrite.sh 2>/dev/null || echo "OK — eliminado"

# Bloques gentle-ai en CLAUDE.md (solo debe quedar engram-protocol si conservas Engram)
grep -n "gentle-ai:" ~/.claude/CLAUDE.md
```

---

## Skill de desinstalación para Claude Code

Si usas Claude Code, hay una skill disponible que guía el proceso de desinstalación de forma interactiva, paso a paso con confirmaciones:

```
~/.claude/skills/uninstall-gentle-ai/SKILL.md
```

Para usarla, simplemente dile a Claude: **"quiero desinstalar gentle-ai"** y seguirá el proceso contigo.

---

## Resumen rápido — desinstalación mínima

```bash
# 1. Desinstalar CLI
brew uninstall gentle-ai
rm -rf ~/.gentle-ai

# 2. Editar ~/.claude/settings.json manualmente:
#    - Dejar solo los plugins que quieres en enabledPlugins
#    - Conservar extraKnownMarketplaces.engram si mantienes Engram

# 3. Limpiar skills SDD si no las usas:
rm -rf ~/.claude/skills/sdd-{init,explore,propose,spec,design,tasks,apply,verify,archive,onboard}

# 4. Limpiar bloques gentle-ai en ~/.claude/CLAUDE.md (edición manual)
```

---

## ¿Qué NO toca gentle-ai?

- Los `CLAUDE.md` de tus proyectos (`.claude/CLAUDE.md` dentro de cada repo)
- Tu configuración de VS Code (extensiones, settings)
- Tu `.bashrc`, `.zshrc` u otras configs de shell
- Tu código, bases de datos, archivos de proyecto

---

## Referencias

- Repositorio gentle-ai: https://github.com/Gentleman-Programming/gentle-ai
- Plugin Engram: https://github.com/Gentleman-Programming/engram
- Plugin Superpowers: disponible en el marketplace `claude-plugins-official`
