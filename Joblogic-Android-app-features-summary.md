# JobLogic Mobile App — Feature Summary

> **Purpose:** High-level inventory of all app features from a business perspective.
> **Last updated:** 2026-03-02
> **Scope:** Business features only — for technical deep dives, see individual guide files.

---

## 1. Authentication & Security

| Feature | Description |
|---|---|
| **SSO Login (OAuth)** | Single Sign-On via OAuth flow. Engineers authenticate through the identity service and receive access/refresh tokens. |
| **Multi-Tenancy** | After login, engineers select which tenant (company) to work under. Supports switching between tenants. |
| **Passcode / PIN Lock** | Device-level 4/6-digit PIN setup and verification on app re-open. Configurable timeout for auto-lock. |
| **Biometric Authentication** | Fingerprint / Face ID as an alternative to PIN entry. |
| **Token Lifecycle** | Automatic token refresh, offline token revocation handling, and SSO token migration from legacy auth. |
| **Client Secret (Native)** | Client secret stored in native C/C++ via JNI — never exposed in Kotlin/Java source. |
| **Root Detection** | Uses RootBeer library to detect rooted devices at app launch. |
| **Session Management** | Engineer session creation/destruction, first-launch cleanup, and crash-safe token refresh state. |

---

## 2. Dashboard & Navigation

| Feature | Description |
|---|---|
| **Home Dashboard** | Landing screen after login with summary tiles/cards showing key metrics and quick-access items. |
| **Bottom Navigation** | Main app shell with tabs: Home, Visits, Routes, and Menu. |
| **Segmentation Dashboard** | Performance KPI tiles — in-progress visits, overdue visits (by age bands), current week, and scheduled visits. Drill-down into each category. |
| **AI Summary** | AI-generated work summary on the segmentation dashboard (per permission). |

---

## 3. Visit Management (Core Feature)

### 3.1 Visit Lists

| Feature | Description |
|---|---|
| **Today's Visits** | Visits scheduled for the current day. |
| **Working Visits** | Visits currently in progress (travelling, on-site). |
| **All Visits** | Complete list of all assigned visits across all dates. |
| **Visit Filters** | Filter by date range, job category, job type, and status. |
| **Quick Actions** | Swipe or tap actions from the visit list for rapid status changes (e.g., start travel, mark on-site). |

### 3.2 Visit Detail

| Feature | Description |
|---|---|
| **Visit Info** | Job reference, description, customer, site, scheduled time, and current status. |
| **Customer Detail** | Customer contact info, address, and account details. |
| **Site Detail** | Site address, assets at site, attachments, notes, and form logbook. |
| **Job Detail** | Parent job info, job notes, job attachments, related jobs, visit history, and job logbook. |
| **Quote Detail** | Associated quote with line items (pricing), notes, and attachments. |
| **Visit Summary** | Public and private notes for the visit. |
| **Team Members** | Co-engineers assigned to the same visit/job. |
| **Visit Status History** | Full audit trail of all status transitions. |
| **Site Job History** | Historical jobs performed at the same site. |
| **Site Quote History** | Historical quotes for the same site. |
| **Other Visits for Job** | Sibling visits under the same parent job. |
| **Warnings** | Site-level hazard warnings and customer-specific operational warnings displayed to the engineer. |

### 3.3 Visit Status Workflow (Lifecycle)

The core field service lifecycle — each status transition is a dedicated screen:

```
Dispatch → Accept → Travel → On-Site → [Work] → Leave Site / Complete
                ↘ Reject                         ↘ Abandon / Abort / No Access
```

| Status | Description |
|---|---|
| **Accept Visit** | Engineer confirms they will attend. |
| **Reject Visit** | Engineer declines the assignment (with reason). |
| **Travel to Site** | Engineer marks departure — triggers GPS tracking. |
| **On-Site** | Engineer marks arrival at the customer site. |
| **At Home** | Remote/home-working status. |
| **Travel Home** | Engineer marks departure toward home. |
| **Leave Site** | Mid-visit departure with customer + engineer signature capture. |
| **Quick Complete** | Streamlined single-screen completion (bypass full wizard). |
| **Complete Visit** | Full multi-step wizard (see below). |
| **Abandon Visit** | Abandon an in-progress visit (with reason). |
| **Abort Visit** | Abort a visit before completion. |
| **No Access** | Record that the engineer could not access the site. |

