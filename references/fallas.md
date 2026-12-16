# Fallas por clase

Cada clase trae señales para buscar, la corrección y los tests negativos. Las señales dan candidatos: leer el código
antes de afirmar nada.

## 1. Proxy que adjunta credenciales (SSRF, confused deputy)

**Señales:** una ruta del servidor recibe `url`, `path`, `method` o `headers` del cliente y hace `fetch` agregando un token.

**Por qué falla el filtro ingenuo.** Con `BASE = https://api.example.test`:

| Entrada | `BASE + entrada` | `new URL(entrada, BASE)` |
|---|---|---|
| `.evil.test/x` | host **api.example.test.evil.test** | host correcto |
| `@evil.test/x` | host **evil.test** | host correcto |
| `//evil.test/x` | host correcto | host **evil.test** |
| `/\evil.test/x` | host correcto | host **evil.test** |
| `https://evil.test` | host **api.example.testhttps** | host **evil.test** |

Ninguna de las dos formas es segura por sí sola. `new URL(path, base)` **sí** puede cambiar el host.

**Corrección**, en este orden:
1. Validar la base configurada (http/https, sin usuario ni query). Si es inválida, responder 500 y no seguir.
2. Aceptar solo rutas relativas con caracteres seguros (`^/[A-Za-z0-9_\-/]*$`): deja afuera `%`, `.`, `\`, `//`, control.
3. Lista blanca de **ruta + método**, con patrones anclados (`^…$`).
4. Query por ruta: parámetros conocidos, formato de cada valor, sin repetidos. Buscar las claves con `hasOwnProperty`,
   para que `__proto__` o `constructor` no pasen.
5. Armar el destino desde el `origin` de la base y volver a comparar el `origin` final.
6. Encabezados por lista blanca de nombre **y** valor. Las credenciales las pone solo el servidor.
7. `redirect: "manual"`, para que el token no siga una redirección a otro host.
8. Límite de tamaño del cuerpo, timeout y `Content-Type` exigido.
9. Rechazar `Sec-Fetch-Site` distinto de `same-origin`. Un subdominio hermano viaja con la cookie aunque sea `SameSite=Lax`.

Ejemplo del núcleo:

```js
const SAFE_PATH = /^\/[A-Za-z0-9_\-/]*$/
const ROUTES = [{ method: "GET", pattern: /^\/api\/orders\/[A-Za-z0-9_-]{1,64}\/$/ }]

function resolveTarget(path, method, baseUrl) {
  const base = new URL(baseUrl)
  if (typeof path !== "string" || !SAFE_PATH.test(path) || path.startsWith("//")) return null
  if (!ROUTES.some((r) => r.method === method && r.pattern.test(path))) return null
  const target = new URL(base.origin)
  target.pathname = base.pathname.replace(/\/+$/, "") + path
  return target.origin === base.origin ? target.toString() : null
}
```

**Tests negativos:** IP interna, `169.254.169.254`, todas las filas de la tabla, `../`, `%2e%2e`, `%2F`, carácter nulo,
espacio, `#`, `javascript:`, ruta válida con otro método, parámetro desconocido o repetido, `Authorization`, `Host` y
`X-Forwarded-For` enviados por el cliente, base vacía o con credenciales.

## 2. Secreto o configuración expuestos

**Señales:** rutas que devuelven un token de aplicación, `debug/env`, variables públicas del bundle con valores internos,
tokens en logs, mensajes de excepción reenviados al cliente.

**Corrección:** borrar la ruta y sus usos; el secreto se usa solo en el servidor. Si estuvo expuesto, **rotarlo**: borrar
la ruta no invalida lo que ya se llevaron. Respuestas con mensajes genéricos y el detalle en el log, sin cuerpos.

**Tests:** la ruta ya no responde el secreto (ojo con los catch-all, que pueden contestar otra cosa en su lugar) y
ninguna respuesta lo contiene.

## 3. Autenticado pero no autorizado (IDOR, cruce entre aplicaciones)

