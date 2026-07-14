# 🐳 Arcane: Interfaz Minimalista para Docker: Reemplaza tu Panel de Control Docker

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/arcane-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/jlalib/docker-arcane)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/JLalib/arcane-docker/blob/main/LICENSE)

## 📋 Descripción general

Arcane es una interfaz de usuario web (Web-UI) que te proporciona una vista de alto nivel y un control total sobre tu daemon de Docker. A diferencia de las interfaces recargadas, Arcane se enfoca en la velocidad y la claridad, ofreciendo una alternativa minimalista a herramientas como Portainer para usuarios que solo necesitan visualizar, iniciar, detener y gestionar de forma básica sus contenedores, imágenes y volúmenes.

## ✨ Características principales

- **Alternativa a Portainer**: Más simple en funcionalidad pero ideal para quienes solo necesitan lo esencial.
- **Diseño Elegante**: Estética limpia y moderna que se integra perfectamente en un Home Lab bien organizado.
- **Fácil Integración Docker**: Instalación directa lanzando el contenedor y conectándolo al socket de Docker.
- **Velocidad y Clarity**: Enfocado en proporcionar información esencial sin sobrecarga.
- **Control Total**: Permite gestionar contenedores, imágenes, volúmenes y redes.
- **Acceso Web**: Interfaz accesible desde cualquier navegador en el puerto configurado.
- **Compatibilidad**: Funciona con cualquier entorno Docker estándar.
- **Documentación**: Fácil de comenzar con enlaces al repositorio y sitio web oficial.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Acceso al socket de Docker (/var/run/docker.sock)
- Puerto 8080 disponible (o el que elijas mapear)
- Navegador web moderno para acceder a la interfaz

## 🐳 Instalación

### Docker Compose (Método recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
version: '3.8'
services:
  arcane:
    image: ghcr.io/getarcaneapp/manager:latest
    container_name: arcane
    ports:
      - '3552:3552'
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - arcane-data:/app/data
    environment:
      - ENCRYPTION_KEY=your-32-char-encryption-key
      - JWT_SECRET=your-jwt-secret
      - TZ=UTC
    cgroup: host
    restart: unless-stopped

volumes:
  arcane-data:
```

Luego, inicia el servicio:

```bash
docker compose up -d
```

Espera a que el contenedor se inicialice y luego abre tu navegador en `http://tu-servidor:3552` para acceder a la interfaz de Arcane.

## ⚙️ Configuración

Arcane no requiere variables de entorno adicionales para su funcionamiento básico. La configuración se realiza mediante el mapeo del socket de Docker y el puerto expuesto.

Si necesitas personalizar el puerto, modifica la sección `ports` en el `docker-compose.yml` (por ejemplo, `"8081:8080"` para usar el puerto 8081 en el host).

## 🚀 Primeros pasos

1. Asegúrate de tener Docker y Docker Compose instalados en tu sistema.
2. Crea un directorio para el proyecto y coloca allí el archivo `docker-compose.yml`.
3. Ejecuta `docker compose up -d` para iniciar el contenedor.
4. Abre tu navegador y navega a `http://localhost:3552` (o la IP de tu servidor y puerto configurado).
5. ¡Disfruta de la interfaz minimalista de Arcane para gestionar tu entorno Docker!

## 💡 Casos de uso

- **Home Lab**: Ideal para entornos caseros donde se busca una interfaz ligera y rápida.
- **Entornos de desarrollo**: Para desarrolladores que necesitan un control rápido sobre contenedores locales.
- **Monitorización básica**: Visualizar el estado de contenedores, imágenes y volúmenes sin sobrecarga.
- **Educación**: Herramienta sencilla para enseñar conceptos de Docker a principiantes.
- **Servicios de producción ligeros**: Cuando se requiere solo lo esencial sin la complejidad de Portainer.

## 🔒 Acceso remoto seguro (opcional)

Si deseas acceder a Arcane desde fuera de tu red local de forma segura, puedes usar un proxy inverso como Caddy o Nginx para obtener un certificado gratuito de Let's Encrypt.

### Configuración Caddyfile (ejemplo)
```caddy
arcane.tudominio.com {
    reverse_proxy localhost:3552
    encode gzip
}
```

> **⚠️ Importante**: Asegúrate de que tu instancia de Arcane no esté expuesta directamente a internet sin autenticación. Aunque Arcane actualmente no incluye mecanismos de autenticación integrados, usar un proxy inverso con autenticación o restringir el acceso mediante una VPN es altamente recomendado para acceso remoto.

### Acceso remoto seguro
1. Configura un dominio y apúntalo a la IP de tu servidor.
2. Instala y configura Caddy o Nginx con el bloque de configuración mostrado arriba.
3. Obtén automáticamente un certificado SSL de Let's Encrypt (Caddy lo hace automáticamente).
4. Habilita la autenticación en tu proxy inverso si es necesario (por ejemplo, con Authelia, LDAP o basic auth).
5. Accede a `https://arcane.tudominio.com` de forma segura desde cualquier ubicación.
6. Mantén tu sistema actualizado y revisa los logs periódicamente para detectar accesos no autorizados.

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar servicios
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Limpiar y comenzar desde cero
```bash
docker compose down -v  # Elimina contenedores, redes y volúmenes
```

## 📝 Licencia

Este proyecto se basa en [Arcane](https://github.com/JLalib/docker-arcane) que está licenciado bajo la [MIT License](https://github.com/JLalib/docker-arcane/blob/main/LICENSE). La configuración y documentación proporcionada aquí está bajo la [MIT License](https://github.com/JLalib/arcane-docker/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Arcane en Docker: La Interfaz Minimalista que Reemplazará tu Panel de Control Docker](https://genbyte.blogspot.com/2025/10/arcane-en-docker-la-interfaz.html)
