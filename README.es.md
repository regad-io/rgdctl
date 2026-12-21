<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/regadio-mark-white.svg">
    <img src="assets/regadio-mark.svg" alt="regadio" width="96">
  </picture>
</p>

<h1 align="center">rgdctl</h1>

<p align="center">
  La línea de comandos de <a href="https://regad.io">regadio</a>.<br>
  Enrola nodos y administra tu flota desde la terminal y tus pipelines.
</p>

<p align="center">
  <a href="https://regad.io">regad.io</a> · <a href="README.md">English</a>
</p>

---

## Qué es regadio

**regadio** replica objetos entre storages compatibles con S3 **por eventos**: cuando algo llega a una carpeta vigilada o
se dispara un webhook, lo copia a los destinos que configuraste. AWS S3, Google Cloud Storage (HMAC), Backblaze B2, Hetzner,
MinIO, Cloudflare R2, Wasabi, RunPod… Sin montar una instancia intermedia solo para sincronizar buckets.

Está pensado para equipos con GPUs en varias nubes que mueven muchos terabytes (datasets, checkpoints, artefactos) entre
proveedores, incluidos los neoclouds con una API S3 incompleta.

- **Un solo binario estático** en cada nodo, guiado por un YAML pequeño. Sigue funcionando por sí solo.
- **Copias en streaming**, sin disco de por medio, con verificación de tamaño, reintentos con backoff y cola persistente.
- **Tus datos nunca pasan por regad.io.** Los objetos van del nodo al storage; el plano de control solo maneja configuración,
  estado y métricas.

**acequia** es el plano de control: un solo lugar para ver y administrar todos los nodos, donde sea que corran, con
configuración transaccional (el nodo la aplica o la rechaza y conserva la última buena), historial, salud de los storages y el
estado de cada objeto (sincronizado, ausente, duplicado).

## Qué es rgdctl

`rgdctl` habla con el API de acequia, el mismo que usa el panel web. Está hecho para scripts e infraestructura como código:

- `--json` en todos los comandos, códigos de salida estables y ningún archivo necesario en un pipeline (basta con dos variables
  de entorno).
- Enrola nodos: crea llaves de enrolamiento (de un solo uso, efímeras, con vencimiento) e imprime solo el secreto para
  alimentar tu aprovisionamiento.
- Mira tu flota: lista e inspecciona nodos, revoca uno, relanza el barrido de una ruta o pausa y reanuda.
- Un scope de token propio (`enroll`) para pipelines que solo enrolan nodos: crea llaves de un uso y corta vida, y lee; nada más.

Es un único binario estático, sin dependencias e independiente del nodo regadio.

## Instalación

```sh
curl -fsSL https://github.com/regad-io/rgdctl/releases/latest/download/install.sh | sh
```

Detecta tu sistema y arquitectura (Linux y macOS, amd64 y arm64), descarga el release, verifica su SHA-256 y la firma ed25519 de
`checksums.txt`, e instala `rgdctl` en `~/.local/bin` (o `/usr/local/bin` como root). No instala nada que no coincida. En
Windows, descarga el `.zip` de la página de [releases](../../releases).

Variables: `RGDCTL_VERSION` (por ejemplo `0.1.0`) y `RGDCTL_INSTALL_DIR`.

## Inicio rápido

```sh
# Interactivo: guarda un perfil (el token se lee de stdin, nunca de un argumento)
echo "$TOKEN" | rgdctl login --server https://acequia.example.com --token-stdin --name prod
rgdctl whoami

# Pipelines: sin archivo, solo el entorno
export ACEQUIA_SERVER=https://acequia.example.com
export ACEQUIA_TOKEN=rgd_a_...

# Una llave de enrolamiento efímera y de un solo uso, impresa sola para capturarla
KEY=$(rgdctl keys create --ephemeral --max-uses 1 --expires 1h --tag gpu -o secret)

rgdctl nodes list --json
rgdctl nodes command gpu-1 rescan --route <id-de-ruta>
```

## Uso

```
rgdctl [--profile NOMBRE] [--json] <comando> [opciones]
```

Las opciones pueden ir antes o después de los argumentos (`rgdctl nodes get gpu-1 --json`).

### Opciones globales

| Opción | Qué hace |
|---|---|
| `--json` | Salida para máquinas. El resultado sale por stdout en JSON; los errores, por stderr como `{"error":{"code","message","exit_code"}}`. |
| `--profile NOMBRE` | Usa el perfil guardado `NOMBRE` en vez del actual (también `RGDCTL_PROFILE`). |

### Variables de entorno

| Variable | Qué hace |
|---|---|
| `ACEQUIA_SERVER` | URL de tu server acequia (`https://…`). Manda sobre el perfil. |
| `ACEQUIA_TOKEN` | Token de API (`rgd_a_…`). Manda sobre el perfil. Con las dos variables definidas no se lee ni se escribe ningún archivo. |
| `RGDCTL_PROFILE` | Nombre del perfil a usar, igual que `--profile`. |
| `RGDCTL_CONFIG` | Ruta del archivo de perfiles (por defecto `~/.config/rgdctl/config.json`). |
| `RGDCTL_ALLOW_INSECURE` | `1` permite un server `http://` en una red de confianza. Sin esto solo se aceptan `https://` y localhost, para que el token nunca viaje en claro. |

