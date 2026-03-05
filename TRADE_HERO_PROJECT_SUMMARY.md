# TradeHero - Project Summary

TradeHero is a Flutter-based **field service management app** for tradespeople (plumbers, gas engineers, electricians). It is a **child product of JobLogic** — it uses JobLogic's backend APIs, Azure DevOps organization (`joblogicltd`), and integrates the proprietary `jl_module` (dynamic form module) from `JobLogic Mobile/_git/mobile-dynamic-form-module`.

**Version:** 2.9.2+1 (branch: `poc/dev_poc_cp12_form`)

---

## What This App Does

TradeHero manages the full lifecycle of field service work:

**Appointment → Quote → Job → Payment**

1. Engineer receives/creates an **appointment** (date, time, client, issue)
2. After visiting the client, builds a **quote** (parts, labour, extras, VAT)
3. Client accepts quote → automatically converts to a **job**
4. Engineer completes the job, fills out **regulatory compliance forms** (gas safety certificates, electrical testing, etc.)
5. Collects **payment** (cash or card via Stripe)
6. All data syncs bi-directionally with the JobLogic backend

---

## Core Features

### 1. Todo Dashboard
- Aggregated view of: Appointments, Jobs (in-progress), Pending Quotes, Outstanding Payments
- Sync status indicator
- Quick actions per item

### 2. Appointments & Calendar
- Create/edit/delete appointments with date, time, client, and issue description
- Calendar view with drag-select for multi-date scheduling
- Auto-add to device calendar (configurable)
- Statuses: inactive → active → attended → completed

### 3. Quote Management
- Build quotes with line items: Parts, Labour, Other, Extras
- Part options (alternatives for the same item)
- Collection & delivery details (with Google Maps for location selection)
- PDF preview and email export
- Duplicate quotes
- Notes & attachments (with show-on-quote/show-on-invoice toggles)
- Accept quote flow: accept only, or accept-and-schedule

### 4. Job Management
- Track job status: inactive → inProgress → completed/canceled/rejected
- Manage parts, labour, extras per job
- Record payments and track outstanding balance
- Notes & attachments system
- Orders integration (City Plumbing supplier)
- Invoice PDF generation with company branding, line items, VAT, and payment summary

### 5. Dynamic Regulatory Forms (via jl_module)
- **CP1** — Commissioning Checklist
- **CP12** — Gas Safety Certificate (Landlord)
- **CP15** — Electrical Installation Certificate
- **ELTC** — Electrical Testing Certificate
- **GA** — Gas Appliance Safety Check
- **GB** — General Building Inspection
- **GS** — Gas Safety Record
- **GW** — Gas Warning/Defect Notice
- **MEI** — Mechanical/Electrical Installation
- **PAI** — Portable Appliance Inspection
- **RA** — Risk Assessment
- **DAL Property Survey** — Property inspection form

Forms support: text fields, dropdowns, checkboxes, matrix dropdowns, signature capture, image uploads, and conditional logic (questions triggered by parent answers).

### 6. Visits Management (Newer Feature)
- Visit tracking with Realm database for offline capability
- Visit dashboard with analytics (status breakdown, date filtering)
- Calendar view for visits
- Form completion during visits (CP12, GA, DAL, completion forms)
- Offline queue with retry logic (PendingVisitActionRealm)
- Signature capture for job sign-off

### 7. Payment Processing
- **Cash** and **Card** payment types
- **Stripe integration** (Express accounts, Payment Elements)
- Supported methods: Card, BACS Direct Debit, Klarna
- Currencies: GBP, EUR, USD
- Payment method management
- Partial payments supported

### 8. Parts & Product Library
- Search parts from TradeHero library
- **City Plumbing integration** via GraphQL API (product search, pricing, categories)
- Shopping basket/cart for ordering
- Collection branch selection (with Google Maps showing branch locations)
- Delivery location selection with geocoding
- Order management: checkout → acknowledged → ready for collection → collected → delivered

