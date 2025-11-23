# TAS6 - Wordpress con docker compose YML
## 1. Título
**Contenerización de una Aplicación React con Docker y Nginx**

## 2. Tiempo de duración
40 minutos

## 3. Fundamentos
La contenerización de aplicaciones es una técnica moderna utilizada para ejecutar software de manera aislada, portable y reproducible. En esta práctica se utilizara Docker, una plataforma que nos permite empaquetar aplicaciones con todas sus dependencias dentro de contenedores ligeros y eficientes. El uso de contenedores garantiza que la aplicación pueda ejecutarse de la misma manera en cualquier sistema operativo, evitando problemas de incompatibilidad.

Un container se basa en una imagen, la cual es una plantilla que contiene el código fuente, librerías necesarias, configuraciones y comandos de inicio. Para construir esta imagen, Docker utiliza un archivo llamado Dockerfile, donde se definen instrucciones como copiar archivos, instalar dependencias, ejecutar scripts o definir un servidor web.

En esta práctica se trabaja con una aplicación React, la cual se compila mediante Node.js para generar una carpeta /build. Esta carpeta contiene la versión optimizada del frontend lista para producción. Además, para que el frontend pueda funcionar correctamente, requiere un backend mock o simulado que responde a las peticiones HTTP. Para este propósito se utiliza una API falsa disponible en un repositorio externo. La comunicación entre frontend y backend se realiza mediante HTTP.

## 4. Conocimientos previos
- Uso básico de comandos Linux: cd, ls, mkdir, docker ps, docker compose up -d
- Conocimientos introductorios de JavaScript y React.
- Conocimiento básico de Node.js.
- Estructura de archivos de un proyecto frontend.

## 5. Objetivos a alcanzar
- Implementar contenedores Docker para una aplicación frontend basada en React.
- Configurar Nginx como servidor web dentro de un contenedor.
- Manipular archivos de configuración como Dockerfile.
- Ejecutar contenedores y exponer puertos para acceso desde el navegador.
- Integrar un backend simulado usando contenedores o ejecución local.
- Validar el funcionamiento final del frontend en un contenedor.

## 6. Equipo necesario
- Docker Desktop 
- Editor de texto 
- Navegador 

## 7. Material de apoyo
- Documentación oficial de React: https://react.dev
- Guía de la asignatura (proporcionada por el docente).
- Dockerfile reference: https://docs.docker.com/engine/reference/builder/

## 8. Procedimiento

#### Paso 1: Clonar el repositorio del frontend y backend

```powershell
git clone https://github.com/Daviddotcoms/suda-frontend-s6
git clone https://github.com/Daviddotcoms/mockAPI
```

![Figura 8-1.](img/Screenshot%202025-11-22%20210735.png)

#### Paso 2: Crear el archivo Dockerfile
Crear un archivo llamado Dockerfile en la raiz del proyecto frontend con el siguiente contenido:

```Dockerfile
# 1. Construcción
FROM node:18 AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# 2. Servir la aplicación con Nginx
FROM nginx:stable-alpine

COPY --from=build /app/build /usr/share/nginx/html

# Copiar config personalizada de Nginx (opcional)

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

![Figura 8-3.](img/Screenshot%202025-11-22%20212832.png)

#### Paso 3: Construir la imagen Docker
En Docker ejecutar el siguiente comando: 
```powershell
docker build -t suda-frontend .
```

![Figura 8-1.](img/Screenshot%202025-11-22%20210620.png)

#### Paso 4: Ejecutar el contenedor
Ejecutar: 
```powershell
docker run -d -p 3000:80 --name suda-frontend-container suda-frontend
```

![Figura 8-1.](img/Screenshot%202025-11-22%20210907.png)

#### Paso 5: Abrir la app en el navegador
Abrir: 
```powershell
http://localhost:3000
```

![Figura 8-1.](img/Screenshot%202025-11-22%20211001.png)


## 9. Resultados esperados
La práctica ha demostrado satisfactoriamente la contenerización de una aplicacion React con Docker

- El contenedor debe ejecutarse correctamente mostrando la aplicación React.
- Nginx debe servir el contenido estático desde el contenedor.
- El frontend debe comunicarse correctamente con el backend simulado.
- El estudiante debe visualizar en el navegador la interfaz completa del proyecto.

## 10. Bibliografía
- Docker Inc. (2024). Docker Documentation. https://docs.docker.com
- Nginx Inc. (2023). Nginx Documentation. https://nginx.org
- Docker Inc. (2023). Dockerfile Reference. https://docs.docker.com/reference/dockerfile/