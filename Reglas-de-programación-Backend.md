Este documento define las reglas esenciales de programación que deben
cumplirse en el desarrollo del proyecto backend en NestJS.

Si alguien realiza un *push* que no siga estas reglas (o la guía de
estilo con Prettier), deberá ser remitido inmediatamente a esta
documentación.

El objetivo es mantener consistencia, tipado fuerte, arquitectura clara
y código profesional.

------------------------------------------------------------------------

# 📌 Estructura Oficial del Proyecto

Toda nueva funcionalidad debe respetar la siguiente estructura:

```
src/
├── auth/               # módulo de autenticación (JWT, guards, strategies)
│   ├── dto/            # DTOs de autenticación
│   ├── guards/         # guards de rutas
│   └── strategies/     # estrategias de Passport
├── common/
│   └── decorators/     # decoradores personalizados
├── database/           # seed service y configuración de base de datos
└── <entidad>/          # un módulo por entidad (ej: users, videogames)
    ├── dto/            # Data Transfer Objects
    ├── entities/       # entidades TypeORM
    ├── <entidad>.controller.ts
    ├── <entidad>.module.ts
    └── <entidad>.service.ts
```

⚠️ Cada entidad nueva debe tener obligatoriamente:

-   Entity
-   DTOs (según necesite)
-   Service
-   Controller
-   Module

------------------------------------------------------------------------

# 📌 Reglas Generales

-   Todo el proyecto debe usar TypeScript.
-   Todas las funciones y métodos deben definir tipo de parámetros y tipo de retorno.
-   Toda variable de entorno debe estar en `.env`.
-   No hardcodear URLs, secrets ni configuraciones.
-   El código debe pasar Prettier y ESLint antes de hacer commit.
-   Todo push debe hacerse mediante Pull Request.
-   Nombres en inglés (clases, funciones, variables, archivos).
-   Los archivos se nombran en `kebab-case` (ej: `create-user.dto.ts`).
-   Las importaciones se agrupan en bloques: primero externas (librerías), luego internas (del proyecto), separadas por un comentario o línea en blanco.
-   Importaciones en orden alfabético dentro de cada bloque.
-   No usar `any` explícito salvo casos justificados; el linter lo permite pero se debe evitar.
-   Toda contraseña debe ser hasheada con `bcrypt` antes de persistirse.

------------------------------------------------------------------------

# 📌 Reglas para Entidades

-   Usar los decoradores de TypeORM: `@Entity`, `@Column`, `@PrimaryGeneratedColumn`, etc.
-   El nombre de la tabla en `@Entity('nombre')` debe estar en `snake_case` plural.
-   Todas las propiedades deben estar tipadas.
-   Las relaciones (`@OneToMany`, `@ManyToOne`, etc.) deben declararse explícitamente.
-   No incluir lógica de negocio dentro de la entidad.
-   Respetar el diagrama de clases previamente realizado.

------------------------------------------------------------------------

# 📌 Reglas para DTOs

-   Usar `class-validator` para todas las validaciones (`@IsString`, `@IsEmail`, `@IsNotEmpty`, etc.).
-   El DTO de creación define la estructura completa del objeto.
-   El DTO de actualización debe extender el de creación usando `PartialType`:
    ```typescript
    export class UpdateUserDto extends PartialType(CreateUserDto) {}
    ```
-   Deben ser estrictamente tipados; no usar `any`.
-   Nombre en `PascalCase` con sufijo `Dto` (ej: `CreateUserDto`).

------------------------------------------------------------------------

# 📌 Reglas para Services

-   Deben ser clases decoradas con `@Injectable()`.
-   Inyectar el repositorio TypeORM mediante `@InjectRepository`.
-   Todos los métodos deben ser `async` si realizan operaciones de I/O.
-   Retornos explícitos con tipo definido (ej: `Promise<User>`).
-   Nunca exponer la contraseña en los retornos; usar `Omit<User, 'password'>`.
-   Lanzar excepciones HTTP apropiadas (`NotFoundException`, `ConflictException`, etc.).
-   El service solo se ocupa de la lógica referente a su propia entidad.
-   No acceder directamente al request/response de HTTP.