### 9. Client Management
- Create/edit clients with contact details and address
- Client search library
- Link clients to appointments, quotes, and jobs

### 10. Notes & Attachments
- Add notes to jobs and quotes
- Photo attachments via camera or gallery
- Image compression on upload
- Azure Blob Storage for file persistence
- Configurable visibility: show on quote / show on invoice

### 11. PDF Generation
- Job invoices and quote PDFs with:
  - Company logo and details
  - Client information
  - Line items (parts, labour, extras) with pricing
  - VAT calculations
  - Payment summary
  - Notes and attachments (filtered by visibility flags)

---

## External Integrations

| Integration | Purpose | Protocol |
|-------------|---------|----------|
| **JobLogic Backend** | Core API for sync, jobs, quotes, payments, forms | REST API v2 |
| **JobLogic Identity Server** | OAuth2 authentication | OAuth2 / OpenID Connect |
| **Stripe** | Payment processing (Express accounts) | REST API via flutter_stripe |
| **City Plumbing** | Parts/inventory supplier | GraphQL |
| **Xero** | Cloud accounting sync | OAuth2 |
| **QuickBooks** | Cloud accounting sync | OAuth2 |
| **Google Maps** | Location/address selection, branch mapping | Places API, Geocoding |
| **Firebase** | Push notifications, crash reporting, analytics | FCM, Crashlytics, Analytics |

---

## Data Architecture

### Backend APIs (~40+ REST endpoints + 6 GraphQL operations)

**Core:** Sync, Jobs, Quotes, Appointments, Payments, Persons, Companies, Library, Devices, Settings, Files, Forms, Notes
**Stripe:** Account connection, payment processing, verification
**City Plumbing (GraphQL):** Product search, branch listing, order creation, order notifications
**Google Maps:** Place autocomplete, place details

### Local Storage

**SQLite** (`TradeHero.db`) — 35+ tables covering:
- Business entities: Appointment, Job, Quote, Payment, Company, Person
- Line items: Job_Part, Job_Labour, Job_Other, Job_Extra (and Quote equivalents)
- Library: Library_Client, Library_Part, Library_Labour, Library_Other
- Orders: PurchaseOrder, OrderDetail, Collection/Delivery details
- Notes: Job_Note, Quote_Note with Attachment tables
- Forms: Hardcoded_Form_Submission_V2
- Sync: SyncRequest, Push_Management
- Config: Setting, Device, Bank_Account, UserExternal

**Realm** — Offline-capable visit management:
- VisitRealm (visit records with nested site/customer data)
- PendingVisitActionRealm (offline action queue with retry tracking)

### Sync Mechanism
- **Bi-directional:** Pull (server → local) then Push (local → server)
- **4 sync modules:** common, job, quote, appointment
- **Change tracking:** Operation enum (I=Insert, U=Update, D=Delete) in Push_Management table
- **Conflict resolution:** Server timestamp vs local timestamp — newer wins
- **Incremental sync:** dataVersion tracking per table
- **Auto-sync:** Triggered on app resume via HomeController lifecycle

---

## Technical Stack

| Category | Technology |
|----------|-----------|
| **Framework** | Flutter (Dart SDK >=3.0.0 <4.0.0) |
| **State Management** | GetX (get: ^4.6.9) |
| **HTTP Client** | Dio 5.x with custom interceptors |
| **GraphQL** | graphql: 5.2.0 |
| **Local DB** | SQLite (sqflite) + Realm (realm: ^20.2.0) |
| **Key-Value Storage** | GetStorage |
| **Authentication** | OAuth2 with token refresh, biometric (local_auth) |
| **Payments** | Stripe (flutter_stripe: ^10.2.0) |
| **Maps** | Google Maps Flutter + Geolocator + Geocoding |
| **PDF** | pdf: ^3.10.4 |
| **Charts** | fl_chart: ^0.68.0 |
| **Signature** | signature: ^5.4.0 |
| **Push Notifications** | Firebase Cloud Messaging |
| **Crash Reporting** | Firebase Crashlytics |
| **Analytics** | Firebase Analytics + custom THLogger |
| **Images** | image_picker, flutter_image_compress, cached_network_image |
| **Encryption** | pointycastle, basic_utils |
| **Dynamic Forms** | jl_module (JobLogic proprietary, via git dependency) |
| **Serialization** | Manual fromJson/toJson + json_serializable (partial) |