### `rgdctl login`

Guarda un server y un token como perfil, tras comprobarlos con el server (si lo rechaza, no se guarda nada). Luego muestra
quién es el token y avisa si es de admin. El primer perfil queda como el actual.

| Opción | Qué hace |
|---|---|
| `--server URL` | URL de acequia. Por defecto, `ACEQUIA_SERVER`. |
| `--token-stdin` | Lee el token de la entrada estándar. Sin esto, lo lee de `ACEQUIA_TOKEN`. Nunca se acepta como argumento, para que no quede en el historial de tu shell. |
| `--name NOMBRE` | Nombre del perfil (por defecto, `--profile` o `default`). |
| `--no-verify` | Guarda sin comprobar con el server. |

### `rgdctl whoami`

Muestra cuáles son las credenciales actuales: el server y de dónde salen (entorno o perfil), el tipo (`api_token`), la
organización con su nivel, el rol y los scopes del token.

### `rgdctl keys`

Las llaves de enrolamiento (`rgd_k_…`) son lo que un nodo presenta una vez para unirse. El nodo que se enrola recibe luego su propio token.

**`rgdctl keys create`** crea una llave e imprime su secreto. **El secreto solo se muestra ahora**; acequia guarda solo su hash.

| Opción | Qué hace |
|---|---|
| `--name NOMBRE` | Una etiqueta para reconocer la llave (por defecto `rgdctl-<fecha>`). |
| `--ephemeral` | Los nodos enrolados con esta llave son efímeros (máquinas autoescaladas o de corta vida): sus nombres se pueden reciclar. |
| `--reusable` | La llave puede enrolar varios nodos. Sin esto, es de un solo uso. |
| `--max-uses N` | Máximo de nodos que pueden usar la llave. Solo con `--reusable` (una de un solo uso siempre permite 1); `0` es sin límite. |
| `--expires CUÁNDO` | Cuándo deja de servir la llave: una duración (`1h`, `36h`, `7d`) o una fecha (`2026-12-31T00:00:00Z`). Si se omite, el server aplica el suyo por defecto (30 días). Las reutilizables tienen un máximo en el server (90 días por defecto). |
| `--tag ETIQUETA` | Una etiqueta que heredan los nodos enrolados; las rutas se asignan a los nodos por etiqueta. Repetible o separada por comas (`--tag gpu --tag eu` o `--tag gpu,eu`). |
| `-o FORMATO` | `table` (por defecto): un resumen más el secreto. `json`: igual que `--json`. `secret`: **solo** el secreto por stdout, para `KEY=$(…)`. |

**`rgdctl keys list`** lista las llaves de tu organización: id, nombre, prefijo, estado (`activa`, `vencida`, `agotada`,
`revocada`), usos (`usados/máximo`), efímera y vencimiento. Nunca muestra secretos.

**`rgdctl keys revoke <id>`** revoca una llave para que ningún nodo nuevo la use.

| Opción | Qué hace |
|---|---|
| `--revoke-nodes` | Revoca también los nodos vivos que ya se enrolaron con esta llave. Úsalo si la llave se filtró: revocar solo la llave no afecta a los nodos que ya entraron, porque cada uno tiene su propio token. |

### `rgdctl nodes`

Donde un comando pide `<nodo>`, puedes pasar el **nombre** del nodo o su **id**. Un nombre debe ser único entre los nodos vivos.

**`rgdctl nodes list`** lista tus nodos: id, nombre, estado (`online`, `offline`, `revoked`), etiquetas, versión del agente,
configuración (versión `aplicada/deseada`, marcada si el nodo la rechazó) y último latido.

| Opción | Qué hace |
|---|---|
| `--tag ETIQUETA` | Solo nodos que tengan **todas** las etiquetas indicadas. Repetible. |
| `--state ESTADO` | `online`, `offline` o `revoked`. Por defecto, todos menos los revocados. |

**`rgdctl nodes get <nodo>`** muestra un nodo en detalle: estado, etiquetas, host, proveedor y región, versión y canal del
agente, configuración aplicada y deseada (y por qué la rechazó el nodo, si lo hizo), último latido y cuántas rutas ejecuta. Si el nodo tiene identidades age para credenciales selladas, imprime también sus huellas (`identidades:`).

**`rgdctl nodes revoke <nodo>`** revoca un nodo: ya no puede conectarse, y las rutas que solo él ejecutaba pasan a otro nodo que coincida, si lo hay. No se puede deshacer.

| Opción | Qué hace |
|---|---|
| `--yes` | Confirmación obligatoria. Sin ella, no pasa nada. |

**`rgdctl nodes command <nodo> <acción> --route <id>`** envía un comando a un nodo. El nodo lo ejecuta y reporta el
resultado; un comando que no se recoge en 24 horas caduca.