### 3.4 Visit Completion Wizard (Multi-Step)

1. **Mandatory Questions** — Answer compliance questions (including Refcom/F-Gas asset checks)
2. **Issue Not Resolved** — Flag if the problem was not fixed
3. **Reason** — Provide reason if unresolved
4. **Visit Notes** — Add public/private completion notes
5. **Status Date & Parts** — Confirm completion date/time, review parts used
6. **Customer Signature** — Touchscreen digital signature capture from customer
7. **Engineer Signature** — Engineer's own digital signature
8. **Revisit Reason** — Select why a follow-up visit is needed (if applicable)

---

## 4. Assets & Equipment

| Feature | Description |
|---|---|
| **Job Assets** | Assets linked to the current job — view, complete, mark incomplete with reason. |
| **Site Assets** | All assets registered at the site — browse, search, filter by status/condition. |
| **Asset Detail** | Full asset info including attributes, condition, service history, and related assets. |
| **Create / Edit Asset** | Create new assets on-site or edit existing asset properties and custom attributes. |
| **Asset Attachments** | Photo/document attachments per asset (add, edit, delete, download). |
| **Related Assets** | Link parent/child asset relationships (e.g., boiler + pump). |
| **Service Type Tasks** | Predefined service tasks per asset with mandatory/optional flags and completion tracking. |
| **Service Kit Parts** | Parts kit associated with a service type — tracks what's needed for each service. |
| **Asset QR / Barcode Scan** | Look up assets by scanning QR codes or barcodes. |
| **Taps & Brands** | Refrigeration-specific: track tap numbers and brand info per asset. |
| **Equipment Library** | Browse equipment classes and library items for asset creation. |
| **Asset Job History** | Historical jobs performed on a specific asset. |
| **Asset Forms** | Inspection/compliance forms linked to a specific asset. |

---

## 5. Refrigerant Compliance (Refcom / F-Gas)

| Feature | Description |
|---|---|
| **Refrigerant Transactions** | Log additions, removals, corrections, and leak checks per asset. |
| **F-Gas Logbook** | Chronological record of all refrigerant transactions for an asset. |
| **My Cylinders** | Gas cylinders assigned to the engineer — create, filter, manage. |
| **Collect Cylinders** | Collect cylinders from sites or storerooms. |
| **Return Cylinders** | Return cylinders to supplier, site, stock location, storeroom, or another engineer. |
| **Cylinder QR Scan** | Look up cylinders by QR code. |
| **Refcom Audit** | Audit trail of all cylinder movements with filtering. |
| **Refrigerant Types** | Reference data for gas types used in transactions. |

---

## 6. Tasks & Checklists

| Feature | Description |
|---|---|
| **Job Tasks** | Structured task list per visit with completion tracking. |
| **Sub-Tasks** | Nested checklist items under each task. |
| **Add Tasks** | Add tasks from the library to a visit. |
| **Incomplete Reasons** | Record why a task could not be completed. |
| **Task Attachments** | Photo/document attachments per task. |

---

## 7. Parts & Materials

| Feature | Description |
|---|---|
| **Visit Parts** | Parts used on a visit — add from library, create new, edit, delete. |
| **Parts Library Search** | Paginated search of the parts catalogue by description. |
| **Part Categories** | Browse parts by category. |
| **Part Locations** | View where parts are stocked. |
| **Serial Numbers** | Track serialized parts with serial number management. |
| **Part Equipment** | Equipment items (hire items, tools) used on a visit — add, create, edit. |
| **Part Arena Integration** | Import parts from the external Part Arena catalogue via Android share intent (`ACTION_SEND`). |
| **Issue from Stock** | Issue parts directly from van/warehouse stock. |

---

## 8. Notes & Links

