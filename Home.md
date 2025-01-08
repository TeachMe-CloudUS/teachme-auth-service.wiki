# Auth-service

## Descripción
El microservicio Authentication-Service es el encargado de gestionar la autenticación y autorización de los usuarios dentro de la plataforma TeachMe. Su principal función es garantizar la seguridad en el acceso a los recursos y servicios de la aplicación, proporcionando mecanismos de autenticación basados en tokens. Además, este servicio centraliza la gestión de roles y permisos para los diferentes tipos de usuarios, asegurando una experiencia de usuario segura y fluida.

Funciones principales del Auth-Service:
- **Registro de Usuarios**: Permite a nuevos usuarios registrarse en la plataforma mediante el suministro de información básica como correo y contraseña.
- **Inicio de Sesión**: Autentica a los usuarios mediante credenciales y genera tokens de acceso (JWT) para sesiones seguras.
- **Gestión de Roles y Permisos**: Administra los niveles de acceso y permisos de los usuarios en base a sus roles asignados.
- **Cierre de Sesión**: Invalida tokens activos para cerrar sesiones de forma segura.

## Nivel de acabado y evidencias

Pretendemos optar al nivel 10.

El microservicio **Authentication-Service** incluye todas las funcionalidades necesarias para garantizar una experiencia segura y eficiente. A continuación, se describen los niveles de acabado alcanzados:

### Funcionalidades básicas:

Se ha implementado un sistema **CRUD** completo, que permite gestionar la autenticación de los usuarios de manera eficiente:
- **GET**: Permite consultar a las personas autenticadas en la aplicación, así como obtener una persona específica mediante su identificador.
- **POST**: El administrador puede crear un nuevo usuario indicando campos como email, password.
- **UPDATE**: Permite actualizar a un usuario existente, ya sea para actualizar password.
- **DELETE**: Permite realizar la eliminación de un usuario.

### Características básicas:
- Implementación de la API REST con validaciones para todas las operaciones.
- Creación de contenedores Docker y despliegue en entornos productivos.
- Pruebas unitarias y de integración que aseguran la correcta operación de cada componente.
- Persistencia con base de datos NoSQL mediante MongoDB Atlas.
- Validación de campos.
- Integración continua configurada mediante GitHub Actions para automatizar pruebas y despliegues.
- Health Check configurado para monitorizar el estado del servicio.

### Características avanzadas:
- **Autenticación segura**: Uso de JWT para garantizar la seguridad y la verificación de los tokens.
- **Consumo de APIs externas**: Se integra el servicio de envío de correos mediante SendGrid.
- **Documentación API**: Uso de Swagger (OpenAPI) para proporcionar una documentación detallada de todas las operaciones disponibles.

### Extras de la aplicación:
- **Frontend común**: Desarrollo de un frontend unificado para facilitar la interacción de los usuarios.