---

## Architecture (Clean Architecture + GetX)

```
lib/
├── app/              # Config, services, constants, localization, utils
│   ├── config/       # AppBinding (DI), routes, enums, styles, colors
│   ├── environments/ # DEV / UAT / LIV environment configs
│   ├── services/     # AppService, SyncService, NotificationService, etc.
│   ├── localization/ # i18n: en_US, vi_VN, en_GB
│   └── constants/    # API, DB, Storage constants
├── domain/           # Business logic (pure Dart)
│   ├── entities/     # 32 entity classes (Equatable)
│   ├── repositories/ # 14+ abstract repository interfaces
│   └── usecases/     # 14 use case groups (ParamUseCase / NoParamUseCase)
├── data/             # Data access
│   ├── models/       # Request/Response DTOs (23+ each)
│   ├── mappers/      # 25 manual mapper classes (DTO ↔ Entity)
│   ├── repositories/ # 29 repository implementations
│   └── providers/    # Dio network client, SQLite database, Realm
├── presentation/     # UI
│   ├── pages/        # 26+ screen directories
│   ├── controllers/  # 26+ GetX controllers with Bindings
│   └── widgets/      # Reusable components (forms, calendar, navigation)
└── main.dart         # Entry point
```

---

## Detailed Technical Architecture

### App Initialization Sequence (`main.dart`)

```
1. GetStorage.init()               → Local key-value storage
2. Database providers init          → SQLite database creation/migration
3. THLogger.init()                  → Custom logging system
4. LocationService.init()           → GPS location tracking
5. AppState.ensureInitialized()     → Connectivity + lifecycle observer
6. Firebase.initializeApp()         → Firebase core
7. NotificationService.init()       → FCM push notifications
8. FirebaseService.init()           → Crashlytics + Analytics
9. AppFonts.init()                  → Custom fonts
10. GALogs.setDefaultEventParams()  → Analytics defaults
11. AppConfig(env: ...)             → Environment config singleton
12. runApp(GetMaterialApp(...))     → initialBinding: AppBinding()
```

### Dependency Injection (GetX)

**Two-tier DI system:**

**Global (AppBinding)** — `Get.put(..., permanent: true)`:
- `AppService` (GetxService) — token storage, user data, settings
- `Dio` + `DioClient` — HTTP client with interceptors
- `GraphqlClient` + `GraphqlIdentityClient` — City Plumbing GraphQL
- 25+ repository implementations — all registered as global singletons
- `SyncService` — pull/push orchestration
- `UpgradeService` — version checking
- `TodosController` — shared across multiple screens

**Feature-scoped (per-route Binding)** — `Get.lazyPut(() => ..., fenix: true)`:
- Each route has a `Binding` class that creates its controller on first access
- Controllers receive use cases via constructor injection
- Use cases are created inline in bindings, wired to global repositories via `Get.find<T>()`
- `fenix: true` allows controller re-creation when navigating back to the route

**DI flow example:**
```dart
// In JobDetailBinding.dependencies():
Get.lazyPut(
  () => JobDetailController(
    updateJobStatusUseCase: UpdateJobStatusUseCase(
      jobRepository: Get.find<JobRepositoryImpl>(),  // ← global singleton
    ),
  ),
  fenix: true,
);
```

**ConfigModule mixin** — provides `appConfig` getter to `AppBinding` for passing environment-specific URLs/keys to network clients.

### Networking Layer

**Dual DioClient Architecture:**

| Client | Token Source | Base Domain | Used For |
|--------|-------------|-------------|----------|
| Default DioClient | `AppService.accessToken` | syncDomain | Business API (jobs, quotes, sync) |
| Identity DioClient | `AppService.identityToken` | authDomain | Auth operations, OAuth flows |

