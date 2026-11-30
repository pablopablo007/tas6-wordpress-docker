# TAS6 – Despliegue de WordPress y MySQL con Docker Compose

| | |
|---|---|
| **Actividad** | TAS6 – WordPress con Docker Compose |
| **Fecha** | 30 de noviembre de 2026 |
| **Herramientas** | Docker 29.9.3 · Docker Compose v5.7.1 · `wordpress:latest` (WordPress 7.1.5, PHP 8.3) · `mysql:8.0` (MySQL 8.0.46) |

---

## 1. Objetivo

Desplegar una aplicación **WordPress** usando **Docker Compose**, con dos contenedores (WordPress y MySQL) que se comunican a través de una red propia y que guardan sus datos en volúmenes persistentes. Al final se completa la instalación de WordPress y se accede a su panel de administración.

## 2. Arquitectura

```
                Navegador
                    │  http://localhost:8080
                    ▼
 ┌──────────────────────────────────────────────────────┐
 │  Red bridge: wp_network                               │
 │                                                       │
 │  ┌───────────────────┐   db:3306   ┌───────────────┐  │
 │  │ wordpress (wp_app)│ ──────────► │ db (wp_mysql) │  │
 │  │ Apache + PHP :80  │             │ MySQL 8.0     │  │
 │  └─────────┬─────────┘             └───────┬───────┘  │
 └────────────┼───────────────────────────────┼──────────┘
              ▼                               ▼
      volumen wp_data                  volumen db_data
      (/var/www/html)                  (/var/lib/mysql)
```

- Solo WordPress publica un puerto al host (`8080 → 80`). MySQL **no** se expone fuera: solo es accesible desde la red interna.
- WordPress encuentra a MySQL por el **nombre del servicio** (`db`), gracias al DNS interno que Docker ofrece en las redes definidas por el usuario.

## 3. Estructura del proyecto

```
tas6-wordpress-docker/
├── docker-compose.yml   # definición de servicios, red y volúmenes
├── .env.example         # plantilla de variables (credenciales)
├── .gitignore           # evita subir el .env real
├── README.md            # este informe
├── img/                 # capturas de pantalla
├── evidencias/          # salidas de los comandos de verificación
└── audio/               # audio explicativo (.mp3)
```

## 4. Variables de entorno (`.env`)

Las credenciales no se escriben directamente en el `docker-compose.yml`, sino en un archivo `.env` que Compose lee automáticamente:

```env
MYSQL_ROOT_PASSWORD=RootPass_2026
MYSQL_DATABASE=wordpress
MYSQL_USER=wp_user
MYSQL_PASSWORD=WpPass_2026
WP_PORT=8080
```

> El `.env` real está en `.gitignore`; en el repositorio se entrega `.env.example`. Para usarlo: `cp .env.example .env`.

## 5. Archivo `docker-compose.yml`

```yaml
services:
  # ---------------------------------------------------------------
  # Servicio de base de datos MySQL
  # ---------------------------------------------------------------
  db:
    image: mysql:8.0
    container_name: wp_mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql          # persistencia de la base de datos
    networks:
      - wp_network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  # ---------------------------------------------------------------
  # Servicio WordPress (Apache + PHP)
  # ---------------------------------------------------------------
  wordpress:
    image: wordpress:latest
    container_name: wp_app
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy      # espera a que MySQL esté listo
    ports:
      - "${WP_PORT}:80"                 # http://localhost:8080
    environment:
      WORDPRESS_DB_HOST: db:3306        # nombre del servicio = hostname en la red
      WORDPRESS_DB_NAME: ${MYSQL_DATABASE}
      WORDPRESS_DB_USER: ${MYSQL_USER}
      WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}
      WORDPRESS_TABLE_PREFIX: wp_
    volumes:
      - wp_data:/var/www/html           # persistencia de archivos, temas y plugins
    networks:
      - wp_network

# -----------------------------------------------------------------
# Red interna para la comunicación entre servicios
# -----------------------------------------------------------------
networks:
  wp_network:
    driver: bridge

# -----------------------------------------------------------------
# Volúmenes con nombre para la persistencia
# -----------------------------------------------------------------
volumes:
  db_data:
  wp_data:
```

### 5.1 Explicación por partes

**Servicio MySQL (`db`)**