| Feature | Description |
|---|---|
| **Visit Notes** | Public and private notes on a visit (CRUD). |
| **Site Notes** | Persistent notes attached to a site (CRUD). |
| **Internal Notes** | Back-office-only private notes (CRUD). |
| **Job Notes** | Notes on the parent job (read). |
| **Quote Notes** | Notes on associated quotes (read). |
| **Links** | URL/document links associated with visits, jobs, sites, quotes, and internal records. |
| **Phrase Book** | Reusable text snippets for faster note-writing — create and select from library. |

---

## 9. Attachments & Photo Editing

| Feature | Description |
|---|---|
| **Visit Attachments** | Upload photos/documents as evidence of work (before/after photos, certificates). |
| **Site / Customer / Asset Attachments** | Attachments at site, customer, and asset levels. |
| **Photo Editor** | Built-in editor for annotating photos: crop, brightness/contrast, drawing brush, shapes, text overlay. |
| **File Download** | Download attachments from server for offline viewing. |

---

## 10. Invoicing & Payments

| Feature | Description |
|---|---|
| **Create Invoice** | Generate invoices from job parts/labour. |
| **Invoice Lines** | Add, edit, delete individual invoice line items. |
| **Tax & Nominal Codes** | Search and apply tax rates and accounting codes. |
| **Approve Invoice** | Submit draft invoices for approval. |
| **Payment by Card** | On-site card payment via Stripe integration (including card scanning). |
| **Stripe Payment Element** | Stripe-hosted payment UI for secure card processing. |
| **Other Payment Methods** | Record cash, cheque, or other payment types. |
| **Invoice Permissions** | Role-based access control for invoice operations. |
| **Async Payment Tracking** | Lock mechanism to prevent concurrent payment processing. |

---

## 11. Expenses

| Feature | Description |
|---|---|
| **Visit Expenses** | Job-related expense claims (mileage, accommodation, etc.) tied to a specific visit. |
| **Expense Types** | Create and manage expense categories. |
| **Non-Job Expenses** | Personal/overhead expenses not tied to a job (training, general travel). |
| **Non-Job Expense Attachments** | Receipt photos and documents for non-job expense claims. |

---

## 12. SOR Items (Schedule of Rates)

| Feature | Description |
|---|---|
| **SOR Item List** | View schedule of rates items applied to a visit. |
| **Add / Edit / Delete SOR** | Select from a pre-agreed rate card library. |
| **SOR Library Search** | Browse and search the SOR library. |

> Used in contract-based work (often public sector/housing) where labour and materials are priced from pre-agreed rate cards.

---

## 13. Stock Management

| Feature | Description |
|---|---|
| **Stock Locations** | Browse warehouses and van stock locations. |
| **Stock Records** | Inventory records at a specific location. |
| **Rack & Shelf Browser** | Navigate warehouse rack/shelf structure. |
| **Stock Requests (Per Visit)** | Request parts from warehouse mid-visit. |
| **Van Replenishment** | Request van stock replenishment from warehouse. |
| **Stock Returns** | Process stock returns to warehouse. |
| **Stock Sign-Off** | Formally sign off received stock deliveries (pending, signed-off, not received, cancelled). |
| **Stock Inventory** | View current stock inventory levels. |

---

## 14. Picklist (Warehouse Picking)

| Feature | Description |
|---|---|
| **Picklist** | Warehouse picking workflow — items to physically gather for a job. |
| **Picklist Types** | Filter by job-related vs. other picklist types. |
| **Sign-Off** | Confirm picklist completion. |
| **Not Received** | Mark items as not received. |

---

## 15. Routes

| Feature | Description |
|---|---|
| **Today's Route** | Planned sequence of visits for the current day. |
| **Dated Routes** | Routes for a specific future/past date. |
| **All Routes** | Complete route history across all dates. |
| **Route Visit Actions** | Accept all visits, travel home warnings, mandatory form counts per route. |

---

## 16. Log Job & Log Quote

| Feature | Description |
|---|---|
| **Log New Job** | Create a follow-on job from the field — select customer, site, job type, category, priority, and fault codes. |
| **Log New Quote** | Raise a quote for additional work from the field. |
| **Fault Code Library** | Browse and select fault codes and sub-fault codes. |
| **Create New Site** | Create a new customer site inline during job logging. |

