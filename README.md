# skills-catalog

Catálogo abierto de skills para [Claude Code](https://claude.com/claude-code): skills genéricas (diseño web de nivel
agencia, vídeo con HyperFrames, 3D con Blender, frontend moderno, diagramas de arquitectura) y un servidor MCP local,
`skills`, que las busca (`skill_search`) y las carga enteras bajo demanda (`skill_load`).

> **Generado, de solo lectura.** Este repo lo genera un proceso a partir de un catálogo privado; no se edita a mano y
> no acepta PRs. Cada versión es un tag.

## Explorar

La web del repo (GitHub Pages, carpeta `docs/`) lista todas las skills de este tag: búsqueda por texto, filtros por
tema, rol, estado, origen y fuente, recuentos por categoría, la ficha de cada una con su comando de instalación y las
novedades frente al tag anterior. Los mismos datos, en `docs/catalog.json`. Sin datos de uso ni telemetría: el plugin
local no envía nada a ningún sitio.

## Instalar

Necesitas [`uv`](https://docs.astral.sh/uv/) (el servidor MCP corre con `uv run`, con sus dependencias fijadas).

```bash
claude plugin marketplace add pocharlies-org/skills-catalog
claude plugin install catalogo@skills-catalog
```

En la siguiente sesión, el MCP `skills` aparece en `/mcp`. Pide algo («rediseña la portada para que parezca premium»)
y la sesión busca la skill con `skill_search` y la carga con `skill_load` antes de actuar.

Para fijar una versión: `claude plugin marketplace add pocharlies-org/skills-catalog@<tag>`.

## Añadir tus propias skills

El MCP lee varias carpetas: las de este plugin y las tuyas. Apunta la variable `SKILLS_CATALOGO_EXTRA` a una carpeta
(o varias, separadas por `:`) con la forma `skills/<nombre>/SKILL.md`, antes de arrancar Claude Code:

```bash
export SKILLS_CATALOGO_EXTRA=$HOME/mis-skills
```

Si una skill tuya se llama igual que una de aquí, gana la tuya. Formato de una skill: frontmatter YAML con `name`,
`description` (una línea), `estado` (`candidata` | `verificada`), `origen` (`claude` | `hermes` | `externa`) y `version`, y
el procedimiento en el cuerpo.

## Cómo funciona

- **Copias y fichas.** Algunas skills viven aquí enteras (copias). Otras son fichas: frontmatter con `fuente` y cuerpo
  vacío; `skill_load` trae el SKILL.md de su repo de origen, en la rama de `plugins/catalogo/skills/_fuentes.yaml`.
  Las fichas necesitan salida a `api.github.com` (anónima: 60 peticiones/hora; con `GITHUB_TOKEN_FILE` apuntando a un
  fichero con un token, más).
- **Búsqueda.** Por texto (BM25). Con `LITELLM_URL` y `LITELLM_KEY` (un proxy compatible con OpenAI que sirva
  `bge-m3`) añade similitud semántica.
- **Estado.** `skill_load` avisa `aviso: candidata` en las que aún no están verificadas por la evaluación del catálogo.
- `skill_propose` y `skill_buscar` abren PRs contra un repo de catálogo: necesitan `CATALOGO_REPO` y
  `SKILLS_WRITE_TOKEN_FILE`; sin ellos responden `error propuesta_no_disponible`.

## Licencia

Apache-2.0 (`LICENSE`). Las skills de terceros conservan su licencia y su aviso: `NOTICE`.