### Evidencias (formato tabla)
| **Requisito**                   | **Evidencia**                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| API REST                        | [Código de los controladores](https://github.com/TeachMe-CloudUS/teachme-auth-service/tree/master/src/main/java/us/cloud/teachme/auth_service/controller)                                                                                                                                                                                        |
| Autenticación                   | [JWTAuthenticationFilter](https://github.com/TeachMe-CloudUS/teachme-auth-service/blob/master/src/main/java/us/cloud/teachme/auth_service/filters/JwtAuthenticationFilter.java) y [SecurityConfig](https://github.com/TeachMe-CloudUS/teachme-auth-service/blob/master/src/main/java/us/cloud/teachme/auth_service/config/SecurityConfig.java) |
| Frontend                        | [Repositorio](https://github.com/TeachMe-CloudUS/teachme-frontend)                                                                                                                                                                                                                                                                             |
| Despliegue en la nube           | [Página web](http://40.78.109.31:8080/) y [Configuración base](https://github.com/TeachMe-CloudUS/k8s-deployment-guide/tree/main/minikube)                                                                                                                                                                                                                                                                                                       |
| Versionado                      | [Código de los controladores](https://github.com/TeachMe-CloudUS/teachme-auth-service/tree/master/src/main/java/us/cloud/teachme/auth_service/controller)                                                                                                                                                                                        |
| Documentación de la API         | [Documentación](https://github.com/TeachMe-CloudUS/teachme-auth-service/wiki)                                                                                                                                                                                                                                                                  |
| MongoDB                         | [Código de los Repository encargados de conectarse](https://github.com/TeachMe-CloudUS/teachme-auth-service/tree/master/src/main/java/us/cloud/teachme/auth_service/repository)                                                                                                                                                                |
| Validación de los datos         | [UserValidator](https://github.com/TeachMe-CloudUS/teachme-auth-service/blob/master/src/main/java/us/cloud/teachme/auth_service/model/UserValidator.java)                                                                                                                                                                                          |
| Gestión de código               | [Gestión de código](https://github.com/TeachMe-CloudUS/teachme-auth-service/tree/master/.github/workflows)                                                                                                                                                                                                                                     |
| Imagen Docker                   | [Imagen Docker](https://github.com/TeachMe-CloudUS/teachme-auth-service/pkgs/container/teachme-auth-service)                                                                                                                                                                                                                                                |
| Pruebas                         | [Testing](https://github.com/TeachMe-CloudUS/teachme-auth-service/tree/master/src/test/java/us/cloud/teachme/auth_service)                                                                                                                                                                                                                     |
| Frontend con rutas y navegación | [Rutas de navegación](https://github.com/TeachMe-CloudUS/teachme-frontend/blob/main/src/App.tsx)                                                                                                                                                                                                                                               |
| Pruebas de interfaz             | [Pruebas en el frontend](https://github.com/TeachMe-CloudUS/teachme-frontend/tree/main/src/tests)                                                                                                                                                                                                                                                             |
| Consumo de API externa          | [MailService](https://github.com/TeachMe-CloudUS/teachme-auth-service/blob/master/src/main/java/us/cloud/teachme/auth_service/service/MailService.java)                                                                                                                                                                                                                          |
| Autenticación JWT               | [JwtService](https://github.com/TeachMe-CloudUS/teachme-auth-service/blob/master/src/main/java/us/cloud/teachme/auth_service/service/JwtService.java), [JWTAuthenticationFilter](https://github.com/TeachMe-CloudUS/teachme-auth-service/blob/master/src/main/java/us/cloud/teachme/auth_service/filters/JwtAuthenticationFilter.java) y [SecurityConfig](https://github.com/TeachMe-CloudUS/teachme-auth-service/blob/master/src/main/java/us/cloud/teachme/auth_service/config/SecurityConfig.java)                                                                                                                                                                                                               |
| Circuit Breaker                 | [CircuitBreakerConfiguration (API Gateway)](https://github.com/TeachMe-CloudUS/teachme-api-gateway/blob/master/src/main/java/us/cloud/teachme/gateway/config/CircuitBreakerConfiguration.java)                                                                                                                                                                             |
| Throttling                      | [RateLimiterConfig (API Gateway)](https://github.com/TeachMe-CloudUS/teachme-api-gateway/blob/master/src/main/java/us/cloud/teachme/gateway/config/RateLimiterConfig.java)                                                                                                                                                                                       |

**Swagger**:
   - Se ha utilizado la API de Swagger desde el backend. Puede encontrarse su configuración en: `src/main/java/us/cloud/teachme/auth_service/config/OpenApiConfig.java`. Además, para que registre las diferentes APIs, se añade al `AuthController.java` el `@Tag()` de `io.swagger.v3.oas.annotations.tags.Tag`.
En el frontend se encuentra la llamada en `\src\pages\Swagger.tsx`. Asimismo, es accesible desde el botón agregado en frontend, visualizándose de la siguiente manera:
![imagen](https://github.com/user-attachments/assets/447c1a53-d05c-4475-9fe8-cd0a1ff067d8)