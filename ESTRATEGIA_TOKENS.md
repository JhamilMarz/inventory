# Estrategia Anti-Límite de Tokens - Código Completo e Iterable

## 1. Principio Fundamental

**"Divide y Vencerás con Contexto Mínimo"**

Cada iteración debe producir código 100% funcional y autocompleto, sin depender de archivos externos no creados aún.

## 2. Metodología de Implementación Modular

### 2.1 Orden de Creación (Dependencias Primero)

```
Fase 1: Infraestructura Base (Iteración 1-3)
  1. package.json + tsconfig.json
  2. .env.example + configuración
  3. Prisma schema completo

Fase 2: Core System (Iteración 4-8)
  4. Interfaces y tipos base
  5. Errores personalizados
  6. Logger
  7. Middleware base
  8. Utilidades comunes

Fase 3: Módulo por Módulo (Iteración 9-N)
  9. Auth module COMPLETO
  10. Users module COMPLETO
  11. Tenants module COMPLETO
  12. Subscriptions module COMPLETO
  ...
```

### 2.2 Regla de Oro: Un Módulo = Una Iteración

Cada módulo debe incluir en una sola iteración:

- Controller
- Service
- Repository
- DTOs
- Validator
- Routes
- Tests básicos

**Tamaño máximo**: 800-1000 líneas por iteración.

## 3. Estructura de Archivos Auto-Contenidos

### 3.1 Patrón de Módulo Completo

Cada archivo debe tener TODO lo necesario para funcionar:

```typescript
// ✅ CORRECTO: auth.service.ts
import { injectable } from 'tsyringe';
import { IAuthService } from './auth.interface';
import { IUserRepository } from '../users/user.repository.interface';

// Tipos locales definidos en el mismo archivo
type LoginResult = { token: string; user: User };
type RegisterData = { email: string; password: string };

// Clase con toda la lógica
@injectable()
export class AuthService implements IAuthService {
  constructor(private userRepo: IUserRepository) {}

  async login(data: LoginData): Promise<LoginResult> {
    // Implementación COMPLETA
  }

  async register(data: RegisterData): Promise<LoginResult> {
    // Implementación COMPLETA
  }

  // Métodos privados auxiliares
  private generateToken(userId: string): string {
    // Implementación COMPLETA
  }
}
```

### 3.2 Anti-Patrón: Referencias Incompletas

```typescript
// ❌ INCORRECTO: Nunca hacer esto
import { UserService } from './user.service'; // No existe aún
// ... código que depende de UserService

// Esto rompe el código hasta que se cree user.service.ts
```

## 4. Técnicas de Reducción de Tokens

### 4.1 Código Compacto pero Legible

```typescript
// En lugar de:
export class UserController {
  constructor(
    private readonly userService: UserService,
    private readonly logger: Logger,
  ) {}

  public async getUserById(
    req: Request,
    res: Response,
    next: NextFunction,
  ): Promise<void> {
    try {
      const userId = req.params.id;
      const user = await this.userService.findById(userId);
      res.json({ success: true, data: user });
    } catch (error) {
      next(error);
    }
  }
}

// Usar:
export class UserController {
  constructor(
    private userService: UserService,
    private logger: Logger,
  ) {}

  async getUserById(req: Request, res: Response, next: NextFunction) {
    try {
      const user = await this.userService.findById(req.params.id);
      res.json({ success: true, data: user });
    } catch (error) {
      next(error);
    }
  }
}
```

### 4.2 Reutilización con Genéricos

```typescript
// Base repository (una vez)
export class BaseRepository<T> {
  constructor(protected model: any) {}

  async findById(id: string): Promise<T | null> {
    return this.model.findUnique({ where: { id } });
  }

  async findAll(filter: any): Promise<T[]> {
    return this.model.findMany(filter);
  }

  async create(data: Partial<T>): Promise<T> {
    return this.model.create({ data });
  }
}

// Luego extender (minimal code)
export class UserRepository extends BaseRepository<User> {
  constructor() {
    super(prisma.user);
  }

  async findByEmail(email: string) {
    return this.model.findUnique({ where: { email } });
  }
}
```

