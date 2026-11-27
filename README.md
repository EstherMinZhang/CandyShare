<!--
中文学习旁注（只用于阅读，不参与运行）：
建议先读 CandyShareApplication，再读 CandyController -> SharingService -> Repository -> Entity。
登录链路单独看 SecurityConfig -> AccountService -> AuthController；前端从 main.tsx -> App.tsx -> api.ts 阅读。
frontend/package.json 是标准 JSON，不能直接写 // 注释：
- name/version 是包名和版本；private=true 防止误发布 npm 包；type=module 使用 ES 模块语义。
- scripts.dev 启动 Vite；scripts.build 先 tsc -b 检查类型再 vite build 打包；preview 仅本地预览产物。
- dependencies/devDependencies 声明依赖范围；package-lock.json 由 npm 自动维护，npm ci 按锁文件安装。
frontend/public/staticwebapp.config.json 也是标准 JSON：
- navigationFallback.rewrite 将前端导航回退到 index.html；exclude 让静态资源缺失不被误替换成 HTML。
- globalHeaders 配置浏览器响应头，nosniff 遵循声明的内容类型，Referrer-Policy 控制来源信息发送范围。
这些文件和 application-production.yml 都不是 Azure 实际配置的快照，不能据此确认线上数据库名或部署状态。
本轮中文只增加到注释，文件名、接口字段和页面文案保持英文；依赖、锁文件及生成产物不加手工注释。
-->
# Halloween CandyShare

**After Halloween, Give Your Extras. Take What You Need.**

CandyShare is a full-stack platform for sharing leftover, unopened Halloween candy. Community members can publish donations, browse available candy, and reserve a whole bag for local pickup. The app uses Java and Spring Boot, React with TypeScript, and PostgreSQL in production.

The Spring Boot API runs on **Azure App Service** with **Azure Database for PostgreSQL**. The React frontend runs on **Azure Static Web Apps**. **GitHub Actions** runs backend integration tests and frontend build checks on every push and deploys both services after changes land on `main` and the checks pass.

## Features

- Registration, email/password sign-in, sign-out, and current-user lookup using Spring Security server-side sessions. Passwords use BCrypt; the browser receives an HttpOnly session cookie, not a password or bearer token.
- A single responsive English notes board with All notes, My notes, and My pickups tabs. Small dialogs handle posting, editing, note details, registration, and login.
- Search note text and filter by a case-insensitive exact pickup area.
- Create and edit available listings, withdraw available listings, reserve a whole bag, cancel an active reservation, and confirm handoff as the publisher.
- Posting and editing require only two fields: `notes` and `region`. Candy type, approximate amount, allergens, and timing can be described naturally in the note rather than separate questions.
- Only the publisher and current active claimant receive private contact and handoff details. Public list responses never include them. Completed and cancelled claims retain history but do not reveal a later claimant's contact information.
- REST endpoints for listings and pickup reservations use request validation and centralized JSON exception handling. Reserving a bag locks the listing row, updates its availability, and creates the reservation record in one database transaction.
- CSRF protection, credentialed CORS with explicit allowed origins, and backend ownership checks.

The board intentionally uses text-only paper notes. There are no photo questions, image cards, upload controls, or separate brand/quantity/date fields. Existing image/metadata values remain stored for compatibility, but are not exposed as fields in the simplified API or UI.

Notes are public. The composer asks users to share unopened candy and keep phone numbers and exact addresses out of notes. Registration only asks for a name, email, and password; the email becomes the private pickup contact. The app does not certify wrapper condition, allergens, or the accuracy of user-written notes.

There are **no seeded accounts, sample listings, fake counters, or automatic demo-data inserts**. New databases start empty. Register two accounts in separate browsers (or a normal and private window) to try both sides of a pickup.

## Technology and structure

- Backend: Java 8, Spring Boot 2.7.18, Spring MVC, Spring Data JPA/Hibernate, Spring Security, Maven.
- Frontend: React, TypeScript, Vite, existing Lucide icons, CSS.
- Database: H2 for disposable local development/tests; PostgreSQL in CI and production.
- Hosting and delivery: Azure App Service, Azure Database for PostgreSQL, Azure Static Web Apps, and GitHub Actions.

