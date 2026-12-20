# Project Context — `digital_bank_payout_configure`

Comprehensive technical reference for developers and AI agents working in this repository.

## 1. Tech Stack & Runtime Versions

- **Runtime**: Node.js `18.17.0` (from `Dockerfile`)
- **Framework**: NestJS `^12.7.3` (`@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express`, `@nestjs/platform-fastify`, `@nestjs/microservices`, `@nestjs/config`, `@nestjs/axios`, `@nestjs/jwt`, `@nestjs/passport`, `@nestjs/swagger`)
- **Language**: TypeScript `^6.0.0` (`target: es2017`, `module: commonjs`, `strict: false`)
- **Package Managers**: `npm` (`package-lock.json`, `Dockerfile`) and `pnpm` (`pnpm-lock.yaml`, `pnpm-workspace.yaml` with `sqlite3` build enabled)
- **Database / ORM**: `sequelize` `^6.37.8`, `sequelize-typescript` `^2.1.6`, `sqlite3` `^6.0.1` (default), `pg` `^8.23.1` (PostgreSQL), `tedious` `^20.6.0` (MSSQL)
- **Cache & Messaging**: `redis` `^6.4.0` (active client in `src/config/redis/redis.providers.ts`), `kafkajs` `^2.2.4` (`ioredis` and `nestjs-redis` are also listed in `package.json`)
- **Auth**: `passport` `^0.7.0`, `passport-jwt` `^4.0.1`, `passport-local` `^1.0.0`, `jsonwebtoken` `^9.0.3`, `bcryptjs` `^3.0.3`
- **Validation**: `class-validator` `^0.15.1`, `class-transformer` `^0.5.1`
- **Logging & i18n**: `winston` `^3.19.0`, `nest-winston` `^2.0.0`, `winston-daily-rotate-file` `^5.0.0`, `winston-transport` `^4.9.0`, `i18n-2` `^0.7.3` (`en`, `bn`)
- **Testing & Tooling**: Jest `^30.5.2`, `ts-jest` `^29.4.15`, `supertest` `^7.3.2`, ESLint `^10.17.0`, Prettier `^3.10.3`

## 2. Directory Structure

```text
.
├── Dockerfile                  # Multi-stage Node 18.17.0 build (development & production)
├── locales/                    # i18n translation dictionaries (en.js, bn.js)
├── logs/                       # Winston daily-rotated info/error logs
├── sample_db/                  # Local SQLite database file (database.sqlite)
├── ssl/                        # SSL cert/key files used when SSL=true
├── test/                       # Jest e2e config (jest-e2e.json) & app.e2e-spec.ts
└── src/
    ├── main.ts                 # Bootstrap, global prefix (/bsapi), Swagger, i18n, CORS, pipes
    ├── app.module.ts           # Root module, global interceptors/filters, LoggerMiddleware
    ├── app.controller.ts       # Sample Hello controller (not currently mounted in AppModule)
    ├── app.service.ts          # Sample AppService
    ├── config/
    │   ├── constants.ts        # Injection tokens & env constants
    │   ├── winstonLog.ts       # Winston logger, daily-rotate & Sequelize DB transports
    │   ├── sequelize-instance.ts
    │   ├── sequelize-transport.ts  # Custom Winston transport writing to LogModel
    │   ├── database/           # Sequelize module, providers, and dialect config
    │   ├── kafka/              # KafkaModule, ConsumerService, ProducerService
    │   └── redis/              # RedisModule & reconnect-capable/no-op client provider
    ├── dto/                    # class-validator DTOs (LoginAuthDto, UserDto, UserEmailDto)
    ├── helpers/                # cipher.ts, interceptor.ts, responseHelper.ts, utils.ts
    ├── middleware/             # LoggerMiddleware, NoSniffMiddleware, XPoweredByMiddleware, ValidateInputPipe, localize
    │   └── guards/             # JwtAuthGuard, LocalAuthGuard, AuthModuleGuard
    ├── models/                 # Sequelize models (UserModel, LogModel)
    └── modules/
        ├── apifetch/           # External HTTP API proxy/quote endpoints (JWT-guarded)
        ├── auth/               # JWT & Local Passport strategies + login endpoint
        ├── email-send/         # Kafka consumer/producer service (OnModuleInit)
        ├── telegraphic-transfer/ # Scaffolded service module (no controller yet)
        └── user/               # User CRUD & Redis test endpoint
```

## 3. Module & Route Map

All HTTP routes are prefixed with `/bsapi` (`app.setGlobalPrefix('bsapi')` in `src/main.ts`). Swagger UI is served at `/api` when `NODE_ENV != 'production'`.

