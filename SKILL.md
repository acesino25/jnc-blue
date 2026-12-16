---
name: jnc-blue
description: JNC Blue Team — análisis defensivo paso a paso de una aplicación propia. Mapea quién adjunta credenciales, encadena fallas (SSRF, proxy abierto, token expuesto, IDOR, escritura masiva), se hace preguntas recursivas para encontrar fallas leves que combinadas causan un daño catastrófico, clasifica CVE de dependencias según dónde se ejecutan y si el código llega a la ruta vulnerable, actualiza el framework y el stack con línea de base, entorno limpio y despliegue documentado, mide TLS y riesgo post-cuántico, integra ramas sin regresiones silenciosas, corrige con tests de regresión y entrega siempre un informe HTML de amenazas y soluciones. Usar cuando pidan revisar la seguridad de un proyecto, "qué pasaría si nos atacan", auditar rutas o proxies, priorizar vulnerabilidades o CVE, interpretar un pip-audit, actualizar Django u otro framework, integrar una rama, revisar TLS o migración post-cuántica, preparar un ejercicio red/blue team, o explicar un riesgo a un equipo. Security review, threat modeling, hardening, blue team.
trigger: /jnc-blue
---

# JNC Blue Team

El objetivo es **cerrar** fallas en un sistema que el usuario controla, y que el equipo entienda por qué. Cada hallazgo
termina en una corrección con su test, no en un exploit.

## Dos reglas que siempre se aplican

1. **Preguntar de forma recursiva.** Ante cada hecho, aunque parezca inofensivo: *¿qué da?, ¿qué supone?, ¿con qué se
   junta?, ¿y si se repite?, ¿quién se entera?* Cada respuesta abre la pregunta siguiente, hasta que una vuelta completa
   no suma nada. Nunca descartar algo "por leve" sin haberlo combinado con el resto. Leer `references/preguntas.md`
   **antes** de empezar. Se hace por cuenta propia: al usuario se le consulta solo lo que el código no puede responder.
2. **Entregar el informe HTML.** Ningún análisis está terminado sin él, aunque sea puntual o no haya fallas. Se genera
   con `references/informe.md` y `assets/informe.html`.

## Límites

- Trabajar sobre el código y un entorno local con backend falso. No mandar pedidos de ataque a testing, producción ni
  terceros. Si hace falta probar contra algo desplegado, pedir antes autorización explícita con alcance.
- En informes, simulador y tests: datos ficticios, dominios `.test` o `.example` y tokens inventados. Nunca secretos,
  datos personales ni tokens reales, aunque aparezcan en el código.
- Los hallazgos son información sensible. No publicarlos ni subirlos a un repo público. Antes de cualquier push,
  revisar la visibilidad del destino.
- Distinguir siempre **verificado** (leído en el código o reproducido en local) de **deducido**. No inflar severidades.
- Verificar con la **prueba mínima** que demuestra el punto (código de estado, memoria, si se emitió un token o cambió
  un registro), no con la cadena de explotación completa.

## Recorrido

Hacerlo en orden. Si el pedido es puntual ("revisá esta ruta"), acotar los pasos 1 a 8 a lo que corresponda. El 4 y el 9
no se saltean.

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
Seguir `references/fallas.md`: señales en el código, corrección y tests negativos de cada clase. Anotar cada hecho como
**necesita → da**, también los leves y los comportamientos normales que podrían servir de eslabón.

### 4. Encadenar con preguntas recursivas
Definir los daños catastróficos y correr el ciclo de `references/preguntas.md` en las dos direcciones: desde lo que tiene
cualquiera hacia adelante, y desde cada daño hacia atrás. Por ejemplo: *obtener token → alcanzar el backend → leer o
escribir lo ajeno*.

La prioridad sale de hasta dónde llega la cadena, no de cada eslabón. Los pasos 5 y 6 también aportan piezas: si suman
una capacidad, volver acá.

Preguntar en cada eslabón: **autenticado, ¿pero como quién y sobre qué?** "El token existe" no es autorización.

