# Backend-Data

Data service para sistema de comentarios usando Node.js, Express y PostgreSQL.

## 🚀 Despliegue con Docker

### GitHub Actions - Despliegue Automático a DockerHub

Este repositorio incluye un workflow de GitHub Actions que construye y publica automáticamente la imagen de Docker a DockerHub.

#### Configuración de Secrets en GitHub

Para que el workflow funcione, necesitas configurar los siguientes secrets en tu repositorio de GitHub:

1. Ve a tu repositorio en GitHub
2. Navega a **Settings** > **Secrets and variables** > **Actions**
3. Haz clic en **New repository secret**
4. Agrega los siguientes secrets:

| Secret Name | Descripción | Cómo obtenerlo |
|-------------|-------------|----------------|
| `DOCKERHUB_USERNAME` | Tu nombre de usuario de DockerHub | Tu username de https://hub.docker.com |
| `DOCKERHUB_TOKEN` | Token de acceso de DockerHub | 1. Ve a https://hub.docker.com/settings/security<br>2. Clic en "New Access Token"<br>3. Dale un nombre descriptivo (ej: "github-actions")<br>4. Copia el token generado |

#### ¿Cuándo se ejecuta el workflow?

El workflow se ejecuta automáticamente cuando:
- 📤 Haces push a la rama `main`
- 🏷️ Creas un tag de versión (ej: `v1.0.0`)
- 🔄 Creas un pull request hacia `main` (solo build, no push)
- 🖱️ Lo ejecutas manualmente desde la pestaña "Actions"

#### Tags de la imagen Docker

El workflow genera automáticamente los siguientes tags:
- `latest` - Para pushes a la rama main
- `v1.0.0` - Para tags de versión semántica
- `main-abc1234` - Para cada commit (con hash SHA)

#### Ejemplo de uso de la imagen

```bash
# Descargar la última versión
docker pull <tu-usuario>/backend-data:latest

# Descargar una versión específica
docker pull <tu-usuario>/backend-data:v1.0.0

# Ejecutar el contenedor
docker run -p 8081:8081 <tu-usuario>/backend-data:latest
```

## 🛠️ Desarrollo Local

### Requisitos
- Node.js 18+
- PostgreSQL

### Instalación

```bash
# Instalar dependencias
npm install

# Iniciar el servidor
npm start
```

### Con Docker

```bash
# Construir la imagen
docker build -t backend-data .

# Ejecutar el contenedor
docker run -p 8081:8081 backend-data
```

## 📝 Variables de Entorno

Configura las siguientes variables de entorno según sea necesario:
- `PORT` - Puerto del servidor (default: 8081)
- `DB_HOST` - Host de PostgreSQL
- `DB_PORT` - Puerto de PostgreSQL
- `DB_NAME` - Nombre de la base de datos
- `DB_USER` - Usuario de la base de datos
- `DB_PASSWORD` - Contraseña de la base de datos

## 📦 Estructura del Proyecto

```
.
├── .github/
│   └── workflows/
│       └── docker-publish.yml    # Workflow de CI/CD
├── Dockerfile                     # Configuración de Docker
├── server.js                      # Servidor Express
├── init-db.sql                    # Script de inicialización de BD
└── package.json                   # Dependencias del proyecto
```
