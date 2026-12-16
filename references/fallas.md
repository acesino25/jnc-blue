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

## 8. Cifrado en tránsito y riesgo cuántico

**Señales:** clientes HTTP con `verify=False` o sin TLS hacia proveedores de identidad, almacenamiento o APIs internas;
firmas de tokens con RSA o ECDSA; un inventario que marca "post-cuántico" sin haber medido qué se negocia.

**Primero lo urgente.** Antes del riesgo cuántico, comprobar que el canal esté **verificado**: sin verificación, hoy
mismo cualquiera en la red se hace pasar por el servidor. Si una clave HMAC (por ejemplo, el `client_secret` que firma
id_token HS256) viajó por un canal sin verificar, rotarla.

**Qué rompe una computadora cuántica.** Shor rompe RSA, ECDSA y el intercambio ECDHE. El tráfico grabado hoy podría
descifrarse mañana (*harvest now, decrypt later*). HMAC y AES no se rompen (Grover solo reduce el margen): una firma HS256
con un secreto largo no es el problema.

**Medir, no suponer:**
- El grupo híbrido (X25519MLKEM768) solo se negocia si **los dos extremos** lo ofrecen. Basta que uno use una versión
  vieja para caer a x25519 clásico sin error: hay que mirar el grupo negociado.
- En Python, `ssl` usa el OpenSSL **del intérprete**, no el que trae `cryptography`. Revisar `ssl.OPENSSL_VERSION` en el
  Python que corre en producción (OpenSSL 3.5 o posterior para ML-KEM).
- Si la biblioteca no expone el grupo, leerlo del ServerHello (viaja sin cifrar) haciendo solo el handshake, sin mandar
  pedidos ni credenciales.
- Un antivirus o proxy con inspección TLS termina la conexión y abre otra con su certificado, incluso hacia 127.0.0.1.
  Lo que se mide es la conexión con el proxy: informar el emisor del certificado recibido. En los tests, hacer el
  handshake en memoria (por ejemplo, con `ssl.MemoryBIO`), sin sockets.

**Corrección:** verificación y TLS activados por defecto, con opción de bundle de CA interna, nunca desactivados en
silencio. Chequeos de despliegue que fallan si alguien los apaga (en Django, `checks.register(..., deploy=True)` con
errores, no avisos). Un comando que mida el grupo negociado contra los destinos configurados. Lo que depende de
infraestructura (versión de OpenSSL, servidores que acepten el híbrido, firmas post-cuánticas en el proveedor de
identidad) va a pendientes con su responsable.

**Tests:** con el entorno vacío, la verificación y HTTPS quedan activados; el cliente HTTP recibe `verify=True`; los
chequeos dan error si se desactivan; el sondeo distingue híbrido, clásico y TLS 1.2 según la versión de OpenSSL.

## 9. Integrar ramas: regresiones que no dan conflicto

Git solo avisa cuando dos ramas tocan las mismas líneas. Los choques de comportamiento pasan sin conflicto:

- **Un filtro que desaparece se ignora en silencio.** Muchos frameworks (django-filter, DRF) ignoran parámetros
  desconocidos: el cliente pide `?campo=x` y recibe **todo**. Comparar los filtros, campos y rutas públicas de la API
  antes y después del merge.
- **Parámetros sin validar.** Pasar texto de la query directo al ORM convierte un valor inválido en un 500. Validar con
  el mecanismo del framework (un FilterSet o serializer) y responder 400.
- **Permisos dispares.** Comparar las clases de permiso de todos los endpoints: si casi todos exigen sesión y uno nuevo
  permite lectura anónima, preguntar si es intencional. Revisar especialmente filtros que exponen estados ocultos
  (`?publicado=false`, `?activo=false`).
- **La rama vieja no conoce la base nueva.** Si la rama sale de antes de una actualización del framework, comprobar sus
  migraciones, ajustes y plantillas contra la versión nueva.

**Cómo integrar:** rama nueva desde `main` actualizado, merge sin commit, resolver conservando el trabajo de las dos
partes (comprobar que ninguna línea propia de `main` se perdió), correr la prueba de humo y los tests nuevos, y dejar
cada corrección de integración con su test negativo que falle sobre el código de la rama original.

## 10. Rastro

**Corrección:** registrar rechazos (estado, motivo, ruta recortada, método) y también las acciones sensibles exitosas.
Nunca cuerpos, tokens ni datos de tarjeta. Alertar por volumen de rechazos y por recorridos de ids.
