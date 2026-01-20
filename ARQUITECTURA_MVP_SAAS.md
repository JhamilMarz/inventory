# Arquitectura Backend MVP SaaS - Node.js 18.20.8

## 1. Stack Tecnológico (Versiones Fijas)

```json
{
  "node": "18.20.8",
  "express": "4.18.2",
  "typescript": "5.3.3",
  "prisma": "5.7.1",
  "jsonwebtoken": "9.0.2",
  "bcryptjs": "2.4.3",
  "zod": "3.22.4",
  "helmet": "7.1.0",
  "cors": "2.8.5",
  "dotenv": "16.3.1",
  "compression": "1.7.4",
  "rate-limiter-flexible": "3.0.0",
  "winston": "3.11.0",
  "jest": "29.7.0",
  "supertest": "6.3.3"
}
```

## 2. Estructura Monorepo

```
/back
├── /src
│   ├── /modules              # Módulos de dominio
│   │   ├── /auth
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.repository.ts
│   │   │   ├── auth.dto.ts
│   │   │   ├── auth.validator.ts
│   │   │   └── auth.routes.ts
│   │   ├── /users
│   │   ├── /subscriptions
│   │   ├── /payments
│   │   └── /tenants
│   ├── /shared               # Código compartido
│   │   ├── /interfaces
│   │   ├── /types
│   │   ├── /utils
│   │   ├── /middleware
│   │   ├── /config
│   │   └── /constants
│   ├── /infrastructure       # Servicios externos
│   │   ├── /database
│   │   ├── /cache
│   │   ├── /email
│   │   ├── /storage
│   │   └── /queue
│   ├── /core                 # Núcleo del sistema
│   │   ├── /errors
│   │   ├── /logger
│   │   └── /security
│   └── app.ts                # Punto de entrada
├── /prisma
│   └── schema.prisma
├── /tests
├── package.json
├── tsconfig.json
├── .env.example
└── README.md
```

## 3. Principios Arquitectónicos

### 3.1 Clean Architecture (Capas)

- **Dominio**: Lógica de negocio pura (services)
- **Aplicación**: Casos de uso (controllers)
- **Infraestructura**: Implementaciones técnicas (repositories, external services)
- **Presentación**: API REST (routes, dto)

### 3.2 SOLID

- **S**: Cada módulo tiene una responsabilidad única
- **O**: Extensible mediante interfaces y abstracciones
- **L**: Inversión de dependencias con interfaces
- **I**: Interfaces segregadas por funcionalidad
- **D**: Inyección de dependencias mediante constructores

### 3.3 DRY, KISS, YAGNI

- Reutilización mediante utilidades compartidas
- Simplicidad en implementaciones
- Solo lo necesario para el MVP

## 4. Patrones de Diseño Implementados

### 4.1 Repository Pattern

```typescript
interface IRepository<T> {
  findById(id: string): Promise<T | null>;
  findAll(filter: object): Promise<T[]>;
  create(data: Partial<T>): Promise<T>;
  update(id: string, data: Partial<T>): Promise<T>;
  delete(id: string): Promise<void>;
}
```

### 4.2 Service Pattern

```typescript
class BaseService<T> {
  constructor(protected repository: IRepository<T>) {}
  // Métodos comunes reutilizables
}
```

### 4.3 Factory Pattern

Para crear instancias de servicios y repositorios con dependencias.

### 4.4 Middleware Chain

Para autenticación, validación, logging, error handling.

### 4.5 Singleton

Para logger, configuración, conexión DB.

## 5. Seguridad (Nivel Producción)

### 5.1 Autenticación y Autorización

- JWT con refresh tokens
- Hash de contraseñas con bcrypt (10 rounds)
- Rate limiting por IP y usuario
- RBAC (Role-Based Access Control)

### 5.2 Protecciones

```typescript
// Helmet headers de seguridad
// CORS configurado
// Validación de entrada con Zod
// Sanitización de datos
// SQL injection prevention (Prisma ORM)
// XSS protection
// CSRF tokens para operaciones críticas
```

### 5.3 Variables de Entorno

```env
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://user:pass@localhost:5432/db
JWT_SECRET=<256-bit-secret>
JWT_REFRESH_SECRET=<256-bit-secret>
JWT_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d
BCRYPT_ROUNDS=10
RATE_LIMIT_WINDOW=15m
RATE_LIMIT_MAX_REQUESTS=100
```

## 6. Multi-Tenancy

### 6.1 Estrategia: Row-Level Security

```typescript
// Cada request incluye tenantId
// Middleware valida tenantId del usuario
// Queries filtran automáticamente por tenantId
```

### 6.2 Schema Prisma

```prisma
model Tenant {
  id        String   @id @default(uuid())
  name      String
  domain    String   @unique
  plan      String   @default("free")
  users     User[]
  createdAt DateTime @default(now())
}

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String
  role      String   @default("user")
  tenantId  String
  tenant    Tenant   @relation(fields: [tenantId], references: [id])
  @@index([tenantId])
}
```

## 7. Gestión de Errores Centralizada

