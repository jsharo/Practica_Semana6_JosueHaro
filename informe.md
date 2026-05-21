# Práctica N°6: Wordpress con docker comspose YML

## 1. Título
Despliegue Automatizado de un entorno Web con WordPress, MySQL y phpMyAdmin utilizando Docker Compose YML.

## 2. Tiempo de duración
60 minutos

## 3. Fundamentos

La contenerización ha revolucionado por completo el ciclo de vida del desarrollo de software, solucionando de raíz el clásico 
dilema de "en mi máquina funciona". Sin embargo, las aplicaciones del mundo real rara vez operan de manera aislada; por el contrario, requieren 
complejas arquitecturas distribuidas que involucran interfaces de usuario (frontend), sistemas de backend, bases de datos, sistemas de 
almacenamiento en caché y colas de mensajes (GeeksforGeeks, 2025). Administrar esta suite de herramientas de forma individual mediante 
comandos tradicionales como `docker run` representa un desafío insostenible a nivel de mantenimiento de scripts, control de variables de 
entorno y asignación manual de direccionamiento de red (GeeksforGeeks, 2025).

Para resolver esta problemática surge Docker Compose, un orquestador especializado para entornos de desarrollo local e implementaciones 
en un solo host que permite declarar toda la infraestructura como código dentro de un único archivo estructurado en formato 
YAML (GeeksforGeeks, 2025). El archivo de configuración `docker-compose.yml` actúa como el mapa arquitectónico de la aplicación, el cual se 
divide principalmente en tres capas o componentes esenciales que interactúan dinámicamente entre sí (GeeksforGeeks, 2025):

1. **Servicios (Capa Informática):** Define los contenedores individuales que integran el ecosistema de la aplicación (GeeksforGeeks, 2025). 
Cada servicio especifica su imagen base correspondiente de Docker Hub, variables de entorno para contraseñas, mapeo de puertos públicos y 
privados, y dependencias operativas (GeeksforGeeks, 2025).
2. **Redes (Capa de Comunicación):** Establece canales aislados y seguros para que los contenedores interactúen entre sí. La gran ventaja 
de estas redes personalizadas es que activan un sistema de DNS interno administrado por Docker, el cual resuelve de forma automática 
el nombre de un servicio directamente a la dirección IP interna de su contenedor, abstrayendo al administrador de gestionar direcciones 
IP dinámicas (GeeksforGeeks, 2025).
3. **Volúmenes (Capa de Persistencia):** Permite el almacenamiento persistente de la información que sobrevive al ciclo de vida de los 
contenedores. Es vital distinguir entre un montaje de enlace (*bind mount*), que sincroniza en tiempo real un directorio físico local con 
el contenedor para desarrollo dinámico, y los volúmenes con nombre (*named volumes*), que son gestionados de forma nativa y aislada por el 
motor de Docker para resguardar la información crítica de las bases de datos de accesos externos o eliminaciones 
accidentales (GeeksforGeeks, 2025).

Adicionalmente, en la orquestación avanzada de servicios cobra vital importancia el control de dependencias mediante la directiva `depends_on`. 
Por defecto, Docker Compose inicia los contenedores en paralelo; no obstante, una base de datos requiere preciados segundos para inicializar 
sus procesos internos antes de aceptar conexiones (GeeksforGeeks, 2025). El uso correcto de condiciones de dependencia evita errores tempranos 
de conexión en el servidor web, garantizando la estabilidad inicial del entorno (GeeksforGeeks, 2025).

<div align="center">
  <img src="https://github.com/user-attachments/assets/f9bb3527-89b9-4de9-8b1e-1ce2d079a855" width="400px" alt="Diagrama Conceptual de Arquitectura Docker Compose" />
  <p><em>Figura 3-1. Capas y componentes esenciales de la arquitectura de Docker Compose (Servicios, Redes y Volúmenes).</em></p>
</div>

## 4. Conocimientos previos
Para realizar esta práctica se requiere dominar los siguientes temas:
- Comandos básicos de administración de sistemas Linux/Ubuntu.
- Sintaxis y reglas de estructuración del lenguaje de serialización YAML (indentación por espacios, clave-valor y declaración de listas).
- Conceptos fundamentales de virtualización ligera y contenedores Docker.

