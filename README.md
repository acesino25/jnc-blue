# jnc-blue

Skill de Claude Code para hacer análisis de seguridad defensivos (blue team) sobre proyectos propios: mapear la
confianza, preguntarse de forma recursiva cómo se combinan las fallas leves en un daño grave, priorizar CVE, corregir con
tests y entregar siempre un informe HTML de amenazas y soluciones.

## Instalar

```bash
git clone https://github.com/acesino25/jnc-blue.git ~/.claude/skills/jnc-blue
```

Para actualizarla: `git -C ~/.claude/skills/jnc-blue pull`.

Después, en Claude Code: `/jnc-blue revisá la seguridad de este proyecto`.

## Contenido

| Archivo | Para qué |
|---|---|
| `SKILL.md` | Recorrido de 9 pasos, límites y formato de entrega |
| `references/preguntas.md` | Preguntas recursivas para combinar fallas leves |
| `references/fallas.md` | Clases de fallas: señales, corrección y tests negativos |
| `references/dependencias.md` | Cómo clasificar y corregir CVE según dónde se ejecutan |
| `references/actualizacion.md` | Actualizar el framework y el stack: línea de base, entorno limpio, despliegue y PR |
| `references/informe.md` | Cómo completar el informe obligatorio |
| `assets/informe.html` | Plantilla del informe: calcula cadenas y prioridades |
| `references/simulador.md` | Cómo armar el simulador (opcional) |
| `assets/simulador.html` | Plantilla del simulador "antes / después" con datos ficticios |

Usar solo sobre sistemas propios o con autorización. No publicar hallazgos de sistemas reales.