Both share the same `DioClient` class; the `willUseIdentityToken` flag controls token injection behavior.

**QueryInterceptor (request pipeline):**
1. Check internet connectivity via `AppState`
2. Inject auth token (`Authorization: Bearer ...`)
3. Set `Content-Type` (JSON for normal, form-urlencoded during refresh)
4. Inject `App-Version` header for server-side feature gating

**Token refresh flow (on 401/403):**
```
Request fails 401/403
  → Check retrieveCount < 5
  → Set isRefreshToken = true (switches interceptor to identity token mode)
  → POST /connect/token with refresh_token to authDomain
  → Store new access_token + refresh_token
  → Retry original request with new token
  → On success: reset retrieveCount = 0
  → On failure after 5 retries: clear session → redirect to sign-in
```

**GraphQL clients (City Plumbing API):**
- `GraphqlClient` — uses `graphQLToken` (OAuth2 token for CP)
- `GraphqlIdentityClient` — uses `graphQLIdentityToken`
- Both use `FetchPolicy.networkOnly` (no caching)
- Create fresh `GraphQLClient` instance per query (AuthLink + HttpLink)

**Queries:** `searchPartQuery`, `fetchPartQuery`, `fetchBranchesQuery`
**Mutations:** `partnerApplicationRegister`, `createCallOffOrder`

### Data Layer Patterns

**DatabaseProvider (SQLite singleton):**
- Private constructor singleton: `DatabaseProvider._internal()`, accessed via `DatabaseProvider.db`
- Key methods:
  - `insert()` — removes `Id` field (auto-increment), calls `adaptionData()`
  - `insertOrUpdate()` — insert if not exists, update if exists (by serverId)
  - `insertOrUpdateRequestFromServer()` — **timestamp-aware conflict resolution**: compares `updatedAt` between server and local, only updates if server is newer/equal; auto-marks as synced in Push_Management
  - `adaptionData()` — converts `bool → 0/1`, handles null `updatedAt`
  - `runRawQuery()` — custom SQL for complex queries

**Migration system:** 8 migration versions (v2.2.0 → v2.9.0), additive-only (ALTER TABLE ADD COLUMN, CREATE TABLE). Never destructive.

**Response Models (DTOs)** — dual deserialization:
```dart
factory JobResponse.fromJson(json)        // ← from local SQLite (field: 'operate')
factory JobResponse.fromServerJson(json)  // ← from API response (field: 'operation')
```
- Bool stored as int (0/1) in DB, converted during deserialization
- Field name mapping between API and DB (e.g., API `'id'` → DB `'serverId'`, DB `'operate'` → DTO `'operation'`)

**Request Models** — dual serialization:
```dart
Map<String, dynamic> toJson()        // ← for local DB storage (bools as int)
Map<String, dynamic> toServerJson()  // ← for API transmission (bools as bool, nested objects serialized)
```

**Mappers (25 classes)** — bidirectional transformation:
- `Entity → Request`: `DateTime → String`, `bool → int`, `Enum → .index/.name`
- `Response → Entity`: `String → DateTime`, `int → Enum.values[index]`, preserves strong types
- DateTime always converted to local timezone for UI
- Nested collections mapped recursively

**Repository implementations (29 classes):**
- Combine DioClient (remote) + DatabaseProvider (local) operations
- Pattern: `RepositoryImpl({required this.databaseProvider, required this.dioClient})`
- Complex operations insert to both entity table AND Push_Management for sync tracking
- Library items checked for existence before duplicate insert
- Error handling: try-catch with `Utils.debugPrint()` logging

**UseCase pattern:**
```dart
abstract class ParamUseCase<Type, Params> {
  Future<Type> execute(Params params);
}

// Each use case has a dedicated Params class:
class AddJobUseCaseParams {
  final JobEntity jobEntity;
}
```
- Single responsibility: one `execute()` method
- Params object holds all inputs
- Calls mapper to convert entity → request, then delegates to repository
- May include analytics logging (GALogs)