| Parámetro | Para qué sirve |
|---|---|
| `image: mysql:8.0` | Imagen oficial de MySQL, versión 8.0. |
| `MYSQL_ROOT_PASSWORD` | Contraseña del usuario `root` (obligatoria). |
| `MYSQL_DATABASE` | Crea la base de datos `wordpress` en el primer arranque. |
| `MYSQL_USER` / `MYSQL_PASSWORD` | Crea el usuario `wp_user` con permisos sobre esa base de datos. WordPress usa este usuario, no `root`. |
| `volumes: db_data:/var/lib/mysql` | Guarda los datos de MySQL fuera del contenedor. |
| `healthcheck` | Comprueba con `mysqladmin ping` que MySQL ya acepta conexiones. |

**Servicio WordPress (`wordpress`)**

| Parámetro | Para qué sirve |
|---|---|
| `image: wordpress:latest` | Imagen oficial de WordPress con Apache y PHP. |
| `depends_on … condition: service_healthy` | WordPress no arranca hasta que el healthcheck de MySQL da “healthy”. Así se evita el error *“Error establishing a database connection”* al inicio. |
| `ports: "8080:80"` | Publica el puerto 80 del contenedor en el 8080 del equipo. |
| `WORDPRESS_DB_HOST: db:3306` | Conexión a MySQL usando el **nombre del servicio** como hostname. |
| `WORDPRESS_DB_NAME / USER / PASSWORD` | Deben coincidir con las variables de MySQL. |
| `volumes: wp_data:/var/www/html` | Guarda el núcleo de WordPress, `wp-config.php`, temas, plugins y subidas (`wp-content/uploads`). |

**Red (`wp_network`)**: red de tipo `bridge` definida por el usuario. Aísla los dos servicios del resto y les da resolución DNS por nombre.

**Volúmenes (`db_data`, `wp_data`)**: volúmenes con nombre gestionados por Docker. Sobreviven a `docker compose down`; solo se borran con `docker compose down -v`.

## 6. Despliegue paso a paso

```bash
# 1. Entrar en la carpeta del proyecto y crear el .env
cd tas6-wordpress-docker
cp .env.example .env

# 2. Validar la sintaxis del compose
docker compose config --quiet && echo CONFIG_OK

# 3. Levantar los servicios en segundo plano
docker compose up -d

# 4. Ver el estado
docker compose ps
```

Salida obtenida al levantar los servicios:

```
 Volume tas6-wordpress-docker_db_data Created
 Volume tas6-wordpress-docker_wp_data Created
 Network tas6-wordpress-docker_wp_network Created
 Container wp_mysql Created
 Container wp_app Created
 Container wp_mysql Started
 Container wp_mysql Waiting
 Container wp_mysql Healthy
 Container wp_app Starting
 Container wp_app Started
```

Se ve claramente que Compose **espera a que `wp_mysql` esté `Healthy`** antes de arrancar `wp_app`.

```
NAME       IMAGE              SERVICE     STATUS                    PORTS
wp_app     wordpress:latest   wordpress   Up                        0.0.0.0:8080->80/tcp
wp_mysql   mysql:8.0          db          Up (healthy)              3306/tcp, 33060/tcp
```

## 7. Instalación de WordPress desde el navegador

Se abre `http://localhost:8080`. Como WordPress aún no está instalado, redirige a `/wp-admin/install.php`.

> Nota: normalmente lo primero que aparece es la pantalla de **selección de idioma** (se elige *Español*). Esa lista se descarga de wordpress.org; en el entorno donde se tomaron las capturas los contenedores no tenían salida a internet, por eso WordPress pasó directamente al formulario en inglés. El resto del proceso es idéntico.

**7.1 Pantalla de bienvenida**

![Pantalla de bienvenida](img/01-pantalla-bienvenida.png)

**7.2 Formulario de instalación** – título del sitio, usuario administrador, contraseña y correo.

| Campo | Valor usado |
|---|---|
| Título del sitio | `TAS6 - WordPress con Docker Compose` |
| Usuario | `admin` |
| Contraseña | (contraseña segura) |
| Correo | `admin@example.com` |

![Formulario de instalación](img/02-formulario-instalacion.png)

**7.3 Instalación completada**

![Instalación completada](img/03-instalacion-completada.png)

**7.4 Inicio de sesión** en `http://localhost:8080/wp-login.php`

![Login](img/04-login.png)

**7.5 Panel de administración** (`/wp-admin`)

