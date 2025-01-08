# Auth-service

## Descripción
El microservicio Authentication-Service es el encargado de gestionar la autenticación y autorización de los usuarios dentro de la plataforma TeachMe. Su principal función es garantizar la seguridad en el acceso a los recursos y servicios de la aplicación, proporcionando mecanismos de autenticación basados en tokens. Además, este servicio centraliza la gestión de roles y permisos para los diferentes tipos de usuarios, asegurando una experiencia de usuario segura y fluida.

Funciones principales del Auth-Service:
- **Registro de Usuarios**: Permite a nuevos usuarios registrarse en la plataforma mediante el suministro de información básica como correo y contraseña.
- **Inicio de Sesión**: Autentica a los usuarios mediante credenciales y genera tokens de acceso (JWT) para sesiones seguras.
- **Gestión de Roles y Permisos**: Administra los niveles de acceso y permisos de los usuarios en base a sus roles asignados.
- **Cierre de Sesión**: Invalida tokens activos para cerrar sesiones de forma segura.

## Nivel de acabado y evidencias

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
| Despliegue en la nube           | [Página web](http://40.78.109.31:8080/)                                                                                                                                                                                                                                                                                                        |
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

### Evidencias características básicas:
1. **Frontend**:
   - Debe tener un frontend que permita realizar todas las operaciones de la API. Esto se evidencia en el video de demostración.

2. **Despliegue en la nube**:
   - El microservicio a sido desplegado en **Azure Kubernete**, debido a su rendimiento óptimo, escalabilidad y seguridad.

3. **Documentación de API**:
   - Se utiliza Swagger para documentar todas las operaciones de la API, incluyendo peticiones y respuestas.

4. **Persistencia**:
   - Se ha utilizado MongoDB Atlas como base de datos no SQL.
![MongoDB Atlas](https://github.com/user-attachments/assets/a9da0e5e-f082-4480-af36-84f69e26a384)

5. **Validación de datos**:
   - Para la validación los datos de un usuario, se a creado una clase llamada `UserValidator.java`, ubicado en `src\main\java\us\cloud\teachme\auth_service\model\UserValidator.java`, en esta se define el método `validate(@NonNull Object target, @NonNull Errors errors)` que es el encargado de comprobar si el email es válido.

6. **Gestión del código fuente e integración continua**:
   - El código se gestiona en el repositorio GitHub: `TeachMe-CloudUS/teachme-auth-service`, con una estructura de ramas basada en GitFlow  (master, hotfix, release, develop y feature).
   - Se utiliza **GitHub Actions** para integración continua, configurado en `.github/workflows` con los archivos `docker-deploy.yml` y `testing.yml`.
![Workflows](https://github.com/user-attachments/assets/3077fa94-5e64-4833-9087-f1abf4b4c424)

7. **Imagen Docker del proyecto**:
   - Se puede encontrar un archivo Dockerfile en la raíz del proyecto. Este es un archivo de texto plano con un conjunto de instrucciones que Docker utiliza para construir una imagen.
![Dockerfile Image](https://github.com/user-attachments/assets/93ac84e9-f2b4-4df6-9d47-661a2fd3b513)

8. **Pruebas de componente**:
   - Todas las pruebas realizadas se pueden encontrar en:
`src/test/java/us/cloud/teachme/auth_service/controller/AuthControllerTest.java`
`src/test/java/us/cloud/teachme/auth_service/controller/UserControllerTest.java`
![test backend](https://github.com/user-attachments/assets/8eb79a5a-bafa-43c8-96e7-b13e9b47d6a0)

### Evidencias características avanzadas:

1. **Frontend con rutas y navegación**:
   - En el proyecto de frontend, en el archivo situado en la dirección `\src\constant\routes.ts` se encuentran declaradas todas las rutas. En concreto, se encuentra la ruta `/login` que te redirige al login y `/signup` que te redirige al sign up.
![rutas frontend](https://github.com/user-attachments/assets/edd5207c-1f84-41df-b82d-9d4c0290cad3)

2. **Pruebas de interfaz de usuario**:
   - Las pruebas de interfaz de usuario se han realizado mediante la herramienta Selenium. Se puede comprobar en `\src\tests\Auth.test.ts`.
![test de frontend](https://github.com/user-attachments/assets/d2593a93-c3d7-4777-8c2c-4e567f7d5900)

3. **Swagger**:
   - Se ha utilizado la API de Swagger desde el backend. Puede encontrarse su configuración en: `src/main/java/us/cloud/teachme/auth_service/config/OpenApiConfig.java`. Además, para que registre las diferentes APIs, se añade al `AuthController.java` el `@Tag()` de `io.swagger.v3.oas.annotations.tags.Tag`.
En el frontend se encuentra la llamada en `\src\pages\Swagger.tsx`. Asimismo, es accesible desde el botón agregado en frontend, visualizándose de la siguiente manera:
![imagen](https://github.com/user-attachments/assets/447c1a53-d05c-4475-9fe8-cd0a1ff067d8)