| Module | Controller / Entry | Method & Full Route | Guards / DTOs | Key Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `AuthModule` | `AuthController` (`src/modules/auth/auth.controller.ts`) | `POST /bsapi/auth/v1/login` | `LoginAuthDto` | Validates credentials via `AuthService.validateUser()` (currently returns `{ username, login_time }` with password check commented out) and returns `{ user, token }` signed by `JwtModule`. |
| `UserModule` | `UserController` (`src/modules/user/user.controller.ts`) | `POST /bsapi/v1/user/create` | `UserDto` | Creates a record in `UserModel` (`users` table). |
| `UserModule` | `UserController` | `POST /bsapi/v1/user/findbyemail` | `UserEmailDto` | Queries `UserModel.findOne({ where: { email } })`. |
| `UserModule` | `UserController` | `GET /bsapi/v1/user/callstoreprocedure` | — | Calls `UserService.callStoreProcedure('lll')`, reading `roblll` and `roblllex` from `REDIS_CONNECTION`. |
| `ApifetchModule` | `ApifetchController` (`src/modules/apifetch/apifetch.controller.ts`) | `POST /bsapi/apifetch/v1/fetch3partyapi` | `JwtAuthGuard` | Calls `ApifetchService.fetch3partyapi()` (currently empty stub). |
| `ApifetchModule` | `ApifetchController` | `GET /bsapi/apifetch/v1/getQuote` | `JwtAuthGuard` | Fetches `https://jsonplaceholder.typicode.com/todos` via `@nestjs/axios`. |
| `ApifetchModule` | `ApifetchController` | `POST /bsapi/apifetch/v1/submitQuote` | `JwtAuthGuard` | Posts JSON body to `https://jsonplaceholder.typicode.com/todos`. |
| `EmailSendModule` | `EmailSendService` (`src/modules/email-send/email-send.service.ts`) | *(No HTTP routes)* | — | `OnModuleInit` subscribes to `KAFKA_CONSUMER_TOPIC` (`KAFKA_GROUP_ID`); exposes `producerExample()` for `KAFKA_PRODUCER_TOPIC`. |
| `TelegraphicTransferModule` | `TelegraphicTransferService` (`src/modules/telegraphic-transfer/telegraphic-transfer.service.ts`) | *(No HTTP routes)* | — | Empty `@Injectable()` service scaffold. |
| *(Unmounted)* | `AppController` (`src/app.controller.ts`) | `GET /bsapi/hello` (if mounted) | — | Returns `'Hello World!'` with `@HttpCode(204)`. Not listed in `AppModule.controllers`. |

### Additional Service Methods
- `ApifetchService.kaiosNotifyPaid(imei, next_pay_dl)`: Posts `{ imei, next_pay_dl }` (epoch seconds) to `${kaios_integration_service_base_url}/api/v1/kaios/notify_paid` with header `module: process.env.kaios_header_module_key`.

## 4. Database Models & Schemas

Configured in `src/config/database/database.config.ts` and `database.providers.ts` (`DATABASE_CONNECTION`). `define.timestamps` is `false` globally.

### Identity Domain
- **`UserModel`** (`src/models/user.model.ts`, table `users`, injected via `USER_REPOSITORY`):
  - `id`: `BIGINT` (PK, `autoIncrement`, not null)
  - `name`: `STRING(100)`
  - `email`: `STRING(100)`
  - `password`: `TEXT`
  - `gender`: `ENUM('male', 'female')` (not null)

### Observability Domain
- **`LogModel`** (`src/models/logs.model.ts`, table `logs`):
  - `id`: `BIGINT` (PK, `autoIncrement`, not null)
  - `level`: `STRING(255)`
  - `message`: `TEXT`
  - `createdAt`: `DATE`
  - `appname`: `TEXT` (default: `process.env.SERVICE_NAME || 'nestjs_core'`)
  - `transactionid`: `TEXT`

## 5. Request Lifecycle, Auth, Error Handling & Async Flows

1. **Middleware** (`src/main.ts`, `src/app.module.ts`):
   - `expressBind` (`i18n-2`) + `localize` sets `req.i18n` locale (`en` or `bn`) from `Accept-Language`.
   - `LoggerMiddleware` is applied to `*` in `AppModule.configure()`; logs sanitized request bodies (redacting `password`, `newpassword`) and response status/metadata via Winston.
   - `NoSniffMiddleware` and `XPoweredByMiddleware` exist in `src/middleware/` but are not currently registered in `AppModule`.
