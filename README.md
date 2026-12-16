# jnc-blue

Skill de Claude Code para hacer análisis de seguridad defensivos (blue team) sobre proyectos propios: mapear la
confianza, encadenar fallas, priorizar CVE, corregir con tests y explicar el riesgo con un simulador que no envía
tráfico.

## Instalar

```bash
git clone https://github.com/acesino25/jnc-blue.git ~/.claude/skills/jnc-blue
```

Después, en Claude Code: `/jnc-blue revisá la seguridad de este proyecto`.

## Contenido

| Archivo | Para qué |
|---|---|
| `SKILL.md` | Recorrido de 9 pasos, límites y formato de entrega |
| `references/fallas.md` | Clases de fallas: señales, corrección y tests negativos |
| `references/dependencias.md` | Cómo clasificar y corregir CVE según dónde se ejecutan |
| `references/simulador.md` | Cómo armar el simulador |
| `assets/simulador.html` | Plantilla "antes / después" con datos ficticios |

Usar solo sobre sistemas propios o con autorización. No publicar hallazgos de sistemas reales.
