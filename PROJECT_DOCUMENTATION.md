# BookShelf Manager — Project Documentation

Full-stack personal library management app. Spring Boot 3 backend + React 18 frontend.
Backend runs on port **8080**, frontend on **5173** (Vite proxies `/api` → `8080`).

---

## Project Structure

```
BookShelf/
├── src/
│   ├── main/
│   │   ├── java/com/bookmanager/
│   │   │   ├── BookManagerApplication.java
│   │   │   ├── model/Book.java
│   │   │   ├── dto/BookDTO.java
│   │   │   ├── repository/BookRepository.java
│   │   │   ├── service/BookService.java
│   │   │   ├── controller/BookController.java
│   │   │   ├── controller/WebController.java
│   │   │   ├── config/SecurityConfig.java
│   │   │   ├── config/WebConfig.java
│   │   │   └── exception/GlobalExceptionHandler.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-prod.properties
│   │       ├── schema.sql
│   │       ├── data.sql
│   │       └── templates/
│   │           ├── dashboard.html
│   │           └── login.html
│   └── test/java/com/bookmanager/
│       ├── BookServiceTest.java
│       └── BookControllerTest.java
├── src/ (frontend)
│   ├── App.jsx
│   ├── api.js
│   ├── main.jsx
│   ├── index.css
│   └── components/
│       ├── BookCard.jsx
│       ├── BookForm.jsx
│       ├── Header.jsx
│       ├── Footer.jsx
│       ├── Toast.jsx
│       ├── FeaturesSection.jsx
│       └── QuickLinks.jsx
├── .github/workflows/ci.yml
├── pom.xml
├── Dockerfile
├── docker-compose.yml
├── vite.config.ts
├── tailwind.config.js
├── index.html
├── .env.example
├── .gitignore
└── README.md
```

---

## Backend — Java Source Files

### `BookManagerApplication.java`
Entry point. Standard `@SpringBootApplication` class with `main()` that calls `SpringApplication.run()`. Package: `com.bookmanager`.

---

### `model/Book.java`
JPA entity mapped to the `books` table. Has composite indexes on `status` and `author` columns via `@Table(indexes)`.

Fields:
| Field | Type | Notes |
|---|---|---|
| id | Long | `@GeneratedValue IDENTITY` |
| title | String | `@NotBlank @Size(max=255)` |
| author | String | `@NotBlank @Size(max=255)` |
| status | Enum | `WISHLIST / READING / COMPLETED` |
| source | Enum | `PURCHASED / BORROWED / GIFT` |
| genre | String | optional, max 100 |
| coverUrl | String | optional, max 500 |
| price | BigDecimal | `@Min(0)`, nullable |
| currency | String | default `"USD"` |
| borrowedFrom | String | optional, max 255 |
| notes | String | optional, max 1000 |
| currentPage | int | default `0`, `@Min(0)` |
| totalPages | int | default `0`, `@Min(0)` |
| createdAt | LocalDateTime | `@CreationTimestamp` |
| updatedAt | LocalDateTime | `@UpdateTimestamp` |

---

### `dto/BookDTO.java`
Read-only data transfer object returned by all API responses. Mirrors all `Book` fields plus one computed field:

- `readingProgressPercent` — computed as `(currentPage / totalPages) * 100`. Returns `0` if `totalPages` is 0 (avoids division by zero).

Has a single constructor `BookDTO(Book book)` that maps all fields and computes the progress value.

---

### `repository/BookRepository.java`
Extends `JpaRepository<Book, Long>`. All queries are JPQL.

| Method | Purpose |
|---|---|
| `findByTitleOrAuthorContainingIgnoreCase(String, Pageable)` | Full-text search across title and author |
| `findByStatus(BookStatus, Pageable)` | Filter by status |
| `findByTitleOrAuthorContainingIgnoreCaseAndStatus(String, BookStatus, Pageable)` | Search + status filter combined |
| `countByStatus()` | `GROUP BY status` returning `List<Object[]>` for stats endpoint |

---

### `service/BookService.java`
`@Service` with class-level `@Transactional(readOnly = true)`. Uses constructor injection. Logs via SLF4J.

| Method | Transactional | Description |
|---|---|---|
| `getAllBooks()` | readOnly | Returns all books as `List<BookDTO>` |
| `getBookById(Long)` | readOnly | Returns `BookDTO` or throws `NoSuchElementException` |
| `searchBooks(search, statusFilter, Pageable)` | readOnly | Delegates to correct repository method based on which params are present. Calls `parseStatus()` helper to convert string → enum, throws `IllegalArgumentException` on invalid value |
| `createBook(Book)` | write | Saves and returns `BookDTO` |
| `updateBook(Long, Book)` | write | Finds existing, copies all fields, saves |
| `updateStatus(Long, String)` | write | Finds existing, parses and sets status only |
| `deleteBook(Long)` | write | Returns `true` if deleted, `false` if not found |
| `getBookStats()` | readOnly | Converts `List<Object[]>` from repo into `Map<String, Long>` |

