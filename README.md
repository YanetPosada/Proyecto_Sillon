# Sillón - Backend

API REST para la gestión de salones de belleza: agenda de citas, estilistas, servicios, clientes y pagos en un solo lugar.

Proyecto desarrollado por **Yanet Posada**.

## Tecnologías

- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Maven
- Swagger / OpenAPI
- Docker
- Postman

## Módulos de la API

- **Autenticación**: registro e inicio de sesión de usuarios.
- **Salones**: administración de los salones registrados.
- **Estilistas**: gestión del personal de cada salón.
- **Servicios**: catálogo de servicios con su precio y duración.
- **Clientes**: registro y consulta de clientes.
- **Citas**: agendamiento y control de citas.
- **Pagos**: registro de pagos asociados a las citas.
- **Público**: endpoints de consulta sin autenticación.
- **Solicitudes de contacto**: mensajes de salones interesados en la plataforma.

## Cómo ejecutarlo en local

1. Clona el repositorio:

   git clone https://github.com/YanetPosada/Proyecto_Sillon.git

2. Crea tu archivo de configuración a partir del ejemplo. En Windows:

   Copy-Item secrets.example.properties secrets.properties

3. Edita `secrets.properties` con los datos de tu MySQL local. Este archivo está ignorado por Git y nunca debe subirse al repositorio.

4. Levanta la aplicación. En Windows:

   .\mvnw.cmd spring-boot:run

5. Abre la documentación interactiva:

   http://localhost:8080/swagger-ui.html

## Pruebas con Postman

En la carpeta `postman/` encuentras la colección `sillon.postman_collection.json` y los entornos de local y producción, listos para importar.

## Autora

**Yanet Posada** - https://github.com/YanetPosada