```text
backend/src/main/java/com/candyshare/
  Account, CandyListing, Claim         database entities
  *Repository                         Spring Data database access
  AccountService, SharingService      account and pickup business rules
  AuthController, CandyController    HTTP endpoints
  RegisterRequest, ListingRequest    validated input
  ApiViews                           explicit public/private response fields
  SecurityConfig                     session authentication, CSRF, CORS
  ApiError, ApiException,
  GlobalExceptionHandler             JSON error handling
frontend/src/
  App.tsx                            notes board, dialogs, and reusable UI components
  api.ts                             API types and credentialed requests
  styles.css                         responsive presentation
```

The layers stay deliberately small: Controller → Service → Repository. Request classes prevent clients from setting ownership or state; response classes avoid serializing password hashes and private entity relationships. Identity always comes from the authenticated session, never a supplied user ID.

## Run locally

Prerequisites: a Java 8 JDK, Maven, and Node.js 22 or a compatible version. The checkout directory may still be named `BookFlow`; renaming it or the GitHub repository is not required.

Terminal 1, from the repository root:

```powershell
cd backend
mvn spring-boot:run
```

Terminal 2:

```powershell
cd frontend
npm ci
npm run dev
```

Open the Vite URL, normally `http://127.0.0.1:5173`. Vite proxies `/api` to `http://localhost:8080`, so local session cookies and CSRF requests share the frontend origin. Leave `VITE_API_BASE_URL` unset/empty for this setup. If you have an old `.env`, check its API URL first.

Do not mix `localhost` and `127.0.0.1` between separate direct API/frontend URLs. Use the proxy, or consistently use the same hostname with an allowed origin. The default development backend uses H2 memory; restarting it removes local accounts/listings. Existing PostgreSQL data is unaffected by this default.

## Authentication and pickup flow

1. Register a publisher account with a name, email, and password. The email is the private pickup contact; it is not shown on the public board.
2. Write a note describing the candy and enter a general pickup area. For example: "A bag of unopened chocolate and gummies, about 30 pieces. Some contain peanuts. Pickup this weekend." Keep exact addresses and contact details out of this public text.
3. In another browser session, register a recipient and reserve that bag.
4. The recipient finds the publisher's contact in My pickups; the publisher finds the claimant's contact in My notes. There is no built-in chat or automatic notification. Arrange the exact place and time privately.
5. The claimant can cancel before handoff; the bag becomes available and the cancelled record remains.
6. After the real-world exchange, the publisher confirms handoff; both records become completed.

| Action | Listing transition | Claim result |
| --- | --- | --- |
| Reserve | AVAILABLE → RESERVED | New RESERVED record |
| Cancel | RESERVED → AVAILABLE | Active record → CANCELLED |
| Confirm handoff | RESERVED → COMPLETED | Active record → COMPLETED |
| Withdraw | AVAILABLE → WITHDRAWN | No new claim |

All these writes lock the listing row inside a database transaction. Only one request can change that listing at a time. Failed claim insertion rolls back the listing status. Repeated cancellation/completion is rejected. Reserved, completed, and withdrawn listings cannot be edited or deleted; there is no DELETE endpoint. A best-before date already stored on an older listing still prevents a new reservation when past; new notes have no structured date field.

## API

| Method | Endpoint | Access |
| --- | --- | --- |
| GET | `/api/auth/csrf` | Public; issues session CSRF token |
| POST | `/api/auth/register` | Public with CSRF; JSON registration |
| POST | `/api/auth/login` | Public with CSRF; URL-encoded `email`, `password` |
| POST | `/api/auth/logout` | CSRF-protected logout |
| GET | `/api/auth/me` | Current account only |
| GET | `/api/listings?query=&region=` | Public summaries |
| GET | `/api/listings/{id}` | Public detail, with private fields only for authorized participants |
| POST | `/api/listings` | Signed-in publisher |
| PUT | `/api/listings/{id}` | Owner, AVAILABLE only |
| POST | `/api/listings/{id}/withdraw` | Owner, AVAILABLE only |
| POST | `/api/listings/{id}/claims` | Signed-in non-owner, AVAILABLE only |
| POST | `/api/claims/{id}/cancel` | Current claimant only |
| POST | `/api/listings/{id}/complete` | Owner, RESERVED only |
| GET | `/api/me/listings` | Current account's listings |
| GET | `/api/me/claims` | Current account's claim history |

Mutating browser requests first fetch `/api/auth/csrf`, then send the returned `headerName`/`token`, always with `credentials: include`. The frontend refreshes this token for each write, including after login/logout. The server changes the session ID on login and expires idle sessions after 30 minutes.

Both `POST /api/listings` and `PUT /api/listings/{id}` accept just:

