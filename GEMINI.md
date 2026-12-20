# Repository Guide (`digital_bank_payout_configure`)

NestJS (`^12.7.3`) + TypeScript (`^6.0.0`) backend service targeting Node `18.17.0` (`Dockerfile`).
For the full route table, database schemas, env var list, and lifecycle details, read `./PROJECT_CONTEXT.md`.

## Key Conventions & Path Aliases
- **Global API Prefix**: `/bsapi` (`src/main.ts`); Swagger UI is at `/api` when `NODE_ENV != 'production'`.
- **Path Aliases** (`tsconfig.json`): `@helpers/*` (`src/helpers/*`), `@config/*` (`src/config/*`), `@middleware/*` (`src/middleware/*`), `@models` / `@models/*` (`src/models/*`).
- **Response Envelope**: `TransformInterceptor` & `ErrorsInterceptor` (`src/helpers/interceptor.ts`) wrap all responses using `src/helpers/responseHelper.ts` (`{ issuccess, statusCode, payload | errors, message }`). Messages are localized via `i18n-2` (`locales/en.js`, `locales/bn.js`).
- **Validation**: Global `ValidateInputPipe` (`src/middleware/validate.ts`) formats `class-validator` DTO errors into `422 UnprocessableEntityException`.

## Auth & Security Patterns
- **JWT Auth**: `JwtAuthGuard` (`src/middleware/guards/JwtAuthGuard.ts`) uses `JwtStrategy` (Bearer token, `JWTKEY`, `ignoreExpiration: true`).
- **Module Header Guard**: `AuthModuleGuard` validates `headers['module']` against `AUTH_MODULE` (currently commented out in `src/main.ts`).
- **Credential Encryption**: When `IS_CRD_PLAIN !== 'true'`, DB/Auth/Kafka credentials are decrypted via `decrypt()` in `src/helpers/cipher.ts` (AES-256-GCM).
- **Logging**: `LoggerMiddleware` redacts `password` and `newpassword`; `winstonLog.ts` writes to console, `logs/`, and `LogModel` (`SequelizeTransport`).

## Core Subsystems
- **Database** (`src/config/database/`): Sequelize (`sequelize-typescript`), switched via `DB_CONNECTION` (`sqlite` default using `DB_STORAGE`, or `postgres`). Models live in `src/models/` (`UserModel`, `LogModel`).
- **Redis** (`src/config/redis/`): `REDIS_CONNECTION` provider; returns a no-op mock unless `ENABLE_REDIS=true`.
- **Kafka** (`src/config/kafka/`): `ProducerService` & `ConsumerService` (`kafkajs`); disabled/no-op unless `ENABLE_KAFKA=true`. Consumed by `EmailSendService` on `OnModuleInit`.
- **Feature Modules** (`src/modules/`): `auth`, `user`, `apifetch` (JWT-guarded), `email-send`, and `telegraphic-transfer` (scaffold).

## Common Commands
- `npm run start:dev` / `npm run build` / `npm run start:prod`
- `npm run test` / `npm run test:e2e` / `npm run lint` / `npm run format`
