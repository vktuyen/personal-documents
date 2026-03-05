# JobLogic Mobile App — Detailed Feature Documentation for Flutter Migration

> **Purpose:** Comprehensive feature documentation with screen flows, data models, business rules, API interactions, offline behavior, and key source file references — designed to support a Flutter migration.
> **Last updated:** 2026-03-02
> **Companion file:** `app-features-summary.md` (high-level overview)

---

## Table of Contents

1. [Authentication & Security](#1-authentication--security)
2. [Dashboard & Navigation](#2-dashboard--navigation)
3. [Visit Management (Core Feature)](#3-visit-management-core-feature)
4. [Assets & Equipment](#4-assets--equipment)
5. [Refrigerant Compliance (Refcom / F-Gas)](#5-refrigerant-compliance-refcom--f-gas)
6. [Tasks & Checklists](#6-tasks--checklists)
7. [Parts & Materials](#7-parts--materials)
8. [Notes & Links](#8-notes--links)
9. [Attachments & Photo Editing](#9-attachments--photo-editing)
10. [Invoicing & Payments](#10-invoicing--payments)
11. [Expenses](#11-expenses)
12. [SOR Items (Schedule of Rates)](#12-sor-items-schedule-of-rates)
13. [Stock Management](#13-stock-management)
14. [Picklist (Warehouse Picking)](#14-picklist-warehouse-picking)
15. [Routes](#15-routes)
16. [Log Job & Log Quote](#16-log-job--log-quote)
17. [Action Alerts](#17-action-alerts)
18. [Forms & Workflow](#18-forms--workflow)
19. [Messaging / In-App Chat](#19-messaging--in-app-chat)
20. [Documents](#20-documents)
21. [Lone Worker Safety](#21-lone-worker-safety)
22. [Advanced Features / Marketplace](#22-advanced-features--marketplace)
23. [TVS Parts (Third-Party Supplier)](#23-tvs-parts-third-party-supplier)
24. [Geofencing](#24-geofencing)
25. [Notifications & Push](#25-notifications--push)
26. [Offline-First & Sync](#26-offline-first--sync)
27. [Barcode & QR Scanning](#27-barcode--qr-scanning)
28. [Back-Office Web Portal](#28-back-office-web-portal)
29. [Flutter Module Integration](#29-flutter-module-integration)
30. [User & Device Management](#30-user--device-management)
31. [System & Settings](#31-system--settings)

---

## 1. Authentication & Security

### 1.1 Screen Flows

```
SSOActivity (NavHostFragment → nav_sso.xml)
  ├─ WelcomeFragment (start destination, ScreenType.LOGIN_SSO)
  ├─ SSOLoginFragment (WebView-based OAuth/OIDC, 120s timeout)
  ├─ SelectTenancyFragment (shown if user has >1 tenant)
  └─ [Exit → SetupApplicationActivity (Splash)]

SetupApplicationActivity
  └─ PasscodeVerificationFragment
       ├─ BiometricBottomSheetFragment (fingerprint/Face ID)
       └─ [Success → DashBoardActivity]

PasscodeSetupFragment → 4-digit PIN creation
PasscodeVerificationFragment → PIN verification on app re-open
```

### 1.2 Data Models

**TokenResponse** (API — identity service token exchange):

| Field | Type | Description |
|-------|------|-------------|
| accessToken | String? | JWT access token |
| expiresIn | String? | Seconds until expiry |
| tokenType | String? | "Bearer" |
| refreshToken | String? | For token refresh |
| scope | String? | OAuth scopes |

**DTOTenant** (domain):

| Field | Type | Description |
|-------|------|-------------|
| localAutoId | Int | Local PK |
| userId | String | User identifier |
| tenantId | String | Unique tenant ID |
| companyName | String | Display name |
| industryDescription | String | Industry label |
| logo | String | Company logo URL |
| accessToken | String | JWT for this tenant |
| refreshToken | String | Refresh token |
| groupId | String | Group identifier |
| companyId | Int | Company numeric ID |
| email | String | User email |

**DTOUser** (domain):

| Field | Type | Description |
|-------|------|-------------|
| localAutoId | Int | Local PK |
| userId | String | Primary identifier |
| userName | String | Display name |
| engineerId | String | Engineer string ID |
| engineerName | String | Engineer display name |
| tenantId | String | Tenant scope |
| currency | String | Currency code (e.g. "GBP") |
| culture | String | Locale (e.g. "en-GB") |
| engineerAutoId | Int | Numeric engineer ID |
| active | Int | 1 = active |
| lastSyncedTimestamp | Long? | Last sync time |

**AccessTokenPayload** (JWT decoded):

| Field | Type | Description |
|-------|------|-------------|
| exp | Long | Expiration timestamp |
| iss | String | Issuer |
| client_id | String? | OAuth client |
| sub | String? | Subject |
| email | String? | User email |
| tenant_id | String? | Tenant ID |
| user_id | String? | User ID |
| app_session_id | String? | Session tracking |

**Room Entities**: `User` (table: "Users"), `Tenant` (table: "Tenants")

### 1.3 Business Rules

- **Passcode**: 4-digit numeric PIN; encrypted in SharedPreferences
- **Max Attempts**: 5 wrong attempts → auto logout; 4 wrong on change passcode → logout
- **Biometric**: AndroidX BiometricPrompt; fallback to PIN; disabled if user removes fingerprints
- **Token Refresh**: `RefreshAccessTokenUseCase` (on demand), HTTPInterceptor (on 401)
- **Multi-Tenancy**: `SelectTenancyFragment` shown if tenant count > 1; single tenant auto-proceeds
- **Tenant ID Header**: All API calls include `X-Tenant-Id` header
- **Client Secret**: Stored in native C/C++ via JNI (`System.loadLibrary("secret_lib")`)
- **Token Revocation on Logout**: POST to identity service; if offline, userId saved for retry on next login

### 1.4 API Interactions

| Endpoint | Method | Description |
|----------|--------|-------------|
| `{REFCOM_URL}/auth/login` | WebView | SSO login (OAuth/OIDC) |
| `{REFCOM_URL}/connect/token` | POST | Token exchange/refresh (form-urlencoded) |
| `{REFCOM_URL}/api/connect/revoke` | POST | Token revocation (logout) |
| Identity Service | GET | List tenants for user |

**Token Refresh Body**: `client_id`, `client_secret` (JNI), `grant_type=refresh_token`, `scope=openid profile email offline_access`, `refresh_token`

**Standard Headers**: `Authorization: Bearer {token}`, `X-Tenant-Id`, `X-User-Id`, `Content-Type: application/json`

### 1.5 Offline Behavior

| Works Offline | Requires Network |
|---------------|-----------------|
| Passcode verification | SSO/OAuth login |
| Biometric authentication | Token refresh |
| Reading cached session data | Multi-tenant list fetch |
| Viewing previously synced data | Token revocation |

**Offline token handling**: If refresh fails offline, cache last valid token; retry on next network; `isTokenRefreshProgress` flag prevents multiple retries. Failed revokes saved in `LAST_USERS_NEED_REVOKE` list.

### 1.6 Key Source Files

| Layer | Path |
|-------|------|
| SSO Activity | `presentation/ui/newLogin/SSOActivity.kt` |
| SSO Login Fragment | `presentation/ui/newLogin/soo/SSOLoginFragment.kt` |
| Tenant Selection | `presentation/ui/newLogin/tenancy/SelectTenancyFragment.kt` |
| Passcode Setup | `presentation/ui/passcodeAuthentication/fragments/passCodeSetup/` |
| Passcode Verify | `presentation/ui/passcodeAuthentication/fragments/passcodeVerification/` |
| Biometric Manager | `presentation/ui/passcodeAuthentication/fragments/biometric/SupportBiometricManager.kt` |
| Identity Service API | `data/network/IdentityServiceApi.kt` |
| Identity Repo | `data/repository/IdentityServiceRepositoryImpl.kt` |
| Session Repo | `data/repository/joblogic/SessionRepositoryImpl.kt` |
| Token Response | `data/network/response/TokenResponse.kt` |
| User Entity | `data/db/entity/joblogic/User.kt` |
| Nav Graph | `res/navigation/nav_sso.xml` |

**Use Cases**: `InitLoginSessionUseCase`, `RefreshAccessTokenUseCase`, `RevokeTokenUseCase`, `GetListTenantsUseCase`, `CreateEngineerSessionUseCase`, `DestroyEngineerSessionUseCase`, `LogoutUseCase`, `SavePassCodeUseCase`, `GetPassCodeUseCase`, `SaveFingerPrintEnabledUseCase`

---

## 2. Dashboard & Navigation

### 2.1 Screen Flows

```
DashBoardActivity (legacy main shell)
  └─ HomeFragment (menu grid + bottom navigation)
       ├─ Routes tab
       ├─ Visits tab (Today's visits)
       └─ Menu items (dynamic, based on permissions/subscriptions):
            → Action Alerts, Advanced Features, Lone Worker, Stock,
              Stock Sign Off, Refcom, Forms, Picklist, Non-Job Expenses,
              Documents, Segmentation Dashboard, BackOffice

SegmentationDashboardActivity (new KPI dashboard)
  └─ nav_segmentation_dashboard.xml
       ├─ SegmentationDashboardFragment (KPI tiles)
       ├─ SegmentationInProgressVisitFragment
       ├─ SegmentationParentOverdueVisitFragment
       ├─ SegmentationCurrentWeekVisitsFragment
       └─ SegmentationScheduledVisitFragment
```

### 2.2 Data Models

**KPI Metrics** (SegmentationDashboardViewModel):

| Field | Type | Description |
|-------|------|-------------|
| inProgressVisitsCount | LiveData\<Int\> | Visits currently in progress |
| totalOverdueVisitsCount | LiveData\<Int\> | Overdue visits |
| scheduledVisits | LiveData\<Int\> | Future scheduled visits |
| requiringPartsVisits | LiveData\<Int\> | Awaiting parts |
| visitsInCurrentWeek | LiveData\<String\> | Week summary |

**WIP Dashboard Permissions** (enum values):
- `MobileWipVisitsInProgressView`
- `MobileWipOverdueVisitsView`
- `MobileWipScheduledVisitsView`
- `MobileWipRequiringPartsVisitsView`
- `MobileWipVisitsInCurrentWeekView`

**AI Summary**: `GetAiSummaryByLevelUseCase` returns AI-generated summary text per KPI level (in-progress, overdue, etc.). Requires network.

### 2.3 Business Rules

- WIP Dashboard access gated by `GetWipUserPermissionUseCase` (at least one permission required)
- Menu items gated by `CheckSubscribedAdvanceFeatureUseCase` (Lone Worker, Stock Sign Off, Refcom, etc.)
- Dashboard items assembled dynamically: core items + subscription checks + system settings + user permissions
- KPI counts calculated from local Room database visits
- Refresh on fragment resume (`refreshCurrentDashboardFragment()`)

### 2.4 Offline Behavior

| Works Offline | Requires Network |
|---------------|-----------------|
| Cached visit counts (KPI tiles) | AI Summary generation |
| Navigate to synced visits | Live permission checks |
| View cached menu items | Feature subscription checks |

### 2.5 Key Source Files

| Layer | Path |
|-------|------|
| Dashboard Activity | `jobs/ui/dashboard/DashBoardActivity.kt` |
| Home Fragment | `jobs/ui/dashboard/fragments/home/HomeFragment.kt` |
| Segmentation Activity | `presentation/ui/menu/segmentationDashboard/SegmentationDashboardActivity.kt` |
| Segmentation Fragment | `presentation/ui/menu/segmentationDashboard/dashboardSegment/SegmentationDashboardFragment.kt` |
| Segmentation VM | `presentation/ui/menu/segmentationDashboard/dashboardSegment/SegmentationDashboardViewModel.kt` |
| WIP Permission UC | `domain/usecase/segmentationDashboard/GetWipUserPermissionUseCase.kt` |
| AI Summary UC | `domain/usecase/segmentationDashboard/GetAiSummaryByLevelUseCase.kt` |
| Nav Graph | `res/navigation/nav_segmentation_dashboard.xml` |

---

## 3. Visit Management (Core Feature)

### 3.1 Visit Lists — Screen Flows

```
VisitsFragment (parent with tabs)
  ├─ TodayVisitsFragment — visits scheduled for current day
  ├─ WorkingVisitsFragment — visits in progress (travelling, on-site)
  └─ AllVisitsFragment — all assigned visits with sorting
       └─ FilterVisitsActivity — date, job type, job category filtering
```

### 3.2 Visit Detail — Screen Flows

```
VisitDetailActivity (container)
  ├─ VisitDetailHeaderFragment (status buttons, action menu)
  ├─ VisitDetailFragment (basic visit information)
  ├─ VisitOtherDetailsFragment (tabbed: Job, Customer, Site, Team, Summary, Status History, Site History)
  └─ VisitActionsFragment (parts, attachments, expenses, notes, logs, forms, assets)
```

### 3.3 Data Models

**JobVisit** (Room entity, core visit record):

| Field | Type | Description |
|-------|------|-------------|
| localAutoId | Int | PK (auto-generated) |
| id | Int? | Server ID |
| userId | String? | Engineer user ID |
| jobNumber | String? | Unique job identifier |
| engineerName | String? | Assigned engineer |
| revisitReason | String? | Reason if revisit needed |
| statusId | Int? | Current status ID |
| statusDescription | String? | Status text |
| visitStartDate | Date? | When visit started |
| visitEndDate | Date? | When visit ended |
| note | String? | Visit notes |

**VisitDetails** (Room entity, extended visit info):

| Field | Type | Description |
|-------|------|-------------|
| visitId | Int? | FK to visit |
| visitNumber | String? | Display identifier |
| jobId | Int? | FK to parent job |
| jobNumber | String? | Job reference |
| statusId | Int? | Current status |
| status | String? | Status description |
| signatureRequired | Boolean? | Signature mandatory flag |
| statusDate | Date? | When status set |
| startDate / endDate | Date? | Visit time window |
| isPPMJob | Boolean? | Preventive maintenance flag |
| isSuspended | Boolean? | Suspended flag |
| isTeamVisit | Boolean? | Team assignment flag |
| teamId | String? | Team reference |

**VisitStatusAudit** (Room entity, status audit trail):

| Field | Type | Description |
|-------|------|-------------|
| localAutoId | Long | PK |
| visitId | Int? | FK to visit |
| userId | String? | Engineer ID |
| uniqueKey | String? | Unique identifier |
| statusId | Int? | Status code |
| statusDate | Date? | When status occurred |

**VisitNote** (Room entity):

| Field | Type | Description |
|-------|------|-------------|
| id | Int? | Server ID |
| visitId | Int? | FK to visit |
| notes | String? | Note content |
| dateCreated | Date? | Created timestamp |
| isPrivate | Boolean? | Private flag |
| user | String? | Created by |
| isNotifyOffice | Int? | Notify flag (0/1) |
| customUniqueKey | String? | Custom identifier |

### 3.4 Visit Status Enum (VisitStatus.kt)

| Status | Value | Display String |
|--------|-------|---------------|
| NEW_JOB | 0 | "New Job" |
| REJECTED | 5 | "Rejected" |
| ABORTED | 10 | "Aborted" |
| ACCEPTED | 15 | "Accepted" |
| TRAVELLING | 35 | "Travelling" |
| ON_SITE | 40 | "On Site" |
| LEFT_SITE | 45 | "Left Site" |
| COMPLETED | 55 | "Completed" |
| QUICK_COMPLETED | 56 | "Quick Completed" |
| CANCELLED | 65 | "Cancelled" |
| CANCELLED_ON_ACK | 70 | "Cancelled" |
| ABANDON_TRAVEL | 75 | "Abandoned" |
| JOB_UPDATED | -100 | "Job Updated" |
| NO_ACCESS | -200 | "No Access" |
| AT_HOME | -300 | "At Home" |
| TRAVEL_HOME | -400 | "Travelling Home" |
| ABORT_HOME | -500 | "Abort (Home)" |

### 3.5 Status Transition Rules

```
NEW_JOB (0) → ACCEPTED (15), REJECTED (5)
ACCEPTED (15) → TRAVELLING (35), REJECTED (5)
TRAVELLING (35) → ON_SITE (40), ABANDON_TRAVEL (75), REJECTED (5)
ON_SITE (40) → LEFT_SITE (45), COMPLETED (55), QUICK_COMPLETED (56),
                NO_ACCESS (-200), ABORTED (10)
LEFT_SITE (45) → AT_HOME (-300), TRAVEL_HOME (-400)
AT_HOME (-300) → TRAVEL_HOME (-400), ABORT_HOME (-500)
TRAVEL_HOME (-400) → AT_HOME (-300)

Terminal States: COMPLETED, REJECTED, ABORTED, NO_ACCESS, CANCELLED, ABANDON_TRAVEL
```

### 3.6 Visit Completion Wizard (7-Step)

**Activity**: `CompleteStatusActivity`

| Step | Fragment | Description |
|------|----------|-------------|
| 1 | MandatoryQuestionsFragment | Attachments/parts/expenses count, status date/time picker |
| 2 | IssueNotResolvedFragment | "Is issue resolved?" (Yes/No radio); if No → revisit reason dropdown |
| 3 | Recommendations | Optional: recommendation text, actual fault code, sub-fault code, make correction toggle |
| 4 | Revisit Reason Details | Conditional: fault code/sub-fault code selection |
| 5 | VisitNotesFragment | Existing notes display, add new note |
| 6 | EngineerSignatureFragment | Signature canvas + clear button |
| 7 | CustomerSignatureFragment | Customer name, position, signature canvas |

**Completion Data (DTOVisitComplete)**: visitId, jobId, statusDate, isIssueResolved, reasonId, reason, recommendation, actualSubFaultCodeId, customerName, customerPosition, customerSignature, engineerSignature, cancelOpenVisits, totalVisitAttachment

### 3.7 Sync Queue (SyncActionType enum)

| Action | Value | Description |
|--------|-------|-------------|
| JOB_ACCEPTED | 1 | Accept job |
| JOB_REJECTED | 2 | Reject with reason |
| JOB_ABORTED | 3 | Abort visit |
| TRAVELLING_TO_JOB_SITE | 4 | Travel status |
| REACHED_ON_SITE | 5 | On-site arrival |
| LEFT_SITE | 6 | Leave site with signatures |
| JOB_COMPLETED | 7 | Full completion |
| VISIT_NOTE_ADDED | 8 | Note added |
| VISIT_ATTACHMENT_ADDED | 9 | Photo/document |
| VISIT_EXPENSE_ADDED | 10 | Expense item |
| VISIT_PART_ADDED | 12 | Part used |
| AT_HOME | 23 | At home status |
| ABANDON_TRAVEL | 31 | Abandon travel |
| NO_ACCESS | 37 | No access |
| TRAVELLING_TO_HOME | 50 | Travel home |
| VISIT_ABORT_HOME | 63 | Abort from home |

### 3.8 API Interactions

**Update Visit Status**:
- **Request**: `UpdateVisitByPostActionRequest` — userId, visitId, actionType (SyncActionType), actionParameters (JSON), isUTCTime
- **Response**: `UpdateVisitByPostActionResponse` — `updateVisitByPostActionResult: Boolean?`

**AcceptVisit ActionParams**: uniqueKey, statusId, locationLatitude, locationLongitude, locationProvider, travelingSpeed, deviceUUID, applicationSource, statusDate, timestamp

**Completion ActionParams**: All AcceptVisit fields PLUS customerName, customerPosition, customerSignature, engineerSignature, revisitRequired, issueResolved, reasonId, reason, note, customerSignatureWidth, engineerSignatureWidth, actualSubFaultCodeId, totalVisitAttachment, cancelOpenVisits

### 3.9 Offline Behavior

1. All changes saved to Room database immediately
2. VisitStatusAudit updated before API call
3. SyncQueue entry created with `isSynced=false`
4. GPS coordinates captured and stored
5. `SyncUpdateVisitWorker` processes queue on network return
6. Server-side timestamp comparison (UTC) for conflict resolution

### 3.10 Key Source Files

| Layer | Path |
|-------|------|
| Visit Lists | `jobs/ui/dashboard/fragments/visit/VisitsFragment.kt` |
| Today Visits | `jobs/ui/dashboard/fragments/visit/fragments/todayvisits/TodayVisitsFragment.kt` |
| Visit Detail | `jobs/ui/dashboard/fragments/visit/visitDetails/VisitDetailActivity.kt` |
| Status Header | `jobs/ui/dashboard/fragments/visit/visitDetails/visitHeader/VisitDetailHeaderViewModel.kt` |
| Complete Wizard | `jobs/ui/dashboard/fragments/visit/visitDetails/visitHeader/completeStatus/CompleteStatusActivity.kt` |
| Quick Complete | `jobs/ui/dashboard/fragments/visit/visitDetails/quickComplete/QuickCompleteActivity.kt` |
| Quick Actions | `jobs/ui/dashboard/fragments/visit/bottomsheets/quickactions/QuickActionsBottomSheetFragment.kt` |
| Visit Entity | `data/db/entity/joblogic/JobVisit.kt` |
| VisitDetails Entity | `data/db/entity/joblogic/VisitDetails.kt` |
| StatusAudit Entity | `data/db/entity/joblogic/VisitStatusAudit.kt` |
| Visit Repo | `data/repository/joblogic/VisitRepositoryImpl.kt` |
| Status Enum | `jobs/utils/enums/VisitStatus.kt` |
| SyncAction Enum | `jobs/utils/enums/SyncActionType.kt` |
| Sync Worker | `syncQueueProcessor/visits/SyncUpdateVisitWorker.kt` |

---

## 4. Assets & Equipment

### 4.1 Screen Flows

```
AssetsActivity (nav_asset.xml)
  ├─ JobAssetFragment — assets linked to current job
  ├─ SiteAssetFragment — all site-level assets
  ├─ AssetDetailParentFragment (ViewPager tabs)
  │    ├─ AssetDetailFragment — core asset info
  │    └─ AdditionalInfoFragment — service tasks, kit parts, related assets,
  │         taps & brands, job history, asset forms
  ├─ CreateNewAssetFragment — create new asset on-site
  ├─ EditAssetFragment — edit asset properties
  ├─ CompleteAssetFragment — mark asset completed
  └─ InCompleteAssetFragment — mark incomplete with reason
```

### 4.2 Data Models

**JobAsset** (Room entity — 40+ fields):

| Field | Type | Description |
|-------|------|-------------|
| id | Int | PK |
| userId | String? | Scope |
| uniqueKey | String? | Unique ID |
| qrCode | String? | QR/barcode |
| visitId | Int? | FK to visit |
| siteAssetId | Int? | FK to site asset |
| equipmentClassId | Int? | Classification |
| assetDescription | String? | Display name |
| assetNumber | String? | Asset identifier |
| serialNumber | String? | Serial tracking |
| location | String? | Physical location |
| completed | Boolean? | Completion flag |
| dateCompleted | Date? | Completion timestamp |
| refrigerantTypeId | Int? | FK to gas type |
| refrigerantTypeEnabled | Boolean? | Refrigerant tracking flag |
| refrigerantCharge | Double? | Current charge amount |
| serviceType | String? | Service classification |
| serviceDuration | String? | Duration estimate |
| make | String? | Manufacturer |
| model | String? | Model number |
| warrantyExpiryDate | Date? | Warranty expiry |
| isActive | Boolean? | Visibility flag |
| isSuspended | Boolean? | Prevent changes |
| panelWidth / panelHeight | Double? | Panel-specific dimensions |
| serviceKitId | String? | Service kit reference |

**ServiceTypeTask** (Room entity):

| Field | Type | Description |
|-------|------|-------------|
| id | Int | PK |
| visitId | Int? | FK to visit |
| assetId | Int? | FK to asset |
| description | String? | Task description |
| isCompleted | Boolean? | Completion flag |
| isMandatory | Boolean? | Required flag |
| dateCompleted | Date? | When completed |
| serviceOrder | Int? | Display order |
| reasonId | String? | Incomplete reason |

**ServiceKitParts** (Room entity):

| Field | Type | Description |
|-------|------|-------------|
| serviceKitId | String? | FK to kit |
| partId | Int? | Part reference |
| partNumber | String? | SKU |
| partDescription | String? | Display name |
| quantity | Double? | Allocated qty |
| used | Double? | Used qty |
| jobAssetId | Int? | FK to asset |

**AssetTapAndBrand** (Room entity — refrigeration-specific):
- budwiserBrandId, assetGuidId, tapNumber, dateCreated

### 4.3 Business Rules

- `completed: Boolean` marks asset as done; requires `dateCompleted`
- `isSuspended` prevents changes for site assets
- Refrigerant fields only active when `refrigerantTypeEnabled = true`
- Mandatory fields: assetNumber, equipmentClassId
- Related assets linked via `masterId` field (parent/child)
- QR code scanning via JLScanner module for asset lookup

### 4.4 Offline Behavior

Room database is source of truth. Assets cached locally with sync queues. Attachments stored with local file paths, upload queued. Service type tasks stored locally, synced on connectivity.

### 4.5 Key Source Files

| Layer | Path |
|-------|------|
| Job Assets Fragment | `presentation/ui/visit/visitDetail/visitAction/asset/jobAsset/JobAssetFragment.kt` |
| Asset Detail | `presentation/ui/visit/visitDetail/visitAction/asset/assetDetailParent/assetDetail/AssetDetailFragment.kt` |
| Create Asset | `presentation/ui/visit/visitDetail/visitAction/asset/createAsset/CreateNewAssetFragment.kt` |
| Related Assets | `presentation/ui/visit/visitDetail/visitAction/asset/assetDetailParent/additionalInfo/relatedAsset/RelatedAssetsFragment.kt` |
| Taps & Brands | `presentation/ui/visit/visitDetail/visitAction/asset/assetDetailParent/additionalInfo/tapAndBrand/TapAndBrandFragment.kt` |
| Service Tasks | `presentation/ui/visit/visitDetail/visitAction/asset/assetDetailParent/additionalInfo/serviceTypeTask/ServiceTypeTasksFragment.kt` |
| Service Kit Parts | `presentation/ui/visit/visitDetail/visitAction/asset/assetDetailParent/additionalInfo/serviceKitParts/ServiceKitPartsFragment.kt` |
| Job History | `presentation/ui/visit/visitDetail/visitAction/asset/assetDetailParent/additionalInfo/jobHistory/JobHistoryFragment.kt` |
| Entities | `data/db/entity/joblogic/{JobAsset, SiteAsset, ServiceTypeTask, AssetTapAndBrand, ServiceKitParts}.kt` |
| DAOs | `data/db/dao/joblogic/{JobAssetDao, SiteAssetDao, ServiceTypeTasksDao}.kt` |
| Nav Graph | `res/navigation/nav_asset.xml` |

---

## 5. Refrigerant Compliance (Refcom / F-Gas)

### 5.1 Screen Flows

```
RefcomActivity (nav_refcom.xml)
  ├─ RefcomMenuFragment — main refcom menu
  ├─ RefcomAssetFragment — asset refrigerant transactions view
  │    ├─ AddRemovalOrAdditionFragment — add/remove gas
  │    ├─ AddCorrectionFragment — correct transaction
  │    └─ AddLeakCheckFragment — leak check
  ├─ MyCylinderFragment — engineer's assigned cylinders
  │    ├─ ReturnToSiteFragment
  │    ├─ ReturnToSupplierFragment
  │    ├─ ReturnToStockLocationFragment
  │    └─ ReturnToEngineerFragment
  ├─ CreateCylinderFragment — create new cylinder
  ├─ RefcomCollectCylinderFragment — collect cylinders
  │    ├─ CollectSiteFragment
  │    ├─ CollectCylinderFragment (storeroom)
  │    └─ CollectStockLocationFragment
  ├─ RefcomAuditFragment — audit logbook
  └─ CylinderScanResultFragment — QR scan results
```

### 5.2 Data Models

**GasCylinderTransactionType** (enum):

| Type | Value | Description |
|------|-------|-------------|
| ADDITION | 1 | Add refrigerant |
| REMOVAL | 2 | Remove refrigerant |
| REVERT | 4 | Undo transaction |
| CORRECTION | 5 | Correct previous |
| LEAK_CHECK | 6 | Safety leak test |
| ASSET_HISTORY | 7 | Historical record |

**CylinderType** (enum):

| Type | Value | Description |
|------|-------|-------------|
| RECOVERY_RECEIVER | 0 | Recovery / Receiver |
| VIRGIN | 1 | Virgin gas |
| WASTE | 2 | Waste gas |
| NON_REFRIGERANT_TYPE | 3 | Non-refrigerant |

**DTOCylinder** (domain model):

| Field | Type | Description |
|-------|------|-------------|
| id | Int | Cylinder ID |
| type | CylinderType | Cylinder classification |
| refrigerantTypeId | Int | Gas type reference |
| weight | Double | Full weight |
| currentWeight | Double | Current weight |
| remainingWeight | Double | Remaining capacity |
| serialNo | String | Serial number |
| QRCode | String | QR code identifier |
| engineerStringId | String | Assigned engineer |
| siteId | Int? | Site location |
| stockLocationId | Int? | Stock location |
| inStoreroom | Boolean | In storeroom flag |
| isActive | Boolean | Active flag |
| engineerSignatureData | String? | Signature on transfer |
| wasteReceiverSignatureData | String? | Waste receiver signature |

**DTORefrigerantDetails** (~75 fields): refrigerantCharge, refrigerantGWP, co2Equivalent, isSuspended, transactionExisted, equipmentClassID, assetID, serialNumber, make, model, installationDate, warrantyExpiryDate, estimatedReplacementDate

**DTOLogBookTransaction**: logType, assetNo, systemId, jobNumber, date, refrigerationType, quantity, gasCylinderId, leakLocationDescription, checkResult, followUpActions, isPassed, isGasLeak, isAssetSuspended

### 5.3 Business Rules

- **Leak Check**: checkResult (Pass/Fail), followUpActions required if failed, isGasLeak flag
- **Cylinder Weight Tracking**: weight (full) → currentWeight → remainingWeight
- **F-Gas Compliance**: GWP calculated, CO2 equivalent tracked, discontinued refrigerants flagged
- **Asset Suspension**: `isSuspended` prevents further refrigerant operations
- **Cylinder Location Chain**: Engineer → Site → StockLocation/Storeroom → Supplier
- **Signature Capture**: Required on waste disposal/cylinder transfers

### 5.4 Key Source Files

| Layer | Path |
|-------|------|
| Refcom Activity | `presentation/ui/menu/refcom/RefcomActivity.kt` |
| My Cylinders | `presentation/ui/menu/refcom/myCylinder/MyCylinderFragment.kt` |
| Audit Log | `presentation/ui/menu/refcom/audit/RefcomAuditFragment.kt` |
| Refcom Asset | `presentation/ui/visit/visitDetail/visitAction/asset/assetDetailParent/additionalInfo/refcomAsset/RefcomAssetFragment.kt` |
| Transaction Enums | `jobs/utils/enums/GasCylinderTransactionType.kt`, `CylinderType.kt` |
| Refrigerant Type Entity | `data/db/entity/joblogic/RefrigerantType.kt` |
| DTOs | `domain/dto/joblogic/{DTORefrigerantType, DTORefrigerantDetails, DTOMultiCylinder}.kt` |
| Nav Graph | `res/navigation/nav_refcom.xml` |

---

## 6. Tasks & Checklists

### 6.1 Screen Flows

```
TaskActivity (nav_task.xml)
  ├─ TasksFragment — task list for visit
  ├─ TaskDetailFragment — task detail with sub-tasks
  ├─ SubTaskDetailFragment — individual sub-task
  └─ AddTaskFragment — add task from library
```

### 6.2 Data Models

**JobTask** (Room entity): id, visitId, uniqueId, summary, task (description), isMandatory, isHandymanTask, customTaskUniqueKey, dateAdded

**JobSubTask** (Room entity): localAutoId, visitId, uniqueId, description, duration, isMandatory, jobTaskUniqueId, isCompleted (nullable: true=done, false=incomplete, null=N/A), dateCompleted, reasonId

**InCompleteTaskReasons** (Room entity): uniqueId, description, reasonType

**HandymanTaskAction** (enum): NONE(0), COMPLETE_TASK_OR_RAISE_REACTIVE(1), INCOMPLETE_AND_MOVE_TO_NEXT_VISIT(2), INCOMPLETE_AND_CANT_MOVE(3)

### 6.3 Business Rules

- `isMandatory = true` → must complete before leaving visit
- Sub-task `isCompleted`: true = done, false = incomplete (requires reasonId), null = N/A
- All mandatory sub-tasks must be completed before parent task can be marked done
- Handyman tasks have special actions (raise reactive job, move to next visit)
- Task attachments follow same pattern as visit attachments

### 6.4 Key Source Files

| Layer | Path |
|-------|------|
| Tasks Fragment | `presentation/ui/visit/visitDetail/visitAction/task/list/TasksFragment.kt` |
| Task Detail | `presentation/ui/visit/visitDetail/visitAction/task/detail/TaskDetailFragment.kt` |
| Sub-Task Detail | `presentation/ui/visit/visitDetail/visitAction/task/detail/subTask/SubTaskDetailFragment.kt` |
| Entities | `data/db/entity/joblogic/{JobTask, JobSubTask, InCompleteTaskReasons, TaskLine}.kt` |
| Use Cases | `domain/usecase/task/{FlowGetJobTasksUseCase, UpdateTaskByUniqueIdUseCase, AddJobTaskUseCase}.kt` |
| Nav Graph | `res/navigation/nav_task.xml` |

---

## 7. Parts & Materials

### 7.1 Screen Flows

```
PartActivity (nav_part.xml)
  ├─ Part list (visit parts)
  ├─ addJobPart — add part from library
  ├─ createPart — create new custom part
  ├─ edit — edit existing part
  ├─ addEquipment — add equipment item
  ├─ createEquipment — create new equipment
  ├─ searchJobPart — paginated library search
  └─ partArena — Part Arena import (Android share intent ACTION_SEND)
```

### 7.2 Data Models

**VisitPart** (Room entity):

| Field | Type | Description |
|-------|------|-------------|
| id | Long | PK |
| visitId | Int? | FK to visit |
| partId | Int? | Part master reference |
| partNumber | String? | SKU |
| description | String? | Part description |
| partQuantity | Double? | Quantity used |
| cost | Double? | Unit cost |
| sellPrice | Double? | Selling price |
| partUseSource | Int? | Source code |
| isFromStock | Boolean? | From inventory flag |
| isSerialNumbered | Int? | Serial tracking (0/1) |
| locationId | Int? | Stock location |
| rackShelfId | Int? | Rack/shelf position |
| associatedAssets | String? | Related assets (JSON) |
| serviceKitId | String? | Service kit reference |
| issueTransactionId | String? | Stock issue reference |
| stockRecordId | String? | Stock record reference |

**Part** (Room entity): partId, partNumber, description, sellPrice, price, isAsset, equipmentClass, make, model, partLibraryId, isSerialNumbered

**PartSerialNumbers** (Room entity): serializedNumber, partId, visitPartUniqueKey, dateAdded

### 7.3 Business Rules

- **Quantity**: Max value validated via `AppConstants.QUANTITY_MAX_VALUE`
- **Serial Numbers**: `isSerialNumbered = 1` activates serial number tracking
- **Issue from Stock**: Calls `IssuePartFromStockUseCase` → API returns issueTransactionId, stockRecordId, stockPrice
- **Part Arena**: Receives parts via Android `ACTION_SEND` intent from external catalog

### 7.4 Sync Queue

- `VISIT_PART_ADDED` (12), `VISIT_PART_REMOVED` (13)
- Action params: partUseSource, cost, uniqueKey, partNumber, description, partQuantity, sellPrice, serialNumbers, locationId, associatedAssets

### 7.5 Key Source Files

| Layer | Path |
|-------|------|
| Part Activity | `presentation/ui/visit/visitDetail/visitAction/part/PartActivity.kt` |
| Entities | `data/db/entity/joblogic/{VisitPart, Part, PartLibrary, PartCategory, PartSerialNumbers}.kt` |
| Use Cases | `domain/usecase/part/addVisitPart/{AddVisitPartUseCase, IssuePartFromStockUseCase}.kt` |
| Repositories | `data/repository/joblogic/{VisitPartRepository, PartRepository}.kt` |

---

## 8. Notes & Links

### 8.1 Screen Flows

```
NoteLinks parent (visit actions)
  ├─ Visit Notes (CRUD, public/private)
  ├─ Site Notes (CRUD, persistent to site)
  ├─ Internal Notes (CRUD, back-office only)
  ├─ Job Notes (read-only)
  ├─ Quote Notes (read-only)
  ├─ Links (URL/document links per entity)
  └─ Phrase Book (reusable text snippets)
```

### 8.2 Data Models

**VisitNote** (Room entity): id, visitId, notes, dateCreated, isPrivate, user, isNotifyOffice (0/1), customUniqueKey
**SiteNote** (Room entity): id, siteId, notes, dateCreated, isPrivate, user, customUniqueKey
**InternalNote** (Room entity): noteId, visitId, notes, dateCreated, isPrivate, user, customUniqueKey
**JobNotes** (Room entity): id, jobId, notes, dateCreated, isPrivate, user
**NoteLinks** (Room entity): id, entityKeyId, noteId, url, urlText, entityType, visitId

### 8.3 Business Rules

- `isPrivate: Boolean` controls visibility (public = customer-visible, private = internal only)
- `isNotifyOffice: Int (0/1)` triggers office notification
- Entity types differentiate visit, site, job, quote, internal notes
- Phrase Book provides reusable text for faster note creation
- Notes created offline with `customUniqueKey`, synced when online

### 8.4 Key Source Files

| Layer | Path |
|-------|------|
| Presentation | `presentation/ui/visit/visitDetail/visitAction/noteLinks/` |
| Visit Note VM | `presentation/ui/visit/visitDetail/visitAction/noteLinks/visitNote/VisitNoteViewModel.kt` |
| Site Note VM | `presentation/ui/visit/visitDetail/visitAction/noteLinks/siteNote/SiteNoteViewModel.kt` |
| Internal Note VM | `presentation/ui/visit/visitDetail/visitAction/noteLinks/internalNote/InternalNoteViewModel.kt` |
| Phrase Book VM | `presentation/ui/visit/visitDetail/visitAction/noteLinks/phraseBook/PhraseBookViewModel.kt` |
| Entities | `data/db/entity/joblogic/{VisitNote, SiteNote, InternalNote, JobNotes, QuoteNotes, NoteLinks}.kt` |
| DAOs | `data/db/dao/joblogic/{VisitNoteDao, SiteNoteDao, InternalNoteDao, JobNoteDao, QuoteNoteDao, NoteLinksDao}.kt` |
| Use Cases | `domain/usecase/notesAndLinks/` |

### 8.5 Notes Offline Behavior

All notes stored in Room database. Notes created offline with `customUniqueKey` and synced via sync queue actions: `CreateVisitNote`, `UpdateVisitNote`, `CreateSiteNote`, `UpdateSiteNote`, `CreateInternalNote`, `UpdateInternalNote`, `DeleteNote`. Phrase Book items sync via `CreatePhraseBook` action.

**Permissions**: `MOBILE_VISIT_*_NOTE_*` (5037-5040), `MOBILE_ADD_SITE_NOTE` (80001), `MOBILE_DELETE_SITE_NOTE` (80002), `MOBILE_EDIT_VISIT_NOTE` (5051), `MOBILE_DELETE_VISIT_NOTE` (5052). Default visibility controlled by system setting `NOTES_DEFAULT_PUBLIC_VISIBILITY` (keyId: 17).

---

## 9. Attachments & Photo Editing

### 9.1 Screen Flows

```
Visit Attachment flow:
  ├─ Attachment list (FlowListVisitAttachmentsUseCase)
  ├─ Add attachment (AddVisitAttachmentUseCase — generates uniqueGuid + batchId)
  ├─ Edit attachment (EditVisitAttachmentUseCase — description/privacy)
  ├─ Delete attachment (DeleteVisitAttachmentUseCase — marks for deletion, queues sync)
  ├─ Download attachment (DownloadVisitFileUseCase — from blob storage)
  └─ Photo Editor (editphoto/ + cropping/ + tools/)

Attachment Types:
  ├─ Visit Attachments — evidence of work (before/after)
  ├─ Site Attachments — persistent site photos
  ├─ Customer Attachments — customer-level docs
  ├─ Asset Attachments — per-asset photos/docs
  ├─ Job Attachments — job-level attachments
  └─ Quote Attachments — quote-level attachments
```

### 9.2 Data Models

**VisitAttachment** (Room entity):

| Field | Type | Description |
|-------|------|-------------|
| id | Int | PK |
| visitId | Int | FK to visit |
| fileName | String | File name |
| filePath | String | Local file path |
| description | String | Display description |
| isPrivate | Boolean | Privacy flag |
| isUploaded | Boolean | Upload status |
| isDownloaded | Boolean | Download status |
| isCreatedOnDevice | Boolean | Locally created flag |
| batchId | String | Batch upload group |
| uniqueGuid | String | Global unique ID |
| nextAttemptDate | Long | Retry schedule |
| attemptDelay | Int | Backoff delay (default 180s) |
| failedAttemptCount | Int | Retry counter |
| exception | String | Last error |
| sasCreatedOn | Date? | Azure SAS token date |

**SiteAttachments**, **CustomerAttachments**, **AssetAttachment** — same structure with entity-specific FKs.

### 9.2 Business Rules

- Upload retry: exponential backoff via `attemptDelay`
- Batch upload: grouped by `batchId`
- Azure Blob Storage: SAS token management via `sasCreatedOn`
- Photo editor: crop, brightness/contrast, drawing brush, shapes, text overlay (photoeditor module)

### 9.3 Key Source Files

| Layer | Path |
|-------|------|
| Attachments | `presentation/ui/visit/visitDetail/visitAction/attachment/` |
| Photo Editor | `presentation/ui/visit/visitDetail/visitAction/attachment/editphoto/` |
| Entities | `data/db/entity/{extended/VisitAttachment, joblogic/SiteAttachments, joblogic/CustomerAttachments}.kt` |
| Sync | `synchronization/syncQueue/syncAttachments/` |
| Photo Editor Module | `photoeditor/` |

---

## 10. Invoicing & Payments

### 10.1 Screen Flows

```
InvoiceActivity (nav_invoice.xml)
  ├─ InvoicesListFragment — invoice list for visit/job
  ├─ InvoiceDetailFragment — create/view/edit invoice
  ├─ InvoiceLineFragment — add/edit/delete line items
  ├─ ApproveInvoiceConfirmationFragment — approve draft
  ├─ SearchTaxRateAndNominalCodeFragment — tax/nominal lookup
  └─ PaymentActivity
       ├─ PaymentByCardViewModel (Stripe integration)
       ├─ PaymentByOtherMethodViewModel (cash, cheque)
       └─ PaymentElementViewModel (Stripe-hosted UI)
```

### 10.2 Data Models

**DTOInvoice** (domain):

| Field | Type | Description |
|-------|------|-------------|
| invoiceId | Int | Invoice ID |
| invoiceNumber | String | Display number |
| isDraft | Boolean | Draft flag |
| grandTotal | Double | Grand total |
| subTotal | Double | Subtotal |
| totalVatAmount | Double | VAT amount |
| totalIncludingVat | Double | Total with VAT |
| totalExcludingVat | Double | Total without VAT |
| totalPayment | Double | Amount paid |
| remainingBalance | Double | Outstanding balance |
| globalDiscount | Double | Invoice-level discount |
| isEnabledMultipleCurrencies | Boolean | Multi-currency flag |
| conversionRate | Double | Exchange rate |

**DTOInvoiceLine** (domain): description, quantity, pricePerUnit, discountAmount, discountPercentage, taxCodeId, taxCodeDescription, vatRateValue, nominalCodeId, nominalCodeDescription, totalExcludingVat, totalIncludingVat, totalVatAmount

### 10.3 Business Rules

- **Pricing**: itemPrice = pricePerUnit × quantity; discountedPrice = itemPrice - discount; totalVat = totalExcl × (vatRate/100)
- **Workflow**: Draft → Approved → Payment
- **Permissions** (UserInvoiceSettingEnum): VIEW_APPROVED(5001), CREATE(5002), EDIT(5003), TAKE_PAYMENT(5004), ADD_LINE(5005)
- **Stripe**: Card scan via ML (SSD/YOLO models), Payment Element for 3D Secure
- **Async Payment**: `TryLockInvoiceInAsyncPaymentProgressUseCase` prevents concurrent processing

### 10.4 Key Source Files

| Layer | Path |
|-------|------|
| Invoice Activity | `presentation/ui/visit/visitDetail/visitAction/invoice/InvoiceActivity.kt` |
| Payment | `presentation/ui/visit/visitDetail/visitAction/invoice/payment/` |
| Stripe Scan | `presentation/ui/visit/visitDetail/visitAction/invoice/payment/paymentByCard/stripeScan/` |
| DTOs | `domain/dto/joblogic/{DTOInvoice, DTOInvoiceLine}.kt` |
| Responses | `data/network/response/{InvoiceResponse, InvoiceLineResponse}.kt` |
| Use Cases | `domain/usecase/invoices/` |

---

## 11. Expenses

### 11.1 Data Models

**VisitExpense** (Room entity): id (Long), visitId, expenseId, description, cost (Double), quantity (Double), isActive, dateCreated, uniqueKey
**Expense** (Room entity — types library): id, description, uniqueId
**NonJobExpenseAttachment** (Room entity): uniqueId, expensesId, expensesDescription, quantity, costValue, taxCodeId, nominalCodeId, dateIncurred, attachmentId, fileName, filePath

### 11.2 Business Rules

- **Quantity**: Validated against `AppConstants.QUANTITY_MAX_VALUE`
- **Cost**: Validated against `AppConstants.COST_MAX_VALUE`, must be numeric
- **Error Codes**: QuantityOutOfRange, CostOutOfRange, ERROR_EXPENSE_EXISTS(220)
- **Sync**: VISIT_EXPENSE_ADDED(10), VISIT_EXPENSE_REMOVED(11)

### 11.3 Key Source Files

| Layer | Path |
|-------|------|
| Visit Expenses | `presentation/ui/visit/visitDetail/visitAction/expenses/` |
| Non-Job Expenses | `presentation/ui/menu/nonJobExpenses/` |
| Entities | `data/db/entity/joblogic/{VisitExpense, Expense, NonJobExpenseAttachment}.kt` |
| Use Cases | `domain/usecase/expense/{AddExpenseUseCase, FlowGetVisitExpensesUseCase}.kt` |

---

## 12. SOR Items (Schedule of Rates)

### 12.1 Screen Flows

```
SOR Items (visit action)
  ├─ SORItemsListFragment — paginated list
  ├─ AddSORItemFragment — add from library
  ├─ EditSORItemFragment — modify existing
  ├─ SORItemDetailFragment — view with rate splits
  └─ SearchSORItemFragment — library search
```

### 12.2 Data Models

**DTOSORItems** (domain — extensive pricing model):

| Field | Type | Description |
|-------|------|-------------|
| sorId | Int | SOR item ID |
| jobId | Int | FK to job |
| scheduleOfRateLibraryId | Int | Library reference |
| scheduleOfRateItemId | Int | Item reference |
| scheduleOfRateItemCode | String | Item code |
| quantity | Double | Quantity |
| costPerUnit | Double | Cost per unit |
| sellPerUnit | Double | Selling price per unit |
| itemSellValue | Double | Total selling value |
| priceCalculationType | Int | Calculation method |
| isChargeable | Boolean | Billable flag |
| uplift | Double | Markup % |
| discount | Double | Discount amount |
| taxCodeId | Int | Tax rate reference |
| customerContractId | Int? | Contract reference |
| limitedSORAccess | Boolean | Access restriction |
| scheduleOfRateItemSplits | List\<String\> | Multi-rate splits |
| isFixValue | Boolean | Fixed vs. variable pricing |
| scheduleOfRateItemCommentsRequired | Boolean | Comments mandatory |

### 12.3 Key Source Files

| Layer | Path |
|-------|------|
| Presentation | `presentation/ui/visit/visitDetail/visitAction/sorItems/` |
| Responses | `data/network/response/sorItems/` |
| DTOs | `domain/dto/joblogic/DTOSORItems.kt` |
| Data Sources | `data/network/apiClient/datasource/pagingDataSouce/sorItems/` |
| Use Cases | `domain/usecase/sorItems/` |

---

## 13. Stock Management

### 13.1 Screen Flows

```
StockActivity (nav_stock.xml)
  ├─ StockLocationFragment — stock locations list
  ├─ StockRackShelvesFragment — rack/shelf browser
  ├─ StockRackShelfDetailsFragment — shelf item details
  ├─ StockRecordsFragment — stock records list
  ├─ StockRecordDetailsFragment — individual record
  ├─ StockLocationDetailsFragment — location details
  ├─ StockReturnListFragment — returns list
  ├─ StockReturnDetailFragment — return details
  ├─ StockReturnRequestFragment — create return
  └─ VanStockRequestDetailFragment — van replenishment
```

### 13.2 Data Models & Enums

**StockRequestStatus**: NONE(0), AWAITING_PARTS(1), NOT_REQUIRED(2), ISSUED_STOCK(3), ISSUED_FROM_PO(4), CANCELLED(5), USED(7)

**StockSignOff Status**: PENDING(1), SIGNED_OFF(2), NOT_RECEIVED(3), CANCELLED(4)

**StockRecordLibraryType**: PART(1), EQUIPMENT(2), GAS(3)

**DTOStockRequest**: stockRequestId, jobId, visitId, stockId, status, totalIssuedQuantity, jobNumber, stockDescription, stockNumber, usedQuantity, requestedQuantity, reservedQuantity, locations, serialNumbers

### 13.3 Business Rules

- **Location Hierarchy**: Stock Location → Rack/Shelf → Stock Record
- **Status Transitions**: Pending statuses {AWAITING_PARTS, CANCELLED}; stock management statuses {ISSUED_STOCK, ISSUED_FROM_PO, USED, NOT_REQUIRED}; mark-as-used statuses {ISSUED_STOCK, ISSUED_FROM_PO, NOT_REQUIRED}
- **Quantity Management**: requestedQuantity vs totalIssuedQuantity; partial issues supported; validate available quantity before issuing
- **Serial Number**: Differentiate between selected and original serial numbers; serialized stock tracking

### 13.4 API Interactions (IStockRequestRepository)

| Method | Description |
|--------|-------------|
| `fetchStockRequests(visitId, jobId)` | List stock requests |
| `getStockRequestDetail(stockId)` | Single request detail |
| `updateStockRequestList(items)` | Bulk update requests |
| `updateStockRequestItem(item)` | Single item update |
| `getStockRequestCount(visitId, jobId)` | Count requests |
| `getStockAvailableQuantity(stockId, locationId, rackShelfId)` | Check availability |
| `createStockRequest(jobId, visitId, items)` | Create new request |
| `getPendingUnusedStocks(visitId)` | Check pending unused |
| `getReturnedStockLocations(userId)` | List return locations |
| `deleteStockRequest(id)` | Delete request |

### 13.5 Offline Behavior

Repository pattern abstracts local (Room DB) vs remote (API) data sources. Room database is single source of truth. Core listing functionality available offline from local database. Sync occurs when online.

### 13.6 Key Source Files

| Layer | Path |
|-------|------|
| Presentation | `presentation/ui/menu/stock/` |
| Domain DTOs | `domain/dto/joblogic/DTOStock*.kt` |
| Repository | `domain/repository/stockRequest/IStockRequestRepository.kt` |
| Data Sources | `data/network/apiClient/datasource/pagingDataSouce/stock/` |
| Responses | `data/network/response/stockRequest/` |
| Nav Graph | `res/navigation/nav_stock.xml` |

---

## 14. Picklist (Warehouse Picking)

### 14.1 Screen Flows

```
PicklistActivity (nav_picklist.xml)
  ├─ PicklistFragment — main picklist list
  ├─ PicklistTypeFragment — by type (Ready To Pick, Signed Off, Not Received, Returned)
  ├─ PicklistDetailFragment — detail with QR scan
  └─ SignOffSelectedPicklistAdapter — sign-off bottom sheet
```

### 14.2 Data Models & Enums

**PickListTypeEnum**: READY_TO_PICK(1), SIGNED_OFF(2), NOT_RECEIVED(3), RETURNED(4)

**PickListBasedEnum**: JOB_BASED(3), VISIT_BASED(4), VAN_REPLENISHMENT(5)

**VanStockRequestStatusEnum**: REQUESTED(1), CANCELLED(2), ISSUED(3), RESERVED(4), PARTIALLY_RESERVED(5), PARTIALLY_ISSUED(6)

**StockReturnStatusEnum**: PENDING(5), APPROVED(6), CANCELLED(7)

**DTOPicklist**: id, picklistNumber, status, stockRequestType, bayAreaId, bayArea, jobId, jobNumber, visitNumber, vanReplenishment, items

### 14.3 Business Rules

- Picklists categorized by type (Ready To Pick, Signed Off, Not Received, Returned)
- Can be job-based, visit-based, or van replenishment
- Sign-off with date and optional note; track signOffQuantity vs issueQuantity
- Van replenishment requests lifecycle: REQUESTED → ISSUED/CANCELLED/RESERVED
- Stock returns lifecycle: PENDING → APPROVED/CANCELLED
- Bay Area grouping for warehouse organization
- QR code scanning in detail view for item identification
- Permissions: VAN_REPLENISHMENT_REQUEST(2708), VAN_REPLENISHMENT_VIEW_REQUEST(2709), VAN_REPLENISHMENT_CANCEL_REQUEST(2710)
- Notification types: CANCEL_STOCK_SIGN_OFF(20), STOCK_SIGN_OFF_ASSIGN(21)

### 14.4 API Interactions (IPicklistRepository)

| Method | Description |
|--------|-------------|
| `getPicklistCount(visitId)` | Count for badge |
| `getPicklists(visitId, searchFilter, pageSize)` | Paginated list |
| `getPicklistByType(selectedTab, picklistId, pageSize)` | By type tab |
| `getPicklistDetail(picklistId, qrCode)` | Detail with QR |
| `signOffRequestList(picklistId, signOffDate, note, items)` | Sign off items |
| `notReceivedPickList(picklistId, signOffDate, note, items)` | Mark not received |
| `completePickList(picklistId)` | Complete picklist |
| `createVanReplenishmentRequest(items)` | Van replenishment |
| `cancelVanReplenishmentRequest(id)` | Cancel replenishment |
| `getStockInventory(searchFilter, pageSize)` | Inventory view |
| `createStockReturnRequest(returnLocationId, items)` | Create return |
| `cancelStockReturn(id)` | Cancel return |

### 14.5 Key Source Files

| Layer | Path |
|-------|------|
| Presentation | `presentation/ui/menu/picklist/` |
| Domain DTOs | `domain/dto/picklist/` |
| Repository | `domain/repository/picklist/IPicklistRepository.kt` |
| Responses | `data/network/response/picklist/` |
| Nav Graph | `res/navigation/nav_picklist.xml` |

---

## 15. Routes

### 15.1 Screen Flows

```
Route tabs (in main navigation)
  ├─ TodayRoutesFragment — today's route visits
  ├─ DatedRoutesFragment — historical/future routes
  └─ TodayAndDatedRouteFragment — parent with tabs
```

### 15.2 Data Models

**Route** (Room entity): localAutoId (PK), routeId, userId, visitId, jobId, startDate, endDate

**DTORoute** (extends Visit): jobId, visitId, orderNumber, visitDescription, status, timeOfCreation, duration, location, siteContact, visitActions, jobNumber, attendanceDate, completionDate, showJobKPI

### 15.3 Business Rules

- Routes split into TODAY (current day) and DATED (other dates) via `RouteType` enum
- Each route contains multiple visits with their status actions
- Dynamic `VisitStatusActions` per visit based on current status
- Job KPI display controlled by `showJobKPI` flag
- Location tracking: stores temporary site location/coordinates
- What3Words support for precise location identification
- Time allocation and duration tracking per visit
- Support for suspension and team visits
- Accept all visits bulk action available on route level

### 15.4 Offline Behavior

Routes are **fully offline** — Room database is primary source. Local-first approach with sync when online. Supports offline route viewing and visit management actions.

### 15.5 Key Source Files

| Layer | Path |
|-------|------|
| Today Routes | `presentation/ui/route/TodayRoutesFragment.kt` |
| Dated Routes | `presentation/ui/route/DatedRoutesFragment.kt` |
| Base Routes | `presentation/ui/route/BaseRoutesFragment.kt` |
| Route Adapter | `presentation/ui/route/BaseRouteAdapter.kt` |
| Route Entity | `data/db/entity/joblogic/Route.kt` |
| Route DAO | `data/db/dao/joblogic/RouteDao.kt` |
| DTO | `domain/dto/DTORoute.kt` |
| Repository | `domain/repository/joblogic/IRoutesRepo.kt` |
| Use Case | `domain/usecase/route/FlowGetRoutesUseCase.kt` |

---

## 16. Log Job & Log Quote

### 16.1 Screen Flows

```
LogJobAndQuoteActivity (nav_log_job_quote.xml)
  ├─ LogJobFragment — create new job form
  ├─ LogQuoteFragment — create new quote form
  ├─ SearchJobCustomerBottomSheetFragment — customer search
  ├─ SearchJobSiteBottomSheetFragment — site search
  ├─ SearchJobTypeBottomSheetFragment — job type selection
  ├─ SearchJobCategoryBottomSheetFragment — category selection
  └─ AddJobPartFragment — add parts to logged job
```

### 16.2 Data Models

**DTOLogJob**: engineers, jobTypes, taskTypes
**DTOJobCustomer**: Customer details for job creation
**DTOLogSite**: Site information for logging
**DTOJobFaultCode**: libraryFCAutoId, fCDescriptionText, librarySubFCAutoId, subFCDescriptionText, isActual
**TypeOfJob** (enum): REACTIVE(1), PPM(2), RMG(3), AXA(4), SERVICE(5)

### 16.3 Business Rules

- Select customer (with prospect support via `includeProspect` flag)
- Select site (or create new inline via `AddNewSiteUseCase` with account manager)
- Select job type, category, priority
- Fault codes: library-based with equipment class, sub-fault codes, actual vs standard
- Document validation: `GetEngineerExpiredMandatoryDocuments` prevents logging with expired docs
- Permission: `MOBILE_LOG_JOB_ON_MOBILE` (5041) required for job creation
- Quote logging: `MOBILE_QUOTE_LOG_QUOTE` (5015) required
- Sync queue actions: `SaveLogJob`, `SaveLogQuote` for offline creation

### 16.4 API Interactions (ILogJobLogQuoteRepository)

| Method | Description |
|--------|-------------|
| `getLogJob(userId)` | Fetch log job configuration |
| `getJobCustomer(userId, customerId, pageSize, includeProspect)` | Paginated customer search |
| `getLogJobSiteDetail(userId, customerFilter, searchFilter, siteID)` | Site detail |
| `getSiteAccountManager(searchTemp, pageSize)` | Account manager search |
| `addNewSite(params)` | Create new site inline |
| `getLogJobSites(userId, customerFilter, searchFilter, pageSize)` | Paginated site search |
| `getJobTypes(userId, siteId, searchTemp, pageSize)` | Paginated job types |
| `getTaskTypes(userId, siteId, searchTemp, pageSize)` | Paginated task types |
| `getPriorities(userId, customerId, searchTemp, pageSize)` | Paginated priorities |
| `getEngineerExpiredMandatoryDocuments(userId, engineerIds)` | Expiry check |

### 16.5 Offline Behavior

Limited offline support — primarily an online feature. Can cache customer/site lists. Job/quote creation queued via sync queue (`SaveLogJob`, `SaveLogQuote` action params) when offline.

### 16.6 Key Source Files

| Layer | Path |
|-------|------|
| Presentation | `presentation/ui/visit/visitDetail/visitAction/log/` |
| Repository | `domain/repository/joblogic/ILogJobLogQuoteRepository.kt` |
| Data Sources | `data/network/apiClient/datasource/pagingDataSouce/logJob/` |
| Responses | `data/network/response/logJob/` |
| Models | `presentation/model/` |
| Nav Graph | `res/navigation/nav_log_job_quote.xml` |

---

## 17. Action Alerts

### 17.1 Screen Flows

```
ActionAlertsActivity (nav_action_alerts.xml)
  ├─ ActionAlertsFragment — paginated alert list
  ├─ ActionAlertDetailFragment — full detail with attachments
  ├─ CreateActionAlertFragment — create new alert
  ├─ EditActionAlertFragment — edit existing
  ├─ ActionAlertFilterFragment — advanced filtering
  ├─ ChangeStatusFragment — bulk status change
  └─ ReAssignFragment — bulk reassignment
```

### 17.2 Data Models

**DTOSearchActionAlert**: id, description, typeId, typeName, jobId, jobNumber, assetId, assetName, siteId, siteAddress, customerId, customerAddress, statusId, status, statusColor, priorityId, priority, source, assignedUsers, assignedRoles, batches

**ActionAlertsFilterModel**: createDate, endDate, alertType, priority, status, source, assignedUsersIds, assignedRolesIds

### 17.3 Business Rules

- Multi-select filtering (users, roles, status, type, priority, source)
- Bulk operations: status change, reassignment
- Permission-based: create, edit, change status, reassign controls
- Links to jobs, assets, sites, customers; attachment support

### 17.4 Key Source Files

| Layer | Path |
|-------|------|
| Presentation | `presentation/ui/menu/actionAlerts/` |
| Domain DTOs | `domain/dto/actionAlerts/` |
| Repository | `domain/repository/actionAlerts/IActionAlertsRepository.kt` |
| Request Models | `data/network/request/actionAlert/` |
| Nav Graph | `res/navigation/nav_action_alerts.xml` |

---

## 18. Forms & Workflow

### 18.1 Screen Flows

```
FormsMenuActivity
  ├─ FormsMenuFragment — list of available forms
  └─ WorkFlowFormFragment — dynamic form rendering engine
       (120+ use cases in WorkFlowFormViewModel)

Form Types (FormScreenType enum):
  VISIT_LIST_FORM(0) — forms in visit list
  VISIT_STATUS_MANDATORY_FORM(1) — status-triggered mandatory forms
  GENERAL_FORM(2) — standalone general forms
  DETAIL_FORM(3) — detail view forms

AssetFormFragment — asset-specific forms
```

### 18.2 Data Models

**Form** (Room entity — FormDatabase):

| Field | Type | Description |
|-------|------|-------------|
| id | Long | PK (auto-increment) |
| engineerId | String? | Engineer reference |
| formType | String? | Form classification |
| visitId | Int? | FK to visit |
| complete | Int | 0 = in progress, 1 = done |
| sendForm | Int | Ready to sync flag |
| sent | Int | Synced flag |
| formData | ByteArray | BLOB — form content |
| assetId | Int? | FK to asset |
| mobileFormHeaderId | Int? | Server form header ID |
| uniqueKey | String? | Unique identifier |

**Forms** (Room entity — library, JobLogicDatabase):

| Field | Type | Description |
|-------|------|-------------|
| formId | Int | Server form ID |
| description | String | Display name |
| filePath | String | Local definition file |
| isJsSurveyForm | Boolean | JsSurvey type flag |
| jsSurveyFormJson | String | JsSurvey JSON def |
| formType | String | Classification |
| isMandatory | Boolean | Required flag |
| showOnComplete | Boolean | Show when completing |
| showOnArrival | Boolean | Show when arriving |
| showOnAccept | Boolean | Show when accepting |
| showOnTravel | Boolean | Show when travelling |
| showOnLeaveSite | Boolean | Show when leaving |
| showOnReject | Boolean | Show when rejecting |
| showOnAbort | Boolean | Show when aborting |
| showInAssetList | Boolean | Asset context |
| showInFormList | Boolean | Menu visibility |
| frequency | Int | Schedule frequency |

**FormAttachment** (Room entity): formId, formType, imageUniqueIdentifier, fileName, filePath, isUploaded, isFormCompleted, attachmentViewId, retry fields

**InProgressForm** (Room entity): formType, visitId, assetId, jsSurveyFormJson, filePath

**FormRule** (Room entity): formId, isRemoved, isRequired, show flags per status, isRequiredOnAsset

**RAMSDocument** (Room entity): documentId, isEngineerAckRequired, showOnVisitStatusList, isAcknowledged, isDownloaded

### 18.3 Form Rendering Rules (WorkFlowForm enum)

| Value | Trigger |
|-------|---------|
| SHOW_ON_COMPLETE(2) | When visit completed |
| SHOW_ON_ARRIVAL(3) | When engineer arrives |
| SHOW_ON_ACCEPT(4) | When job accepted |
| SHOW_ON_TRAVEL(5) | During travel |
| SHOW_ON_ABANDON_TRAVEL(6) | When abandoning travel |
| SHOW_ON_LEAVE_SITE(7) | When leaving site |
| SHOW_ON_REJECT(8) | When rejecting job |
| SHOW_ON_ABORT(9) | When aborting visit |
| SHOW_NO_ACCESS(10) | When no access |

### 18.4 API Interactions

| Endpoint | Method | Description |
|----------|--------|-------------|
| `WorkFlowService.svc/GetFormsPaged` | GET | Fetch forms paginated |
| `WorkFlowService.svc/SaveForm` | POST | Submit completed form |
| `WorkFlowService.svc/GetFormDataList` | GET | Lookup data for dropdowns |
| `WorkFlowService.svc/GetCompressedForms` | GET | Download form definitions |
| `api/File/GenerateUploadableSAS` | POST | SAS token for attachment upload |

### 18.5 Key Source Files

| Layer | Path |
|-------|------|
| Forms Menu | `presentation/ui/menu/form/FormsMenuActivity.kt` |
| Form Engine | `presentation/ui/menu/form/workFlowForm/WorkFlowFormFragment.kt` |
| Form VM | `presentation/ui/menu/form/workFlowForm/WorkFlowFormViewModel.kt` |
| Form Entity | `data/db/entity/forms/Form.kt` |
| FormAttachment | `data/db/entity/forms/FormAttachment.kt` |
| InProgressForm | `data/db/entity/forms/InProgressForm.kt` |
| Forms Library | `data/db/entity/joblogic/Forms.kt` |
| FormRule | `data/db/entity/joblogic/FormRule.kt` |
| RAMS | `data/db/entity/joblogic/RAMSDocument.kt` |
| Sync Worker | `synchronization/syncQueue/syncForms/SyncFormsWorker.kt` |

---

## 19. Messaging / In-App Chat

### 19.1 Screen Flows

```
ConversationListFragment — all active conversations
  ├─ ChatDetailActivity → ChatDetailFragment — message view
  ├─ CreateGroupChatBottomSheet — create new group
  ├─ ContactsBottomSheet — select participants
  ├─ EditGroupChatBottomSheet — modify group
  ├─ GroupChatMenuBottomSheet — leave/delete
  └─ BottomSheetPreviewImage — media preview
```

### 19.2 Data Models

**DTOConversation**: sid (Twilio SID), friendlyName, uniqueName, isGroupConversation, createdBy, dateCreated

**DTOMessage**: sid, conversationSid, index (order), author, body, participantId, dateCreated, attachedMedia (List\<DTOMedia\>), dummyMessageId (optimistic send), fileDuration (audio ms)

**DTOMedia**: sid, contentType (MIME), fileName, size (bytes), temporaryContentUrl

**DTOParticipant**: sid, identity, lastReadMessageIndex (read receipts), conversationSid

**DTOUser**: identity, friendlyName, isOnline, profilePicture

**MessageWrapper** (UI state): conversationSid, userName, message, isSentMsg, fileType ("audio"/"image"/"document"), messageStatus (NONE/UNREAD/READ), uploadProgress (0-100)

**MessageStatus** enum: NONE, UNREAD, READ
**MediaUploadStatus** enum: STARTED, PROGRESS, COMPLETED, FAILED, SENT

### 19.3 Twilio SDK Integration

**Core Operations** (TwilioConversationWrapper):
- `initializeTwilioSDK(context, token)` — create ConversationsClient
- `updateToken(token)` — refresh Twilio access token
- `sendTextMessageToConversation(sid, text)` — send text
- `sendAttachmentsMessageToConversation(wrapper, fileUrl, inputStream)` — send media
- `getMessagesForConversation(sid, count)` — load history
- `setAllMessagesReadForConversation(sid)` — mark as read
- `getTemporaryUrl(media)` — generate download URL

**Real-time Events** (SharedFlow listeners): conversationAdded, conversationUpdated, conversationDeleted, newMessageAdded, newParticipantAdded, participantDeleted, participantUpdated, userUpdated, tokenExpireOrAboutToExpire

### 19.4 Key Source Files

| Layer | Path |
|-------|------|
| Conversation List | `presentation/ui/chats/conversationList/ConversationListFragment.kt` |
| Chat Detail | `presentation/ui/chats/chatDetails/ChatDetailActivity.kt` |
| Chat Adapter | `presentation/ui/chats/chatDetails/adapter/ChatAdapter.kt` |
| Twilio Wrapper | `data/repository/chat/twilioConversationWrapper/TwilioConversationWrapper.kt` |
| DTOs | `domain/dto/chat/{DTOMessage, DTOConversation, DTOMedia, DTOParticipant, DTOUser}.kt` |
| Chat Utils | `utils/ChatUtils.kt` |
| Network | `data/network/response/{ChatUser, CreateConversationResponse, UnreadMessagesCount}.kt` |

---

## 20. Documents

### 20.1 Screen Flows

```
CompanyDocumentActivity — company documents browser
  └─ CompanyDocFilterFragment — filter by type/date

MyDocumentParentFragment
  ├─ MyDocumentDocumentsFragment — personal documents
  └─ MyDocumentNotesFragment — personal notes
```

### 20.2 Data Models

**DocumentResponse**: id, documentId, description, dateAdded, isPrivate, expireDate, documentTypeDescription, attachments (List)

**ExpiredMandatoryDocumentsResponse**: List of `EngineerWarningExpiredMandatoryDocuments` containing EngineerId, EngineerName, and list of expired docs (DocumentId, Description, DocumentType, ExpiryDate)

**RAMSDocument** (Room entity): documentId, isEngineerAckRequired, showOnVisitStatusList (comma-separated statuses), isAcknowledged, isDownloaded, userId, jobId, visitId, tenantId

### 20.3 API Interactions

| Endpoint | Method | Description |
|----------|--------|-------------|
| `api/CompanyDocument/GetDocumentTypes` | GET | Document types for filtering |
| `api/CompanyDocument/GetCompanyDocumentsFiltered` | GET | Paginated company docs |
| `Visit/GetUserDocuments` | GET | Personal notes |
| `Visit/GetEngineerDocuments` | GET | Professional documents |
| `VisitService.svc/GetEngineerWarningExpiredMandatoryDocuments` | GET | Expiry warnings |

### 20.4 Key Source Files

| Layer | Path |
|-------|------|
| Company Docs | `presentation/ui/menu/companyDocument/` |
| My Docs | `presentation/ui/menu/myDocument/` |
| RAMS Entity | `data/db/entity/joblogic/RAMSDocument.kt` |
| DTOs | `domain/dto/joblogic/{DTODocument, DTOExpiredMandatoryDocuments, DTORAMSDocument}.kt` |
| Responses | `data/network/response/documents/` |

---

## 21. Lone Worker Safety

### 21.1 Screen Flows

```
LoneWorkerActivity (nav_lone_worker.xml)
  ├─ LoneWorkerRunningFragment — active session display (circular progress timer)
  ├─ LoneWorkerConfigurationFragment — settings (duress PIN, man-down, audible, panic)
  ├─ LoneWorkerManDownFragment — man-down alert status
  ├─ LoneWorkerDuressPinFragment — PIN entry (PinEntryView)
  ├─ LoneWorkerPinFragment — PIN change interface
  ├─ LoneWorkAlertsFragment — alert history
  └─ CompleteSessionPinBottomSheet — confirm session end
```

### 21.2 Data Models

**DTOLoneWorkerSessionInfo**: currentSessionUserId, endSessionDuration (Long ms), startSessionDurationTime, checkInIntervalTime, manDownIntervalTime, batteryPercentageSelected, currentSessionId, panicAlertStatus, isManDownEnabled, isAudibleEnabled, selectedTone (Int), isDuressPinEnabled, isDiscreetPanicEnabled, subscriptionType, isVisitLinked, linkedVisitId, linkedJobId, linkedJobNumber

**DTOLoneWorkerNextCheckInInfo**: nextCheckInDate (Long), timeUntilNextCheckIn (Double seconds), isMissedCheckIn, missCheckInDate

**DTOLoneWorkerInfo**: loneWorkerId, manDownPeriod, batteryThreshold, sessionSettings, activateSession, alerts, duressPinConfig, audibleAlertConfig, manDownConfig, discreetPanicConfig, acknowledgements

### 21.3 Business Rules

- **Session Lifecycle**: Start (duration + check-in interval) → Active (countdown + periodic check-ins) → Complete (with PIN verification)
- **Missed Check-in**: Auto-escalation; duress PIN verification required
- **Man-Down**: Triggered by inactivity for `manDownPeriod` seconds; escalates if not acknowledged
- **Duress PIN**: Fake "complete session" that silently alerts supervisors; PINs Base64 encoded
- **Discreet Panic**: Quick activation (volume button or hidden UI); cannot be disabled by attacker
- **Visit Linking**: Sessions optionally tied to active visit via `linkedVisitId`

### 21.4 API Interactions

| Endpoint | Method | Description |
|----------|--------|-------------|
| `api/v1/Session` | POST | Start session |
| `api/v1/Session/{id}` | PATCH | Extend session |
| `api/v1/Session/{id}/complete` | POST | End session |
| `api/v1/Session/checkIn` | POST | Record check-in |
| `api/v1/Alert` | POST | Create alert (panic/mandown) |
| `api/v1/Alert/cancel` | POST | Cancel alert |
| `api/v1/loneworkers/{id}/mobile/toggle-duress-pin` | POST | Toggle duress PIN |
| `api/v1/loneworkers/{id}/mobile/toggle-mandown-alert` | POST | Toggle man-down |
| `api/v1/loneworkers/{id}/mobile/toggle-audible-alert` | POST | Toggle audible |
| `api/v1/loneworkers/{id}/mobile/change-pin` | POST | Change PIN |

### 21.5 Workers & Receivers

- `LoneWorkCheckInWorker` — periodic check-in reminder (WorkManager CoroutineWorker)
- `LoneWorkEarlyCheckInWorker` — early check-in prompt
- `LoneWorkerNotificationBroadcastReceiver` — notification actions
- `LoneWorkerDiscreetPanicBroadcastReceiver` — panic button handling

### 21.6 Key Source Files

| Layer | Path |
|-------|------|
| Activity | `presentation/ui/menu/loneWorker/LoneWorkerActivity.kt` |
| Running | `presentation/ui/menu/loneWorker/running/LoneWorkerRunningFragment.kt` |
| Config | `presentation/ui/menu/loneWorker/configuration/LoneWorkerConfigurationFragment.kt` |
| Man-Down | `presentation/ui/menu/loneWorker/manDown/LoneWorkerManDownFragment.kt` |
| DTOs | `domain/dto/loneWorker/` |
| Data Source | `data/network/apiClient/datasource/loneWorker/` |
| Workers | `workers/loneWorker/` |
| Receivers | `utils/broadcastReceiver/advanceFeatures/LoneWorker*.kt` |
| Utils | `utils/advanceFeatures/LoneWorkerUtils.kt` |

---

## 22. Advanced Features / Marketplace

### 22.1 Screen Flows

```
AdvanceFeaturesListActivity
  ├─ AdvanceFeaturesOverviewFragment — dashboard showing all features
  ├─ AdvanceFeaturesListFragment — paginated feature grid
  └─ AdvanceFeaturesDetailFragment — individual feature page (WebView + JS bridge)
```

### 22.2 Data Models

**AdvanceFeatures** (Room entity): featureId, version, name, description, keyBenefits, longDescription, enable (Boolean), type (AdvanceFeatureType), bauModule (JSON), featureIcon, featureUrl, featureCategories (JSON), subscriptionPricing, isAdded

**AdvanceFeatureType** (enum): ISOLATED_EMBED_OFFLINE, ISOLATED_OFFLINE, ISOLATED_ONLINE

### 22.3 Business Rules

- Feature availability checked via `CheckAdvanceFeatureEnabledUseCase`
- Subscription validation: `enable` flag + subscription tier
- Downloaded features cached locally; offline features work without network
- AI Rephrase: `api/AIAgent/Rephrase` (POST) — text + context → rephrased text
- Receipt Scanner: `api/receipts/upload` (POST) — image → OCR expense data (Azure Document Intelligence)

### 22.4 Key Source Files

| Layer | Path |
|-------|------|
| Feature List | `presentation/ui/menu/advanceFeatures/advanceFeaturesList/` |
| Feature Detail | `presentation/ui/menu/advanceFeatures/advanceFeaturesDetail/` |
| JS Bridge | `presentation/ui/menu/advanceFeatures/helper/AdvanceFeatureJavascriptHandler.kt` |
| Entity | `data/db/entity/joblogic/AdvanceFeatures.kt` |
| DTO | `domain/dto/joblogic/DTOAdvanceFeature.kt` |
| Use Cases | `domain/usecase/advanceFeatures/` |
| Enums | `presentation/ui/enums/{AdvanceFeaturesEnum, AdvanceFeatureType}.kt` |

---

## 23. TVS Parts (Third-Party Supplier)

### 23.1 Screen Flows

```
ActivityTvsParts
  ├─ TvsPartListingFragment — TVS parts list
  └─ TvsPartDetailFragment — detail/return view
```

### 23.2 Data Models

**DTOTvsParts**: itemNumber, externalItemNumber, quantity, serialNumbers (List\<DTOSerials\>), id

### 23.3 Business Rules

- Return to Supplier: quantity > 0 and <= available; serial numbers selected via bottom sheet
- Validation: "quantity_cannot_be_higher_than_available" error
- After return: updates list, shows success toast

### 23.4 Key Source Files

| Layer | Path |
|-------|------|
| Detail | `presentation/ui/visit/visitDetail/visitAction/tvsParts/tvsPartDetail/TvsPartDetailFragment.kt` |
| Use Case | `domain/usecase/tvsParts/ReturnToSupplierTVSPartsUseCase.kt` |

---

## 24. Geofencing

### 24.1 How It Works

- Uses Google Play Services GeofencingClient
- Geofence request ID format: `userId_visitId`
- Transitions: `GEOFENCE_TRANSITION_ENTER` (arriving) and `GEOFENCE_TRANSITION_EXIT` (leaving)

### 24.2 Business Rules

**ENTER event** (from TRAVELLING status):
1. Get device location (Network then GPS priority)
2. Save coordinates to DB via LocationService
3. Calculate mileage from last "Travelling" status
4. Show "On-Site" notification with mileage

**EXIT event** (from ON_SITE status):
1. Show "Leave Site" notification
2. Update visit status

### 24.3 Key Source Files

| Layer | Path |
|-------|------|
| Broadcast Receiver | `utils/geofence/GeofenceBroadcastReceiver.kt` |
| Actions Receiver | `utils/geofence/GeofenceActionsBroadcastReceiver.kt` |
| Dismiss Receiver | `utils/geofence/GeofenceDismissNotificationBroadcastReceiver.kt` |
| Device Coordinates | `data/db/entity/joblogic/DeviceCoordinates.kt` |

---

## 25. Notifications & Push

### 25.1 Notification Types

**NotificationTypeEnum**: CANCEL_STOCK_SIGN_OFF(20), STOCK_SIGN_OFF_ASSIGN(21)

**Notification Processors**:
- `UploadLogFileToServerNotificationProcessor`
- `AddUpdateVisitNotificationProcessor`
- `MarketPlaceNotificationProcessor`
- `ChatUserCreatedNotificationProcessor`
- `SuspendPPMJobNotificationProcessor`

### 25.2 Data Models

**PendingNotification** (Room entity): localAutoId, id, userId, visitId, notificationType (Int), isPending (Boolean), jsonParameters, dateCreated

### 25.3 Business Rules

1. FCM message received → extract type and payload
2. Find appropriate NotificationProcessor by type
3. Store as PendingNotification if processing delayed
4. Process via corresponding use case
5. Mark processed via `MarkNotificationAsProcessedUseCase`
6. Library hash notifications trigger `UpdateLibraryHashesWorker` for differential sync

### 25.4 Key Source Files

| Layer | Path |
|-------|------|
| Pending Notification | `data/db/entity/joblogic/PendingNotification.kt` |
| Processors | `synchronization/notifications/notificationProcessor/concreteImplementations/` |
| Repository | `data/repository/joblogic/PendingNotificationsRepositoryImpl.kt` |

---

## 26. Offline-First & Sync

### 26.1 Room Database Architecture

**Three Databases**:
1. `JobLogicDatabase` — main data (visits, jobs, assets, parts, etc.)
2. `FormDatabase` — form-specific data (forms, form data lists, rules)
3. `ExtendedDatabase` — sync/error tracking (SyncQueue, ErrorLog)

### 26.2 Sync Queue Mechanism

**SyncQueue** (Room entity, table: "SyncronizationQueue"):

| Field | Type | Description |
|-------|------|-------------|
| id | Int | PK |
| visitId | Int | FK to visit |
| userId | String | User scope |
| actionType | Int | SyncActionType value |
| actionParams | String | JSON serialized params |
| isSynced | Boolean | Sync status |
| dateCreated | Date | Creation timestamp |

**ActionParams Types** (polymorphic, nested in DTOSyncQueue):
AcceptVisit, CompleteJobAsset, AddSiteAsset, UpdateVisitAttachAction, DeleteVisitExpenseAction, AddExpenseType, AddJobTaskAction, AddVisitExpense, UpdateVisitNote, UpdateInternalNote, UpdateSiteNote, CreateSiteNote, CreateVisitNote, CreateInternalNote, AddEquipment, AddCustomPart, UpdateVisitPart, DeleteVisitPart, SaveLogJob, SaveLogQuote, SubTask, CreateNonJobExpenseAction, CreatePhraseBook, AcknowledgeRamsDocument, AddDeviceGPSCoordinatesAction, and more

### 26.3 Workers (WorkManager)

| Worker | Purpose |
|--------|---------|
| `SyncUpdateVisitWorker` | Syncs visit changes to server |
| `SyncFormsWorker` | Syncs completed forms |
| `UpdateLibraryHashesWorker` | Processes library update notifications (hash-based diff sync) |
| `DownloadAdvanceFeaturesWorker` | Downloads advanced feature config |
| `SyncFormAssetWorker` | Syncs form-asset associations |

### 26.4 Core Sync Pattern

```
User Action → Store in Room DB (source of truth)
  → Create SyncQueue entry (actionType + actionParams, isSynced=false)
  → WorkManager triggers sync worker (when online)
  → Worker executes UseCase → API call
  → On success: mark isSynced=true
  → On error: retry on next worker trigger
```

### 26.5 Library Sync (Hash-Based)

- `UpdateLibraryHashesWorker` receives notification with library hashes
- Compares local hashes with server hashes
- Only downloads changed libraries (differential sync)
- Stores hashes in `LibraryHashes` table

### 26.6 Key Source Files

| Layer | Path |
|-------|------|
| SyncQueue Entity | `data/db/entity/extended/SyncQueue.kt` |
| SyncQueue DAO | `data/db/dao/extended/SyncQueueDao.kt` |
| DTOSyncQueue | `domain/dto/extended/DTOSyncQueue.kt` (ALL action param types) |
| Visit Sync Worker | `syncQueueProcessor/visits/SyncUpdateVisitWorker.kt` |
| Forms Sync Worker | `synchronization/syncQueue/syncForms/SyncFormsWorker.kt` |
| Library Hashes Worker | `libraryHashesProcessor/UpdateLibraryHashesWorker.kt` |
| WorkManager Module | `di/WorkManagerModule.kt` |
| SyncQueue Repo | `data/repository/extended/SyncQueueRepoImpl.kt` |

---

## 27. Barcode & QR Scanning

### 27.1 JLScanner Module

**Module**: `/JLScanner/` — separate Android Library module

**Technology**: CameraX (camera preview) + ML Kit (barcode detection)

### 27.2 ScanActivity Features

- `ProcessCameraProvider` for camera lifecycle
- `PreviewView` for preview display
- `ImageAnalysis` for real-time frame processing
- `BarcodeScanning.getClient()` from ML Kit
- Lens: `LENS_FACING_BACK` (rear camera)
- Flash: Toggle torch mode
- Alternative: Gallery image selection via `ActivityResultContracts.GetContent`
- EXIF orientation handling

### 27.3 Data Flow

- Result passed as Intent extra: `CONTENT_QR_CODE`
- Error handling: `QR_EXCEPTION` extra
- Required permission: `CAMERA`

### 27.4 Key Source Files

| Layer | Path |
|-------|------|
| Scan Activity | `JLScanner/src/main/java/com/joblogic/barcodescanner/ScanActivity.kt` |
| Camera ViewModel | `JLScanner/src/main/java/com/joblogic/barcodescanner/CameraXViewModel.kt` |
| Utils | `JLScanner/src/main/java/com/joblogic/barcodescanner/Utils.kt` |
| Graphic Overlay | `JLScanner/src/main/java/com/joblogic/barcodescanner/GraphicOverlay.java` |

---

## 28. Back-Office Web Portal

### 28.1 Architecture

Hybrid native + web via embedded WebView. Authentication via Bearer token passed to web content.

### 28.2 Data Models

**WebViewModel** (internal): userId, tenantId, engineerId, engineerAutoId, bearerToken, refreshToken, baseWorkFlowUrl, joblogicWebUrl, refcomURL, identityBaseUrl, baseServerUrl, baseJLWebUrl, timesheetBackOfficePermission (Boolean)

### 28.3 Business Rules

- Permission-based module visibility (e.g., `timesheetBackOfficePermission`)
- Token refresh handled on 401 responses
- URL variants per environment (via BuildConfig)
- Requires network connectivity

### 28.4 Key Source Files

| Layer | Path |
|-------|------|
| WebView UC | `domain/usecase/util/GetWebViewModelUseCase.kt` |
| Form WebView UC | `domain/usecase/menu/form/GetWebViewFormUseCase.kt` |
| WebView Type | `presentation/ui/enums/WebViewType.kt` |
| WebViewModel | `jobs/model/local/WebViewModel.kt` |

---

## 29. Flutter Module Integration

### 29.1 Architecture

**FlutterModuleActivity** extends BaseActivity, hosts embedded Flutter engine.

### 29.2 Flutter Entry Points (FlutterConstants)

| Constant | Entry Point | Description |
|----------|-------------|-------------|
| LOG_JOB | "entryLogJob" | Create offline job |
| LOG_QUOTE | "entryLogQuote" | Create offline quote |
| TIME_SHEET | "entryTimeSheet" | View timesheet |
| TEAM_TIME_SHEET | "entryTeamTimeSheet" | Team timesheet |
| ENTRY_AXA_JOBS | "entryAxaJobs" | AXA job listing |
| ENTRY_AXA_JOB_DETAIL | "entryAxaJobDetail" | AXA job details |
| ENTRY_MY_DOCUMENT | "entryMyDocument" | My documents |
| ENTRY_COMPANY_DOCUMENT | "entryCompanyDocument" | Company documents |

### 29.3 Method Channels

| Channel | Purpose |
|---------|---------|
| MULTIPLE_FLUTTER_CHANNEL | Default communication |
| AXA_CHANNEL | AXA-specific operations |
| ANALYTICS_CHANNEL | Event logging |
| NET_WORKING_CHANNEL | Network operations |
| PERMISSION_CHANNEL | Permission checks |

**Flutter → Native Methods**: fetchCredentials, fetchFaultCode, fetchSubFaultCode, checkCreateSitePermission, openLoginScreen, phoneCall, openVisitDetail, launchUrl, openInvoiceDetail, onRefreshData, onTokenExpired, logAnalyticsEvent, onAppPermission

**Native → Flutter Methods**: onBack, onPreviewFile

### 29.4 FlutterParamsModel

Passed to Flutter engine: userId, tenantId, engineerId, engineerAutoId, accessToken, refreshToken, workflowBaseUrl, webWorkflowUrl, webApiUrl, axaDomain, identityBaseUrl, clientId, clientSecret, grantType, scope, refcomBaseUrl, expiredDate (token expiry), timesheetBackOfficePermission

### 29.5 Key Source Files

| Layer | Path |
|-------|------|
| Activity | `presentation/ui/menu/flutter/FlutterModuleActivity.kt` |
| ViewModel | `presentation/ui/menu/flutter/FlutterActivityViewModel.kt` |
| Constants | `presentation/ui/menu/flutter/FlutterConstants.kt` |
| Params Model | `presentation/model/FlutterParamsModel.kt` |
| Params UC | `domain/usecase/util/GetFlutterParamsUseCase.kt` |
| Layout | `res/layout/activity_flutter_container.xml` |

---

## 30. User & Device Management

### 30.1 Data Models

**Engineers** (Room entity):

| Field | Type | Description |
|-------|------|-------------|
| localAutoId | Int | PK |
| autoId | Int | Server auto ID |
| stringId | String | String identifier |
| name | String | Display name |
| emailAddress | String | Email |
| mobile | String | Phone number |
| carRegistration | String | Vehicle registration |
| latitude / longitude | Double | Last known location |
| gasRegistrationNumber | String | Gas registration |
| electricalRegistrationNumber | String | Electrical registration |
| isMobile | Boolean | Mobile engineer flag |
| timesheetSelfViewEnabled | Boolean | Timesheet access |

**UserPermissions** (Room entity): id (PK), userId, roleId, dateCreated

**UserSetting** (Room entity): localAutoId (PK), userId, settingId, value, isActive

**DeviceCoordinates** (Room entity): localAutoId (PK), userId, latitude, longitude, dateCreated

### 30.2 User Permissions Enum (Extensive)

| Permission | Value | Description |
|------------|-------|-------------|
| ALLOW_QUICK_COMPLETE | 5010 | Quick complete access |
| FORCE_ASSET_COMPLETION | 5011 | Force asset done |
| FORCE_TASK_COMPLETION | 5012 | Force task done |
| MOBILE_QUOTE_LOG_QUOTE | 5015 | Log quote permission |
| ADD_PHRASE_BOOK | 5035 | Create phrases |
| MOBILE_STOCK_VIEW | 5036 | View stock |
| MOBILE_LOG_JOB_ON_MOBILE | 5041 | Log job permission |
| MOBILE_VISIT_CANCEL_OPEN_VISITS | 5050 | Cancel visits |
| MOBILE_EDIT_VISIT_NOTE | 5051 | Edit notes |
| MOBILE_DELETE_VISIT_NOTE | 5052 | Delete notes |
| MOBILE_ADD_SITE_NOTE | 80001 | Add site notes |

### 30.3 EngineerSession (Singleton)

SharedPreferences-based session: TENANT_ID, USER_ID, ENGINEER_STRING_ID, ENGINEER_AUTO_ID, ENGINEER_NAME, CULTURE, CURRENCY, IS_LOGGED_INTO_NEW_APP, HAS_BACKUP_FILE_FROM_OLD_APP, INTERCOM_IDENTIFY_USER_ID

Methods: `create()`, `getTenantId()`, `getUserId()`, `isValid()` (tenantId + userId non-empty)

### 30.4 Key Source Files

| Layer | Path |
|-------|------|
| Engineer Session | `jobs/model/EngineerSession.kt` |
| Engineers Entity | `data/db/entity/joblogic/Engineers.kt` |
| UserPermissions Entity | `data/db/entity/joblogic/UserPermissions.kt` |
| UserSetting Entity | `data/db/entity/joblogic/UserSetting.kt` |
| DeviceCoordinates | `data/db/entity/joblogic/DeviceCoordinates.kt` |
| UserPermissions Enum | `jobs/utils/enums/UserPermissions.kt` |
| DAOs | `data/db/dao/joblogic/{EngineersDao, UserPermissionDao, UserSettingDao}.kt` |

---

## 31. System & Settings

### 31.1 System Settings Enum (30+ settings)

| Setting | KeyId | Description |
|---------|-------|-------------|
| CULTURE | 1 | Locale |
| TIME_ZONE | 2 | Time zone |
| CURRENCY | 3 | Currency code |
| DATE_FORMAT | 4 | Date display format |
| TIME_FORMAT | 5 | Time display format |
| FIRST_DAY_OF_WEEK | 6 | Calendar start day |
| AUTO_ACCEPT_COSTS_ON | 7 | Auto-accept cost flag |
| IS_SHOW_PART_NUMBER | 8 | Show part numbers |
| IS_SHOW_APPOINTMENT | 9 | Show appointments |
| ENABLE_PO_APPROVAL | 10 | Purchase order approval |
| ENGINEER_TRACKING_ON | 14 | GPS tracking |
| RESTRICT_ENGINEER_TRAVEL | 15 | Travel restrictions |
| ALLOW_QUICK_COMPLETE | 16 | Quick complete flag |
| NOTES_DEFAULT_PUBLIC_VISIBILITY | 17 | Notes public default |
| ENABLE_NO_ACCESS_FORM | 18 | No-access form |
| MANDATORY_SIGNATURE_VISIT_STATUSES | 19 | Signature-required statuses |
| SHOW_JOB_KPI | 22 | KPI visibility |
| EnableAssetServiceTypeCompletion | 24 | Service type completion |
| ENABLE_LOCK_COMPLETE_VISITS | 28 | Lock completed visits |
| REFCOM_TYPE | 29 | Refcom/F-Gas type |
| IS_NOMINAL_CODE_MANDATORY_ON_INVOICE | 30 | Invoice nominal code requirement |

### 31.2 SystemSetting (Room entity)

| Field | Type | Description |
|-------|------|-------------|
| id | Int | PK |
| keyId | Int | Setting enum value |
| value | String | Setting value |
| tenantId | String | Tenant scope |
| createdAt | Date | When synced |

### 31.3 Unsynced Count

`SyncQueueDao.getUnsyncedItemCount(userId)` — returns count of `isSynced=false` records, displayed as badge in UI.

### 31.4 Connectivity Check

ConnectivityManager / NetworkCallback for network state; workers constrained to `NetworkType.CONNECTED`.

### 31.5 Version Check

BuildConfig.VERSION_NAME / VERSION_CODE compared against server API version on login; triggers update prompt if outdated.

### 31.6 Data Privacy

Sensitive data (tokens) encrypted via `EncryptConverter`; `Tenant.accessToken` and `Tenant.refreshToken` stored encrypted. `DecryptedString` wrapper handles encryption/decryption.

### 31.7 Key Source Files

| Layer | Path |
|-------|------|
| SystemSetting Entity | `data/db/entity/joblogic/SystemSetting.kt` |
| SystemSetting DAO | `data/db/dao/joblogic/SystemSettingDao.kt` |
| SystemSettings Enum | `jobs/utils/enums/SystemSettings.kt` |
| Get Setting UC | `domain/usecase/systemSetting/GetSystemSettingFromDBUseCase.kt` |
| Fetch & Save UC | `domain/usecase/systemSetting/FetchAndSaveSystemSettingUseCase.kt` |
| SyncQueue DAO | `data/db/dao/extended/SyncQueueDao.kt` (unsynced count) |

---

## Cross-Cutting Architectural Patterns

### Data Flow Pattern (All Features)

```
Presentation Layer: User Action → ViewModel → UseCase
Domain Layer: UseCase builds request → calls Repository Interface
Data Layer: Repository Impl → API DataSource (online) or DAO (offline)
Storage: Room DB as local cache; SyncQueue for pending changes
Background: WorkManager workers process queue when online
```

### Pagination Pattern

Features using Paging 3: Stock records, Picklist, Action Alerts, SOR items, Company Documents, Parts search, Log Job customer/site/type search.

Pattern: `Flow<PagingData<DTO>>` with remote `PagingSource` implementations.

### Attachment Upload Pattern

1. File stored locally with `filePath`
2. Grouped by `batchId`
3. Azure SAS token generated (`sasCreatedOn`)
4. Upload via SAS URL
5. Retry: exponential backoff (`attemptDelay`, `failedAttemptCount`, `nextAttemptDate`)

### Permission Pattern

Each feature has associated permission enums checked via repository:
- Invoices: UserInvoiceSettingEnum (5001-5005)
- Lone Worker: Subscription check
- Stock: MOBILE_STOCK_VIEW (5036)
- Dashboard: WipUserPermission enum
- Forms: FormRule.isRequired per visit status

---

## Migration Notes for Flutter

### Databases to Replicate
1. **JobLogicDatabase** — main entities (~50+ tables)
2. **FormDatabase** — form entities + in-progress state
3. **ExtendedDatabase** — SyncQueue + ErrorLog

### Third-Party SDKs to Replace/Integrate
| SDK | Purpose | Flutter Equivalent |
|-----|---------|-------------------|
| Twilio Conversations | In-app chat | twilio_conversations (or REST API) |
| Stripe | Payments | flutter_stripe |
| Firebase (FCM, Crashlytics) | Push + crash reporting | firebase_messaging, firebase_crashlytics |
| ML Kit | Barcode scanning | google_mlkit_barcode_scanning |
| CameraX | Camera preview | camera |
| Google Play Services | Geofencing | geolocator + geofencing_api |
| Azure Blob Storage | File uploads | azblob or REST API |
| RootBeer | Root detection | flutter_jailbreak_detection |
| BiometricPrompt | Biometric auth | local_auth |

### Existing Flutter Entry Points (Already Migrated)
Log Job, Log Quote, Timesheet, Team Timesheet, AXA Jobs, My Documents, Company Documents — these already have Flutter implementations accessible via `FlutterModuleActivity`.

### Key Enum Values to Preserve
- VisitStatus (0-75 + negative values)
- SyncActionType (1-63)
- SystemSettings (1-30)
- UserPermissions (5010-90002)
- FormScreenType (0-3)
- GasCylinderTransactionType (1-7)
- CylinderType (0-3)
- StockRequestStatus (0-7)
- PickListTypeEnum (1-4)
