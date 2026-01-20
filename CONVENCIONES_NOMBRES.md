# Convenciones de Nombres - Backend SaaS

## 1. Archivos y Directorios

### 1.1 Directorios

- **PascalCase** para módulos de dominio: `/Users`, `/Payments`
- **lowercase** para utilidades: `/utils`, `/config`, `/middleware`
- **plural** para colecciones: `/users`, `/subscriptions`

### 1.2 Archivos TypeScript

#### Controllers

```
Patrón: {entity}.controller.ts
Ejemplos:
  - user.controller.ts
  - auth.controller.ts
  - subscription.controller.ts
```

#### Services

```
Patrón: {entity}.service.ts
Ejemplos:
  - user.service.ts
  - email.service.ts
  - payment.service.ts
```

#### Repositories

```
Patrón: {entity}.repository.ts
Ejemplos:
  - user.repository.ts
  - tenant.repository.ts
```

#### DTOs (Data Transfer Objects)

```
Patrón: {entity}.dto.ts
Ejemplos:
  - user.dto.ts
  - auth.dto.ts
  - create-user.dto.ts
```

#### Validators

```
Patrón: {entity}.validator.ts
Ejemplos:
  - user.validator.ts
  - auth.validator.ts
```

#### Routes

```
Patrón: {entity}.routes.ts
Ejemplos:
  - user.routes.ts
  - auth.routes.ts
```

#### Interfaces

```
Patrón: {name}.interface.ts
Ejemplos:
  - repository.interface.ts
  - service.interface.ts
  - user.interface.ts
```

#### Types

```
Patrón: {name}.types.ts
Ejemplos:
  - auth.types.ts
  - common.types.ts
```

#### Middleware

```
Patrón: {function}.middleware.ts
Ejemplos:
  - auth.middleware.ts
  - validation.middleware.ts
  - error-handler.middleware.ts
```

#### Utils

```
Patrón: {function}.util.ts
Ejemplos:
  - date.util.ts
  - string.util.ts
  - encryption.util.ts
```

#### Tests

```
Patrón: {file-name}.test.ts o {file-name}.spec.ts
Ejemplos:
  - user.service.test.ts
  - auth.controller.spec.ts
```

#### Config

```
Patrón: {service}.config.ts o config.ts
Ejemplos:
  - database.config.ts
  - redis.config.ts
  - config.ts
```

## 2. Clases

### 2.1 Nomenclatura General

- **PascalCase** siempre
- Nombres descriptivos y específicos
- Singular para entidades

#### Controllers

```typescript
Patrón: {Entity}Controller
Ejemplos:
  - class UserController
  - class AuthController
  - class SubscriptionController
```

#### Services

```typescript
Patrón: {Entity}Service
Ejemplos:
  - class UserService
  - class EmailService
  - class PaymentService
```

#### Repositories

```typescript
Patrón: {Entity}Repository
Ejemplos:
  - class UserRepository
  - class TenantRepository
```

#### Errors

```typescript
Patrón: {Type}Error
Ejemplos:
  - class ValidationError
  - class NotFoundError
  - class UnauthorizedError
```

#### DTOs

```typescript
Patrón: {Action}{Entity}Dto
Ejemplos:
  - class CreateUserDto
  - class UpdateUserDto
  - class LoginDto
```

#### Validators

```typescript
Patrón: {Entity}Validator
Ejemplos:
  - class UserValidator
  - class AuthValidator
```

## 3. Interfaces

### 3.1 Nomenclatura

- **PascalCase** con prefijo `I`
- Descriptivo del contrato

```typescript
Patrón: I{Name}
Ejemplos:
  - interface IUserRepository
  - interface IEmailService
  - interface IAuthService
  - interface IConfig
  - interface ILogger
```

## 4. Types

### 4.1 Nomenclatura

- **PascalCase**
- Sufijo `Type` si es ambiguo

```typescript
Ejemplos:
  - type UserId = string;
  - type Role = 'admin' | 'user' | 'guest';
  - type PaginationParams = {...}
  - type JwtPayload = {...}
```

## 5. Variables y Constantes

### 5.1 Variables

- **camelCase**
- Nombres descriptivos

```typescript
Ejemplos:
  - const userId = '123';
  - const userEmail = 'test@test.com';
  - let isAuthenticated = false;
  - const createdAt = new Date();
```

### 5.2 Constantes

- **UPPER_SNAKE_CASE** para constantes globales
- **camelCase** para constantes locales

```typescript
Ejemplos globales:
  - const MAX_UPLOAD_SIZE = 10485760;
  - const JWT_EXPIRY = '15m';
  - const DEFAULT_PAGE_SIZE = 20;

Ejemplos locales:
  - const configPath = './config';
  - const defaultTimeout = 3000;
```

### 5.3 Enums