```json
{
  "notes": "A bag of unopened chocolate and gummies. Some contain peanuts. Pickup this weekend.",
  "region": "Burnaby"
}
```

Notes are required (maximum 2,000 characters), as is the area (maximum 100 characters). Owners and states are assigned by the server. The low-level registration API still accepts `contactDetails`; the simplified registration UI supplies the submitted email automatically.

## Database and existing data

The project retains its existing `spring.jpa.hibernate.ddl-auto=update` strategy. CandyShare uses new tables: `candyshare_users`, `candyshare_listings`, and `candyshare_claims`. Removed BookFlow Java entities are no longer mapped, but the old `books`, `customers`, `customer_orders`, and `order_items` tables/data are **not dropped, renamed, or converted**. Old customer records are not automatically accounts and have no generated passwords.

The notes-only API reuses the existing `description` column. When reading an older listing, its title is included with its description in the note. Editing writes the full note back and clears the redundant title. Other old metadata columns remain mapped and stored, avoiding destructive schema changes or incompatible NOT NULL inserts. On new notes, legacy quantity `0` means unspecified, not zero candy, and is never displayed; wrapper/allergen metadata is not treated as a new user declaration. No automatic data-clearing migration runs.

Hibernate's `update` setting applies schema changes at application startup. Tests use a disposable database with `create-drop`. Set `TEST_DATABASE_URL` only to a disposable test database.

To use PostgreSQL locally, configure the backend:

```powershell
$env:DATABASE_URL = "jdbc:postgresql://localhost:5432/your_existing_database"
$env:DATABASE_USERNAME = "your_username"
$env:DATABASE_PASSWORD = "your_password"
$env:HIBERNATE_DIALECT = "org.hibernate.dialect.PostgreSQLDialect"
mvn spring-boot:run
```

## Verification

```powershell
cd backend
mvn --batch-mode --no-transfer-progress clean verify -DfailIfNoTests=true
```

```powershell
cd frontend
npm ci
npm run build
```

Integration tests cover real registration/login/logout and CSRF session flow, password hashing, whole-bag pickup completion, private-field filtering, user isolation, validation, forbidden state changes, concurrent reservation/cancellation, rollback after failed claim creation, and preservation of an existing unmapped book table under schema update.

Local tests default to H2. CI runs the backend integration suite against a temporary PostgreSQL 16 database configured through `TEST_DATABASE_*` and `TEST_HIBERNATE_DIALECT`. The frontend CI job runs the TypeScript compiler and Vite production build.

## Azure deployment and CI/CD

The [GitHub Actions workflow](.github/workflows/ci-cd.yml) runs backend integration tests and frontend type checks and builds on pushes to any branch and on pull requests targeting `main`.

When changes are merged into `main`, the resulting push triggers the production deployment if both CI jobs pass and `AZURE_DEPLOY_ENABLED` is `true`. The workflow also supports manual runs, with deployment subject to the same branch, configuration, and check requirements.

1. GitHub Actions signs in to Azure through OpenID Connect (OIDC) using the GitHub `production` environment and deploys `candyshare-backend-*.jar` to Azure App Service. The backend connects to Azure Database for PostgreSQL.
2. The workflow sends a smoke-test request to `GET /api/listings` to verify that the deployed API can read from the database.
3. After the smoke test passes, the workflow deploys the prebuilt `frontend/dist` to Azure Static Web Apps.

| Where | Required settings |
| --- | --- |
| GitHub Actions variables | `AZURE_DEPLOY_ENABLED`, `AZURE_WEBAPP_NAME`, `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `VITE_API_BASE_URL` |
| GitHub Actions secret | `AZURE_STATIC_WEB_APPS_API_TOKEN` |
| Azure App Service settings | `SPRING_PROFILES_ACTIVE=production`, `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `CORS_ALLOWED_ORIGINS` |

Set `VITE_API_BASE_URL` to the backend HTTPS origin at build time and `CORS_ALLOWED_ORIGINS` to the frontend HTTPS origin. Omit trailing slashes. `DATABASE_URL` takes a JDBC PostgreSQL URL with TLS enabled, for example via `?sslmode=require`.

Production session cookies use `Secure` and `HttpOnly` and default to `SameSite=None`. `SESSION_COOKIE_SAME_SITE` can override the default. Browsers can restrict session cookies across separate default Azure domains. Sessions are stored in App Service instance memory, so restarting the instance signs users out.
