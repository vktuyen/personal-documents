# Project Summary — Mobile Dynamic Form Module

## What This App Does

A Flutter module for creating, editing, and exporting **gas safety and electrical inspection certificates** as PDFs. It is embedded into a native iOS/Android host app ("TradeHero" by JobLogic) and communicates via `MethodChannel` and an `AppDelegate` mixin.

Engineers use the app on-site to fill out inspection forms, capture photos, collect signatures, and generate professional PDF certificates that can be emailed to clients.

---

## Supported Form Types (11 total)

| Form | Prefix | Description |
|------|--------|-------------|
| **CP12** | CP12 | Gas Safety Certificate (domestic/commercial) — **currently the only enabled form** |
| **CP1** | CP1 | Domestic Appliances Certificate |
| **CP15** | CP15 | Commercial Gas Installation Safety Report |
| **GW** | GWN | Gas Warning Notice |
| **GS** | GSMC | Gas Service / Maintenance Checklist |
| **GB** | GBRS | Gas Breakdown / Repair Sheet |
| **GA** | GA | Gas Audit Form |
| **MEI** | MEI | Minor Electrical Installation Works Certificate |
| **ELTC** | ELTC | Emergency Light Testing Certificate |
| **PAI** | PAI | Portable Appliance Inspection & Testing Certificate |
| **RA** | RA | Risk Assessment |

All 11 forms are fully implemented but only CP12 is enabled at runtime (in `my_app.dart`). Others can be activated by uncommenting their BLoC providers.

---

## App Flow

1. **Home Page** — Two tabs: "Build Form" (create new) and "Completed Form" (view/export)
2. **Form Entry** — Step-by-step wizard:
   - Select certificate type (e.g., Commercial / Domestic)
   - Add appliances with detailed questions (make, model, location, test readings, combustion analysis)
   - Record defects (if any)
   - Smoke / CO / heat alarm testing
   - Footer info (engineer details, customer signature)
3. **Complete** — Mark form as complete, triggering a callback to the host app
4. **PDF Export** — Generate and preview PDF, share via email through native MethodChannel

---

## Data Model Hierarchy

```
Form (master container)
├── metadata: jobId, userId, jobNumber, client info, company info, engineer info
├── cp12Forms: List<CP12Form>
│   └── CP12Form
│       ├── appliances: List<Appliance>
│       │   └── Appliance
│       │       ├── questions: List<Question>
│       │       │   └── Question (answer, options, imageData, signatureData, detailQuestions)
│       │       ├── defects: List<Appliance>
│       │       └── additionalAppliances: List<Appliance>
│       └── footerDetails, alarmDetails, etc.
├── cp1Forms, gwForms, meiForms, ... (same pattern)
```

- **Form** — Top-level container with all sub-form lists and metadata
- **Appliance** — Represents an inspected item; holds questions, defects, and sub-appliances
- **Question** — A single field: text input, checkbox, photo, dropdown, signature, etc.
- **Component** — Used by the dynamic form builder for runtime form design

---

## Key Features

### Dynamic Form Builder
- `presentation/dynamic_form/form_components/` — UI to select field types (text, number, date, image, signature, etc.)
- `presentation/dynamic_form/form_templates/` — UI to assemble selected components into a custom template

### PDF Generation
- Each form type has a dedicated PDF generator in `presentation/static_form/pdf/`
- PDFs include: structured tables, test readings, defect summaries, captured photos, and signature images
- Uses the `pdf` and `printing` packages

### Camera & Media
- Full camera widget with front/rear toggle, auto-focus, haptic feedback (`util/widget/app_camera.dart`)
- Images saved as JPG with UUID filenames under `forms/job_{jobId}/`
- Signature capture as point data, rendered into PDFs

### Host App Integration
- **AppDelegate mixin** exposes callbacks: `didCP12FormChanged(data, isCompleted)`, `didBack()`
- **MethodChannel** `com.joblogic.TradeHero` for native actions (e.g., sending email with PDF attachment)
- Form data passed in/out via `AppData.shared` singleton

---

## Technologies

| Category | Technology |
|----------|-----------|
| Framework | Flutter (Dart SDK >=3.0.0) |
| State Management | flutter_bloc (Cubit pattern) |
| HTTP Client | Dio + Retrofit (code-generated) |
| Error Handling | dartz (Either/Option) |
| PDF | pdf + printing |
| Camera | camera + image_picker |
| Localization | easy_localization (English + Chinese) |
| JSON Serialization | json_annotation + json_serializable |
| DI | Manual mixins (no third-party DI framework) |
| Testing | flutter_test + mockito |

---

## Form Definitions

Form structure is driven by **bundled JSON templates** in `lib/assets/jsons/` (not fetched from an API):

| File | Size |
|------|------|
| form_cp12.json | 43 KB |
| form_cp15.json | 46 KB |
| form_ra.json | 51 KB |
| form_gs.json | 47 KB |
| form_ga.json | 38 KB |
| form_mei.json | 30 KB |
| form_cp1.json | 29 KB |
| form_gb.json | 28 KB |
| form_gw.json | 13 KB |
| form_pai.json | 7 KB |

---

## Key Enums

- **FormType** — 11 form types with display titles and prefixes
- **FormStateType** — `inProgress` (1), `completed` (2), `deleted` (3)
- **ApplianceType** — 25+ types covering different form sections
- **QuestionType** — `textField`, `checkbox`, `takePicture`, `options`, `signature`, `multiComponent`, etc.
- **ComponentType** — `text`, `number`, `date`, `selectBox`, `image`, `signature`, `QR`, etc.
- **GasType** — `Immediately Dangerous`, `At Risk`, `Not To Current Standard`