------------------------------------------------------------------------

# 📌 Reglas para Controllers

-   Deben ser clases decoradas con `@Controller('ruta')`.
-   Cada endpoint debe tener su decorador HTTP correspondiente (`@Get`, `@Post`, `@Patch`, `@Delete`).
-   Usar `@Param`, `@Body`, `@Query` para extraer datos de la solicitud; siempre tipados.
-   Usar `ParseIntPipe` al recibir IDs numéricos desde `@Param`.
-   Proteger los endpoints con `@UseGuards(JwtAuthGuard)` salvo que sean públicos por diseño.
-   No incluir lógica de negocio; delegar al service.
-   Respetar los roles con `@Roles` + `RolesGuard` cuando aplique.

------------------------------------------------------------------------

# 📌 Reglas para Modules

-   Cada entidad tiene su propio módulo decorado con `@Module`.
-   Registrar la entidad con `TypeOrmModule.forFeature([Entidad])`.
-   Declarar `controllers` y `providers` propios.
-   Exportar el service si otros módulos lo necesitan.
-   El `AppModule` importa los módulos de cada entidad; no contiene lógica de negocio.

------------------------------------------------------------------------

# 📌 Reglas para Guards y Strategies

-   Los guards implementan `CanActivate` de NestJS.
-   `JwtAuthGuard` protege todos los endpoints privados; se aplica a nivel de controlador o método.
-   `RolesGuard` se usa junto al decorador `@Roles` para control de acceso por rol.
-   Las estrategias de Passport se registran como `@Injectable()` y se inyectan en `AuthModule`.
-   El payload del JWT debe incluir como mínimo `sub` (id del usuario) y `role`.

------------------------------------------------------------------------

# 📌 Reglas para Autenticación

-   Usar `@nestjs/jwt` y `@nestjs/passport` con estrategia `passport-jwt`.
-   El secret y la expiración del JWT se leen desde `.env` (`JWT_SECRET`, `JWT_EXPIRATION`).
-   El endpoint de login devuelve únicamente el `access_token`; nunca la contraseña.
-   Las contraseñas se comparan con `bcrypt.compare`; nunca en texto plano.
-   El guard de JWT debe aplicarse globalmente o por controlador según necesidad.

------------------------------------------------------------------------

# 📌 Reglas para la Base de Datos

-   Motor: **SQLite** mediante `better-sqlite3` + TypeORM.
-   La configuración de TypeORM se centraliza en `AppModule` (`TypeOrmModule.forRoot`).
-   `synchronize: true` solo en desarrollo; en producción usar migraciones.
-   El `SeedService` en `database/` se encarga de poblar datos iniciales; no colocar seeds dentro de los services de entidades.
-   Los seeds deben verificar existencia antes de insertar para ser idempotentes.

------------------------------------------------------------------------

# 📝 Estándares de Nombramiento

| Elemento        | Convención                        | Ejemplo Correcto              |
|-----------------|-----------------------------------|-------------------------------|
| Clases          | PascalCase                        | `UsersService`                |
| Entidades       | PascalCase                        | `Videogame`                   |
| DTOs            | PascalCase + Dto                  | `CreateUserDto`               |
| Variables       | camelCase                         | `accessToken`                 |
| Métodos         | camelCase                         | `findAll`                     |
| Módulos         | PascalCase + Module               | `UsersModule`                 |
| Services        | PascalCase + Service              | `VideogamesService`           |
| Controllers     | PascalCase + Controller           | `ReviewsController`           |
| Guards          | PascalCase + Guard                | `JwtAuthGuard`                |
| Strategies      | PascalCase + Strategy             | `JwtStrategy`                 |
| Decorators      | camelCase (función exportada)     | `roles`                       |
| Archivos        | kebab-case                        | `create-videogame.dto.ts`     |
| Carpetas        | kebab-case plural                 | `videogames`, `dto`           |
| Tablas BD       | snake_case plural                 | `videogames`, `studio_games`  |
| Variables de env| UPPER_SNAKE_CASE                  | `JWT_SECRET`                  |