---

### `controller/BookController.java`
`@RestController` at `/api/v1/books`. Has a static `ALLOWED_SORT_FIELDS` whitelist (`Set<String>`) to prevent SQL injection via sort parameters. Page size is capped at 100. All endpoints have Swagger `@Operation` annotations.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Paginated list with optional `search`, `status`, `sortBy`, `sortDir`, `page`, `size` |
| GET | `/{id}` | Single book by ID |
| POST | `/` | Create book, returns 201 |
| PUT | `/{id}` | Full update |
| PATCH | `/{id}/status` | Update status only (request body: `{"status":"COMPLETED"}`) |
| DELETE | `/{id}` | Delete, returns 204 or 404 |
| GET | `/stats` | Returns count per status as `Map<String, Long>` |

---

### `controller/WebController.java`
`@Controller` for Thymeleaf server-side views. Not the primary UI (React is), but provides a working dashboard for direct browser access.

| Route | Template | Model attributes |
|---|---|---|
| `/` | `login.html` redirect | — |
| `/login` | `login.html` | — |
| `/dashboard` | `dashboard.html` | `books` (List), `stats` (Map) |

---

### `config/SecurityConfig.java`
Spring Security configuration. Defines a single in-memory user loaded from `@Value` env vars (`ADMIN_USERNAME`, `ADMIN_PASSWORD`) with `ADMIN` role and BCrypt password encoding.

Permit-all paths:
- `/api/v1/**` — REST API (auth handled at service level)
- `/api-docs/**`, `/swagger-ui/**` — OpenAPI docs
- `/actuator/health`, `/actuator/info` — public health checks
- `/h2-console/**` — dev only

`/actuator/**` (other endpoints) requires `ADMIN` role.

CSRF disabled for `/api/v1/**` and `/h2-console/**`. Frame options set to `sameOrigin` so H2 console iframe works.

---

### `config/WebConfig.java`
CORS configuration. Reads `app.cors.allowed-origins` property (comma-separated string), splits it, and registers a `CorsConfigurationSource` for `/api/**`.

Allowed methods: `GET, POST, PUT, DELETE, PATCH, OPTIONS`.

---

### `exception/GlobalExceptionHandler.java`
`@RestControllerAdvice` that converts exceptions to structured JSON error responses. All responses include `timestamp`, `status`, `error`, `message`, and `details` fields via the `errorBody()` helper.

| Exception | HTTP Status |
|---|---|
| `MethodArgumentNotValidException` | 400 — includes per-field validation errors |
| `MethodArgumentTypeMismatchException` | 400 |
| `IllegalArgumentException` | 400 |
| `AccessDeniedException` | 403 |
| `AuthenticationException` | 401 |
| `Exception` (catch-all) | 500 — logs full stack trace |

---

## Backend — Resources

### `application.properties`
Active profile: default (H2 dev). Key settings:

- H2 in-memory datasource, `ddl-auto=none` (schema.sql is source of truth)
- `sql.init.mode=always`, `defer-datasource-initialization=true` (ensures schema runs before data)
- Swagger UI at `/swagger-ui.html`, API docs at `/api-docs`
- Actuator exposes: `health, info, metrics`
- CORS origins default: `http://localhost:5173`
- Admin credentials via env vars with defaults: `admin` / `admin123`

---

### `application-prod.properties`
Activated by `SPRING_PROFILES_ACTIVE=prod` (set in docker-compose). Key differences from default:

- MySQL datasource via `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` env vars
- `ddl-auto=update` (MySQL manages schema evolution)
- H2 console disabled

---

### `schema.sql`
Creates the `books` table from scratch. Runs on every startup in dev (H2 in-memory resets). Columns match all `Book` entity fields. Does NOT use `ON UPDATE CURRENT_TIMESTAMP` (H2-incompatible — `@UpdateTimestamp` handles this in Java instead). Creates indexes on `status` and `author`.

---

### `data.sql`
Seeds 7 sample books covering all statuses (WISHLIST, READING, COMPLETED) and sources (PURCHASED, BORROWED, GIFT). Includes `genre`, `current_page`, and `total_pages` values. A follow-up `UPDATE` sets `borrowed_from` for the BORROWED book.

---

### `templates/dashboard.html`
Thymeleaf template for the server-side dashboard view (accessible at `/dashboard` after login).

- Stats cards using `stats['READING']`, `stats['COMPLETED']`, `stats['WISHLIST']` map keys
- Book grid with status badge (color varies by `status.name()`), genre badge, reading progress bar, price display
- Requires Thymeleaf Spring Security extras for auth-aware rendering

---