---

## 17. Action Alerts

| Feature | Description |
|---|---|
| **Alert List** | Ad hoc tasks/issues requiring attention (separate from visits). |
| **Create / Edit Alert** | Raise new alerts with type, priority, customer, site, asset, and job reference. |
| **Filter & Search** | Filter by alert type, status, priority, assigned user/role, customer, site, asset. |
| **Status Management** | Change alert status (bulk supported). |
| **Reassignment** | Reassign alerts to different users or roles. |

---

## 18. Forms & Workflow

| Feature | Description |
|---|---|
| **Visit Workflow Forms** | Dynamic compliance/service forms attached to visits. |
| **Standalone Forms** | Forms accessible from the menu, not tied to a specific visit (e.g., RAMS). |
| **General Forms** | General-purpose forms with mandatory/non-mandatory tracking. |
| **Form Engine** | Dynamic form rendering with support for: text, dropdowns, matrices, attachments, QR scan fields, vehicle lookups, customer/site search, asset lookups, and AI-assisted text. |
| **In-Progress Form State** | Save partially completed forms and resume later. |
| **Form Attachments** | Photo/document attachments within form fields. |
| **RAMS** | Risk Assessment and Method Statements — mandatory document acknowledgment before work begins. |

---

## 19. Messaging / In-App Chat

| Feature | Description |
|---|---|
| **1-to-1 Chat** | Direct messaging between engineers and back-office staff. |
| **Group Chat** | Group conversations with member management (add, remove, leave, rename). |
| **Text Messages** | Send and receive text messages in real-time. |
| **Media Attachments** | Share photos and files in conversations. |
| **Voice Messages** | Record and send voice messages. |
| **Online Status** | See if contacts are online. |
| **Conversation List** | Browse all active conversations. |

> Powered by Twilio Conversations SDK.

---

## 20. Documents

| Feature | Description |
|---|---|
| **Company Documents** | Read-only library of company policies, certificates, and procedures synced from head office. Filter by document type. |
| **My Documents** | Engineer's personal documents (certificates, qualifications). |
| **My Notes** | Personal notes not tied to any job. |
| **Engineer Documents** | Fetch engineer-specific documents from server. |
| **Expired Document Warnings** | Alert engineers about expired mandatory documents (e.g., certifications). |

---

## 21. Lone Worker Safety

| Feature | Description |
|---|---|
| **Lone Worker Session** | Start/extend/complete a lone worker safety session with configurable duration. |
| **Periodic Check-In** | Automated reminders to check in — escalates if missed. |
| **Man Down Detection** | Detects if the engineer may be incapacitated (no movement/response). |
| **Panic Alert** | Trigger a silent or audible panic alert to supervisors. |
| **Duress PIN** | Secret PIN that silently alerts supervisors while appearing to cancel the alert. |
| **Audible Alerts** | Configurable alert sounds for different situations. |
| **Visit-Linked Sessions** | Automatically link lone worker sessions to active visits. |
| **Session Configuration** | Configure check-in intervals, battery monitoring, and alert preferences. |

---

## 22. Advanced Features / Marketplace

| Feature | Description |
|---|---|
| **Feature List** | Browse available premium/add-on modules. |
| **Feature Download** | Download and install advanced feature bundles (compressed). |
| **Subscription Check** | Verify tenant subscription for premium features. |
| **AI Connect (Rephrase)** | AI-assisted text rephrasing for notes and communications. |
| **Receipt Scanner** | OCR-based receipt scanning via Azure Document Intelligence. |

---

## 23. TVS Parts (Third-Party Supplier)

| Feature | Description |
|---|---|
| **TVS Parts List** | View parts from a third-party supplier (TVS). |
| **Return to Supplier** | Process returns of TVS parts back to the supplier. |

---

## 24. Geofencing

| Feature | Description |
|---|---|
| **Create Geofence** | Set up location-based triggers around job sites. |
| **Remove Geofence** | Clean up geofence regions when no longer needed. |

---

## 25. Notifications & Push

