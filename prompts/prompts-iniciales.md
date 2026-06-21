# Prompts Iniciales — Actualización de la Base de Datos (LTI ATS)

Ejercicio: ampliar la base de datos del sistema **LTI - Talent Tracking System** con las
entidades necesarias para operar el flujo completo de aplicación a posiciones (empresas,
empleados, posiciones, flujos de entrevista, candidaturas y entrevistas).

- **Rama:** `db-RT`
- **Stack:** Express + TypeScript + Prisma 5 · PostgreSQL (Docker)
- **Artefactos:** `backend/prisma/schema.prisma`, migraciones en `backend/prisma/migrations/`

---

## 1. Prompt principal

> Actúa como un senior data architect, analiza el proyecto actual y lee atentamente el
> archivo `README.md`. Tu misión es actualizar la base de datos con las nuevas entidades que
> nos permitan operar el flujo completo de aplicación para diversas posiciones.
>
> Convierte el ERD en formato mermaid proporcionado a un script SQL. Analiza la base de datos
> actual y expande la estructura usando **migraciones de Prisma**.
>
> Aplica buenas prácticas: definición de **índices** y **normalización** de la base de datos
> (el ERD proporcionado no cuenta con ello).
>
> Verifica con herramientas visuales (PGAdmin) la conexión y que la estructura es correcta;
> prueba a guardar datos y realizar consultas.
>
> Los cambios de modelo y la migración `.sql` van en `backend/prisma`. Crea un fichero
> `prompts/prompts-iniciales.md`. Crea una rama `db-RT`.

### ERD de partida (mermaid)

```mermaid
erDiagram
    COMPANY ||--o{ EMPLOYEE : employs
    COMPANY ||--o{ POSITION : offers
    POSITION ||--|| INTERVIEW_FLOW : assigns
    INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
    INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
    POSITION ||--o{ APPLICATION : receives
    CANDIDATE ||--o{ APPLICATION : submits
    APPLICATION ||--o{ INTERVIEW : has
    INTERVIEW ||--|| INTERVIEW_STEP : consists_of
    EMPLOYEE ||--o{ INTERVIEW : conducts
```

---

## 2. Decisiones de diseño (criterio de senior data architect)

| Tema | Decisión | Motivo |
|------|----------|--------|
| **Campos de estado/tipo** | `enum` en Postgres (`PositionStatus`, `ApplicationStatus`, `InterviewResult`, `EmploymentType`) | Dominio controlado en lugar de strings libres → integridad y normalización (sin literales repetidos). |
| **Estrategia de migración** | **Baseline + incremental** (no reset destructivo) | Más segura: se preserva cualquier dato existente. `0_init` registra las 4 tablas previas; `add_ats_entities` añade solo lo nuevo. |
| **POSITION ↔ INTERVIEW_FLOW** | Muchas posiciones → un flujo (N:1) en vez del 1:1 literal del ERD | Un flujo de entrevistas es reutilizable entre posiciones → elimina redundancia. |
| **Tipos de columna** | `Decimal(12,2)` para salarios, `Text` para campos largos, `Date` para fechas | Precisión y semántica correctas frente a `VarChar` genérico. |

### Normalización a 3FN
- Datos de la empresa (`name`, `companyDescription`) se **referencian** desde `Position` vía
  `companyId`, no se duplican por posición.
- Metadatos del tipo de entrevista (`InterviewType.description`) viven una sola vez y se
  referencian desde `InterviewStep`.
- `Interview` referencia `interviewStepId` / `employeeId` en lugar de copiar nombres → cada
  fila depende solo de su propia clave (sin dependencias transitivas).

### Índices derivados de las consultas más frecuentes (no indexado ciego de FKs)
| Caso de uso esperado | Índice |
|----------------------|--------|
| Listar posiciones visibles y abiertas de una empresa | `Position(companyId, status, isVisible)` compuesto |
| Cola de revisión de candidaturas de una posición por estado | `Application(positionId, status)` compuesto |
| Candidaturas de un candidato (dashboard) | `Application(candidateId)` |
| Evitar candidatura duplicada | `Application` UNIQUE `(positionId, candidateId)` |
| Pasos de un flujo en orden / sin duplicar orden | `InterviewStep` UNIQUE `(interviewFlowId, orderIndex)` |
| Agenda de un entrevistador por fecha | `Interview(employeeId, interviewDate)` compuesto |
| Entrevistas de una candidatura | `Interview(applicationId)` |
| Login/búsqueda de empleado | `Employee.email` UNIQUE |

---

## 3. Cómo replicar la actualización

```bash
# 1. Levantar la base de datos (desde la raíz del repo)
docker-compose up -d

# 2. Instalar dependencias y generar cliente (desde backend/)
cd backend && npm install

# 3. Aplicar las migraciones existentes (baseline + incremental)
npx prisma migrate deploy      # crea las 12 tablas + enums + índices
npx prisma generate            # regenera el Prisma Client
```

Para regenerar desde cero las migraciones (referencia de cómo se crearon):

```bash
# Baseline de las 4 tablas previas (antes de añadir entidades nuevas al schema):
npx prisma migrate diff --from-empty \
  --to-schema-datamodel prisma/schema.prisma \
  --script > prisma/migrations/0_init/migration.sql

# Tras añadir las entidades ATS al schema.prisma:
npx prisma migrate dev --name add_ats_entities
```

### Migraciones resultantes
- `backend/prisma/migrations/0_init/migration.sql` — esquema base (Candidate, Education,
  WorkExperience, Resume).
- `backend/prisma/migrations/20260621024206_add_ats_entities/migration.sql` — 8 tablas nuevas,
  4 enums, índices y constraints del flujo ATS.

---

## 4. Verificación realizada (PGAdmin / psql)

Conexión: `localhost:5432`, base `LTIdb`, usuario `LTIdbUser` (credenciales en `.env`).

- ✅ 12 tablas de dominio + `_prisma_migrations` presentes.
- ✅ 4 enums creados con sus valores.
- ✅ 20 índices sobre las tablas ATS.
- ✅ Inserción de datos de ejemplo recorriendo el flujo completo
  (Company → Employee, InterviewFlow → InterviewType → InterviewStep, Position,
  Candidate → Application → Interview).
- ✅ Consulta JOIN del flujo completo (candidato → candidatura → posición → entrevista).
- ✅ La constraint `UNIQUE(positionId, candidateId)` rechaza candidaturas duplicadas.

Consulta de verificación (flujo completo):

```sql
SELECT c."firstName"||' '||c."lastName" AS candidate,
       p.title AS position, co.name AS company, a.status AS app_status,
       ist.name AS step, it.name AS interview_type,
       e.name AS interviewer, i.result, i.score
FROM "Application" a
JOIN "Candidate" c       ON c.id  = a."candidateId"
JOIN "Position" p        ON p.id  = a."positionId"
JOIN "Company" co        ON co.id = p."companyId"
JOIN "Interview" i       ON i."applicationId"  = a.id
JOIN "InterviewStep" ist ON ist.id = i."interviewStepId"
JOIN "InterviewType" it  ON it.id  = ist."interviewTypeId"
JOIN "Employee" e        ON e.id   = i."employeeId";
```