**Señales:** permisos que solo comprueban que hay token (`request.auth is not None`); `objects.all()` u
`objects.get(id=…)` con un id del cliente; comparación de dueño comentada o en un TODO; ids correlativos.

**Corrección:** filtrar por dueño en la consulta (`get(id=…, user=usuario)` o por la aplicación del token), no después.
Emitir tokens separados por aplicación no sirve si nadie comprueba **cuál** es. Ajeno, inexistente y borrado responden
igual, para no revelar qué ids existen. Sumar scopes y límite de pedidos.

**Tests:** con dos usuarios y dos aplicaciones, A no lee, modifica, borra ni usa lo de B; sin sesión tampoco; el rechazo
ocurre **antes** de crear registros o llamar al proveedor.

## 4. Métodos de más y escritura masiva

**Señales:** viewsets o controladores CRUD completos (`ModelViewSet`) cuando se usan dos métodos; serializers que dejan
escribir estados, montos o dueños; `list` sin restricción.

**Corrección:** habilitar solo los métodos usados (`http_method_names` o mixins puntuales) y marcar como solo lectura lo
que decide el servidor. El estado "pagado" nunca viene del cliente.

**Tests:** `PUT`, `PATCH`, `DELETE` y el listado responden 405 o 403, y el dato no cambió en la base.

## 5. Identidad delegada (OAuth / OIDC)

**Señales:** aceptar un token porque `userinfo` contesta 200; guards del tipo `if (!session)` que dejan pasar un objeto
con error; renovaciones de token en paralelo.

**Corrección:**
- Verificar audiencia (`aud`/`azp`) y emisor: un token emitido para otro sistema no vale acá.
- Comprobar que exista el usuario, no solo que el objeto no sea nulo.
- Si el refresh token es de un solo uso, renovar una sola vez por cadena y compartir el resultado.
- Con renovación automática, el vencimiento del token **no** cierra la sesión. Hace falta un límite de inactividad
  aplicado en el servidor.

## 6. Operaciones que no se pueden repetir

**Señales:** reintentos automáticos de un `POST` que cobra o crea algo; un `catch` que borra el registro local después
de llamar al proveedor; errores internos devueltos como 400.

**Corrección:** no reintentar sin clave de idempotencia. Ante timeout o 5xx, consultar el resultado antes de repetir.
Conservar el registro del intento, aunque falle lo posterior al cobro.

**Tests:** el proveedor aprueba y falla el guardado: el registro queda y un segundo intento no vuelve a cobrar.

## 7. Valores por defecto que fallan abiertos

**Señales:** `env("DEBUG", default=True)`; verificación TLS apagada por defecto (`VERIFY_SSL=False`, `verify=False`);
clave secreta con valor de ejemplo; credenciales escritas como `default=` en el código; hosts o CORS en `*`; un archivo de
configuración de producción que no está en el repositorio y del que depende el arranque.

**Por qué importa:** alcanza con que falte una variable en un ambiente para que el sistema arranque inseguro y sin
avisar. Combinado con la identidad delegada (clase 5), un TLS sin verificar le permite a quien está en la red responder
como el proveedor de identidad.

**Corrección:** lo sensible no tiene valor por defecto: si falta, la aplicación no arranca. Para el resto, valores
seguros por defecto (debug apagado, TLS verificado). Las credenciales salen del código y, si estuvieron en el historial,
se **rotan**. Correr el chequeo de despliegue del framework (`manage.py check --deploy` o equivalente).

**Tests:** arrancar sin la variable falla; con el entorno vacío no se activan debug ni herramientas de desarrollo; el
cliente HTTP rechaza un certificado inválido.

## 8. Rastro

**Corrección:** registrar rechazos (estado, motivo, ruta recortada, método) y también las acciones sensibles exitosas.
Nunca cuerpos, tokens ni datos de tarjeta. Alertar por volumen de rechazos y por recorridos de ids.