| Feature | Description |
|---|---|
| **Push Notifications (FCM)** | Firebase Cloud Messaging for dispatch alerts, status updates. |
| **Notification Permission** | Android 13+ runtime permission request for notifications. |
| **Notification-Driven Launch** | App launch from notification carries visit ID, notification type, and invoice ID. |
| **Library Update Notifications** | Push-triggered background sync of reference data (parts, tasks, fault codes). |

---

## 26. Offline-First & Sync

| Feature | Description |
|---|---|
| **Offline Data Access** | Room database as single source of truth — app works without network. |
| **Sync Queue** | Local changes queued and pushed to server when connectivity returns. |
| **Visit Sync Worker** | Background WorkManager task to flush visit updates. |
| **Form Sync Worker** | Background sync for completed forms. |
| **Library Sync** | Hash-based comparison to incrementally sync reference data. |
| **Database Backup / Restore** | Download database backup from server; restore from backup. |

---

## 27. Barcode & QR Scanning

| Feature | Description |
|---|---|
| **Asset QR Scan** | Look up job/site assets by QR code. |
| **Cylinder QR Scan** | Look up gas cylinders by QR code. |
| **Card Scan** | Camera-based credit card number scanning for payments. |
| **Engineer QR Lookup** | Identify engineers by QR code. |
| **General Scanner** | Barcode scanning module (CameraX + ML Kit) accessible from home screen. |

---

## 28. Back-Office Web Portal

| Feature | Description |
|---|---|
| **Embedded WebView** | Access the Joblogic web back-office portal within the mobile app. |
| **Permission-Based Access** | Role-based visibility of back-office features. |

---

## 29. Flutter Module Integration

| Feature | Description |
|---|---|
| **Flutter Bridge** | Host activity for embedding Flutter-built screens into the native Android app — used for incremental migration of newer features. |

---

## 30. User & Device Management

| Feature | Description |
|---|---|
| **User Settings** | User preferences and product settings. |
| **User Permissions** | Role-based access control synced from server. |
| **Device Registration** | Register device info and FCM token for push notifications. |
| **Location Tracking** | Save engineer GPS coordinates on status changes. |
| **Engineer Vehicle** | Retrieve engineer's assigned vehicle registration. |
| **Multi-User Support** | Active user switching, inactive user cleanup. |
| **Logout** | Session cleanup and sign-out. |

---

## 31. System & Settings

| Feature | Description |
|---|---|
| **System Settings** | Fetch and cache system-wide configuration (currency, business hours, etc.). |
| **App Version Check** | Save and compare latest Android app version. |
| **Connectivity Check** | Monitor network connectivity status. |
| **Unsynced Item Count** | Display count of pending offline changes. |
| **Contact Us** | In-app support/contact screen. |
| **Data Privacy** | Data privacy consent dialog. |
| **Dose Mode** | Screen dimming/lockdown permission. |

---

## Feature Count Summary

| Category | Feature Areas |
|---|---|
| Authentication & Security | 8 |
| Visit Management & Lifecycle | 15+ status transitions |
| Assets & Equipment | 12 |
| Refrigerant Compliance | 8 |
| Parts & Materials | 8 |
| Invoicing & Payments | 6 |
| Stock & Inventory | 8 |
| Forms & Workflow | 6 |
| Communication (Chat + Notes) | 10 |
| Safety (Lone Worker) | 7 |
| **Total distinct feature areas** | **~70+** |
| **Total use cases (domain layer)** | **~450+** |

---

## Architecture Notes (for context)

- **Modern architecture** (`presentation/`, `domain/`, `data/`): Clean Architecture with MVVM, Use Cases, Room, Coroutines/Flow
- **Legacy architecture** (`jobs/`): Older MVVM with DataBinding-style ViewModels, service-based data layer, legacy SQLite helpers, RxJava. Being progressively migrated.
- **Comm module**: Realm-based legacy sync layer with Retrofit APIs — shared library for network and sync operations
- **Chat**: Powered by Twilio Conversations SDK
- **Payments**: Stripe integration for card processing
- **OCR**: Azure Document Intelligence for receipt scanning
- **AI**: AI rephrase (tone/type) and AI dashboard summaries