## 5. Objetivos a alcanzar
- Construir un archivo de configuración `docker-compose.yml` utilizando de manera correcta el formato YML y respetando la indentación jerárquica.
- Estructurar e interconectar de forma exitosa 3 servicios: WordPress, MySQL y phpMyAdmin.
- Definir una red aislada con el controlador *bridge* para habilitar el descubrimiento mutuo de servicios mediante DNS interno.
- Configurar un volumen local administrado para asegurar la persistencia de datos del motor de base de datos de manera independiente al 
  ciclo de vida del contenedor.

## 6. Equipo necesario
- Computadora.
- Docker Desktop.
- Emulador de terminal avanzada Warp configurado y enlazado al entorno de Ubuntu.

## 7. Material de apoyo
- Video de clase de docker compose y YML.
- Artículo técnico especializado de GeeksforGeeks: *Docker Compose YAML Explained*.
- Cheat sheet de comandos esenciales de Docker.

## 8. Procedimiento

**Paso 1:** Abrir la terminal Warp en el entorno de Ubuntu y crear una carpeta dedicada de forma exclusiva para el laboratorio de la Semana 6 
con el fin de mantener el orden de los archivos. Navegar inmediatamente dentro de ella:
mkdir Practica_Semana6 && cd Practica_Semana6

**Paso 2:** Crear un archivo de configuración vacío denominado exactamente docker-compose.yml utilizando el comando touch:
touch docker-compose.yml

**Paso 3:** Abrir el archivo recién creado con el editor de texto nativo Nano para proceder a estructurar la receta de infraestructura:
nano docker-compose.yml

**Paso 4:** Escribir el código estructurado en formato YML cuidando rigurosamente que cada jerarquía tenga dos espacios de indentación 
y definir los 3 servicios con sus correspondientes variables de entorno, redes y volúmenes:
version: "3.8"

services:
  # Servicio 1: Base de datos MySQL
  db_mysql:
    image: mysql:8.0
    container_name: mysql_container
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=root_password
      - MYSQL_DATABASE=wordpress_db
      - MYSQL_USER=wp_user
      - MYSQL_PASSWORD=wp_password
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wp_network

  # Servicio 2: Servidor Web WordPress
  wordpress:
    image: wordpress:latest
    container_name: wordpress_container
    restart: always
    ports:
      - "8080:80"
    environment:
      - WORDPRESS_DB_HOST=db_mysql:3306
      - WORDPRESS_DB_USER=wp_user
      - WORDPRESS_DB_PASSWORD=wp_password
      - WORDPRESS_DB_NAME=wordpress_db
    networks:
      - wp_network

  # Servicio 3: Administrador Gráfico phpMyAdmin
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin_container
    restart: always
    ports:
      - "8090:80"
    environment:
      - PMA_HOST=db_mysql
    networks:
      - wp_network

# Definición global de volúmenes persistentes
volumes:
  db_data:
    driver: local

# Definición global de redes aisladas
networks:
  wp_network:
    driver: bridge


**Paso 5:** Ejecutar el comando inicial de despliegue en segundo plano: docker-compose up -d. Al ejecutarlo, se identificó un error de sistema 
debido a que la distribución aislada de WSL 2 no lograba comunicarse con el motor de Docker de la máquina anfitriona.

**Paso 6:** Para resolver el error se abrió la aplicacion Docker Destop.

**Paso 7: ** Regresar a la terminal Warp y aplicar el comando de orquestación para iniciar la descarga automatizada de las imágenes y 
la creación de la red y el volumen:


## 9. Resultados esperados

Al finalizar la ejecución automatizada del archivo YML, se obtienen tres contenedores estables corriendo de forma aislada en segundo plano. 
Los resultados se validan abriendo un navegador web local y accediendo de forma independiente a cada plataforma expuesta:
 
1. **Interfaz de wordpress:** http://localhost:8080

<img src="interfaz-wordpress.png" width="800px" alt="Descripción de la captura" />

2. **Interfaz de phpMyAdmin** http://localhost:8090

<img src="interfaz-phpMyAdmin.png" width="800px" alt="Descripción de la captura" />

## 10. Bibliografía
GeeksforGeeks. (2025). Explicación de Docker Compose YAML: Un análisis en profundidad de la configuración. GeeksforGeeks. 
	https://www.geeksforgeeks.org/devops/docker-compose-yaml-explained-a-deep-dive-into-configuration/