### 4.3 Constantes Compartidas

```typescript
// constants.ts (crear una vez, usar siempre)
export const HTTP_STATUS = {
  OK: 200,
  CREATED: 201,
  BAD_REQUEST: 400,
  UNAUTHORIZED: 401,
  NOT_FOUND: 404,
  SERVER_ERROR: 500,
} as const;

export const MESSAGES = {
  USER_NOT_FOUND: 'User not found',
  UNAUTHORIZED: 'Unauthorized access',
  VALIDATION_ERROR: 'Validation failed',
} as const;

export const LIMITS = {
  MAX_PAGE_SIZE: 100,
  DEFAULT_PAGE_SIZE: 20,
  MAX_UPLOAD_SIZE: 10485760,
} as const;
```

## 5. Sistema de Checkpoint y Validación

### 5.1 Checkpoint por Fase

Después de cada fase, crear archivo de validación:

```typescript
// checkpoint-1.test.ts
describe('Checkpoint 1: Infrastructure', () => {
  it('should load config', () => {
    expect(config.port).toBeDefined();
  });

  it('should connect to database', async () => {
    await expect(prisma.$connect()).resolves.not.toThrow();
  });
});
```

### 5.2 README Progresivo

Actualizar README después de cada módulo:

```markdown
# Backend MVP SaaS

## ✅ Completado

- [x] Configuración base
- [x] Prisma schema
- [x] Auth module
- [x] Users module

## 🚧 En Progreso

- [ ] Subscriptions module

## 📋 Pendiente

- [ ] Payments module
- [ ] Email service
```

## 6. Arquitectura de Archivos Independientes

### 6.1 Cada Archivo es una Unidad

```typescript
// user.service.ts - 100% funcional sin dependencies externas no esenciales
import { prisma } from '@/infrastructure/database'; // Siempre existe
import { AppError } from '@/core/errors'; // Siempre existe
import { logger } from '@/core/logger'; // Siempre existe

// NO imports de módulos no creados
// NO imports opcionales

export class UserService {
  // Código completo aquí
}
```

### 6.2 Interfaces Primero

Crear todas las interfaces en una iteración antes de implementar:

```typescript
// Iteración N: interfaces/index.ts
export interface IUserService {
  /* ... */
}
export interface IAuthService {
  /* ... */
}
export interface IPaymentService {
  /* ... */
}

// Iteración N+1: Implementar UserService
// Iteración N+2: Implementar AuthService
// etc.
```

## 7. Estrategia de Documentación Inline

### 7.1 Self-Documenting Code

```typescript
// ✅ BIEN: El código se explica solo
class SubscriptionService {
  async upgradeToProPlan(userId: string, paymentMethodId: string) {
    const user = await this.findActiveUser(userId);
    const payment = await this.chargeProPlanFee(paymentMethodId);
    return await this.activateProFeatures(user, payment);
  }
}

// ❌ MAL: Necesita comentarios extensos
class SubscriptionService {
  // This method upgrades a user to pro plan
  // First it finds the user
  // Then it charges the payment
  // Finally it activates features
  async upgrade(u: string, p: string) {
    /* ... */
  }
}
```

### 7.2 JSDoc Solo Cuando Aporta Valor

```typescript
/**
 * Encrypts password with bcrypt
 * @param password - Plain text password (min 8 chars)
 * @returns Hash string (60 chars)
 */
async hashPassword(password: string): Promise<string> {
  return bcrypt.hash(password, 10);
}
```

## 8. Testing Incremental

### 8.1 Tests por Módulo

Crear tests junto con el módulo (misma iteración):

