# OpenCode server

Servidor de [OpenCode](https://opencode.ai) (`opencode serve`) desplegado en el
cluster y expuesto por el Ingress de Traefik en:

- Web UI: <https://opencode.plasm.es>
- API: `https://opencode.plasm.es/api/info`

El acceso está pensado para hacerse desde la VPN, por lo que no se añade
autenticación extra a nivel de Ingress. La web y la API siguen protegidas por la
contraseña del propio OpenCode (Basic auth, usuario `opencode`).

## Estado persistente

Todo vive en el PVC `opencode-data` (50Gi, `openebs-hostpath`, montado en
`/data`):

| Ruta | Contenido |
| --- | --- |
| `/data/home` | Sesiones, configuración, credenciales de git, cachés |
| `/data/workspace` | Repos clonados y ficheros de trabajo |
| `/data/sysroot` | Toolchain base instalado en el primer arranque |
| `/data/home/.opencode-password` | Contraseña generada (si no se usa un Secret) |

El primer arranque instala en `/data/sysroot` un toolchain base:

- git, openssh-client, curl, bash, jq, unzip
- nodejs + npm, python3 + pip
- aws-cli, glab (GitLab CLI) y github-cli (`gh`)
- terraform (binario oficial, versión fijada en el script)
- build-base, make, gcc/g++, musl-dev y linux-headers

Puede tardar unos minutos; los arranques siguientes son rápidos. El toolchain
se reinstala automáticamente si cambia la versión de Alpine de la imagen o si se
sube `TOOLCHAIN_VERSION` en el script de arranque.

Comandos disponibles:

```bash
terraform version
aws --version
gh --version
glab --version
```

Las herramientas que instales después con `npm`, `pip`, `cargo`, `go`, etc.
también se guardan en el PVC gracias a `HOME=/data/home` y a los prefijos
configurados en el script de arranque.

## Contraseña

Si el Secret `opencode-env` no existe, el contenedor genera una contraseña
aleatoria la primera vez y la guarda en el PVC. Para leerla:

```bash
kubectl -n opencode exec deploy/opencode -- cat /data/home/.opencode-password
```

Para fijar tu propia contraseña y/o pasar claves de proveedores, crea el Secret
(opcional):

```bash
kubectl -n opencode create secret generic opencode-env \
  --from-literal=OPENCODE_PASSWORD='cambia-esto' \
  --from-literal=ANTHROPIC_API_KEY='...' \
  --from-literal=GITHUB_TOKEN='...'
```

Después reinicia el Deployment para que tome las variables:

```bash
kubectl -n opencode rollout restart deploy/opencode
```

Cualquier variable del Secret se inyecta en el servidor. Algunos nombres útiles:
`OPENCODE_PASSWORD`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`,
`GITHUB_TOKEN`, etc.

## Acceso

1. Abre <https://opencode.plasm.es> desde el navegador (Linux o Android).
2. Introduce la contraseña (usuario `opencode`).
3. Desde el escritorio también puedes conectar el cliente indicando la URL del
   servidor: `https://opencode.plasm.es`.

Las sesiones de la web duran 30 días. Si cambias `OPENCODE_PASSWORD`, se cierran
todas las sesiones.

## Crear proyectos

OpenCode registra carpetas existentes; el selector de proyectos no crea
directorios. Si el path no existe, la web devuelve un error de lectura. Hay dos
formas de crear la carpeta:

### Desde la propia UI

1. Abre el proyecto `/data/workspace` (ya está registrado en el servidor).
2. En el composer pulsa el botón `!` para entrar en modo shell y ejecuta:

   ```bash
   mkdir -p /data/workspace/nuevo-proyecto
   ```

3. Vuelve a añadir el proyecto desde la web con el path
   `/data/workspace/nuevo-proyecto`.

También puedes usar la terminal integrada de OpenCode si la tienes abierta.

### Desde kubectl

```bash
kubectl -n opencode exec deploy/opencode -- mkdir -p '/data/workspace/nuevo-proyecto'
```

Después añade ese path como proyecto desde la web.

## Enlace de emparejamiento

Los enlaces son de un solo uso y caducan a los 5 minutos. Para generar uno
contra el servidor desplegado:

```bash
kubectl -n opencode exec deploy/opencode -- sh -c '
  export OPENCODE_PASSWORD="${OPENCODE_PASSWORD:-$(cat /data/home/.opencode-password)}"
  code=$(opencode api --server http://127.0.0.1:4096 POST /api/pair | sed -n "s/.*\"code\":\"\([^\"]*\)\".*/\1/p")
  echo "https://opencode.plasm.es/auth/connect/${code}"
'
```

Abre el enlace en el navegador del dispositivo o pégalo en la app de OpenCode.

## Operación

```bash
kubectl -n opencode get pods
kubectl -n opencode logs deploy/opencode -f
kubectl -n opencode exec -it deploy/opencode -- sh
```

El Deployment usa `strategy: Recreate` porque el PVC es `ReadWriteOnce`.

## Actualizar OpenCode

Cambia el tag de la imagen en [`sync.yaml`](./sync.yaml) y haz commit. Flux lo
reconciliará automáticamente:

```yaml
image: ghcr.io/anomalyco/opencode:2.4.4
```