### `templates/login.html`
Minimal Thymeleaf login form. Posts to `th:action="@{/login}"` with `username` and `password` fields. Shows error message if `?error` param is present.

---

## Backend — Tests

### `BookServiceTest.java`
Unit tests with `@ExtendWith(MockitoExtension.class)`. Mocks `BookRepository`. 10 tests:

| Test | Covers |
|---|---|
| `createBook_savesAndReturnsDTO` | Happy path create |
| `createBook_computesReadingProgress` | `readingProgressPercent` calculation |
| `getBookById_found` | Returns DTO when present |
| `getBookById_notFound` | Throws `NoSuchElementException` |
| `updateBook_found` | Updates and returns DTO |
| `updateBook_notFound` | Throws `NoSuchElementException` |
| `updateStatus_valid` | Sets new status |
| `deleteBook_exists` | Returns `true` |
| `deleteBook_notExists` | Returns `false` |
| `getBookStats_returnsMap` | Converts `Object[]` list to map |

---

### `BookControllerTest.java`
Slice tests with `@WebMvcTest(BookController.class)` + `@WithMockUser`. Mocks `BookService`. 9 tests:

| Test | Covers |
|---|---|
| `getAllBooks_returnsPage` | 200 + pagination JSON |
| `getAllBooks_invalidSortBy_sanitized` | Rejects unknown sort field |
| `getById_found` | 200 + book JSON |
| `getById_notFound` | 404 |
| `createBook_valid` | 201 + created book |
| `createBook_missingTitle` | 400 validation error |
| `patchStatus_valid` | 200 + updated status |
| `deleteBook_exists` | 204 |
| `deleteBook_notFound` | 404 |
| `getStats_returnsMap` | 200 + stats map |

---

## Frontend — React Source Files

### `main.jsx`
Entry point. Wraps `<App />` in `React.StrictMode` and mounts to `#root` via `createRoot`.

---

### `App.jsx`
Root component. Contains all application state and orchestration logic.

State:
- `books` — current page of books from API
- `stats` — `{ READING, COMPLETED, WISHLIST }` counts
- `pagination` — `{ page, size, totalPages, totalElements }`
- `showForm` — controls add/edit modal visibility
- `editingBook` — book object being edited, or `null` for new
- `searchTerm` — raw input value (debounced before API call)
- `filterStatus` — selected status filter
- `sortBy / sortDir` — current sort field and direction
- `loading` — boolean for spinner
- `toast` — `{ message, type }` for notifications

Key logic:
- `useDebounce` hook (400ms) prevents API call on every keystroke
- `fetchBooks` and `fetchStats` wrapped in `useCallback`
- Filter/search/sort changes reset to page 0 via `useEffect`
- `handleDeleteBook` uses `window.confirm` before calling API

---

### `api.js`
All HTTP calls to the backend. Base path: `/api/v1/books`.

`request()` is a private helper that calls `fetch`, parses JSON errors, and throws with the server's error message.

| Export | Method | Endpoint |
|---|---|---|
| `getBooks(search, status, page, size, sortBy, sortDir)` | GET | `/?...params` |
| `getStats()` | GET | `/stats` |
| `createBook(data)` | POST | `/` |
| `updateBook(id, data)` | PUT | `/{id}` |
| `updateStatus(id, status)` | PATCH | `/{id}/status` |
| `deleteBook(id)` | DELETE | `/{id}` |

---

### `index.css`
Tailwind CSS directives (`@tailwind base/components/utilities`) plus custom component classes:

- `.glass` — `backdrop-blur` frosted glass card effect
- `.btn-primary` — gradient purple-to-blue button with hover scale
- `.card` — white rounded shadow card with hover lift effect

---

### `components/BookCard.jsx`
Displays a single book in the grid.

- Cover image with emoji fallback if `coverUrl` is absent
- Status badge with icon (color-coded per status)
- Genre pill
- Reading progress bar (uses `readingProgressPercent` from DTO)
- Price with currency symbol
- `borrowedFrom` field (shown only for BORROWED source)
- Notes (truncated)
- `createdAt` formatted date

---

### `components/BookForm.jsx`
Add/edit modal form. `GENRES` constant array drives the genre dropdown.

Validation (client-side):
- Title and author are required
- `currentPage` must be ≤ `totalPages`

Conditional fields shown based on state:
- Price + currency — shown when source is `PURCHASED`
- `borrowedFrom` — shown when source is `BORROWED`
- `currentPage` + `totalPages` — shown when status is `READING`

`handleSubmit` converts `status` and `source` to uppercase before sending to API.

---

### `components/Header.jsx`
Top bar with app title and four stats cards (Total / Reading / Completed / Wishlist). Uses `.glass` CSS class.

---

### `components/Footer.jsx`
Three-column footer:
1. Brand name + short description
2. Tech stack list (Spring Boot, React, MySQL, Docker)
3. Links (GitHub, Swagger UI, Contact)

