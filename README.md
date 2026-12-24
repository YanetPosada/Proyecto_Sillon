# Sillón · Backend 

API REST multi-inquilino en Java 17 y Spring Boot para barberías y salones de belleza: gestión de agenda sin cruces, catálogo público, reservas en línea, pagos y suscripciones con Stripe, recordatorios con IA y chatbot con escalamiento y regla anti-promesas.

Proyecto desarrollado por **Yanet Posada**.

## Despliegue en producción

Pendiente de despliegue propio en Render + Supabase.

- Swagger UI local: http://localhost:8080/swagger-ui.html
- Especificación OpenAPI local: http://localhost:8080/v3/api-docs

### Guía rápida para desplegar en Render con Supabase

1. **Base de datos en Supabase (PostgreSQL)**: crea un proyecto y copia la cadena de conexión Session Pooler. Formato para `SPRING_DATASOURCE_URL`:
   `jdbc:postgresql://<host>.pooler.supabase.com:5432/postgres?sslmode=require`
2. **Servicio Web en Render**: conecta este repositorio como Web Service con runtime Docker, usando el `Dockerfile` de la raíz. Configura las variables de entorno de la tabla de abajo.
3. **Webhook en Stripe (modo prueba)**: agrega el endpoint `https://<tu-app>.onrender.com/api/pagos/webhook` con los eventos `checkout.session.completed` y `customer.subscription.deleted`.

## Cómo correrlo en local

### Requisitos

- Java 17
- MySQL 8 en `localhost:3306`
- Maven Wrapper incluido (`mvnw.cmd`)

### Configuración

1. Copia la plantilla como archivo local, ignorado por Git:

   Copy-Item secrets.example.properties secrets.properties

2. Completa tus claves de prueba en `secrets.properties`.
3. Arranca la aplicación:

   .\mvnw.cmd spring-boot:run

4. Ejecuta las pruebas:

   .\mvnw.cmd clean test

5. Prueba con Postman importando la colección y los entornos de la carpeta `postman/`.

## Variables de entorno

| Variable | Uso |
| --- | --- |
| `PORT` | Puerto HTTP del servidor |
| `SPRING_DATASOURCE_URL` | JDBC de MySQL en local o PostgreSQL en producción |
| `SPRING_DATASOURCE_USERNAME` | Usuario de la base de datos |
| `SPRING_DATASOURCE_PASSWORD` | Contraseña de la base de datos |
| `JWT_SECRETO` | Secreto para firmar tokens JWT, mínimo 32 caracteres |
| `URL_PUBLICA` | URL base pública para redirecciones de Stripe |
| `STRIPE_CLAVE_SECRETA` | Clave secreta de Stripe en modo prueba |
| `STRIPE_SECRETO_WEBHOOK` | Secreto de firma del webhook de Stripe |
| `STRIPE_PRECIO_PRO` | ID de precio mensual del plan PRO |
| `STRIPE_PRECIO_CREDITOS` | ID de precio del paquete de créditos |
| `GEMINI_LLAVE` | API key de Gemini |

## Endpoints principales

| Módulo | Método y ruta | Acceso | Descripción |
| --- | --- | --- | --- |
| Auth | `POST /api/auth/registro` | Público | Registra salón y dueño |
| Auth | `POST /api/auth/login` | Público | Inicia sesión y devuelve JWT |
| Salón | `GET /api/salon` | DUEÑO | Consulta datos, plan y créditos |
| Salón | `PUT /api/salon/configuracion` | DUEÑO | Actualiza horario e intervalo |
| Servicios | `POST /api/servicios` | DUEÑO | Crea un servicio |
| Servicios | `GET /api/servicios` | DUEÑO, ESTILISTA | Lista servicios del salón |
| Equipo | `POST /api/estilistas` | DUEÑO | Crea un estilista |
| Equipo | `GET /api/estilistas` | DUEÑO | Lista estilistas del salón |
| Clientes | `GET /api/clientes` | DUEÑO | Lista clientes del salón |
| Agenda | `POST /api/citas` | DUEÑO | Agenda una cita confirmada |
| Agenda | `GET /api/citas?fecha=` | DUEÑO, ESTILISTA | Agenda diaria por rol |
| Agenda | `PATCH /api/citas/{id}/estado` | DUEÑO, ESTILISTA | Cambia el estado de la cita |
| IA | `POST /api/citas/{id}/recordatorio` | DUEÑO | Genera recordatorio con IA |
| Público | `GET /api/publico/salones/{slug}` | Público | Catálogo público del salón |
| Público | `GET /api/publico/salones/{slug}/disponibilidad` | Público | Horarios libres reales |
| Público | `POST /api/publico/salones/{slug}/reservas` | Público | Crea una reserva en línea |
| Público / IA | `POST /api/publico/salones/{slug}/chat` | Público | Chatbot con catálogo real |
| Solicitudes | `GET /api/solicitudes` | DUEÑO | Lista solicitudes escaladas |
| Pagos | `POST /api/pagos/suscripcion` | DUEÑO | Checkout para plan PRO |
| Pagos | `POST /api/pagos/creditos` | DUEÑO | Checkout para paquete de créditos |
| Pagos | `POST /api/pagos/webhook` | Stripe | Procesa eventos de pago |
| Admin | `GET /api/admin/salones` | ADMIN | Lista salones de la plataforma |

## Autora

**Yanet Posada** - https://github.com/YanetPosada