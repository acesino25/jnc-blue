# Dependencias y CVE

Los identificadores y versiones cambian: consultarlos en el momento (`npm audit`, `pnpm audit`, `pip-audit`, OSV, avisos
del proyecto). No citarlos de memoria ni copiarlos de un informe anterior. Contrastar la versión **instalada** en el
lockfile, no el rango del manifiesto.

## 1. Clasificar por dónde se ejecuta

| Prioridad | Dónde | Ejemplos | Qué está en juego |
|---|---|---|---|
| 1 | Producción | framework, sesión, imágenes, validación | usuarios y datos |
| 2 | Build | CSS, source maps, generadores de ids | secretos del build, artefacto, host |
| 3 | Equipo local y CI | tests, globs, ejecución de procesos | equipo de quien programa, cadena de entrega |

El manifiesto no alcanza: una `devDependency` puede correr en el build que publica la imagen. Buscar la cadena con
`pnpm why`, `npm ls` o `pipdeptree`.

## 2. Alcanzabilidad: ¿se ejecuta el código vulnerable?

Que un paquete esté instalado no lo vuelve explotable. Para cada CVE, ubicar la función, clase o backend afectado y
comprobar si el proyecto lo ejecuta:

- **Quién llama de verdad.** Una librería de identidad puede verificar firmas con otra librería distinta de la del CVE.
  Seguir los imports desde el código propio hasta la función afectada, y buscar su nombre exacto (`PyJWKClient`,
  `extract_zipped_paths`…) en el proyecto **y** en las dependencias que se usan.
- **Opciones apagadas por defecto.** Si la ruta vulnerable depende de un ajuste (un modo OIDC, un renderer de debug, un
  backend), leer el valor por defecto de la librería y el que tiene el proyecto en cada ambiente.
- **Backends o plugins no configurados.** Muchos CVE afectan a un proveedor concreto (un backend social, una curva, un
  formato). Si no figura en la configuración, no aplica.
- **Importar no es ejecutar**, salvo que el import tenga efectos (registrar rutas, parchear funciones, leer
  configuración). En ese caso, el import ya cuenta.
- **El orden del pipeline.** Lo que corre antes de la autorización es alcanzable sin sesión. Una clase de autenticación
  que lee el cuerpo (`request.POST`) dispara el parser en todos los pedidos, también en rutas que después rechazan por
  permisos.

Estados: **alcanzable** (el código lo ejecuta), **condicional** (tras activar una opción hoy apagada: escribir cuál),
**no alcanzable** (no se usa: explicar por qué) y **fuera de runtime** (build, desarrollo, tests).

Un "condicional" deducido leyendo puede estar mal. Si sostiene una prioridad, confirmarlo en local con la prueba mínima:
código de estado, memoria consumida, si se emitió el token. No hace falta una explotación completa.

**Una corrección cambia la alcanzabilidad de otras.** Activar la verificación TLS vuelve alcanzable un CVE del bundle
de autoridades (una CA comprometida pasa a ser aceptada); habilitar un módulo trae sus CVE al runtime. Después de cada
corrección, repasar los descartados que dependían de lo que se acaba de cambiar.

Los descartados van al informe con su motivo, no se borran: cambian si mañana alguien activa la opción. Las alertas
automáticas (Dependabot, `npm audit`) cuentan todo lo instalado; explicarle la diferencia al equipo en lugar de forzar
que los números coincidan.

**Reportes de otro entorno.** Antes de analizar un `pip-audit` pegado por el usuario, comparar sus versiones con las del
repositorio: si difieren las transitivas, aparecen paquetes que nada requiere o faltan los que ya se actualizaron, es un
entorno viejo con requirements nuevos encima. Decirlo, preguntar de qué entorno es y recomendar reconstruirlo con un lock
(ver `actualizacion.md`, paso 6). Después, igual, clasificar cada aviso por alcanzabilidad.

## 3. Escribir la circunstancia

Para cada CVE: **¿qué tiene que darse acá para que ocurra?** Por ejemplo, "solo si la optimización de imágenes está
activa y es alcanzable", "solo en Windows" o "requiere CSS de terceros en el build". Verificarlo en el código. Si no
aplica, decirlo y bajar la prioridad, sin esconderlo.

El sistema operativo importa: un CVE de Windows no afecta al contenedor Linux, pero sí a quien programa en Windows.

## 4. Amplificadores del entorno

- Testing y producción en el mismo host: un build colgado o sin memoria en testing puede tumbar producción. Poner
  límites de CPU y memoria, o separar hosts.
- Secretos montados durante el build.
- Servidor de desarrollo expuesto a la red.
- Variables de entorno copiadas entre ambientes: un error de configuración puede dejar abierto un control.

## 5. Corregir

- Subir a la primera versión corregida. Los saltos de versión mayor van aparte, salvo que el paquete ni se use o que
  la corrección lo exija. En ese caso, avisarle al usuario antes y probar como se indica abajo.
- Antes de instalar, leer los requisitos declarados de la versión corregida (`Requires-Dist`, `peerDependencies`,
  versión mínima de Python/Node y del framework). La corrección de una librería puede exigir subir el framework.
- Buscar lo que la versión nueva elimina (ajustes, filtros de plantillas, APIs deprecadas), también en las plantillas y
  el código de terceros. Si el paquete de terceros no tiene versión nueva, sobrescribir la plantilla en el proyecto con
  un comentario que diga por qué.
- Transitivas: `overrides` (npm, pnpm) o `resolutions` (yarn), con un comentario que diga cuándo sacarlos. En Python,
  fijarlas en `requirements` o en un archivo de constraints, con un comentario que diga qué CVE las fija.
- **Probar en una copia del entorno, no en el del usuario.** Clonar el entorno virtual, instalar ahí y correr **la
  misma** prueba de humo contra la versión anterior y la nueva. Comparar resultado por resultado: lo que difiere es
  regresión o corrección; lo que falla en ambas es previo y se informa aparte. Recién después, instalar en el entorno
  real y repetir la prueba.
- Un error nuevo puede ser la corrección funcionando: por ejemplo, un pedido malicioso que ahora se rechaza como
  `server_error`. Leer el log antes de llamarlo regresión, y confirmar que los flujos legítimos siguen iguales.
- Si el gestor de paquetes no valida TLS (proxy o antivirus con CA propia), no desactivar la verificación: descargar
  con una herramienta que use el almacén de certificados del sistema e instalar desde el archivo local.
- Revisar cambios de **formato o comportamiento**, no solo que compile. Un salto mayor de una librería de
  serialización puede cambiar la forma de los errores y romper a los clientes en silencio.
- Volver a auditar, construir y correr los tests. Lockfile fijo y revisado en cada PR.
- Si el pedido es una actualización completa del framework, seguir `actualizacion.md`: línea de base, versión LTS,
  entorno limpio, auditoría del entorno final y despliegue documentado.
- Si el paquete no se usa, sacarlo.
