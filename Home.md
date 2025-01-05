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

### Detalles adicionales:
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

7. **