**Entity pattern:**
- Extends `Equatable` for value-based equality
- All fields `final`, `const` constructor
- `copyWith()` for immutable updates
- Strong types: `DateTime` (not String), enums (not int/String)
- Contains nested entity collections (e.g., `List<LibraryEntity>`)

### Presentation Layer Patterns

**Controller lifecycle (GetxController):**
- `onInit()` — fetch initial data, register listeners
- `onReady()` — after first frame render
- `onClose()` — cleanup resources
- `HomeController` extends `FullLifeCycleController` with `FullLifeCycleMixin` — adds `onResumed()`, `onPaused()`, `onInactive()`, `onDetached()` for app lifecycle

**Reactive state (.obs):**
```dart
var appointmentList = RxList<TodosItemEntity>([]);  // Observable list
var jobSegmentType = Rx(JobSegmentType.inProgress);  // Observable enum
var isBackgroundSyncing = false.obs;                  // Observable bool
var branchEntity = Rxn<BranchEntity?>();              // Nullable observable
```
- Services/computed getters don't use `.obs` (not reactive)
- `update()` called manually for non-reactive state refresh

**Page widget patterns:**

| Pattern | Usage | Controller Access |
|---------|-------|-------------------|
| `GetView<T>` | Most pages/widgets that need reactive refresh | `controller` property auto-injected |
| `GetBuilder<T>` | Manual refresh control | `builder: (controller) => ...` |
| `StatelessWidget + Get.find()` | Static widgets (headers, footers) | `Get.find<T>()` |
| `StatefulWidget + RouteAware` | Pages needing route visibility lifecycle | `Get.find<T>()` + `didPush()`/`didPop()` |

**Reactive UI rebuilds:**
```dart
Obx(() => Column(
  children: [
    Text('${controller.appointmentList.length}'),  // Rebuilds on list change
  ],
))
```
- Wrap reactive subtree in single `Obx()`
- Combine `GetBuilder` + `Obx` for complex cases

**Navigation:**
```dart
Get.toNamed(AppRoutes.jobDetail, arguments: jobEntity);  // Push with args
Get.back();                                                 // Pop
Get.offNamedUntil(AppRoutes.signIn, (route) => false);    // Clear stack

// Receiving args in destination:
var entity = Get.arguments as JobEntity;
```

**Route definitions (AppPages):**
```dart
GetPage(
  name: AppRoutes.jobDetail,
  page: () => JobDetailPage(),
  binding: JobDetailBinding(),
  transition: Transition.downToUp,      // Optional custom transition
  fullscreenDialog: true,                // Optional modal presentation
  transitionDuration: Duration(ms: 300),
)
```

### Theming & Styling

- `AppColors` — semantic color constants (primary, background, status colors)
- `AppStyles` — parameterized `TextStyle` factories + preset styles + `InputDecoration` templates
- `primaryTheme` — `ThemeData` with `MaterialColor` swatch, `useMaterial3: false`
- No Material 3 — uses Material 2 design system

### Extension Methods (`app/utils/extensions.dart`)

- **DateTime**: `.toDayOfWeek()`, `.toPdfDate()`, `.toTime()`, `.isSameDate()`
- **String**: `.strToDateTime()`, `.toOperation()`, `.toVersion()`, `.getHour()`, `.getMinute()`, `.orderStatus()` (returns Color)
- **TodoType**: `.title` (localized string), `.icon(ratio)` (returns Widget)
- **BuildContext**: `.pushRoute()`, `.pop()`, `.showSnackBarWithText()`
- **StatelessWidget**: `.isPortrait(context)`, `.padding(context)`

### Singletons

