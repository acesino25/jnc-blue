# Preguntas recursivas

Las fallas graves suelen ser varias fallas leves que nadie miró juntas. Este método las junta: cada respuesta se
convierte en la pregunta siguiente, hasta que ya no aparece nada nuevo.

## La unidad: necesita → da

Anotar cada hecho, por menor que parezca, como una pieza que encaja con otras:

> **Hallazgo:** el login responde distinto si el email existe.
> **Necesita:** acceso a internet. **Da:** lista de emails registrados.

Una **capacidad** es algo que el atacante ahora sabe, tiene o puede hacer. "Da: nada" es una respuesta válida, pero hay
que haberlo pensado. Usar siempre el mismo nombre para la misma capacidad: si no, las piezas no encajan.

Anotar también lo que no es una falla: un comportamiento normal, una función legítima o un dato público pueden ser el
eslabón que falta.

## Las cinco preguntas

Hacerlas sobre **cada** hecho y sobre **cada capacidad nueva**:

1. **¿Qué da?** Si esto es cierto, ¿qué sabe, tiene o puede hacer ahora alguien que antes no?
2. **¿Qué supone?** ¿Qué da por cierto este código y quién lo garantiza? ¿Y si ese otro supone lo mismo de vuelta?
3. **¿Con qué se junta?** Entre lo ya anotado, ¿qué estaba frenado solo porque faltaba esto?
4. **¿Y si se repite?** ¿Qué pasa mil veces por minuto, dos veces a la vez, fuera de orden o a mitad de camino?
5. **¿Quién se entera?** ¿Queda rastro? ¿Alguien lo mira? ¿Cuánto tiempo hay hasta que lo noten?

## El ciclo

1. Empezar con lo que tiene cualquiera: acceso a internet. Repetir después desde otros puntos de partida: usuario
   registrado, integrador con credenciales, empleado, dependencia comprometida.
2. Aplicar todos los hallazgos cuyos requisitos ya se cumplen y sumar lo que dan.
3. Por cada capacidad nueva, volver a las cinco preguntas **y releer los hallazgos descartados por leves**.
4. Repetir. **Terminar cuando una vuelta completa no suma ninguna capacidad.**
5. Recorrerlo al revés: partir de cada daño catastrófico y preguntar "¿qué haría falta para esto?" hasta llegar a algo
   que ya existe o a una barrera comprobada. Las dos direcciones encuentran cosas distintas.

Definir los daños antes de empezar, con el usuario si no son evidentes: perder dinero, filtrar datos de todos, tomar
cuentas, ejecutar código, frenar el servicio, adulterar registros.

Si el sistema es grande, acotar por daño y no por cansancio, y dejar escrito qué no se recorrió.

## Combinaciones que conviene buscar

| Leve | + Leve | + Leve | = Grave |
|---|---|---|---|
| Ids correlativos | Respuesta distinta si existe | Sin límite de pedidos | Extracción de todos los registros |
| Mensaje que revela usuarios | Código de recuperación corto | Sin límite de intentos | Toma de cuentas |
| Ruta de debug con configuración | Permiso que solo pide "un token" | Solo se registran errores | Acceso ajeno sin rastro |
| Redirección abierta | Token en la URL | Encabezado `Referer` | Robo de sesión |
| Reintento automático | Borrado del registro al fallar | Error interno como 400 | Cobro duplicado |
| Dependencia sin fijar | Secretos en el build | Host compartido | Compromiso de producción |
| Subdominio olvidado | Cookie para todo el dominio | Sin control de origen | Acciones en nombre del usuario |
| TLS sin verificar por defecto | Posición en la red | Identidad tomada de los claims | Toma de cuenta de administrador |
| Autenticación que lee el cuerpo | Parser que acepta el códec del cliente | Sin sesión previa | Memoria agotada con pedidos chicos |
| Debug encendido por defecto | Clave secreta de ejemplo | Herramienta de debug que firma con esa clave | Consultas arbitrarias a la base |

Es un disparador, no una lista cerrada. La combinación propia del sistema casi nunca está en una tabla.

## Rigor

- **Una cadena vale lo que su eslabón más débil.** Si uno es deducido, la cadena es deducida. Verificar primero el
  eslabón que más cadenas sostiene.
- Probar el **encaje**, no solo las piezas: que lo que da uno sea exactamente lo que necesita el otro, en el mismo
  ambiente y con la misma identidad.
- Buscar lo que **rompe** la cadena. Una barrera que funciona se anota: explica por qué no es grave y qué pasaría si
  alguien la saca.
- La severidad propia de cada falla no se infla. "Leve, y participa de una cadena crítica" es la descripción correcta.
- Todo esto se razona sobre el código o se prueba en local con datos ficticios. No se ejecutan cadenas en sistemas
  desplegados.

## Qué corregir primero

La corrección que **corta más cadenas**, aunque la falla sea leve. Si ninguna corta sola un daño, hace falta más de una.
Después de corregir, repetir el ciclo: la cadena puede tener otro camino.
