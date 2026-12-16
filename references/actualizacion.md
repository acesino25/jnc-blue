# Actualizar el framework y las dependencias

Para cuando el pedido es "actualizar", no solo "corregir este CVE". El objetivo es una versión soportada, compatible con la
arquitectura real, con regresiones separadas de los problemas previos y con un despliegue que se pueda repetir.

## 1. Antes de tocar nada: línea de base

- Leer README, AGENTS.md, CLAUDE.md y convenciones. Ver ramas, cambios sin commitear y archivos sin seguimiento.
- **No descartar trabajo ajeno.** Nada de `reset --hard`, `checkout --` ni `stash drop` para limpiar el árbol. Si hay
  cambios pendientes, protegerlos (rama o stash con nombre) y avisar. Actualizar `main` y crear una rama nueva desde ahí.
- Registrar el estado inicial, con la salida real de cada comando:
  - versión del lenguaje y del framework;
  - motor y versión de la base;
  - `pip freeze`, `pip check`, `manage.py check`, `makemigrations --check --dry-run` (o sus equivalentes);
  - suite de tests y `pip-audit` / `npm audit`;
  - cómo se despliega: Docker, Nginx, systemd, Circus, Celery, cron.
- Lo que ya falla se anota como **previo**. Sin esto, después no se puede distinguir una regresión de una falla vieja.
- Armar una prueba de humo que recorra lo que el sistema hace de verdad (admin, API, login, tokens, archivos, tareas) y
  correrla antes de cambiar nada.

## 2. Elegir versiones

- Una versión **LTS con soporte vigente**, verificada en la fuente oficial ese día, no de memoria.
- Mantener la misma serie del lenguaje al principio: un cambio de Python o Node va en otra etapa.
- Si el salto es grande, pasar por versiones intermedias y resolver las deprecaciones de cada una.
- Leer las notas de versión y los `Requires-Dist` / `peerDependencies` de cada paquete directo. Un parche de seguridad
  puede exigir subir el framework.
- No copiar versiones de otro proyecto ni subir todo "por las dudas". No sumar herramientas que el proyecto no usa
  (servidores ASGI, WhiteNoise, colas).
- Escribir la versión elegida y el motivo **antes** de aplicarla.

## 3. Incompatibilidades que no avisan

Buscar en el código propio **y** en las plantillas y paquetes de terceros:

- Ajustes eliminados o renombrados (en Django 5.1: `DEFAULT_FILE_STORAGE` / `STATICFILES_STORAGE` → `STORAGES`).
- Filtros y tags de plantillas eliminados (`length_is`). Si el paquete de terceros no tiene versión nueva, sobrescribir
  su plantilla en el proyecto con un comentario que explique por qué.
- Tipos de configuración: `ALLOWED_HOSTS` como lista; un booleano leído como texto.
- Apps que tienen migraciones pero no están registradas, y módulos que cambiaron de nombre.
- **Autenticación que depende de herramientas de debug.** Si una clase de autenticación (por ejemplo,
  `SessionAuthentication`) se agrega solo cuando la debug toolbar está activa, la API cambia de comportamiento entre
  ambientes. La autenticación no puede depender de que una herramienta de desarrollo esté instalada.
- **Claves de cifrado y formatos de datos.** Nunca generar claves nuevas ni reemplazar las actuales. Comprobar que los
  datos cifrados o firmados con la versión anterior se sigan leyendo con la nueva.
- No debilitar permisos, CSRF ni validaciones para que pasen los tests.

## 4. Requirements, constraints y lock

- Separar los requirements solo si el proyecto ya lo hace o lo necesita (`base`, `production`, `development`,
  `testing`). No crear archivos vacíos.
- Las transitivas vulnerables se fijan con comentario (qué CVE, cuándo sacarlo), en requirements o en un archivo de
  constraints que los requirements incluyan (`-c security-constraints.txt`).
- Tener presente lo que cada mecanismo **no** hace:
  - un archivo de constraints no instala nada;
  - un constraint no es un lockfile: acota, no fija todo el árbol;
  - instalar requirements sobre un entorno existente **no** saca lo viejo, y deja las transitivas como estaban si ya
    cumplen los rangos.
