# Backend Mentorship Plan: From Frontend Expert to Backend Developer

## Objetivo

Formar a un desarrollador frontend experimentado como backend developer integral, con comprensión profunda de los fundamentos antes de las abstracciones, y capacidad de contribuir a cualquier proyecto backend con una visión completa de lo que implica el desarrollo del lado del servidor.

## Filosofía del plan

- **Entender backend, no solo aprender Spring.** Los frameworks cambian, los conceptos no.
- **Cero magia al inicio.** Cada abstracción se introduce después de haber sentido el dolor que resuelve.
- **Proyectos progresivos.** Cada módulo construye sobre el anterior o introduce un dominio nuevo con intención.
- **Testing como ciudadano de primera clase.** No es un tema aparte, es parte de cada módulo.
- **Docker desde el día 1.** Nada se instala localmente. Todo corre en contenedores.

## Prerrequisitos

- Dominio sólido de JavaScript/TypeScript
- Experiencia consumiendo APIs REST desde frontend
- Conocimiento básico de Git
- Familiaridad con terminal/línea de comandos
- Java 17+ instalado (o GraalVM)
- Docker Desktop instalado
- IDE: IntelliJ IDEA (recomendado) o VS Code con extensiones de Java

---

## Módulo 1 — HTTP, Concurrencia y Dependency Injection

### Stack tecnológico

