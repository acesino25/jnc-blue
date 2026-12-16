# Simulador "antes / después"

Una página HTML autónoma para explicar la cadena sin tocar ningún sistema. Es un **modelo**: muestra pedidos y
respuestas inventadas, no hace conexiones.

1. Copiar `assets/simulador.html` a una carpeta del proyecto, por ejemplo `ejercicio-seguridad/`.
2. Completar `TITLE`, `INTRO` y `PANELS` al principio del script. El motor no se toca.
3. Ordenar los escenarios como avanza la cadena. Si un paso depende de otro, usar `needs` y `gives`.
4. Cada escenario lleva:
   - `request`: lo que se enviaría, con destino local o `.test`;
   - `before` y `after`: estado, cuerpo, explicación y lo que queda en el log (`log: null` muestra la brecha);
   - `circumstance`: qué tiene que darse para que ocurra.
5. Un panel por frente: aplicación, producción, build, equipo local.

Reglas:
- `after` describe la corrección **implementada**. Si todavía es una propuesta, decirlo en `why`. Al cambiar el código,
  actualizar el simulador: contrastar cada respuesta con los tests.
- Sin datos, dominios ni tokens reales.
- Excluir la carpeta de la imagen (`.dockerignore`) y no servirla desde la aplicación.
- Si el repositorio es público, no commitear el simulador completado.