| Parámetro | Qué hace |
|---|---|
| `<acción>` | `rescan`: el nodo vuelve a mirar el origen de la ruta. En una ruta de carpeta recorre la carpeta y encola cada archivo (los ya replicados se omiten o se sobrescriben según el `skip_existing` de la ruta); en una ruta de sondeo de bucket olvida qué objetos ya había visto, y el siguiente sondeo los considera todos. `pause`: el nodo deja de procesar la ruta. `resume`: la retoma. |
| `--route ID` | **Obligatorio.** El id de la ruta a la que se aplica la acción. |

### `rgdctl billing`

Muestra el nivel de la organización, el saldo de créditos y el uso del mes. Lo puede ejecutar cualquier rol (al token le basta con lectura). No recibe parámetros.

Imprime el estado (`normal`, `saldo bajo`, margen de sobregiro o en pausa: no inician transferencias nuevas hasta recargar), el saldo y para cuántos días alcanza al ritmo actual, el nivel con sus límites y lo que se usa (nodos simultáneos, endpoints, historial), lo que falta para el siguiente nivel, el uso del mes por unidad (hora-nodo y objeto entregado, con lo gratis y el costo), el costo del mes y el proyectado, y los lotes de crédito (compra o cortesía, restante, vencimiento). Si la organización puede recargar, imprime también el monto mínimo y el sugerido; la recarga se hace en el panel. Con `--json` imprime la respuesta completa. Si el cobro está apagado en el server, dice `cobro apagado`.

### `rgdctl credential-keys`

Las **llaves de credenciales** de la organización son las llaves públicas age para las que se [sellan](https://docs.regad.io/es/concepts/sealed-credentials/) las credenciales de los endpoints. Este comando gestiona solo las llaves **públicas** y su huella: la identidad privada vive en tus nodos y nunca llega a acequia (`add` rechaza una identidad privada). Añadir y retirar requieren el scope `admin`; `list` lo lee cualquier token.

**`rgdctl credential-keys list`** lista las llaves: id, etiqueta, tipo (`node` o `recovery`), huella, estado (`activa`, `retirada`), los endpoints sellados que la usan y cuántos nodos vivos reportan tener su identidad.

**`rgdctl credential-keys add <age1…>`** registra una llave pública, por ejemplo una generada con `age-keygen`. También acepta la línea `# public key: age1…` que imprime `age-keygen`.

| Opción | Qué hace |
|---|---|
| `--label TEXTO` | Una etiqueta para reconocer la llave (hasta 64 caracteres). |
| `--kind TIPO` | `node` (por defecto): la identidad se pone en los nodos. `recovery`: la identidad se guarda fuera de los nodos. |

**`rgdctl credential-keys retire <id|huella>`** deja de usar una llave para sellar. La huella se puede escribir con o sin espacios. No se puede deshacer, y acequia se niega si un endpoint sellado se quedaría sin ninguna llave activa.

| Opción | Qué hace |
|---|---|
| `--yes` | Confirmación obligatoria. Sin ella no pasa nada. |
| `--force` | La retira aunque deje endpoints sellados sin llave activa (por ejemplo, si la identidad se filtró). |

Para rotar desde un pipeline: `add` de la llave nueva, vuelve a sellar los endpoints en el panel, pon la identidad nueva en los nodos y `retire` de la vieja. La huella que `nodes get` imprime en `identidades` es la que hay que comparar.

### Otros comandos

`rgdctl version` imprime la versión. `rgdctl help` imprime el resumen de comandos.

### Credenciales y códigos de salida

`ACEQUIA_SERVER` y `ACEQUIA_TOKEN` mandan sobre los perfiles. Los perfiles viven en el archivo de configuración con permisos
`0600` (`rgdctl` se niega a leer uno que otros usuarios puedan leer). `rgdctl` no sigue redirecciones, así que el token nunca se
envía a otro host.

| Código | Significado |
|---|---|
| 0 | Éxito |
| 1 | Error del server o interno |
| 2 | Uso incorrecto (opción desconocida, falta un argumento, valor inválido) |
| 3 | Credenciales ausentes o inválidas, o sin permiso (el token no tiene el permiso) |
| 4 | No existe |
| 5 | No se pudo conectar con el server |

## Scopes de los tokens de API

| Scope | Permite |
|---|---|
| `read` | Ver nodos, rutas, actividad y sincronización, y listar las llaves de credenciales. |
| `operate` | Además, enviar comandos a los nodos. |
| `admin` | Además, editar configuración, crear y revocar llaves y tokens, añadir y retirar llaves de credenciales, y revocar nodos. |
| `enroll` | Para pipelines que solo enrolan nodos: lee, y además crea llaves de enrolamiento efímeras, de un solo uso y de hasta 24 horas. Nada más. Debe vencer y no se combina con otros scopes. |

## Estado

regadio y acequia están en **pre-alfa**. Este repositorio solo aloja los releases de `rgdctl` (binarios firmados e instalador); el
primero se publicará junto con la alfa. ¿Quieres acceso anticipado? Visita **[regad.io](https://regad.io)**.

Los términos de licencia de los binarios se publicarán con el primer release.
