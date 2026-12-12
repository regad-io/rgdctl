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

| Comando | Qué hace |
|---|---|
| `login`, `whoami` | Guarda un perfil y comprueba quién es el token (organización, rol, scopes). |
| `keys create \| list \| revoke` | Llaves de enrolamiento. `create` admite `--ephemeral`, `--reusable`, `--max-uses`, `--expires`, `--tag`, `-o secret`. |
| `nodes list \| get \| revoke \| command` | Tu flota. Los nodos se indican por nombre o id. |

Credenciales: `ACEQUIA_SERVER` y `ACEQUIA_TOKEN` mandan sobre los perfiles, que viven en `~/.config/rgdctl/config.json`
(permisos 0600). El server debe ser `https` (`http` solo para localhost).
Códigos de salida: 0 ok · 1 error · 2 uso · 3 credenciales o permiso · 4 no existe · 5 sin conexión.

## Estado

regadio y acequia están en **pre-alfa**. Este repositorio solo aloja los releases de `rgdctl` (binarios firmados e instalador); el
primero se publicará junto con la alfa. ¿Quieres acceso anticipado? Visita **[regad.io](https://regad.io)**.

Los términos de licencia de los binarios se publicarán con el primer release.