| Singleton | Pattern | Purpose |
|-----------|---------|---------|
| `AppState.currentState` | Factory constructor + static final | Connectivity monitoring, app lifecycle |
| `DatabaseProvider.db` | Factory constructor + static final | SQLite database access |
| `AppConfig.shared` | Factory constructor + static final | Environment configuration |
| `NotificationService.instance` | Standard singleton | FCM push notification setup |
| `FirebaseService.instance` | Standard singleton | Firebase initialization |
| `LocationService.instance` | Standard singleton | GPS location tracking |
| `THLogger` | Static methods | Custom logging with DB persistence |

### Sync Architecture (Detailed)

**Pull flow:**
```
SyncService.requestPullData()
  → Query SyncRequest table for dataVersions per module
  → POST /api/v2/Sync with {modules: [common, job, quote, appointment]}
  → Receive SyncDataResponse with version + operation queue
  → For each operation: insertOrUpdateRequestFromServer()
    → Compare server updatedAt vs local updatedAt
    → Server newer/equal: update local DB + mark synced in Push_Management
    → Local newer: skip (local change preserved for push)
```

**Push flow:**
```
SyncService.requestPushData()
  → Query Push_Management where isSynced = 0
  → For each pending record:
    → Read full entity from local DB
    → Mapper.toServerJson()
    → POST to corresponding API endpoint (/api/v2/Job, /api/v2/Quote, etc.)
    → On success: mark isSynced = 2 in Push_Management
    → On failure: increment failedAmount (max retries tracked)
```

**Realm offline queue (Visits only):**
```
User action (accept/complete/cancel visit)
  → Create PendingVisitActionRealm record
  → Attempt immediate sync if online
  → If offline: queued for retry
  → On connectivity restored: process queue
  → attemptCount tracks retries, synced flag marks completion
  → Housekeeping purges completed actions
```

---

## Environments

| Environment | Purpose | Selection |
|-------------|---------|-----------|
| **DEV** | Development | `--dart-define=ENV=DEV` |
| **UAT** | Testing | `--dart-define=ENV=UAT` |
| **LIV** | Production | `--dart-define=ENV=LIV` |

Each environment configures: auth domain, sync domain, Stripe domain, City Plumbing domain, OAuth credentials, and API keys.

---

## Key Business Enums

| Enum | Values |
|------|--------|
| **Operation** | I (Insert), U (Update), D (Delete) |
| **TodoType** | appointment, job, pendingQuote, outstandingPayment |
| **AppointmentStatus** | inactive, active, attended, completed |
| **JobStatus** | inactive, inProgress, completed, canceled, rejected |
| **QuoteStatus** | pending, approve |
| **OrderStatus** | checkout, acknowledged, readyForCollection, collected, readyForDelivery, delivered, cancelled |
| **TakePaymentType** | cash, card |
| **PaymentMethod** | card, bacs_debit, klarna, cash |
| **CurrencyType** | Dollar ($), Pound (£), Euro (€) |

---

## Supported Languages

- English (US)
- English (GB)
- Vietnamese

---

## Logging & Monitoring

- **THLogger** — Custom module-based logging (common, sync, quote, job, appointment, order) with database storage and email export to `vnmobiledev@joblogic.com`
- **Firebase Crashlytics** — Crash reporting
- **Firebase Analytics** — Event tracking
- **CurlLoggerDioInterceptor** — HTTP request/response logging in debug mode

---

## Relationship to JobLogic

TradeHero is a **consumer-facing companion app** to the JobLogic platform:

- **Backend:** Uses JobLogic's API (`/api/v2/`) for all business operations
- **Identity:** Authenticates via JobLogic's Identity Server
- **Forms:** Uses `jl_module` from JobLogic's Azure DevOps (`mobile-dynamic-form-module`)
- **Branding:** Privacy policy links to `joblogic.com`
- **Support:** Error logs sent to `vnmobiledev@joblogic.com`
- **Organization:** Hosted under `joblogicltd` Azure DevOps organization
- **City Plumbing:** Integration shared with the broader JobLogic ecosystem

TradeHero provides mobile field engineers with a streamlined interface for the work they do on-site, while JobLogic serves as the broader field service management platform handling scheduling, dispatching, and back-office operations.
