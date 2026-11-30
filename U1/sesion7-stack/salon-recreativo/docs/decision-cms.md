# Decisión de imagen y requisitos del CMS (Sesión 9)

Documentación técnica previa al despliegue de WordPress dentro del stack **Salón Recreativo Retro** (`nginx` + `wordpress` + `mariadb`).

## 1. Requisitos oficiales de WordPress

Según la documentación oficial ([wordpress.org/about/requirements](https://wordpress.org/about/requirements/)):

| Componente | Requisito recomendado | Configuración en este stack |
|---|---|---|
| **PHP** | Versión **8.3 o superior** recomendada (mínimo 7.4) con extensiones `mysqli`, `gd`, `zip`, `intl`, `imagick`, etc. | `php8.3-fpm` en RA2 (actualizada de forma controlada a `php8.4-fpm` en RA3) |
| **Base de datos** | **MariaDB 10.6 o superior** o **MySQL 8.0 o superior** | `mariadb:11` |
| **Servidor web** | **Nginx** o **Apache** con soporte de reescritura de URLs | `nginx:stable` como servidor web y proxy FastCGI |
| **HTTPS** | **Altamente recomendado** (no bloqueante para arranque local) | HTTP en `localhost:8080` para desarrollo; soporte automático de `X-Forwarded-Proto: https` tras proxy inverso |

## 2. Comparativa en Docker Hub: `-fpm` vs `-apache`

En el repositorio oficial `wordpress` de Docker Hub existen dos variantes principales orientadas a ejecución web:

| Criterio | Variante `-apache` | Variante `-fpm` (`php8.3-fpm`) |
|---|---|---|
| **Arquitectura** | Monolítica: Apache HTTP Server + `mod_php` embebido en el mismo contenedor. | Desacoplada: ejecuta únicamente **PHP-FPM** (*FastCGI Process Manager*) escuchando en el puerto interno `9000`. |
| **Servidor web** | Apache integrado (puerto `80` directo). | Requiere un servidor web externo delante (**Nginx**) que sirva los estáticos y reenvíe los `.php` por FastCGI (`fastcgi_pass wordpress:9000`). |
| **Rendimiento y recursos** | Mayor consumo de memoria por proceso Apache cuando sirve gran volumen de estáticos. | Nginx gestiona estáticos y conexiones concurrentes de forma asíncrona con menor consumo de RAM. |
| **Seguridad y control** | Reglas en `.htaccess` o configuración Apache dentro del propio contenedor CMS. | Endurecimiento centralizado en `nginx/default.conf` (`server_tokens off`, cabeceras de seguridad, denegación de `/xmlrpc.php`, `/wp-config.php` y PHP en `uploads/`). |

**Decisión:** se elige la variante **`-fpm`** para separar responsabilidades entre el proxy inverso/servidor de estáticos (`nginx:stable`) y el motor PHP de WordPress (`wordpress`), compartiendo el volumen `wp_data` en `/var/www/html`.

## 3. Significado de `php8.3` y por qué fijar versión en lugar de `latest`

- **Significado de `php8.3` en la etiqueta:** indica la rama mayor y menor del intérprete PHP compilada dentro de la imagen base (PHP 8.3.x), manteniendo parches de seguridad de esa serie sin saltar a otra rama mayor de PHP de forma involuntaria.
- **Por qué fijar etiqueta (`wordpress:7.1-php8.3-fpm`) frente a `latest`:**
  - **Reproducibilidad:** `latest` es una etiqueta móvil que cambia con el tiempo; fijar versión de WordPress y PHP garantiza que todos los miembros del equipo y el entorno de evaluación desplieguen exactamente el mismo entorno.
  - **Estabilidad y compatibilidad:** evita que un `docker compose pull` o un despliegue limpio introduzca una actualización mayor inesperada de WordPress o de PHP capaz de romper temas, plugins o configuraciones existentes.
  - **Nota de disponibilidad en Docker Hub:** siguiendo el criterio de la Sesión 9, se parte de la referencia `wordpress:7.1-php8.3-fpm` y, al comprobar las etiquetas publicadas en Docker Hub, se fija la etiqueta equivalente de la variante `php8.3-fpm` disponible (`wordpress:6.7-php8.3-fpm` en RA2, actualizada después de forma controlada a `wordpress:6.7-php8.4-fpm` en RA3).