![Panel de administración](img/05-panel-administracion.png)

**7.6 Sitio público funcionando**

![Sitio público](img/06-sitio-publico.png)

## 8. Verificaciones

### 8.1 Comunicación por la red

```
$ docker network inspect tas6-wordpress-docker_wp_network
tas6-wordpress-docker_wp_network (bridge)
  - wp_mysql  172.18.0.2/16
  - wp_app    172.18.0.3/16

$ docker exec wp_app getent hosts db
172.18.0.2      db
```

Los dos contenedores están en la misma red y desde WordPress el nombre `db` se resuelve a la IP del contenedor de MySQL.

### 8.2 La base de datos tiene las tablas de WordPress

```
$ docker exec wp_mysql mysql -uwp_user -p*** wordpress -e "SHOW TABLES;"
Tables_in_wordpress
wp_commentmeta
wp_comments
wp_links
wp_options
wp_postmeta
wp_posts
wp_term_relationships
wp_term_taxonomy
wp_termmeta
wp_terms
wp_usermeta
wp_users

$ docker exec wp_mysql mysql ... -e "SELECT option_name, option_value FROM wp_options WHERE option_name IN ('siteurl','blogname');"
option_name   option_value
blogname      TAS6 - WordPress con Docker Compose
siteurl       http://localhost:8080
```

### 8.3 Persistencia de datos

Se eliminan los contenedores y la red (sin `-v`), se vuelven a crear y se comprueba que WordPress sigue instalado:

```
$ docker compose down
 Container wp_app Removed
 Container wp_mysql Removed
 Network tas6-wordpress-docker_wp_network Removed

$ docker volume ls          # los volúmenes siguen existiendo
local     tas6-wordpress-docker_db_data
local     tas6-wordpress-docker_wp_data

$ docker compose up -d
 ...
 Container wp_mysql Healthy
 Container wp_app Started

$ curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/
200
$ curl -s http://localhost:8080/ | grep -o "<title>.*</title>"
<title>TAS6 &#8211; WordPress con Docker Compose</title>
```

Devuelve **200** (no redirige a `install.php`) y mantiene el título configurado: los datos se conservaron gracias a los volúmenes. Las salidas completas están en [`evidencias/`](evidencias/).

## 9. Comandos útiles

| Comando | Qué hace |
|---|---|
| `docker compose up -d` | Crea y arranca los servicios en segundo plano. |
| `docker compose ps` | Muestra el estado de los contenedores. |
| `docker compose logs -f wordpress` | Ver los logs de WordPress en vivo. |
| `docker compose stop` / `start` | Parar / arrancar sin borrar contenedores. |
| `docker compose down` | Borra contenedores y red, **conserva** los volúmenes. |
| `docker compose down -v` | Borra también los volúmenes (**se pierden los datos**). |
| `docker exec -it wp_mysql mysql -u wp_user -p` | Entrar a la consola de MySQL. |

## 10. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| *Error establishing a database connection* al arrancar | WordPress arranca antes de que MySQL termine de inicializarse (`depends_on` simple solo espera a que el contenedor *exista*). | `healthcheck` en MySQL + `depends_on: condition: service_healthy`. |
| No aparece la pantalla de idioma | Sin acceso a internet desde los contenedores no se descarga la lista de idiomas. | Se instaló en inglés; con internet se puede elegir Español o cambiarlo después en *Ajustes → Generales*. |
| Contraseñas visibles en el YAML | Mala práctica de seguridad. | Variables en `.env` + `.gitignore`. |

## 11. Conclusiones

- Con un solo archivo `docker-compose.yml` se describe una aplicación completa de varios servicios y se levanta con un solo comando.
- Las variables de entorno permiten configurar MySQL y conectar WordPress sin tocar las imágenes.
- Una red definida por el usuario permite que los servicios se comuniquen **por nombre** (`db`) y que la base de datos no quede expuesta al exterior.
- Los contenedores son efímeros; lo que debe perdurar (base de datos y archivos de WordPress) se guarda en **volúmenes**, como se comprobó al hacer `down` y `up`.
- El `healthcheck` con `service_healthy` controla el orden real de arranque y evita errores de conexión.

## 12. Audio: lo aprendido esta semana

Explicación en audio (1 min 4 s): [audio/TAS6-audio.mp3](audio/TAS6-audio.mp3)