2. **Validation** (`src/middleware/validate.ts`):
   - Global `ValidateInputPipe` extends `ValidationPipe`, transforming `class-validator` `ValidationError[]` into `UnprocessableEntityException` keyed by property name.
3. **Authentication & Guards** (`src/middleware/guards/`, `src/modules/auth/`):
   - `JwtAuthGuard` uses `JwtStrategy` (`ExtractJwt.fromAuthHeaderAsBearerToken()`, `ignoreExpiration: true`, `secretOrKey: process.env.JWTKEY`).
   - `LocalAuthGuard` uses `LocalStrategy` (`usernameField: 'username'`).
   - `AuthModuleGuard` checks `headers['module'] === AUTH_MODULE`, but its global registration in `src/main.ts` is currently commented out.
4. **Interceptors, Filters & Response Envelope** (`src/helpers/interceptor.ts`, `src/helpers/responseHelper.ts`):
   - `TimeoutInterceptor`: 50,000 ms timeout (`RequestTimeoutException`).
   - `TransformInterceptor`: Wraps handler return values into `{ issuccess: true, statusCode: 200, payload, message }` (extracting optional `data.res_message`).
   - `ErrorsInterceptor`: Normalizes `UnprocessableEntityException` (422, localized via `req.i18n.__`), `NotFoundException` (404), `UnauthorizedException` (401), `BadRequestException` (400), and unexpected errors (500) into `{ issuccess: false, statusCode, message, errors? }`.
   - `HttpExceptionFilter`: Catches `NotFoundException` and returns `NOT_FOUND(null, request)`.
5. **Async / Messaging & Logging Flows**:
   - **Kafka** (`src/config/kafka/`): `ConsumerService` and `ProducerService` are gated by `ENABLE_KAFKA === 'true'`; when disabled, operations log and no-op. `EmailSendService` starts consuming on `onModuleInit`.
   - **Redis** (`src/config/redis/redis.providers.ts`): Gated by `ENABLE_REDIS === 'true'`; when disabled, provides a no-op mock (`get`, `set`, `setEx`, `del`, `getClient`). When enabled, auto-reconnects every 5 seconds on disconnect/error.
   - **Winston DB Logging** (`src/config/winstonLog.ts`, `src/config/sequelize-transport.ts`): `SequelizeTransport` writes application and Sequelize query logs (`Db-Log`) to `LogModel` (`logs` table) alongside console and `logs/info-%DATE%.log` / `logs/error-%DATE%.log`.

## 6. Environment Variables

> When `IS_CRD_PLAIN` is not `'true'`, sensitive env vars are decrypted at startup via `decrypt()` in `src/helpers/cipher.ts` (AES-256-GCM).

- **App & Runtime**: `TZ`, `NODE_ENV` (`development` | `test` | `production`), `PORT`, `SERVICE_NAME`, `IS_CRD_PLAIN`, `SSL`
- **Database**: `DB_CONNECTION` (`sqlite` | `postgres`), `USE_SQLITE`, `DB_STORAGE`, `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASS`, `DB_DIALECT`, `DB_NAME_DEVELOPMENT`, `DB_NAME_TEST`, `DB_NAME_PRODUCTION`, `DB_USE_UTC`, `DB_TIMEZONE`
- **Auth**: `AUTH_MODULE`, `JWTKEY`, `TOKEN_EXPIRATION`, `BEARER`
- **Kafka**: `ENABLE_KAFKA`, `KAFKA_BROKERS`, `KAFKA_GROUP_ID`, `KAFKA_CONSUMER_TOPIC`, `KAFKA_PRODUCER_TOPIC`
- **Redis**: `ENABLE_REDIS`, `REDIS_USERNAME`, `REDIS_PASS`, `REDIS_HOST`, `REDIS_PORT`
- **External Integrations**: `kaios_integration_service_base_url`, `kaios_header_module_key`

## 7. Build, Test & Deployment Commands

```bash
# Development
npm run start           # Start NestJS
npm run start:dev       # Watch mode
npm run start:debug     # Debug + watch mode

# Build & Production
npm run build           # Clean dist (rimraf) and run nest build
npm run start:prod      # Run node dist/main

# Lint & Format
npm run lint            # ESLint with --fix
npm run format          # Prettier write on src/**/*.ts and test/**/*.ts

# Testing
npm run test            # Jest unit tests (src/**/*.spec.ts)
npm run test:watch      # Jest watch mode
npm run test:cov        # Jest coverage report
npm run test:e2e        # Jest e2e tests (./test/jest-e2e.json)

# Docker
docker build -t digital-bank-payout-configure .
docker run -p 5002:5002 digital-bank-payout-configure
```
