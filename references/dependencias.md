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

## 2. Escribir la circunstancia

Para cada CVE: **¿qué tiene que darse acá para que ocurra?** Por ejemplo, "solo si la optimización de imágenes está
activa y es alcanzable", "solo en Windows" o "requiere CSS de terceros en el build". Verificarlo en el código. Si no
aplica, decirlo y bajar la prioridad, sin esconderlo.

El sistema operativo importa: un CVE de Windows no afecta al contenedor Linux, pero sí a quien programa en Windows.

## 3. Amplificadores del entorno

- Testing y producción en el mismo host: un build colgado o sin memoria en testing puede tumbar producción. Poner
  límites de CPU y memoria, o separar hosts.
- Secretos montados durante el build.
- Servidor de desarrollo expuesto a la red.
- Variables de entorno copiadas entre ambientes: un error de configuración puede dejar abierto un control.

## 4. Corregir

- Subir a la primera versión corregida. Los saltos de versión mayor van aparte, salvo que el paquete ni se use.
- Transitivas: `overrides` (npm, pnpm) o `resolutions` (yarn), con un comentario que diga cuándo sacarlos.
- Revisar cambios de **formato o comportamiento**, no solo que compile. Un salto mayor de una librería de
  serialización puede cambiar la forma de los errores y romper a los clientes en silencio.
- Volver a auditar, construir y correr los tests. Lockfile fijo y revisado en cada PR.
- Si el paquete no se usa, sacarlo.
