# kubectl debug-pvc

Un plugin de kubectl que crea contenedores de depuración efímeros en pods de Kubernetes en ejecución, con acceso a volúmenes PVC.

Aunque `kubectl debug` puede crear contenedores efímeros, su interfaz de línea de comandos no permite especificar `volumeMounts` para ellos. No existe un comando de kubectl que pueda modificar directamente el subrecurso `ephemeralcontainers`. Aunque Kubernetes 1.33+ añadió soporte para `--subresource` en `kubectl patch` ([KEP-2590](https://github.com/kubernetes/enhancements/issues/2590)), en la versión 1.35 solo se aceptan `status`, `scale` y `resize`; `ephemeralcontainers` no está soportado.

La única forma de adjuntar volúmenes a un contenedor efímero es llamando directamente a la API de Kubernetes. Esta herramienta hace exactamente eso, integrando todo el proceso — desde el descubrimiento de PVCs y el filtrado de pods hasta la selección de volúmenes, la construcción del parche, la espera de preparación y la conexión — en un único comando.

![Demostración de kubectl debug-pvc](assets/kubectl-debug-pvc-demo.gif)

## Por qué es necesaria

Si un pod tiene un bloqueo exclusivo (RWO) sobre un PVC, no puedes simplemente crear otro pod para inspeccionar los datos. Necesitas acceder al pod en ejecución para obtener acceso a esos volúmenes. Aunque `kubectl debug` crea un contenedor efímero, no permite montar volúmenes. Esta herramienta soluciona este problema.

## Características

- Monta volúmenes PVC en contenedores de depuración efímeros.
- Interfaz de usuario interactiva (TUI) con selección de espacio de nombres, pod y volumen.
- Filtrado inteligente: solo muestra espacios de nombres y pods que tienen volúmenes PVC.
- Modo no interactivo para su uso en scripts.
- Navegación al estilo Vim (`j`/`k`) y filtrado difuso (`/`) en la TUI.
- Selección múltiple de volúmenes: monta uno o más PVCs en una sola sesión de depuración.
- Conexión automática con `kubectl attach` tras la creación del contenedor.
- Compatible con PodSecurity: hereda el `securityContext` del contenedor objetivo para cumplir con las políticas `restricted`, `baseline` o cualquier otra aplicada.

## Requisitos

- Go 1.25+ (para compilar desde el código fuente).
- `kubectl` en el PATH (utilizado para `attach`).
- Clúster Kubernetes con contenedores efímeros habilitados (v1.25+).
- Permisos para modificar el subrecurso `pods/ephemeralcontainers`.

## Instalación

### A través de Krew (recomendado)

[Krew](https://krew.sigs.k8s.io/) es el gestor de plugins de kubectl.

```bash
kubectl krew install debug-pvc
```

Una vez instalado, actualízalo con:

```bash
kubectl krew upgrade debug-pvc
```

### Desde el código fuente

```bash
git clone https://github.com/zwindler/kubectl-debug-pvc.git
cd kubectl-debug-pvc
make install
```

Esto compila el binario e instala `kubectl-debug_pvc` en `/usr/local/bin/`. Como kubectl detecta automáticamente los plugins por nombre, `kubectl debug-pvc` funcionará de inmediato.

### En GOPATH

```bash
make install-gobin
```

### Solo compilación

```bash
make build
# Binario: ./kubectl-debug_pvc
```

## Uso

### Modo interactivo (TUI)

```bash
kubectl debug-pvc
```

La interfaz TUI te guía a través de los siguientes pasos:

1. **Espacio de nombres**: selecciona un espacio de nombres que tenga pods con volúmenes PVC.
2. **Pod**: selecciona un pod con volúmenes PVC.
3. **Volúmenes**: selecciona uno o más volúmenes PVC para montar.
4. **Configuración**: establece la imagen del contenedor de depuración y el prefijo de la ruta de montaje.
5. **Conectar**: el contenedor efímero se crea y te conectas automáticamente.

### Modo no interactivo

Proporciona los flags `--namespace`, `--pod` y al menos uno `--volume`:

```bash
# Un solo volumen
kubectl debug-pvc -n my-namespace -p my-pod-0 -v data:/debug/data

# Múltiples volúmenes
kubectl debug-pvc -n my-namespace -p my-pod-0 -v data:/debug/data -v logs:/debug/logs

# Imagen personalizada
kubectl debug-pvc -n my-namespace -p my-pod-0 -v data:/debug/data -i alpine:latest
```

### Flags

| Flag | Corto | Predeterminado | Descripción |
|---|---|---|---|
| `--namespace` | `-n` | | Espacio de nombres de Kubernetes |
| `--pod` | `-p` | | Nombre del pod |
| `--volume` | `-v` | | Montaje de volumen como `nombre:ruta` (repetible) |
| `--image` | `-i` | `ubuntu:latest` | Imagen del contenedor de depuración |
| `--mount-base` | | `/debug` | Base de la ruta de montaje (modo interactivo) |
| `--kubeconfig` | | | Ruta al archivo kubeconfig (resolución estándar) |
| `--context` | | | Contexto de kubeconfig a usar (contexto actual por defecto) |

## Atajos de teclado de la TUI

### Selección de espacio de nombres y pod

| Tecla | Acción |
|-----|--------|
| `j` / `Abajo` | Mover cursor hacia abajo |
| `k` / `Arriba` | Mover cursor hacia arriba |
| `Enter` | Seleccionar elemento |
| `/` | Iniciar filtrado (escribir para buscar) |
| `Esc` | Salir del filtro o volver atrás |
| `q` | Salir |

### Selección de volúmenes

| Tecla | Acción |
|-----|--------|
| `j` / `Abajo` | Mover cursor hacia abajo |
| `k` / `Arriba` | Mover cursor hacia arriba |
| `Espacio` | Alternar selección de volumen |
| `Enter` | Confirmar (al menos uno debe estar seleccionado) |
| `Esc` | Volver atrás |
| `q` | Salir |

### Configuración

| Tecla | Acción |
|-----|--------|
| `Tab` | Alternar entre campos de imagen y prefijo de montaje |
| `Enter` | Confirmar (campos vacíos usan predeterminados) |
| `Esc` | Volver atrás |

### Progreso / Error

| Tecla | Acción |
|-----|--------|
| `Enter` | Conectarse al contenedor (en caso de éxito) |
| `r` | Reintentar (en caso de error) |
| `Esc` | Volver atrás (en caso de error) |
| `q` | Salir |

## Cómo funciona

1. Lista los PVCs en todo el clúster en una sola llamada a la API para identificar los espacios de nombres que tienen almacenamiento PVC.
2. Lista los pods solo en el espacio de nombres seleccionado, filtrándolos para incluir solo aquellos con volúmenes PVC.
3. Construye una especificación de contenedor efímero con `volumeMounts` que hacen referencia a los volúmenes existentes del pod.
4. Aplica un parche de fusión estratégica al subrecurso `ephemeralcontainers` del pod a través de la API de Kubernetes.
5. Espera a que el contenedor efímero alcance el estado "Running".
6. Ejecuta `kubectl attach -it` para conectarse al contenedor de depuración.

El parche es una fusión estratégica estándar aplicada al subrecurso `pods/ephemeralcontainers`. No existe un comando de kubectl que pueda emitirlo, ya que `kubectl patch --subresource` no soporta `ephemeralcontainers`. La llamada de API equivalente (por ejemplo, usando `kubectl proxy`) es:

```bash
curl http://localhost:8001/api/v1/namespaces/<namespace>/pods/<pod>/ephemeralcontainers \
  -X PATCH \
  -H 'Content-Type: application/strategic-merge-patch+json' \
  -d '{
    "spec": {
      "ephemeralContainers": [
        {
          "name": "debugger",
          "image": "ubuntu",
          "command": ["/bin/sh"],
          "targetContainerName": "<target-container>",
          "stdin": true,
          "tty": true,
          "volumeMounts": [
            {
              "name": "<volume-name>",
              "mountPath": "/debug/<volume-name>"
            }
          ]
        }
      ]
    }
  }'
```

Esta herramienta automatiza los pasos de descubrimiento, construcción de parches, espera de preparación y conexión, para que no tengas que hacerlo manualmente.

## RBAC

La herramienta requiere los siguientes permisos:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: debug-pvc
rules:
  # Descubrir espacios de nombres con PVCs
  - apiGroups: [""]
    resources: ["persistentvolumeclaims"]
    verbs: ["list"]
  # Listar y obtener pods
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
  # Crear contenedores efímeros de depuración
  - apiGroups: [""]
    resources: ["pods/ephemeralcontainers"]
    verbs: ["patch"]
  # kubectl attach
  - apiGroups: [""]
    resources: ["pods/attach"]
    verbs: ["create"]
```

## Limitaciones

### Los contenedores efímeros no pueden eliminarse

Los contenedores efímeros son de solo append en la API de Kubernetes. Una vez creados, no pueden eliminarse ni modificarse; esta es una limitación de diseño de Kubernetes, no de esta herramienta. Los contenedores de depuración detenidos permanecen como entradas terminadas en el spec del pod. No consumen CPU ni memoria, pero aparecen en la salida de `kubectl describe pod`.

La única forma de limpiarlos es reiniciar el pod (por ejemplo, `kubectl rollout restart deployment/...`).

## Lanzamientos

Los lanzamientos se automatizan mediante [GoReleaser](https://goreleaser.com/) y un flujo de trabajo de GitHub Actions que se activa al hacer push de una etiqueta semver.

### Crear un lanzamiento

```bash
# Etiquetar el commit que deseas lanzar
git tag -s v1.2.3 -m "Release v1.2.3"
git push origin v1.2.3
```

El flujo de trabajo `release` entonces:

1. Ejecuta `go vet ./...` como una puerta de calidad; la etiqueta se rechaza si falla.
2. Construye binarios para Linux, macOS y Windows (amd64 + arm64) con `-trimpath` y `CGO_ENABLED=0` para obtener binarios estáticos y reproducibles.
3. Empaqueta cada binario como un `.tar.gz` (`.zip` en Windows) junto con el LICENSE y README.
4. Genera un archivo de suma de verificación SHA-256 que cubre todos los archivos.
5. Firma el archivo de suma de verificación con [cosign](https://github.com/sigstore/cosign) usando **firma sin clave**: no se almacena ninguna clave privada; el token OIDC de GitHub Actions se usa para obtener un certificado de corta duración de [Sigstore Fulcio](https://github.com/sigstore/fulcio), y la firma se registra en el log de transparencia público de [Rekor](https://github.com/sigstore/rekor).
6. Crea el Lanzamiento de GitHub con todos los activos adjuntos.

### Verificar un lanzamiento

Para verificar la firma del archivo de suma de verificación después de descargarlo:

```bash
# Descargar los activos del lanzamiento
gh release download v1.2.3 --repo zwindler/kubectl-debug-pvc

# Verificar el bundle cosign contra el log de transparencia de Rekor
cosign verify-blob \
  --bundle kubectl-debug_pvc_v1.2.3_checksums.txt.sigstore.json \
  --certificate-identity-regexp "https://github.com/zwindler/kubectl-debug-pvc/.github/workflows/release.yml@refs/tags/v.*" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  kubectl-debug_pvc_v1.2.3_checksums.txt

# Luego, verificar el archivo contra las sumas de verificación
sha256sum --check --ignore-missing kubectl-debug_pvc_v1.2.3_checksums.txt
```

### Postura de seguridad de GitHub Actions

- Todos los permisos del flujo de trabajo son predeterminados a `{}` (ninguno); cada trabajo otorga solo los permisos necesarios.
- Todas las acciones de terceros están vinculadas a SHA inmutables, no a etiquetas de versión mutables.
- `id-token: write` se otorga solo al trabajo de lanzamiento, y solo durante la duración de ese trabajo.
- `GITHUB_TOKEN` es el único secreto utilizado; no se almacenan credenciales externas en el repositorio.

## Licencia

Consulta el archivo [LICENSE](LICENSE) para obtener más detalles.