### 5. Detección
¿Qué vería quien monitorea? Es común registrar solo errores: entonces el ataque exitoso es justo el que no deja rastro.
Anotar la brecha como un hallazgo más.

### 6. Dependencias
Seguir `references/dependencias.md`; si el pedido es actualizar el framework o el stack completo, también
`references/actualizacion.md`. Se ordenan por **dónde se ejecutan** (producción, build, equipo local), por
**alcanzabilidad** (si el código ejecuta la función afectada) y por la circunstancia que las vuelve explotables, no solo
por el puntaje. Un paquete instalado no es un riesgo hasta que se demuestra que su ruta vulnerable corre; los
descartados se informan con su motivo.

### 7. Corregir
- **Empezar por lo que corta más cadenas**, aunque sea una falla leve. Después, repetir el paso 4 para ver si queda otro
  camino.
- **Cortar el acceso y además arreglar el origen.** Cerrar el front no protege una API que también usan otros.
- Eliminar antes que proteger: una ruta que nadie necesita se borra, tras buscar sus usos.
- Lista blanca, no lista negra. Ante configuración inválida, fallar cerrado.
- Repetir la validación crítica en la capa que ejecuta la acción, por si aparece otro llamador.
- Revisar qué rompe: confirmar que cada función legítima siga andando contra el backend **real** y no solo contra el
  falso. Un mock más permisivo que el backend esconde errores.
- Ramas separadas por repositorio. Commits que explican qué se cerró, sin publicar un exploit.
- No descartar trabajo ajeno para limpiar el árbol: nada de `reset --hard` ni `checkout --` sobre cambios que no son
  propios.
- Al integrar ramas, buscar las regresiones que Git no marca como conflicto (`fallas.md`, clase 9).
- Si una corrección depende de infraestructura (versión de OpenSSL, TLS en un servidor, rotar un secreto), el código
  la deja medible y verificable en el despliegue, y el resto va a pendientes con su responsable.

### 8. Probar
Por cada corrección, un test del uso legítimo y varios negativos (ver cada clase en `fallas.md`). Comprobar que el test
negativo **falla sin la corrección**. Correr la suite antes y después, para no atribuirse ni ocultar fallas previas.

- Los clientes de prueba de alto nivel normalizan la entrada. Para cuerpos, charsets o encabezados malformados, mandar
  bytes crudos al handler (WSGI/ASGI) o al servidor local: si no, el error lo da el cliente y se prueba el cliente, no la
  aplicación.
- Al actualizar dependencias, comparar con la misma prueba de humo la versión anterior y la nueva, en una copia del
  entorno (`dependencias.md`, paso 5).
- Si un antivirus o proxy intercepta TLS en el equipo, las pruebas con sockets miden al proxy: hacer el handshake en
  memoria.
- No declarar probado lo que no se ejecutó: queda en pendientes, con el motivo.

### 9. Informar
Generar el informe HTML (`references/informe.md`). Es obligatorio. El simulador (`references/simulador.md`) es un extra,
para cuando hay que mostrarle el ataque paso a paso a un equipo.

## Entrega

1. **El informe HTML**, con su ruta completa. Contiene cadenas, amenazas, soluciones, orden de corrección y alcance.
2. **En el chat**, breve: hasta qué daño llega hoy la cadena más grave, qué corrección la corta y qué quedó cerrado.
3. **Pendientes**, a la vista: lo no corregido, lo no probado, y lo corregido en una rama que todavía no se desplegó. Una
   corrección sin desplegar no protege.

Antes de cerrar, comprobar:
- [ ] La última vuelta de preguntas no sumó ninguna capacidad, o está escrito qué faltó recorrer.
- [ ] Cada falla tiene solución, certeza y estado.
- [ ] El informe abre sin avisos y no contiene secretos ni datos personales. Buscar en el archivo cada secreto hallado
      durante el análisis (por su valor y por su comienzo): es fácil copiarlo al describir dónde está.
- [ ] La carpeta del informe está fuera de Git y de la imagen.
- [ ] Cada validación informada se ejecutó de verdad; lo no probado figura en pendientes.
- [ ] Después de cada corrección se repasaron los CVE descartados que dependían de lo cambiado.
