# **Informe: Implementación de un Entorno de Desarrollo con Docker para una Aplicación Django**

**Autor:** Joaquin Aguilar
**Fecha:** 2025-10-07

## **1. Introducción**

El presente informe detalla el proceso de configuración de un entorno de desarrollo contenerizado para una aplicación web basada en el framework Django. La utilización de Docker y Docker Compose se ha elegido como estrategia para garantizar la portabilidad, consistencia y reproducibilidad del entorno a través de diferentes sistemas y etapas del ciclo de vida del software (desarrollo, pruebas y producción).

Se abordará la creación de una imagen de Docker personalizada para la aplicación Django, la orquestación de servicios (base de datos PostgreSQL y servidor web) mediante Docker Compose, y la configuración necesaria para la interconexión de los contenedores.

## **2. Objetivos**

*   **Estandarizar el entorno de desarrollo:** Crear un entorno de desarrollo que sea idéntico para todos los miembros del equipo, eliminando el problema de "en mi máquina funciona".
*   **Aislar dependencias:** Encapsular la aplicación y sus dependencias (incluyendo la base de datos) en contenedores aislados.
*   **Facilitar el despliegue:** Simplificar el proceso de despliegue de la aplicación en entornos de producción.
*   **Documentar el proceso:** Generar una guía clara y reproducible para la configuración del entorno.

## **3. Metodología y Desarrollo**

El proceso se dividió en las siguientes fases:

### **3.1. Inicialización del Proyecto Django**

Se partió de un proyecto Django estándar, creado con el siguiente comando:
```bash
django-admin startproject myproject
```

### **3.2. Definición de Dependencias**

Se creó un archivo `requirements.txt` para listar las bibliotecas de Python necesarias para el proyecto.
```
Django==5.2.7
djangorestframework==3.14
dj-database-url==0.5.0
psycopg2-binary
```

### **3.3. Creación de la Imagen de la Aplicación (Dockerfile)**

Se definió un `Dockerfile` para construir la imagen del contenedor de la aplicación. Este archivo instruye a Docker para:
1.  Usar una imagen base de Python.
2.  Establecer un directorio de trabajo.
3.  Instalar las dependencias de Python.
4.  Copiar el código fuente de la aplicación.
5.  Exponer el puerto para el servidor de desarrollo.

```dockerfile
# Usar la imagen oficial de Python
FROM python:3.10-slim

# Establecer el directorio de trabajo dentro del contenedor
WORKDIR /app

# Copiar el archivo de requerimientos y luego instalarlos
COPY requirements.txt /app/
RUN pip install --no-cache-dir -r requirements.txt

# Copiar el resto del proyecto a la carpeta de trabajo
COPY . /app/

# Exponer el puerto 8000 para el servidor Django
EXPOSE 8000

# Comando para ejecutar la aplicación Django
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

### **3.4. Orquestación de Servicios (docker-compose.yml)**

Se utilizó Docker Compose para definir y gestionar los servicios de la aplicación:
*   **Servicio `db`:** Un contenedor ejecutando una base de datos PostgreSQL. Se configuraron las credenciales y un volumen persistente para los datos.
*   **Servicio `web`:** El contenedor de la aplicación Django, construido a partir del `Dockerfile`. Se configuró para que dependa del servicio `db` y se conecte a él a través de una variable de entorno (`DATABASE_URL`).

```yaml
version: '3'

services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: mydatabase
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
    volumes:
      - postgres_data:/var/lib/postgresql/data

  web:
    build: .
    command: python manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/app
    ports:
      - "8000:8000"
    depends_on:
      - db
    environment:
      - DATABASE_URL=postgres://myuser:mypassword@db:5432/mydatabase

volumes:
  postgres_data:
```

### **3.5. Configuración de la Base de Datos en Django**

Se modificó el archivo `settings.py` para que la aplicación Django se conecte a la base de datos PostgreSQL proporcionada por el contenedor `db`, utilizando la variable de entorno `DATABASE_URL`.

```python
import os
import dj_database_url

DATABASES = {
    'default': dj_database_url.config(default=os.getenv('DATABASE_URL'))
}
```

## **4. Resultados**

Al ejecutar el comando `docker-compose up`, se construyeron y levantaron exitosamente los contenedores definidos. La aplicación Django fue accesible en `http://localhost:8000`, demostrando una correcta comunicación entre el contenedor `web` y el contenedor `db`.

![Resultado de `docker-compose up`](https://raw.githubusercontent.com/JoaquiinAguilar/Docker_Django/main/img/dockerCompose.png)

Posteriormente, se ejecutaron las migraciones de la base de datos con el comando `docker-compose run web python manage.py migrate`, inicializando el esquema de la base de datos de manera satisfactoria.

![Resultado de las migraciones](https://raw.githubusercontent.com/JoaquiinAguilar/Docker_Django/main/img/migrations.png)

## **5. Conclusión**

La implementación de Docker y Docker Compose en el proyecto Django ha resultado en un entorno de desarrollo robusto, portátil y fácil de gestionar. Se han cumplido los objetivos de estandarización y aislamiento, sentando una base sólida para futuras fases de desarrollo y para un despliegue simplificado en producción.

La metodología empleada demuestra ser un estándar de facto en la industria del desarrollo de software moderno, y su adopción representa una mejora significativa en el flujo de trabajo del proyecto.