- **PascalCase** para el enum
- **UPPER_CASE** para valores

```typescript
enum UserRole {
  ADMIN = 'admin',
  USER = 'user',
  GUEST = 'guest',
}

enum HttpStatus {
  OK = 200,
  CREATED = 201,
  BAD_REQUEST = 400,
  UNAUTHORIZED = 401,
}
```

## 6. Funciones y Métodos

### 6.1 Nomenclatura

- **camelCase**
- Verbos para acciones
- Prefijos específicos

#### Métodos CRUD

```typescript
Ejemplos:
  - async findById(id: string)
  - async findAll(filter: object)
  - async create(data: CreateDto)
  - async update(id: string, data: UpdateDto)
  - async delete(id: string)
```

#### Getters

```typescript
Patrón: get{Property}
Ejemplos:
  - getUser()
  - getUserById()
  - getActiveSubscriptions()
```

#### Setters

```typescript
Patrón: set{Property}
Ejemplos:
  - setUser()
  - setPassword()
```

#### Validaciones

```typescript
Patrón: is{Condition} | has{Property} | can{Action}
Ejemplos:
  - isAuthenticated()
  - hasPermission()
  - canAccess()
  - isValidEmail()
```

#### Conversiones

```typescript
Patrón: to{Format} | from{Format}
Ejemplos:
  - toJSON()
  - toDto()
  - fromPrisma()
```

#### Handlers

```typescript
Patrón: handle{Event} | on{Event}
Ejemplos:
  - handleError()
  - onUserCreated()
```

## 7. Parámetros y Argumentos

- **camelCase**
- Descriptivos pero concisos

```typescript
Ejemplos:
  - function createUser(userData: CreateUserDto)
  - function sendEmail(to: string, subject: string, body: string)
  - function hashPassword(password: string, rounds: number)
```

## 8. Propiedades de Clase

### 8.1 Públicas

```typescript
class User {
  id: string;
  email: string;
  createdAt: Date;
}
```

### 8.2 Privadas

```typescript
Patrón: private {name}
class UserService {
  private repository: IUserRepository;
  private logger: ILogger;
}
```

### 8.3 Protegidas

```typescript
class BaseService {
  protected repository: IRepository<any>;
}
```

## 9. Módulos y Namespaces

- **PascalCase** para namespaces
- **lowercase** con guiones para carpetas de módulos

```typescript
namespace Auth {
  export class Service {}
  export class Controller {}
}

Carpetas:
  - /auth
  - /user-management
  - /payment-gateway
```

## 10. Base de Datos (Prisma)

### 10.1 Modelos

- **PascalCase**
- Singular

```prisma
model User {
  id    String @id
  email String @unique
}

model Subscription {
  id     String @id
  userId String
}
```

### 10.2 Campos

- **camelCase**

```prisma
model User {
  firstName  String
  lastName   String
  createdAt  DateTime
  tenantId   String
}
```

### 10.3 Relaciones

- Singular para one-to-one y many-to-one
- Plural para one-to-many

```prisma
model User {
  tenant        Tenant @relation(fields: [tenantId])
  subscriptions Subscription[]
}
```

## 11. Environment Variables

- **UPPER_SNAKE_CASE**

```env
DATABASE_URL=
JWT_SECRET=
JWT_EXPIRY=
MAX_UPLOAD_SIZE=
NODE_ENV=
```

## 12. Rutas de API

- **lowercase**
- **kebab-case** para múltiples palabras
- Plural para colecciones

```
/api/v1/users
/api/v1/auth/login
/api/v1/subscriptions
/api/v1/payment-methods
/api/v1/user-profiles
```

## 13. Git Commits

### 13.1 Formato

```
{type}({scope}): {subject}

Tipos:
  - feat: Nueva funcionalidad
  - fix: Corrección de bug
  - refactor: Refactorización
  - docs: Documentación
  - test: Tests
  - chore: Mantenimiento
  - style: Formato

Ejemplos:
  - feat(auth): add JWT refresh token
  - fix(user): resolve email validation bug
  - refactor(service): simplify error handling
```

## 14. Branches

```
Patrón: {type}/{description}

Ejemplos:
  - feature/user-authentication
  - bugfix/email-validation
  - hotfix/security-patch
  - refactor/service-layer
```

## 15. Resumen Rápido

```typescript
// Archivos
user.service.ts
user.controller.ts
user.repository.ts

// Clases
class UserService
class UserController
interface IUserRepository

// Variables
const userId = '123';
const MAX_SIZE = 100;
let isValid = false;

// Funciones
async findById(id: string)
isAuthenticated()
handleError(error: Error)

// Enums
enum UserRole { ADMIN, USER }

// DB Models
model User { ... }

// Routes
/api/v1/users
/api/v1/auth/login
```
