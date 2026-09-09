# Versiones base

Fuente unica. No cambiar ningun valor sin una decision nueva y aprobada.

| Componente | Version | Nota |
| --- | --- | --- |
| Node.js | `24.20.0` | instalacion local |
| NestJS | `12.0.0` | common, core, platform-express y testing | Con dependencias 12.0.1
| React | `19.2.8` | incluye react-dom |
| react-dom | `19.2.8` | misma version que React |
| Babel React Compiler | `1.0.0` | compilador React |
| TypeScript | `6.0.3` | compilador |
| Vite | `8.2.2` | build y desarrollo |
| @vitejs/plugin-react | `6.1.1` | integracion React |
| @types/react | `19.2.18` | tipos |
| @types/react-dom | `19.2.5` | tipos |
| Prisma | `7.10.0` | ORM y migraciones |
| @prisma/client | `7.10.0` | cliente Prisma |
| PostgreSQL | `18.6` | base de datos |
| Express | `5.2.1` | adaptador HTTP |
| express-session | `1.19.0` | sesiones |
| connect-pg-simple | `10.0.0` | sesiones PostgreSQL |
| argon2 | `0.45.1` | hash |
| @types/express | `5.0.6` | tipos |
| @types/express-session | `1.19.0` | tipos |
| class-validator | `0.15.1` | validacion |
| class-transformer | `0.5.1` | transformacion |
| Jest | `30.5.1` | pruebas backend |
| @nestjs/testing | `12.0.1` | pruebas NestJS |
| Supertest | `7.2.2` | pruebas HTTP |
| Vitest | `4.1.11` | pruebas frontend |
| @testing-library/react | `16.3.3` | pruebas React |
| @testing-library/jest-dom | `7.0.1` | matchers |
| jsdom | `30.0.1` | entorno DOM |
| ESLint | `10.9.1` | analisis |
| Prettier | `3.9.6` | formato |
| @types/node | `26.4.1` | tipos Node |
| Git | `2.48.1.windows.1` | instalacion local |
| Docker Desktop | `4.88.1` | incluye Compose |
| npm | `11.19.0` | package manager local |

No se usan versiones `alpha`, `beta`, `rc`, `canary`, `experimental` ni otras
pre-release. Los lockfiles fijan dependencias; CI instala de forma reproducible.
Parches compatibles se prueban antes de integrarse. Las acciones de GitHub
Actions se fijan a SHA completo; Azure documenta sus runtimes y APIs; Compose no
usa el campo `version` obsoleto.