- Evitar dos paquetes que dan el mismo módulo (`psycopg2` y `psycopg2-binary`). Detectar los abandonados y proponer
  reemplazo.
- Documentar cómo actualizar un entorno existente: lo más seguro es recrearlo. Si no se puede, listar qué desinstalar.
- Auditar también `pip`, `setuptools`, `wheel` y las herramientas de instalación.

## 5. Validar en un entorno limpio

- Entorno virtual nuevo con la versión elegida; instalar los requirements del ambiente a validar.
- `pip check`, `manage.py check` (y `check --deploy` con la configuración de producción), `makemigrations --check
  --dry-run` y la suite completa. También los linters o chequeos de tipos que tenga el proyecto.
- Base descartable con **el mismo motor** y, si se puede, la misma versión que producción:
  - `migrate --noinput` y `migrate --check`;
  - mejor todavía: migrar una base con datos sintéticos creados por la versión anterior.
- La misma prueba de humo de la línea de base, comparada resultado por resultado (ver `dependencias.md`, paso 5).
- Funciones que suelen romperse: login y logout, sesiones del admin, usuarios anónimos y permisos, emisión de tokens,
  OAuth/OIDC, filtros de la API, tareas en segundo plano, PDF e imágenes, archivos estáticos (`collectstatic`), arranque
  real del servidor.
- **No declarar validado lo que no se ejecutó.** Lo que no se pudo probar va a la lista de pendientes, con el motivo.

## 6. Auditar el entorno final, no solo el manifiesto

Auditar por separado: lo declarado, lo resuelto, el entorno limpio, las herramientas de instalación, lo heredado del
entorno anterior y la imagen final si hay Docker.

- `pip check` encuentra **conflictos**, `pip-audit` encuentra **vulnerabilidades**. Un entorno sin conflictos no es un
  entorno seguro.
- Paquetes presentes que ningún requirement pide (`pipdeptree -r -p paquete`) delatan un entorno heredado o
  herramientas ajenas.
- Si llega un reporte de **otro entorno** (servidor, imagen, equipo de alguien), compararlo con el repositorio antes de
  analizarlo: versiones distintas de las transitivas, paquetes que nada requiere y la ausencia de los que sí se
  actualizaron indican un entorno viejo con requirements nuevos instalados encima. La respuesta es reconstruirlo y
  fijar un lock, no parchear paquete por paquete. Después, igual, clasificar cada aviso por alcanzabilidad.
- Lo que no se puede corregir se documenta: motivo, impacto y alternativas. No ocultar paquetes ni ignorar avisos para
  obtener un reporte limpio.

## 7. Despliegue documentado, no ejecutado

Escribir el procedimiento para el sistema real; no ejecutarlo sobre producción.

1. Backup de la base y comprobación de que se puede restaurar.
2. Preparar la versión nueva e instalar dependencias en un entorno nuevo.
3. Migraciones **una sola vez**, desde un paso del despliegue, no desde cada proceso que arranca. Lo mismo con
   `collectstatic`.
4. Reinicio ordenado de los procesos. Con Celery: no purgar colas, dejar terminar las tareas activas, conservar las
   programaciones y reiniciar workers y scheduler en orden.
5. No unificar HTTP y WebSockets si hoy están separados.
6. Comprobaciones posteriores y procedimiento de vuelta atrás.
7. Marcar lo que exige coordinar la versión vieja y la nueva: cambios de esquema incompatibles, formatos de datos,
   migraciones lentas sobre tablas grandes.

## 8. Entrega

- Revisar el diff completo: nada de secretos, entornos virtuales, temporales ni informes de seguridad.
- Commits separados: actualización de dependencias, adaptaciones necesarias y arreglos funcionales adicionales.
- Descripción del PR con estas secciones: **Resumen · Versiones** (tabla antes/después) **· Cambios técnicos ·
  Seguridad** (auditorías, corregido, pendiente) **· Validaciones** (comandos y resultados reales) **· Pruebas
  funcionales** (hechas y no hechas) **· Despliegue · Limitaciones**.