Uses `new Date().getFullYear()` for dynamic copyright year. No hardcoded fake info.

---

### `components/Toast.jsx`
Fixed-position notification (bottom-right). Auto-dismisses after 3 seconds.

- Green background + `CheckCircle` icon for `type="success"`
- Red background + `XCircle` icon for `type="error"`

---

### `components/FeaturesSection.jsx`
Static marketing section with three feature cards: Library Management, Reading Progress, Smart Search. Shown on the landing/home view.

---

### `components/QuickLinks.jsx`
Three shortcut buttons that trigger UI actions via DOM `querySelector` (opens add form, focuses search input, focuses status filter). Convenience component for the landing view.

---

## Config & DevOps Files

### `vite.config.ts`
Vite build config. Proxy rule: all requests to `/api` are forwarded to `http://localhost:8080` with `changeOrigin: true`. This means the React dev server never hits CORS issues during local development.

---

### `tailwind.config.js`
Tailwind content paths: `./index.html` and `./src/**/*.{js,ts,jsx,tsx}`. No custom theme extensions — uses Tailwind defaults.

---

### `index.html`
HTML shell for the React SPA. Has an emoji favicon. **Note**: meta description and Open Graph tags still contain references to `jdoodle.ai` from initial scaffolding — should be updated before publishing.

---

### `.github/workflows/ci.yml`
GitHub Actions CI pipeline. Triggers on push to `main`/`develop` and PRs to `main`. Two parallel jobs:

**backend job**
1. Checkout
2. Set up JDK 17 (temurin)
3. `mvn clean verify`
4. Upload Surefire test reports as artifact

**frontend job**
1. Checkout
2. Set up Node 20
3. `npm ci`
4. `npm run lint`
5. `npm run build`

---

### `Dockerfile`
Multi-stage build:

- Stage 1 (`builder`): `eclipse-temurin:17-jdk-alpine` — runs `mvn package -DskipTests`, produces fat JAR
- Stage 2 (runtime): `eclipse-temurin:17-jre-alpine` — copies JAR only, creates non-root user `appuser`, `EXPOSE 8080`, runs as `appuser`

---

### `docker-compose.yml`
Two services:

**db** (`mysql:8.0`)
- Env: `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` from `.env`
- Healthcheck: `mysqladmin ping` every 10s

**app** (built from Dockerfile)
- Env: `SPRING_PROFILES_ACTIVE=prod`, `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`
- `depends_on: db: condition: service_healthy` — waits for MySQL to be ready
- Port: `8080:8080`
- Named volume: `mysql_data`

---

### `.env.example`
Documents all required environment variables. Copy to `.env` and fill in values before running Docker Compose. Never commit `.env`.

| Variable | Purpose |
|---|---|
| `DB_URL` | MySQL JDBC URL |
| `DB_USERNAME` | MySQL app user |
| `DB_PASSWORD` | MySQL app password |
| `DB_ROOT_PASSWORD` | MySQL root password |
| `ADMIN_USERNAME` | Spring Security admin username |
| `ADMIN_PASSWORD` | Spring Security admin password |

---

### `.gitignore`
Excludes: `target/`, `*.jar`, `*.war`, `.env`, IDE files (`.idea/`, `*.iml`, `.vscode/`), `node_modules/`, `dist/`, `logs/`, `*.log`.

---

### `pom.xml`
Maven build file. Parent: `spring-boot-starter-parent 3.2.0`. Java 17.

Dependencies:
| Dependency | Scope |
|---|---|
| spring-boot-starter-web | compile |
| spring-boot-starter-data-jpa | compile |
| spring-boot-starter-validation | compile |
| spring-boot-starter-security | compile |
| spring-boot-starter-thymeleaf | compile |
| thymeleaf-extras-springsecurity6 | compile |
| springdoc-openapi-starter-webmvc-ui 2.3.0 | compile |
| spring-boot-starter-actuator | compile |
| h2 | runtime |
| mysql-connector-j | runtime |
| spring-boot-starter-test | test |
| spring-security-test | test |

Prod profile: sets `spring.profiles.active=prod` for `mvn package -Pprod`.

---

## How Everything Connects

```
Browser (localhost:5173)
    │
    ├── React SPA (Vite)
    │       │  /api/* proxied to →
    │       ▼
    │   Spring Boot (localhost:8080)
    │       ├── /api/v1/books  →  BookController  →  BookService  →  BookRepository  →  H2 (dev) / MySQL (prod)
    │       ├── /dashboard     →  WebController   →  Thymeleaf templates
    │       ├── /swagger-ui.html  →  SpringDoc OpenAPI
    │       └── /actuator/*    →  Spring Actuator
    │
    └── Direct browser access to /dashboard or /swagger-ui.html also works
```
