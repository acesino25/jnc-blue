# Informe HTML (obligatorio)

Todo análisis termina con este archivo, también si es puntual o si no se encontraron fallas: en ese caso documenta qué
se revisó y qué barreras funcionan. El resumen en el chat lo acompaña, no lo reemplaza.

## Cómo generarlo

1. Copiar `assets/informe.html` a `informe-seguridad/informe-AAAA-MM-DD.html` en el proyecto, salvo que el usuario pida
   otro lugar.
2. Completar solo el bloque `COMPLETAR`. El motor calcula las cadenas, las prioridades y los avisos.
3. Abrirlo o ejecutarlo para confirmar que no haya errores ni avisos de "dato sin origen".
4. Dar al usuario la ruta completa del archivo.

## Datos

- `REPORT`: proyecto, fecha, resumen, alcance, `notCovered` (lo que no se revisó) y `barriers` (lo que funciona).
- `START`: capacidades de partida.
- `DAMAGES`: daños catastróficos. Su `id` es la capacidad que los produce.
- `FINDINGS`: uno por falla, con amenaza **y** solución. Ninguna falla va sin solución propuesta.
  - `needs` y `gives`: las capacidades de `preguntas.md`, escritas igual en todos lados. Todas las de `needs` son
    necesarias. Si hay caminos alternativos, hacer un hallazgo por camino.
  - `severity`: la propia, sin contar las cadenas: `leve`, `media`, `alta` o `critica`.
  - `certainty`: `verificado` o `deducido`.
  - `status`: `abierto`, `en rama` o `desplegado`. **Solo `desplegado` corta una cadena.** No marcarlo sin haberlo
    confirmado: un merge no es un despliegue.

El informe muestra un camino por daño, aunque haya más. "Alcanza con corregir una de estas" sí tiene en cuenta
todos los caminos.

## Cuidados

- Es información sensible. Agregar `informe-seguridad/` a `.gitignore` y a `.dockerignore`, avisándole al usuario. No
  commitearlo, publicarlo ni subirlo a un servicio externo sin que lo pida sabiendo qué contiene.
- Sin secretos, tokens ni datos personales, ni siquiera recortados: indicar dónde están, no cuánto valen.
- Lenguaje llano en `threat` e `impact`: lo lee gente que no programa. Lo técnico va en `evidence` y `fix`.
- Al cerrar una corrección, actualizar el `status` y la fecha en el mismo informe.