- [Dropwizard](https://www.dropwizard.io/en/stable/) (framework HTTP ligero basado en Jetty + Jersey)
- [Google Guice](https://github.com/google/guice) (dependency injection)
- PostgreSQL (en Docker)
- Docker & Docker Compose
- JUnit 5 + Mockito

### ¿Por qué este módulo existe?

Quien viene de frontend ya conoce HTTP desde el lado del cliente. Sabe hacer `fetch()`, conoce los verbos, ha lidiado con CORS. Ahora necesita entender qué pasa del otro lado: cómo llega un request al servidor, quién lo rutea, cómo se procesa, y qué decisiones arquitectónicas hay detrás de cada respuesta.

Dropwizard expone las piezas sin ocultarlas. No hay auto-configuración, no hay component scanning mágico. Cada recurso se registra manualmente, cada dependencia se inyecta de forma explícita.

### Contenido

#### 1.1 — El ciclo de vida de un HTTP Request en el servidor

- Qué es un servlet y cómo Jetty (el servidor embebido de Dropwizard) procesa requests
- Cómo se rutea un request a un recurso JAX-RS
- Thread pools: qué son, cómo se configuran, y qué pasa cuando se agotan
- Modelo de concurrencia de un servidor HTTP: un thread por request, implicaciones de rendimiento
- Request → Thread assignment → Resource method → Response. El flujo completo.

#### 1.2 — Concurrencia fundamental

- Threads en Java: creación, ciclo de vida, `Runnable` vs `Callable`
- Thread pools (`ExecutorService`): por qué no creamos un thread por request
- I/O blocking vs CPU-bound: por qué esta distinción define decisiones arquitectónicas
- Race conditions básicas: qué pasa cuando dos requests modifican el mismo recurso
- `synchronized`, `AtomicInteger`, `ConcurrentHashMap`: herramientas básicas
- **Ejercicio práctico**: simular 500 requests concurrentes y observar el comportamiento del thread pool

#### 1.3 — JAX-RS a mano

- Registrar un recurso REST en Dropwizard
- `@Path`, `@GET`, `@POST`, `@PUT`, `@DELETE`, `@PATCH`
- `@PathParam`, `@QueryParam`, `@HeaderParam`
- `@Consumes` y `@Produces`: content negotiation
- Status codes con intención: no todo es `200 OK` o `500 Internal Server Error`
  - `201 Created` con header `Location`
  - `204 No Content` para deletes exitosos
  - `400 Bad Request` vs `422 Unprocessable Entity`
  - `404 Not Found` vs `410 Gone`
  - `409 Conflict` para duplicados
- Request validation con Hibernate Validator (`@NotNull`, `@Size`, `@Valid`)
- Serialización/deserialización con Jackson: `@JsonProperty`, `@JsonIgnore`, date handling

#### 1.4 — Dependency Injection desde cero

- **Primero sin framework**: constructor injection manual. Entender el principio de inversión de dependencias en código puro
- **Después con Guice**: `@Inject`, `Module`, `bind()`, `@Provides`
- Scopes: `@Singleton` vs sin scope (una instancia nueva por uso)
- Por qué DI existe: testability, flexibilidad, separación de responsabilidades
- **Comparación explícita**: ¿cómo sería esto sin DI? Que la persona vea el acoplamiento que DI elimina

#### 1.5 — Error handling como ciudadano de primera clase

- Exception Mappers en JAX-RS: mapear excepciones a respuestas HTTP consistentes
- Diseño de un contrato de error: estructura JSON estándar para todos los errores
  ```json
  {
    "status": 409,
    "code": "TASK_ALREADY_EXISTS",
    "message": "A task with this title already exists",
    "timestamp": "2025-01-15T10:30:00Z"
  }
  ```
- Diferencia entre errores de negocio (dominio) y errores técnicos (infraestructura)
- Logging de errores: qué loguear, a qué nivel, qué NO loguear (datos sensibles)

#### 1.6 — Docker desde el día 1

- Dockerfile para la aplicación Dropwizard (multi-stage build)
- Docker Compose: PostgreSQL + la aplicación
- Volúmenes para persistencia de datos de la BD
- Variables de entorno para configuración
- Healthchecks (Dropwizard trae soporte nativo)

### Proyecto: Task Manager API

API REST de gestión de tareas con los siguientes requerimientos:

- CRUD completo de tareas
- Tareas con estados (PENDING, IN_PROGRESS, DONE, CANCELLED) y transiciones válidas
- Asignación de tareas a usuarios
- Filtrado por estado, usuario asignado, fecha de creación
- Paginación de resultados
- Healthcheck endpoint

La persistencia en este módulo es **in-memory** (`ConcurrentHashMap`). El foco está en HTTP, concurrencia y DI, no en bases de datos.

### Testing

- Tests unitarios con JUnit 5 y Mockito para lógica de negocio
- Tests de recursos JAX-RS con el test support de Dropwizard (`ResourceExtension`)
- Tests de integración levantando la aplicación completa (`DropwizardAppExtension`)

### Entregables

- [ ] Repositorio Git con el proyecto completo
- [ ] Docker Compose funcional que levante toda la aplicación
- [ ] README del proyecto con instrucciones de ejecución
- [ ] Colección de Postman o archivo `.http` con todos los endpoints
- [ ] Cobertura de tests > 80%

---

## Módulo 2 — Persistencia sin magia

### Stack tecnológico

- Dropwizard (continuación del Módulo 1)
- JDBI 3 (incluido en Dropwizard)
- PostgreSQL (en Docker)
- HikariCP (connection pool)
- Testcontainers
- JUnit 5

### ¿Por qué este módulo existe?

Si la persona salta directo a JPA, va a escribir `@Entity`, `@OneToMany`, `findAll()` y va a pensar que así funciona la persistencia. Cuando aparezca un N+1 query en producción, no va a tener las herramientas mentales para diagnosticarlo. JDBI está en el punto justo: no es JDBC crudo (demasiado verboso) ni es un ORM (demasiada magia). Escribe SQL real con binding cómodo.

### Contenido

#### 2.1 — SQL como lenguaje

- DDL: `CREATE TABLE`, constraints (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`)
- DML: `INSERT`, `UPDATE`, `DELETE` con condiciones
- Queries: `SELECT`, `WHERE`, `JOIN` (INNER, LEFT, RIGHT), `GROUP BY`, `HAVING`, `ORDER BY`
- Subqueries y CTEs (`WITH`)
- Índices: qué son, cuándo crearlos, `EXPLAIN ANALYZE` para verificar que se usan
- Tipos de datos de PostgreSQL relevantes: `UUID`, `TIMESTAMP WITH TIME ZONE`, `JSONB`, `ENUM`

#### 2.2 — JDBI como puente entre SQL y Java

- Fluent API: `handle.createQuery()`, `handle.createUpdate()`
- SQL Object API: interfaces con `@SqlQuery`, `@SqlUpdate`
- Parameter binding: named parameters (`:paramName`)
- Row Mappers: `ResultSet` → Objeto Java
- `@RegisterRowMapper`, `@RegisterColumnMapper`
- Batch operations

#### 2.3 — Connection pools

- Qué es un connection pool y por qué existe
- HikariCP: configuración, métricas básicas
- Qué pasa cuando se agotan las conexiones: diagnóstico y solución
- Connection leaks: cómo detectarlos
- **Ejercicio**: configurar un pool de 2 conexiones, lanzar 10 queries concurrentes, observar el comportamiento

#### 2.4 — Transacciones

- ACID: qué significa cada letra con ejemplos concretos
- `BEGIN`, `COMMIT`, `ROLLBACK` en SQL
- `@Transaction` en JDBI
- Isolation levels: READ COMMITTED vs REPEATABLE READ (los dos más relevantes en PostgreSQL)
- **Ejercicio**: reproducir un dirty read, un phantom read. Que lo vea, no que lo lea en un libro

#### 2.5 — El dolor del mapeo manual

- Mapear relaciones a mano: una tarea tiene un usuario, un usuario tiene muchas tareas
- El problema de las queries separadas vs un JOIN grande
- Lazy loading manual: cuando cargar datos relacionados y cuando no
- **Reflexión guiada**: "¿Qué pasaría si existiera algo que hiciera todo esto automáticamente?" — setup para JPA

### Proyecto: Task Manager API con persistencia

Evolución del proyecto del Módulo 1:

- Migrar de almacenamiento in-memory a PostgreSQL con JDBI
- Agregar entidades relacionadas:
  - Usuarios (creadores y asignados)
  - Categorías/tags para tareas (relación many-to-many)
  - Comentarios en tareas (relación one-to-many)
- Búsquedas con filtros combinados (SQL dinámico con JDBI)
- Paginación real con `LIMIT`/`OFFSET` y conteo total

### Testing

- Tests de repositorio contra PostgreSQL real usando **Testcontainers**
- Verificar queries con `EXPLAIN ANALYZE` en los tests
- Tests de transacciones: verificar rollback ante errores
- No mockear la base de datos. Testear contra lo real.

### Entregables

- [ ] Proyecto del Módulo 1 evolucionado con persistencia
- [ ] Scripts SQL de creación de esquema (o archivos de migración manuales)
- [ ] Tests de integración con Testcontainers
- [ ] Documento breve: "3 cosas que me sorprendieron de SQL / persistencia"

---

## Módulo 3 — API First, Contratos y Mappers

### Stack tecnológico

- Spring Boot 3.x
- OpenAPI Generator (plugin Maven)
- MapStruct
- Maven (este módulo usa Maven por el plugin de OpenAPI Generator)
- JUnit 5 + MockMvc

### ¿Por qué este módulo existe?

Es el puente al ecosistema Spring, pero con un enfoque que resuena con el background frontend: **el contrato primero, la implementación después**. Es el mismo mindset de definir interfaces en TypeScript o schemas en GraphQL antes de implementar. Además, introduce MapStruct para separar la representación API (DTOs) del modelo interno.

### Contenido

#### 3.1 — Primer contacto con Spring Boot

- Crear un proyecto desde [start.spring.io](https://start.spring.io/)
- Estructura de un proyecto Spring Boot: `@SpringBootApplication`, auto-configuration, component scanning
- **Comparación explícita con Dropwizard**:
  - Dropwizard: registro manual de recursos → Spring: `@RestController` autodetectado
  - Guice modules → Spring `@Configuration` + `@Bean`
  - Dropwizard YAML config → Spring `application.yml` + `@ConfigurationProperties`
- Qué ganaste: productividad, ecosistema enorme. Qué perdiste: visibilidad de lo que pasa por debajo.
- Spring DevTools para hot reload

#### 3.2 — Diseño de un OpenAPI Spec

- Estructura de un archivo OpenAPI 3.0 en YAML
- `paths`, `components/schemas`, `responses`
- Schema design: request bodies vs response bodies (no siempre son iguales)
- Error schemas reutilizables
- Enums en OpenAPI
- Tags para organización
- **Ejercicio**: diseñar el spec completo antes de escribir una sola línea de Java

#### 3.3 — OpenAPI Generator con Maven

- Configurar el plugin `openapi-generator-maven-plugin`
- Generación de interfaces de controllers (`@RestController`) y DTOs
- Opciones de generación: `interfaceOnly`, `useTags`, `dateLibrary`
- Entender el código generado: qué son esas interfaces, por qué no se editan, cómo se implementan
- El controller implementa la interfaz generada: tipo de contrato enforzado por el compilador
- Flujo de trabajo: editar spec → regenerar → implementar cambios

#### 3.4 — MapStruct: mapeo entre capas

- Por qué los DTOs generados por OpenAPI no son tu dominio
- MapStruct basics: `@Mapper`, `@Mapping`, conversion methods
- Mapeos complejos: nested objects, listas, enums
- `@AfterMapping` y `@BeforeMapping` para lógica custom
- Component model Spring: inyectar mappers como beans
- **Reflexión**: separación entre representación API y modelo interno. Aunque el JSON se parezca al modelo, mantenerlos separados es una decisión de diseño, no de pereza.

#### 3.5 — Versionado de APIs

- Estrategias: URI path (`/v1/`, `/v2/`), header (`Accept-Version`), media type
- Trade-offs de cada una
- Recomendación práctica: URI path para APIs públicas, header para APIs internas
- Cómo manejar deprecación

### Proyecto: E-Commerce API (Spec First)

Dominio nuevo, intencionalmente distinto al Task Manager:

- Productos: CRUD, búsqueda por nombre/categoría, stock
- Categorías: jerárquicas (categoría padre/hija)
- Carrito de compras: agregar/quitar productos, calcular total
- Diseñar el OpenAPI spec completo primero
- Implementar controllers que implementen las interfaces generadas
- Mappers entre DTOs generados y modelo interno
- Persistencia en memoria (el foco es API design y mapeo, no BD)

### Testing

- Tests de contrato: validar que la implementación cumple el spec
- MockMvc para tests de controllers
- Tests unitarios de mappers

### Entregables

- [ ] OpenAPI spec completo del e-commerce
- [ ] Proyecto Spring Boot con controllers generados e implementados
- [ ] Mappers con MapStruct para todas las conversiones
- [ ] Tests de contrato y de controllers
- [ ] Documento: "Comparación Dropwizard vs Spring Boot — qué abstracciones gané y qué visibilidad perdí"

---

## Módulo 4 — Monolito con Spring Data JPA

### Stack tecnológico

- Spring Boot 3.x
- Spring Data JPA + Hibernate
- PostgreSQL (en Docker)
- Flyway (migraciones)
- Testcontainers
- JUnit 5

### ¿Por qué este módulo existe?

Después de haber escrito SQL a mano con JDBI y haber mapeado resultados manualmente, JPA va a ser un alivio y un peligro al mismo tiempo. El alivio es la productividad. El peligro es asumir que todo es gratis.

### Contenido

#### 4.1 — Entidades y relaciones

- `@Entity`, `@Table`, `@Id`, `@GeneratedValue` (estrategias: IDENTITY, SEQUENCE, UUID)
- `@Column`: nullable, unique, length, columnDefinition
- Relaciones:
  - `@OneToMany` / `@ManyToOne`: la más común, el lado dueño de la relación
  - `@ManyToMany`: tabla intermedia, `@JoinTable`
  - `@OneToOne`: cuándo realmente la necesitas (casi nunca)
- Cascadas: `CascadeType.PERSIST`, `CascadeType.MERGE`, `CascadeType.REMOVE`. Por qué `CascadeType.ALL` es peligroso
- `orphanRemoval`: qué hace y cuándo usarlo

#### 4.2 — Lazy vs Eager loading

- Defaults: `@ManyToOne` es EAGER, `@OneToMany` es LAZY
- Por qué EAGER es casi siempre un error en producción
- `LazyInitializationException`: qué es, por qué aparece, y por qué la "solución" de `EAGER` es peor que el problema
- `JOIN FETCH` en JPQL
- `@EntityGraph`: declarativo y reusable
- **Ejercicio**: escribir una query que genere 100 queries extra por N+1. Verla en los logs. Arreglarla.

#### 4.3 — El problema N+1

- Reproducirlo intencionalmente
- Activar logging de SQL en Hibernate: `spring.jpa.show-sql=true`, `logging.level.org.hibernate.SQL=DEBUG`
- Herramientas: Hibernate Statistics, p6spy
- Soluciones: `JOIN FETCH`, `@EntityGraph`, `@BatchSize`, projection queries

#### 4.4 — Transacciones en Spring

- `@Transactional`: qué hace realmente (proxy AOP)
- Propagation levels: `REQUIRED`, `REQUIRES_NEW`, `NESTED`
- Rollback rules: `rollbackFor`, `noRollbackFor`
- **La trampa clásica**: llamar un método `@Transactional` desde la misma clase (el proxy no intercepta)
- Read-only transactions: `@Transactional(readOnly = true)` y sus beneficios
- **Ejercicio**: reproducir la trampa del proxy. Debuggear. Entender por qué pasa.

#### 4.5 — Migraciones con Flyway

- Por qué `spring.jpa.hibernate.ddl-auto=update` es inaceptable fuera de desarrollo
- Convención de nombres: `V1__create_products_table.sql`
- Migraciones incrementales: cada cambio es un nuevo archivo
- Rollback strategies: migraciones inversas (Flyway Teams) o migraciones compensatorias
- Baseline para proyectos existentes

### Proyecto: E-Commerce con persistencia JPA

Evolución del proyecto del Módulo 3:

- Migrar de persistencia in-memory a Spring Data JPA
- Entidades con relaciones:
  - Producto → Categoría (ManyToOne)
  - Producto → Tags (ManyToMany)
  - Pedido → Líneas de pedido (OneToMany)
  - Usuario → Pedidos (OneToMany)
- Migraciones Flyway para todo el esquema
- Queries optimizadas para los endpoints de búsqueda

### Testing

- `@DataJpaTest` para tests de repositorio aislados
- Testcontainers para PostgreSQL real
- Verificar que no haya N+1 en las queries principales
- Tests de migraciones Flyway

### Entregables

- [ ] E-commerce evolucionado con JPA
- [ ] Migraciones Flyway completas
- [ ] Tests de repositorio con Testcontainers
- [ ] Documento: "Cosas que JPA hace por mí y cuánto costarían con JDBI"

---

## Módulo 5 — Criteria Pattern con JPA

### Stack tecnológico

- Spring Boot 3.x
- Spring Data JPA Specifications
- JPA Criteria API

### ¿Por qué este módulo existe?

Después de escribir `findByNameContainingAndCategoryIdAndPriceGreaterThanAndStockGreaterThan` se va a dar cuenta de que los query methods no escalan. Criteria y Specifications son la solución para búsquedas dinámicas y complejas.

### Contenido

#### 5.1 — JPA Criteria API

- `CriteriaBuilder`, `CriteriaQuery`, `Root`, `Predicate`
- Construcción programática de queries: selects, wheres, joins
- `Predicate` composition: `and()`, `or()`, `not()`
- Type-safe queries con el metamodel (`_` classes)
- Cuándo vale la pena vs JPQL

#### 5.2 — Spring Data Specifications

- `Specification<T>` interface
- Composición con `.and()`, `.or()`
- `JpaSpecificationExecutor<T>` en los repositorios
- Patrón builder para construir specifications reutilizables
- Paginación con specifications: `findAll(Specification, Pageable)`

#### 5.3 — Filtrado dinámico

- Diseño de un endpoint de búsqueda con múltiples parámetros opcionales
- Convertir query params a specifications
- Combinar specifications según los parámetros presentes
- **Conexión frontend**: "Es lo mismo que construir query strings dinámicos en el frontend, pero del lado del servidor y type-safe"

#### 5.4 — Cuándo usar cada herramienta

- Query methods derivados: queries simples y estáticas
- `@Query` con JPQL: queries complejas pero estáticas
- Specifications: queries dinámicas con parámetros opcionales
- Criteria API directo: queries muy complejas que necesitan control total
- SQL nativo: cuando JPA no puede expresarlo o el rendimiento es crítico

### Proyecto: Búsqueda avanzada para el E-Commerce

Extender el e-commerce con:

- Endpoint de búsqueda avanzada de productos:
  - Filtro por nombre (contains, case insensitive)
  - Filtro por rango de precio (min, max)
  - Filtro por categoría (incluyendo subcategorías)
  - Filtro por stock disponible (con/sin stock)
  - Filtro por tags (cualquiera de los tags seleccionados)
  - Ordenamiento dinámico (precio, nombre, fecha de creación)
  - Paginación
- Todos los filtros son opcionales y combinables
- Specifications reutilizables y compuestas

### Testing

- Tests unitarios de cada specification individual
- Tests de integración combinando specifications
- Tests de rendimiento: verificar que las queries generadas usan índices

### Entregables

- [ ] Búsqueda avanzada implementada con Specifications
- [ ] Tests para cada specification y sus combinaciones
- [ ] Análisis de las queries generadas con `EXPLAIN ANALYZE`

---

## Módulo 6 — Arquitectura Hexagonal: El proyecto evolutivo

### Stack tecnológico

- Spring Boot 3.x
- Spring MVC
- Gradle (multi-módulo)
- Spring Data JPA + MongoDB
- Spring Cache + Redis
- Spring Security + JWT
- Testcontainers
- JUnit 5

### ¿Por qué este módulo existe?

Este es el corazón del plan. Aquí se integran todos los conceptos anteriores en una arquitectura limpia, mantenible y testable. El enfoque es **Clean Architecture con influencia de hexagonal** (Enfoque 2): puertos y adaptadores con una capa de aplicación (use cases) explícita.

### Enfoque arquitectónico: Hexagonal + Clean Architecture

La arquitectura sigue estas reglas:

1. **Las dependencias apuntan hacia adentro**: infraestructura → aplicación → dominio
2. **El dominio no conoce a nadie**: no tiene dependencias de Spring, JPA, ni ningún framework
3. **Los puertos definen contratos**: interfaces que el dominio expone (entrada) y necesita (salida)
4. **Los adapters implementan puertos**: son intercambiables sin afectar al dominio
5. **Los use cases orquestan**: coordinan dominio y puertos de salida para cumplir un caso de uso

```
┌──────────────────────────────────────────────────────────┐
│                    INFRASTRUCTURE                         │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │  REST API   │  │  JPA Adapter │  │ Kafka Adapter  │  │
│  │  (Adapter   │  │  (Adapter    │  │ (Adapter       │  │
│  │   In)       │  │   Out)       │  │  Out)          │  │
│  └──────┬──────┘  └──────┬───────┘  └───────┬────────┘  │
│         │                │                   │           │
│  ┌──────┴────────────────┴───────────────────┴────────┐  │
│  │                  APPLICATION                        │  │
│  │  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │  │
│  │  │  Use Case  │  │  Use Case  │  │   Use Case   │  │  │
│  │  │  (Service) │  │  (Service) │  │   (Service)  │  │  │
│  │  └──────┬─────┘  └──────┬─────┘  └──────┬───────┘  │  │
│  │         │               │               │          │  │
│  │  ┌──────┴───────────────┴───────────────┴───────┐  │  │
│  │  │                   DOMAIN                      │  │  │
│  │  │  Models, Domain Services, Port Interfaces     │  │  │
│  │  │  (Cero dependencias externas)                 │  │  │
│  │  └───────────────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

### Estructura de módulos Gradle

```
reservation-system/
├── build.gradle                  # Root build file
├── settings.gradle               # Module declarations
├── domain/
│   ├── build.gradle              # Sin dependencias de Spring
│   └── src/main/java/
│       └── com/example/domain/
│           ├── model/            # Entities, Value Objects, Enums
│           ├── port/
│           │   ├── in/           # Driving ports (use case interfaces)
│           │   └── out/          # Driven ports (repository interfaces, etc.)
│           ├── service/          # Domain services (lógica de dominio pura)
│           └── exception/        # Domain exceptions
├── application/
│   ├── build.gradle              # Depende de :domain
│   └── src/main/java/
│       └── com/example/application/
│           ├── service/          # Use case implementations
│           ├── command/          # Commands (write operations input)
│           └── query/            # Queries (read operations input)
├── infrastructure/
│   ├── build.gradle              # Depende de :domain y :application
│   └── src/main/java/
│       └── com/example/infrastructure/
│           ├── adapter/
│           │   ├── in/
│           │   │   └── rest/     # Controllers, DTOs, Mappers
│           │   └── out/
│           │       ├── persistence/
│           │       │   ├── jpa/  # JPA entities, repositories, adapter
│           │       │   └── mongo/# Mongo documents, repositories, adapter
│           │       ├── cache/    # Cache adapter
│           │       └── messaging/# Event publisher adapter
│           └── config/           # Spring configuration, security, etc.
└── boot/
    ├── build.gradle              # Depende de todos, contiene @SpringBootApplication
    └── src/main/java/
        └── com/example/
            └── ReservationApp.java
```

### Proyecto: Sistema de Gestión de Reservas

Dominio con reglas de negocio reales que justifican la arquitectura:

**Entidades core:**
- Espacio reservable (sala, mesa, habitación) con capacidad y disponibilidad
- Reserva con fecha, hora inicio/fin, estado, cliente
- Cliente con historial y posibles restricciones
- Política de cancelación configurable

**Reglas de negocio:**
- No se puede reservar un espacio ya ocupado en el mismo horario (conflict detection)
- Cancelaciones tienen ventanas de tiempo con penalizaciones
- Horarios de operación configurables por espacio
- Límite de reservas activas por cliente
- Bloqueo temporal durante el proceso de reserva (hold de 10 minutos)

Este dominio es lo suficientemente rico para que la arquitectura tenga sentido, y lo suficientemente acotado para no perderse en complejidad accidental.

---

### Fase A — Estructura base

#### Contenido

- Crear el proyecto Gradle multi-módulo desde cero
- Implementar el dominio:
  - Modelos: `Reservation`, `Space`, `Client`, `TimeSlot` (como Value Object)
  - Domain exceptions: `SpaceNotAvailableException`, `CancellationWindowExpiredException`
  - Puertos de entrada: `CreateReservationUseCase`, `CancelReservationUseCase`, `FindAvailableSlotsUseCase`
  - Puertos de salida: `ReservationRepository`, `SpaceRepository`, `ClientRepository`
  - Domain services: `AvailabilityChecker`, `CancellationPolicyEvaluator`
- Implementar la capa de aplicación:
  - `CreateReservationService implements CreateReservationUseCase`
  - Commands: `CreateReservationCommand`, `CancelReservationCommand`
  - Orquestación: validar → verificar disponibilidad → persistir → retornar
- Implementar el adapter REST de entrada:
  - Controllers que delegan en use cases
  - DTOs de request/response separados del dominio
  - Mappers (MapStruct) entre DTOs y commands/domain models
- Implementar el adapter JPA de salida:
  - Entidades JPA separadas de los modelos de dominio
  - Mappers entre entidades JPA y modelos de dominio
  - Implementación de los puertos de salida (repository interfaces del dominio)

#### Regla fundamental a verificar

El módulo `domain` **no tiene dependencias de Spring ni de JPA** en su `build.gradle`. Si las tiene, la arquitectura está rota.

```groovy
// domain/build.gradle
dependencies {
    // Solo Java puro. Nada de Spring, nada de JPA, nada de frameworks.
    // Opcionalmente: una librería de validación como jakarta.validation-api
}
```

### Fase B — Error handling arquitectónico

#### Contenido

- Domain exceptions: excepciones que representan violaciones de reglas de negocio
  - `SpaceNotAvailableException`, `InvalidReservationStateException`
  - Tienen sentido en el lenguaje del dominio, no en HTTP
- Cómo los errores cruzan las capas:
  - Dominio lanza → Application propaga (o envuelve) → Infrastructure traduce a HTTP
  - **Nunca**: dominio lanza `HttpException` o algo que conozca HTTP
- `@ControllerAdvice` como adapter de errores:
  - Mapea domain exceptions a HTTP responses
  - Es un adapter más: traduce del lenguaje del dominio al lenguaje de HTTP
- Problem Details (RFC 9457):
  - Formato estándar para errores HTTP
  - Spring 6+ tiene soporte nativo con `ProblemDetail`
  ```json
  {
    "type": "https://api.example.com/errors/space-not-available",
    "title": "Space Not Available",
    "status": 409,
    "detail": "Space 'Sala A' is already reserved from 14:00 to 16:00",
    "instance": "/reservations"
  }
  ```
- Global vs específico: `@ControllerAdvice` global para excepciones comunes, handlers específicos cuando necesites contexto extra

### Fase C — Testing por capas

#### Contenido

- **Tests de dominio** (los más rápidos, los más valiosos):
  - Sin Spring. Sin mocks de infraestructura.
  - `new AvailabilityChecker()` → llamar métodos → verificar resultados
  - Testear reglas de negocio: conflicto de horarios, políticas de cancelación, límites de reservas
  - Deben correr en milisegundos

- **Tests de use cases / aplicación**:
  - Mock de puertos de salida con Mockito
  - Verificar orquestación: que se llame al repository, que se verifique disponibilidad antes de persistir
  - Verificar que las domain exceptions se propagan correctamente

- **Tests de adapters de salida (persistencia)**:
  - Testcontainers con PostgreSQL
  - Verificar que el adapter JPA implementa correctamente el puerto
  - Verificar mapeo entidad JPA ↔ modelo de dominio
  - `@DataJpaTest` para aislar

- **Tests de adapters de entrada (REST)**:
  - MockMvc para testear controllers
  - Verificar serialización/deserialización de DTOs
  - Verificar mapeo de errores (domain exception → HTTP status correcto)
  - Mock del use case inyectado en el controller

- **Tests de integración end-to-end**:
  - `@SpringBootTest` + Testcontainers
  - Request HTTP → todo el stack → base de datos → response HTTP
  - Pocos, lentos, pero verifican que todo está conectado

### Fase D — Adapter de persistencia MongoDB

#### Contenido

- Agregar dependencia de Spring Data MongoDB al módulo infrastructure
- Crear documentos Mongo: `ReservationDocument`, `SpaceDocument`
  - Son distintos a las entidades JPA y distintos a los modelos de dominio
  - Cada adapter de salida tiene sus propios modelos de persistencia
- Implementar los mismos puertos de salida (`ReservationRepository`, etc.) con Mongo
- Mappers entre documentos Mongo y modelos de dominio
- Profile de Spring para intercambiar implementaciones:
  ```yaml
  # application-jpa.yml
  spring.profiles.active: jpa

  # application-mongo.yml
  spring.profiles.active: mongo
  ```
- **El momento de verdad**: el módulo `domain` no cambió ni una línea. El módulo `application` tampoco. Solo se agregó un adapter nuevo en `infrastructure`. Ese es el poder de los puertos.
- Discusión: cuándo Mongo vs relacional
  - No es "Mongo es mejor" ni "SQL es mejor"
  - Trade-offs: schema flexibility vs referential integrity, embedding vs normalization
  - Patrones de acceso: si siempre lees el agregado completo, Mongo es natural. Si haces queries complejas entre entidades, relacional gana.

#### Testing

- Tests del adapter Mongo con Testcontainers (MongoDB)
- Los mismos tests de contrato que los de JPA: verificar que implementan el puerto correctamente

### Fase E — Cache como adapter

#### Contenido

- Cache como concepto: por qué existe, cuándo usarlo, cuándo no
- Dónde vive el cache en hexagonal:
  - **No en el dominio** (el dominio no sabe que hay cache)
  - **No en el use case** (la orquestación no debería saber)
  - **Como decorator de un adapter de salida** o como adapter independiente
- Patrón Cache-Aside implementado como decorator:
  ```
  FindAvailableSlotsPort
      ├── JpaAvailableSlotsAdapter (implementación real)
      └── CachedAvailableSlotsAdapter (decorator que cachea)
  ```
- Spring Cache abstraction:
  - `@Cacheable`, `@CacheEvict`, `@CachePut`
  - Configuración con Redis como backend
  - Redis en Docker
- Estrategias de invalidación:
  - TTL (Time To Live): simple pero puede servir datos stale
  - Invalidación explícita: consistente pero compleja
  - Cache-aside: la aplicación controla lectura y escritura
- Serialización: Jackson para serializar/deserializar objetos en Redis
- **Ejercicio**: medir tiempos de respuesta antes y después del cache. Visualizar el impacto.

#### Testing

- Tests verificando que el cache funciona: primera llamada va a DB, segunda viene de cache
- Tests verificando invalidación: después de un update, el cache se limpia
- Testcontainers con Redis

### Fase F — Spring Security

#### Contenido

- Autenticación vs autorización: conceptos claros antes de código
- JWT (JSON Web Tokens):
  - Estructura: header, payload, signature
  - Claims estándar: `sub`, `exp`, `iat`
  - Claims custom: roles, permisos
  - Por qué JWT para APIs stateless
- Implementación:
  - Endpoint de login que genera JWT
  - Filtro que valida JWT en cada request
  - Extracción de usuario y roles del token
- Cómo encaja en hexagonal:
  - El Security Filter es un adapter de entrada (intercepta antes del controller)
  - Los roles pueden ser parte del dominio si las reglas de negocio dependen de ellos
  - Use cases pueden recibir el usuario autenticado como parámetro (no dependency de Spring Security en application/domain)
- Autorización:
  - Method security: `@PreAuthorize("hasRole('ADMIN')")`
  - URL-based security: `SecurityFilterChain` configuration
  - Cuándo usar cada una
- Protección de endpoints del sistema de reservas:
  - Solo usuarios autenticados pueden crear reservas
  - Solo el dueño puede cancelar su reserva (o un admin)
  - Admins pueden ver todas las reservas
  - Listar espacios disponibles es público

#### Testing

- Tests con `@WithMockUser` para simular autenticación
- Tests verificando que endpoints protegidos rechazan requests sin token
- Tests verificando autorización: usuario X no puede cancelar reserva de usuario Y

### Entregables del Módulo 6

- [ ] Proyecto Gradle multi-módulo completo
- [ ] Módulo domain sin dependencias de framework (verificable en build.gradle)
- [ ] Adapters JPA y MongoDB intercambiables via profiles
- [ ] Cache con Redis funcionando
- [ ] Spring Security con JWT implementado
- [ ] Tests por cada capa: dominio, aplicación, adapters, integración
- [ ] Docker Compose con PostgreSQL + MongoDB + Redis + la aplicación
- [ ] Documento: "Decisiones arquitectónicas y trade-offs del sistema de reservas"

---

## Módulo 7 — Mensajería: Productores y Consumidores

### Stack tecnológico

- Dropwizard (servicio consumidor)
- Spring Boot (servicio productor, del Módulo 6)
- Apache Kafka
- Docker Compose

### ¿Por qué volvemos a Dropwizard?

En Spring Kafka es `@KafkaListener` y una línea de configuración. No se aprende nada sobre lo que realmente está pasando. Con Dropwizard se tiene que crear el consumer manualmente: el polling loop, el manejo de offsets, la deserialización, el ciclo de vida. Es incómodo y por eso es educativo.

### Contenido

#### 7.1 — Kafka fundamentals

- Qué es un message broker y por qué existe (desacoplamiento temporal y espacial)
- Arquitectura de Kafka: brokers, topics, partitions
- Modelo de consumo: consumer groups, partition assignment, rebalancing
- Offsets: qué son, dónde se guardan, qué pasa si el consumer se cae
- Retención: los mensajes no desaparecen al ser consumidos
- **Comparación mental para el dev frontend**: "Es como un EventEmitter, pero persistente, distribuido, y el subscriber puede desconectarse y reconectarse sin perder eventos"

#### 7.2 — Productor

- API de productor de Kafka: `KafkaProducer`, `ProducerRecord`
- Serialización: por qué necesitamos serializar y qué formatos usar (JSON, Avro)
- Partitioning: cómo se decide a qué partición va un mensaje (key-based)
- Acks: `acks=0` vs `acks=1` vs `acks=all` y sus trade-offs
- Idempotent producer: `enable.idempotence=true`
- **Integración con el sistema de reservas**: cuando se crea una reserva, publicar un evento `ReservationCreated`

#### 7.3 — Consumidor en Dropwizard

- `KafkaConsumer` a mano: crear, suscribirse, poll loop
- Commit strategies:
  - Auto-commit: simple pero peligroso (puede perder o duplicar mensajes)
  - Manual commit síncrono: seguro pero lento
  - Manual commit asíncrono: balance
- Deserialización y validación del mensaje
- Error handling en el consumidor:
  - Mensajes con formato inválido (poison pill)
  - Errores transitorios vs permanentes
  - Retry con backoff
- Dead Letter Queue (DLQ): qué hacer cuando un mensaje falla repetidamente
- Managed lifecycle en Dropwizard: arrancar y parar el consumer con la aplicación

#### 7.4 — Patrones de mensajería

- Event notification: "algo pasó, si te interesa, actúa"
- Event-carried state transfer: el evento lleva toda la información necesaria
- Idempotencia del consumidor: por qué "at least once" es el default y cómo manejarlo
  - Idempotency keys
  - Deduplicación por event ID
- Eventual consistency: qué significa, cómo comunicarlo al frontend

### Proyecto: Servicio de notificaciones

Un servicio independiente en Dropwizard que consume eventos del sistema de reservas:

- Consumir `ReservationCreated` → registrar/loguear la notificación (simular envío de email)
- Consumir `ReservationCancelled` → notificación de cancelación
- Consumir `ReservationReminder` → recordatorio 24h antes
- Dead Letter Queue para mensajes que fallen
- Dashboard simple (endpoint REST) que muestre el estado de las notificaciones procesadas

**Arquitectura del ejercicio**:
```
┌──────────────────┐         ┌─────────┐         ┌──────────────────┐
│  Reservation     │  ────>  │  Kafka  │  ────>  │  Notification    │
│  System          │ produce │         │ consume │  Service         │
│  (Spring Boot)   │         │         │         │  (Dropwizard)    │
└──────────────────┘         └─────────┘         └──────────────────┘
```

### Testing

- Tests del productor: verificar que los eventos se publican correctamente (embedded Kafka o Testcontainers)
- Tests del consumidor: verificar procesamiento correcto de mensajes
- Tests de DLQ: verificar que mensajes fallidos van a la DLQ
- Tests de idempotencia: enviar el mismo evento dos veces, verificar que se procesa una sola

### Entregables

- [ ] Productor integrado en el sistema de reservas (Spring Boot)
- [ ] Servicio de notificaciones en Dropwizard con consumer manual
- [ ] DLQ implementada
- [ ] Docker Compose con Kafka (KRaft, sin Zookeeper) + ambos servicios
- [ ] Tests de productor, consumidor, y DLQ
- [ ] Documento: "Lecciones aprendidas construyendo un consumer de Kafka a mano"

---

## Temas transversales

Estos temas no son módulos independientes. Están presentes durante todo el plan y se profundizan progresivamente.

### Docker

| Módulo | Uso de Docker |
|--------|---------------|
| 1 | PostgreSQL en Docker. Dockerfile para la app |
| 2 | Docker Compose: app + PostgreSQL |
| 3 | PostgreSQL (reutilizar compose) |
| 4 | Flyway + PostgreSQL en Docker |
| 5 | Reutilizar setup del Módulo 4 |
| 6 | Compose completo: PostgreSQL + MongoDB + Redis + app |
| 7 | Compose: Kafka (KRaft) + servicio Spring + servicio Dropwizard |

### Error handling

| Módulo | Evolución del error handling |
|--------|------------------------------|
| 1 | Exception Mappers en JAX-RS. Estructura JSON de error. |
| 2 | Errores de persistencia: constraint violations, connection failures |
| 3 | Validación de DTOs generados. Errores de mapeo |
| 4 | Errores de JPA: optimistic locking, constraint violations traducidas |
| 5 | Sin novedades significativas (consolida lo anterior) |
| 6 | Error handling arquitectónico: domain → application → infrastructure |
| 7 | Errores en mensajería: poison pills, DLQ, retry |

### Testing

| Módulo | Enfoque de testing |
|--------|---------------------|
| 1 | JUnit 5 + Mockito. Tests unitarios y de recursos JAX-RS |
| 2 | Testcontainers. Tests de persistencia contra BD real |
| 3 | MockMvc. Tests de contrato |
| 4 | @DataJpaTest + Testcontainers |
| 5 | Tests de Specifications |
| 6 | Testing por capas: dominio → aplicación → adapters → integración |
| 7 | Tests con embedded Kafka / Testcontainers. Tests de idempotencia |

### Git

- Cada módulo es un repositorio independiente (excepto el 6 que es un mono-repo por ser multi-módulo)
- Commits convencionales: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`
- Branching: `main` + feature branches. Merge con squash.
- Cada fase del Módulo 6 puede ser un branch o un tag para poder volver atrás

---

## Orden de ejecución y estimación de tiempo

| Módulo | Nombre | Duración estimada | Acumulado |
|--------|--------|-------------------|-----------|
| 1 | HTTP, Concurrencia y DI | 3-4 semanas | 4 semanas |
| 2 | Persistencia sin magia | 2-3 semanas | 7 semanas |
| 3 | API First y Mappers | 2-3 semanas | 10 semanas |
| 4 | Monolito con JPA | 2-3 semanas | 13 semanas |
| 5 | Criteria Pattern | 1-2 semanas | 15 semanas |
| 6A | Hexagonal: estructura | 3-4 semanas | 19 semanas |
| 6B | Error handling arquitectónico | 1 semana | 20 semanas |
| 6C | Testing por capas | 1-2 semanas | 22 semanas |
| 6D | Adapter MongoDB | 1-2 semanas | 24 semanas |
| 6E | Cache con Redis | 1-2 semanas | 26 semanas |
| 6F | Spring Security | 2-3 semanas | 29 semanas |
| 7 | Mensajería con Kafka | 3-4 semanas | 33 semanas |

**Duración total estimada: 7-8 meses** (asumiendo dedicación parcial, compatible con trabajo)

Las estimaciones son conservadoras. Una persona con fuerte background frontend y dedicación alta puede ir más rápido en los primeros módulos.

---

## Recursos recomendados

### Libros

- *Designing Data-Intensive Applications* — Martin Kleppmann (persistencia, mensajería, sistemas distribuidos)
- *Get Your Hands Dirty on Clean Architecture* — Tom Hombergs (hexagonal con Spring, muy práctico)
- *Java Concurrency in Practice* — Brian Goetz (concurrencia, referencia)
- *Release It!* — Michael Nygard (patrones para sistemas en producción)

### Documentación

- [Dropwizard User Manual](https://www.dropwizard.io/en/stable/manual/index.html)
- [Google Guice Wiki](https://github.com/google/guice/wiki)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [MapStruct Reference Guide](https://mapstruct.org/documentation/stable/reference/html/)

### Artículos clave

- [Hexagonal Architecture — Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [The Clean Architecture — Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

---

## Parte 2 (futuro)

Temas que quedan para una segunda fase del plan:

- **Spring WebFlux y programación reactiva**
- **Observabilidad**: logs estructurados, métricas (Micrometer), tracing distribuido (OpenTelemetry)
- **CQRS y Event Sourcing**
- **gRPC como alternativa a REST**
- **Kubernetes y despliegue en la nube**
- **CI/CD pipelines**
- **Rate limiting y circuit breakers (Resilience4j)**

---

*Plan creado como guía de mentoría. Los tiempos y contenidos son adaptables según el ritmo y las necesidades del mentee.*
