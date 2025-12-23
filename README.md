# Curso de Docker

En este curso abarcaremos los conceptos y nociones basicas relacionadas a Docker.

![Ciclo de Vida](docker-cicle-1.png)

## Comandos Basicos Utiles
```bash
docker run -it -d --rm -p <host_port>:<container_port> --name <container_name> <image_name>
```
En donde:
- `-d - detached` -- Ejecutar en segundo plano.
- `--rm - remove` -- Se eliminará automaticamente al detenerse.
- `-p - port` -- Publicación de puertos.
- `-it - (interactive) (TTY)` -- Si la imagen o contenedor da respuestas, esto permite verlas.

## Imagenes

### Crear una imagen a partir de un Dockerfile
```bash
docker build -t <image_name> . 
```

### Eliminar una imagen
```bash
docker rmi <image_name>
```

### Eliminar imagenes que no son usadas
```bash
docker image prune
```

### Buscar imagenes con un filtro
```bash
docker images --filter-reference='<regular_expresion_or_text>'
```

### Eliminar todas las imagenes
```bash
docker rmi -f $(docker images -aq)
```

## Contenedores

### Crea un contenedor
```bash
docker run --name <container_name> <image_name>
```

### Crea un contenedor y publicar puertos
```bash
docker run -p <host_port>:<container_port> --name <container_name> <image_name>
```

### Crea un contenedor y correr en segudno plado (detach)
```bash
docker run -d --name <container_name> <image_name>
```

### Iniciar o parar un contenedor
```bash
docker start|stop <container_name> (or <container_id>)
```

### Eliminar un contenedor
```bash
docker rm <container_name>
```

### Abrir una terminal dentro del contenedor
```bash
docker exec -it <container_name> bash (or sh)
```

### Crear un contenedor volumen
```bash
docker run -v ./<local_path>:/<container_path> <container_name>
```

## Docker Compose

Es un archivo que sirve como orquestador de contenedores.

Estructura:

```yaml
version: '3.7'

services:
  backend:
    image: backend
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - 5000:5000
  frontend:
    image: frontend
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - 4200:4200
    depends_on:
      - backend
```

## Crear imagenes del Docker Compose
```bash
docker compose build
```

## Crear contenedor
```bash
docker compose up
```

## Crear e iniciar los contenedores (con detach)
```bash
docker compose up -d
```

## Crear e iniciar los contenedor forzando las reconstrucción de imagenes
```bash
docker compose up -d --build
```

## Para y eliminar los servicios ⚠️
```bash
docker compose down
```

## Para y eliminar los servicios con volumenes ⚠️
```bash
docker compose down -v
```

## Ver los logs de los servicios (-f es follow)
```bash
docker compose logs -f
```

## Ver los logs de un servicio (-f es follow)
```bash
docker compose logs -f <service_name>
```

## Reiniciar servicios
```bash
docker compose restart
```

## Ejecutar comando a un servicio
```bash
docker compose exec <service_name> bin/bash 
```

## Validar la sintaxis de mi `docker-compose.yml` no tiene errores
```bash
docker compose config
```