```typescript
class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public isOperational = true,
  ) {
    super(message);
  }
}

// Error Handler Middleware
const errorHandler = (err, req, res, next) => {
  // Log error
  // Determine response
  // Send structured error
};
```

## 8. Logging y Monitoreo

```typescript
// Winston logger con niveles
// Logs estructurados JSON
// Rotación de archivos
// Integración con servicios externos (opcional)
const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.json(),
  transports: [
    /* file, console */
  ],
});
```

## 9. Validación de Datos

```typescript
// Zod schemas para cada DTO
const registerSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8).regex(/[A-Z]/).regex(/[0-9]/),
  name: z.string().min(2).max(100),
});

// Middleware de validación reutilizable
const validate = (schema) => (req, res, next) => {
  try {
    schema.parse(req.body);
    next();
  } catch (error) {
    next(new ValidationError(error));
  }
};
```

## 10. Base de Datos y Migraciones

### 10.1 Prisma ORM

- Type-safe queries
- Migraciones versionadas
- Seeders para datos iniciales
- Connection pooling

### 10.2 Transacciones

```typescript
await prisma.$transaction(async (tx) => {
  // Operaciones atómicas
});
```

## 11. API REST Design

### 11.1 Endpoints Standard

```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout
GET    /api/v1/users/:id
PATCH  /api/v1/users/:id
DELETE /api/v1/users/:id
GET    /api/v1/subscriptions
POST   /api/v1/subscriptions
```

### 11.2 Response Format

```typescript
interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: {
    code: string;
    message: string;
    details?: any;
  };
  meta?: {
    page: number;
    limit: number;
    total: number;
  };
}
```

## 12. Caching Strategy

```typescript
// Redis para sessions y rate limiting
// Cache en memoria para configuraciones
// TTL apropiados por tipo de dato
```

## 13. Testing Strategy

### 13.1 Pirámide de Tests

- **Unit Tests**: Services, utils, validators (70%)
- **Integration Tests**: Controllers + DB (25%)
- **E2E Tests**: Flujos críticos (5%)

### 13.2 Coverage Mínimo

- Statements: 80%
- Branches: 75%
- Functions: 80%
- Lines: 80%

## 14. Performance

### 14.1 Optimizaciones

- Compresión gzip
- Lazy loading de módulos
- Índices en BD
- Pagination por defecto
- Query optimization
- Connection pooling

### 14.2 Límites

```typescript
const LIMITS = {
  MAX_PAGE_SIZE: 100,
  DEFAULT_PAGE_SIZE: 20,
  MAX_UPLOAD_SIZE: '10mb',
  REQUEST_TIMEOUT: 30000,
};
```

## 15. Documentación API

- Swagger/OpenAPI 3.0
- Documentación inline con JSDoc
- README con setup y ejemplos
- Postman collection

## 16. CI/CD Pipeline

```yaml
# GitHub Actions / GitLab CI
stages:
  - lint
  - test
  - build
  - deploy

scripts:
  - npm run lint
  - npm run test:coverage
  - npm run build
  - npm run migrate:deploy
```

## 17. Variables de Configuración

```typescript
class Config {
  private static instance: Config;

  public readonly port: number;
  public readonly nodeEnv: string;
  public readonly databaseUrl: string;
  public readonly jwtSecret: string;

  private constructor() {
    // Load from .env
    // Validate required vars
  }

  static getInstance(): Config {
    if (!Config.instance) {
      Config.instance = new Config();
    }
    return Config.instance;
  }
}
```

## 18. Escalabilidad

### 18.1 Horizontal

- Stateless architecture
- Session en Redis
- Load balancer ready

### 18.2 Vertical

- Worker threads para tareas pesadas
- Queue system para async jobs
- Clustering con PM2

## 19. Módulos del MVP

### Core Modules

1. **Auth**: Registro, login, refresh, logout
2. **Users**: CRUD usuarios, perfil
3. **Tenants**: Multi-tenancy management
4. **Subscriptions**: Planes, upgrades
5. **Payments**: Integración stripe/paypal (webhook)

### Support Modules

6. **Email**: Templates, envío async
7. **Storage**: Upload de archivos
8. **Notifications**: En tiempo real (opcional)

## 20. Deployment Checklist

```
✓ Variables de entorno configuradas
✓ Base de datos migrada
✓ Secrets rotados
✓ HTTPS habilitado
✓ Logs configurados
✓ Backup automatizado
✓ Monitoreo activo
✓ Rate limiting activo
✓ CORS configurado
✓ Health check endpoint
```

## 21. Health Check

```typescript
GET /health
Response: {
  status: "ok",
  uptime: 12345,
  timestamp: "2026-01-19T10:00:00Z",
  database: "connected",
  memory: { used: "123MB", total: "512MB" }
}
```

## 22. Roadmap Post-MVP

1. **Phase 2**: WebSockets, notificaciones push
2. **Phase 3**: Analytics dashboard
3. **Phase 4**: API pública con API keys
4. **Phase 5**: Microservicios (si escala)

---

**Tiempo estimado implementación**: 2-3 semanas
**Líneas de código aprox**: 5,000-8,000 LOC
**Complejidad**: Media-Alta