```typescript
// user.service.test.ts (creado con user.service.ts)
describe('UserService', () => {
  it('should create user', async () => {
    const user = await service.create({ email: 'test@test.com' });
    expect(user).toBeDefined();
  });

  it('should throw on duplicate email', async () => {
    await expect(service.create({ email: 'test@test.com' })).rejects.toThrow();
  });
});
```

### 8.2 Coverage por Fase

No intentar 100% coverage de una vez:

- Fase 1: Happy paths (50-60%)
- Fase 2: Edge cases (70-80%)
- Fase 3: Error handling (80%+)

## 9. Plantillas Reutilizables

### 9.1 Template de Controller

```typescript
export class BaseController<T> {
  constructor(protected service: any) {}

  getAll = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const data = await this.service.findAll(req.query);
      res.json({ success: true, data });
    } catch (error) {
      next(error);
    }
  };

  getById = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const data = await this.service.findById(req.params.id);
      res.json({ success: true, data });
    } catch (error) {
      next(error);
    }
  };

  create = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const data = await this.service.create(req.body);
      res.status(201).json({ success: true, data });
    } catch (error) {
      next(error);
    }
  };
}
```

## 10. Plan de Iteración Ejemplo

```
Iteración 1 (500 LOC):
  ✓ package.json
  ✓ tsconfig.json
  ✓ .env.example

Iteración 2 (600 LOC):
  ✓ prisma/schema.prisma (completo)
  ✓ seed.ts

Iteración 3 (400 LOC):
  ✓ src/core/errors/index.ts
  ✓ src/core/logger/index.ts
  ✓ src/shared/config/index.ts

Iteración 4 (800 LOC):
  ✓ src/modules/auth/* (COMPLETO)
    - auth.controller.ts
    - auth.service.ts
    - auth.repository.ts
    - auth.dto.ts
    - auth.validator.ts
    - auth.routes.ts

Iteración 5 (800 LOC):
  ✓ src/modules/users/* (COMPLETO)

... y así sucesivamente
```

## 11. Checklist Pre-Iteración

Antes de cada nueva iteración, verificar:

```
□ ¿Todas las dependencias están creadas?
□ ¿El código será 100% funcional sin archivos futuros?
□ ¿Puedo hacer npm run build sin errores?
□ ¿Los tests pasan?
□ ¿El tamaño es < 1000 LOC?
□ ¿Actualicé el README con progreso?
```

## 12. Manejo de Dependencias Circulares

### 12.1 Usar Interfaces

```typescript
// user.service.ts
export interface IAuthService {
  validateToken(token: string): Promise<boolean>;
}

export class UserService {
  constructor(private authService: IAuthService) {}
}

// auth.service.ts
export interface IUserService {
  findById(id: string): Promise<User>;
}

export class AuthService implements IAuthService {
  constructor(private userService: IUserService) {}
}
```

## 13. Resumen Ejecutivo

### 13.1 Reglas de Oro

1. **Dependencias primero**: Siempre crear infraestructura antes que features
2. **Un módulo completo por iteración**: No módulos a medias
3. **Sin referencias futuras**: Solo importar lo que existe
4. **Código auto-contenido**: Cada archivo funcional por sí solo
5. **Validación continua**: npm run build después de cada iteración
6. **Tests incrementales**: Tests básicos con cada módulo
7. **Documentación just-in-time**: README actualizado por fase
8. **Genéricos y templates**: Reutilizar, no duplicar
9. **< 1000 LOC por iteración**: Mantener scope manejable
10. **Checkpoint progresivos**: Commit después de cada iteración funcional

### 13.2 Señales de Alerta

🚨 **DETENER si**:

- Importas algo que no existe
- El build falla
- Los tests no pasan
- Superas 1200 LOC en una iteración
- Necesitas "completar después"

### 13.3 Éxito se Mide en:

✅ **Código que funciona HOY, no mañana**
✅ **Build verde en cada commit**
✅ **Tests que pasan siempre**
✅ **README actualizado constantemente**
✅ **Sin TODOs ni "implementar luego"**
