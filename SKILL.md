---
name: jnc-blue
description: JNC Blue Team — análisis defensivo paso a paso de una aplicación propia. Mapea quién adjunta credenciales, encadena fallas (SSRF, proxy abierto, token expuesto, IDOR, escritura masiva), clasifica CVE de dependencias según dónde se ejecutan, corrige con tests de regresión y genera un simulador HTML "antes / después" sin tráfico real. Usar cuando pidan revisar la seguridad de un proyecto, "qué pasaría si nos atacan", auditar rutas o proxies, priorizar vulnerabilidades o CVE, preparar un ejercicio red/blue team, o explicar un riesgo a un equipo. Security review, threat modeling, hardening, blue team.
trigger: /jnc-blue
---

# JNC Blue Team

El objetivo es **cerrar** fallas en un sistema que el usuario controla, y que el equipo entienda por qué. Cada hallazgo
termina en una corrección con su test, no en un exploit.

## Límites

- Trabajar sobre el código y un entorno local con backend falso. No mandar pedidos de ataque a testing, producción ni
  terceros. Si hace falta probar contra algo desplegado, pedir antes autorización explícita con alcance.
- En informes, simulador y tests: datos ficticios, dominios `.test` o `.example` y tokens inventados. Nunca secretos,
  datos personales ni tokens reales, aunque aparezcan en el código.
- Los hallazgos son información sensible. No publicarlos ni subirlos a un repo público. Antes de cualquier push,
  revisar la visibilidad del destino.
- Distinguir siempre **verificado** (leído en el código o reproducido en local) de **deducido**. No inflar severidades.

## Recorrido

Hacerlo en orden. Si el pedido es puntual ("revisá esta ruta"), usar solo los pasos que correspondan.

### 1. Mapa de confianza
Dibujar quién habla con quién y **en qué punto se agregan las credenciales**. Para cada salto: qué token viaja, quién lo
puso y qué comprueba el que lo recibe. El componente que adjunta un secreto a un pedido armado por el cliente es el
primer sospechoso.

Incluir todo lo que alcanza el servidor: base, proveedores, servicios internos, metadata de la nube. Si hay varios
repositorios (front y back), leer los dos: la falla suele estar en lo que uno supone del otro.

### 2. Inventario de entradas
Listar todas las rutas, incluidas las de debug y las que "solo usa el front". De cada una: ¿pide sesión?, ¿qué parte del
destino, método, encabezados o id controla el cliente?, ¿qué devuelve?

### 3. Buscar fallas por clase
Seguir `references/fallas.md`: señales en el código, corrección y tests negativos de cada clase.

### 4. Encadenar
Una falla sola puede parecer menor. Armar la cadena: *obtener token → alcanzar el backend → leer o escribir lo ajeno*.
La severidad sale de hasta dónde llega la cadena, no del primer eslabón.

Preguntar en cada eslabón: **autenticado, ¿pero como quién y sobre qué?** "El token existe" no es autorización.

### 5. Detección
¿Qué vería quien monitorea? Es común registrar solo errores: entonces el ataque exitoso es justo el que no deja rastro.
Anotar la brecha como un hallazgo más.

### 6. Dependencias
Seguir `references/dependencias.md`. Se ordenan por **dónde se ejecutan** (producción, build, equipo local) y por la
circunstancia que las vuelve explotables, no solo por el puntaje.

### 7. Corregir
- **Cortar el acceso y además arreglar el origen.** Cerrar el front no protege una API que también usan otros.
- Eliminar antes que proteger: una ruta que nadie necesita se borra, tras buscar sus usos.
- Lista blanca, no lista negra. Ante configuración inválida, fallar cerrado.
- Repetir la validación crítica en la capa que ejecuta la acción, por si aparece otro llamador.
- Revisar qué rompe: confirmar que cada función legítima siga andando contra el backend **real** y no solo contra el
  falso. Un mock más permisivo que el backend esconde errores.
- Ramas separadas por repositorio. Commits que explican qué se cerró, sin publicar un exploit.

### 8. Probar
Por cada corrección, un test del uso legítimo y varios negativos (ver cada clase en `fallas.md`). Comprobar que el test
negativo **falla sin la corrección**. Correr la suite antes y después, para no atribuirse ni ocultar fallas previas.

### 9. Explicar
Si hay que mostrarlo a un equipo, generar el simulador con `references/simulador.md`.

## Entrega

1. **Resumen** en dos o tres frases: hasta dónde llegaba la cadena y qué quedó cerrado.
2. **Hallazgos** por prioridad:

   | Campo | Contenido |
   |---|---|
   | Falla | Qué permite, en lenguaje llano, con `archivo:línea` |
   | Circunstancia | Qué tiene que darse para que ocurra |
   | Certeza | Verificado o deducido |
   | Corrección | Cambio, impacto y qué función podría afectar |
   | Estado | Corregido y probado / corregido sin desplegar / pendiente |

3. **Pendientes**, a la vista: lo no corregido, lo no probado, y lo corregido en una rama que todavía no se mergeó. Una
   corrección sin desplegar no protege.
