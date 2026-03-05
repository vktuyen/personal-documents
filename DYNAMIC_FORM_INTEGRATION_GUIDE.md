# Integration Guide — jl_module

How to embed this dynamic form module into a host application.

---

## Option 1: Use as a Flutter Package (in another Flutter app)

### Step 1 — Add the dependency

In your host app's `pubspec.yaml`, add `jl_module` as a path or git dependency:

```yaml
dependencies:
  jl_module:
    path: ../mobile-dynamic-form-module/jl_module
    # or from git:
    # git:
    #   url: <your-repo-url>
    #   path: jl_module
```

Then run:

```bash
flutter pub get
```

### Step 2 — Implement the AppDelegate mixin

Create a class (or use your existing widget state) that implements `AppDelegate` to receive callbacks from the module:

```dart
import 'package:jl_module/app_delegate.dart';
import 'package:jl_module/domain/model/form/cp12_form.dart';
// ... import other form types as needed

class MyHostAppDelegate with AppDelegate {
  @override
  void didBack() {
    // User pressed back — navigate back to your host app screen
    print('User navigated back from form module');
  }

  @override
  void didCP12FormChanged({
    required List<CP12Form> data,
    required bool isCompleted,
  }) {
    // Receive updated CP12 form data whenever the user edits
    print('CP12 forms updated: ${data.length}, completed: $isCompleted');
    // Save to your backend, update local state, etc.
  }

  // Implement all other form callbacks (can be empty if unused):
  @override
  void didCP1FormChanged({required List<CP1Form> data, required bool isCompleted}) {}
  @override
  void didGWFormChanged({required List<GWForm> data, required bool isCompleted}) {}
  @override
  void didMEIFormChanged({required List<MEIForm> data, required bool isCompleted}) {}
  @override
  void didPAIFormChanged({required List<PAIForm> data, required bool isCompleted}) {}
  @override
  void didGAFormChanged({required List<GAForm> data, required bool isCompleted}) {}
  @override
  void didCP15FormChanged({required List<CP15Form> data, required bool isCompleted}) {}
  @override
  void didELTCFormChanged({required List<ELTCForm> data, required bool isCompleted}) {}
  @override
  void didGSFormChanged({required List<GSForm> data, required bool isCompleted}) {}
  @override
  void didRAFormChanged({required List<RAForm> data, required bool isCompleted}) {}
  @override
  void didGBFormChanged({required List<GBForm> data, required bool isCompleted}) {}
}
```

### Step 3 — Set form data and launch the module

Before displaying the form module, populate `AppData.shared` with the job/form data, then embed `MyApp`:

```dart
import 'package:jl_module/my_app.dart';
import 'package:jl_module/util/app_data.dart';
import 'package:jl_module/domain/model/form/form.dart' as jl;

// Prepare form data for the module
final formData = jl.Form(
  jobId: 'JOB-12345',
  userId: 'USER-001',
  cp12Forms: [],   // Pass existing forms or empty list
  cp1Forms: [],
  gwForms: [],
  meiForms: [],
  paiForms: [],
  gaForms: [],
  gsForms: [],
  gbForms: [],
  cp15Forms: [],
  eltcForms: [],
  raForms: [],
  // Optional metadata
  jobNumber: 'JN-2024-001',
  clientName: 'John Smith',
  clientEmail: 'john@example.com',
  clientAddress: '123 Main Street',
  clientPostcode: 'SW1A 1AA',
  clientTelephone: '020 7946 0958',
  companyInfo: jl.CompanyInfo(
    name: 'ACME Gas Services',
    gasSafeNo: '123456',
    gasOperative: 'ENG-001',
    address: '456 Company Road',
    postCode: 'EC1A 1BB',
    telephone: '020 7123 4567',
    companyLogo: null, // base64 or URL to logo
  ),
  engineerInfo: jl.EngineerInfo(
    engineerName: 'Jane Engineer',
    engineerPhone: '07700 900000',
    engineerAddress: '789 Engineer Lane',
  ),
);

// Set form data in the global singleton
AppData.shared.setFormData(formData);

// Create the delegate
final delegate = MyHostAppDelegate();

// Embed the module widget in your widget tree
MyApp(delegate: delegate)
```

### Step 4 — Retrieve updated form data

Form data flows back to you in two ways:

1. **Via AppDelegate callbacks** — called in real-time as the user edits forms
2. **Via AppData.shared** — read the latest state at any time:

```dart
final currentForm = AppData.shared.form;
final cp12Forms = currentForm?.cp12Forms ?? [];
```

---

## Option 2: Use as a Flutter Add-to-App Module (in a native iOS/Android app)

This module can be embedded into native apps using Flutter's [add-to-app](https://docs.flutter.dev/add-to-app) approach.

### iOS (Swift)

#### 1. Add the Flutter module to your Xcode project

In your iOS app's `Podfile`:

```ruby
flutter_application_path = '../mobile-dynamic-form-module/jl_module'
load File.join(flutter_application_path, '.ios', 'Flutter', 'podhelper.rb')

target 'YourApp' do
  install_all_flutter_pods(flutter_application_path)
end
```

Then run `pod install`.

#### 2. Launch the Flutter module

```swift
import Flutter

class ViewController: UIViewController {
  lazy var flutterEngine = FlutterEngine(name: "jl_module_engine")

  override func viewDidLoad() {
    super.viewDidLoad()
    flutterEngine.run()
  }

  @IBAction func openFormModule(_ sender: Any) {
    let flutterVC = FlutterViewController(engine: flutterEngine, nibName: nil, bundle: nil)
    present(flutterVC, animated: true)
  }
}
```

#### 3. Handle the MethodChannel (for email/PDF sharing)

The module sends email requests via `MethodChannel("com.joblogic.TradeHero")`. Implement the handler in your native app:

```swift
let channel = FlutterMethodChannel(
  name: "com.joblogic.TradeHero",
  binaryMessenger: flutterEngine.binaryMessenger
)

channel.setMethodCallHandler { (call, result) in
  if call.method == "send_mail" {
    guard let args = call.arguments as? [String: Any] else { return }
    let subject = args["subject"] as? String ?? ""
    let recipients = args["recipients"] as? [String] ?? []
    let attachment = args["attachment"] as? String ?? ""
    // Present MFMailComposeViewController with these parameters
    result(nil)
  }
}
```

### Android (Kotlin)

#### 1. Add the Flutter module to your Android project

In your `settings.gradle`:

```gradle
setBinding(new Binding([gradle: this]))
evaluate(new File(
  settingsDir.parentFile,
  'mobile-dynamic-form-module/jl_module/.android/include_flutter.groovy'
))
```

In your app's `build.gradle`:

```gradle
dependencies {
  implementation project(':flutter')
}
```

#### 2. Launch the Flutter module

```kotlin
import io.flutter.embedding.android.FlutterActivity

class MainActivity : AppCompatActivity() {
  fun openFormModule() {
    startActivity(
      FlutterActivity.createDefaultIntent(this)
    )
  }
}
```

#### 3. Handle the MethodChannel

```kotlin
val channel = MethodChannel(flutterEngine.dartExecutor.binaryMessenger, "com.joblogic.TradeHero")

channel.setMethodCallHandler { call, result ->
  if (call.method == "send_mail") {
    val subject = call.argument<String>("subject") ?: ""
    val recipients = call.argument<List<String>>("recipients") ?: emptyList()
    val attachment = call.argument<String>("attachment") ?: ""
    // Launch email intent with these parameters
    result.success(null)
  }
}
```

---

## MethodChannel API Reference

The module communicates with the native host via `MethodChannel("com.joblogic.TradeHero")`:

| Method | Arguments | Description |
|--------|-----------|-------------|
| `send_mail` | `{ subject, body, recipients, cc, bcc, attachment, is_html }` | Send email with PDF attachment |

- `subject` (String) — email subject
- `recipients` (List\<String\>) — recipient email addresses
- `attachment` (String) — file path to the generated PDF
- `is_html` (bool) — whether the body is HTML

---

## AppDelegate Callback Reference

| Callback | When it fires |
|----------|---------------|
| `didBack()` | User presses back on the form list (return to host app) |
| `didCP12FormChanged(data, isCompleted)` | CP12 form data updated or marked complete |
| `didCP1FormChanged(data, isCompleted)` | CP1 form data updated |
| `didGWFormChanged(data, isCompleted)` | Gas Warning form updated |
| `didMEIFormChanged(data, isCompleted)` | Minor Electrical form updated |
| `didPAIFormChanged(data, isCompleted)` | Portable Appliance form updated |
| `didGAFormChanged(data, isCompleted)` | Gas Audit form updated |
| `didCP15FormChanged(data, isCompleted)` | CP15 Commercial form updated |
| `didELTCFormChanged(data, isCompleted)` | Emergency Light form updated |
| `didGSFormChanged(data, isCompleted)` | Gas Service form updated |
| `didRAFormChanged(data, isCompleted)` | Risk Assessment form updated |
| `didGBFormChanged(data, isCompleted)` | Gas Breakdown form updated |

---

## Data Flow Diagram

```
┌─────────────────────────────────────────────────────┐
│                    HOST APP                          │
│                                                     │
│  1. Create Form object with job/client/company data │
│  2. AppData.shared.setFormData(form)                │
│  3. Launch MyApp(delegate: myDelegate)              │
│                                                     │
│         ┌──────────────────────────────┐            │
│         │        jl_module             │            │
│         │                              │            │
│         │  User fills form  ──────►    │            │
│         │  BLoC state changes ────►    │            │
│         │  AppDelegate callbacks  ─────────►  Host receives data
│         │                              │            │
│         │  PDF generated  ─────────────────►  MethodChannel: send_mail
│         │  User presses back  ─────────────►  delegate.didBack()
│         │                              │            │
│         └──────────────────────────────┘            │
│                                                     │
│  4. Read AppData.shared.form for latest state       │
│  5. Handle didBack() to dismiss module              │
└─────────────────────────────────────────────────────┘
```

---

## Notes

- **Currently only CP12 is enabled**. To enable other forms, uncomment the corresponding `BlocProvider` and `BlocListener` entries in `jl_module/lib/my_app.dart`.
- Assets use the prefix `packages/jl_module` — this works automatically when consumed as a Flutter package dependency.
- The module uses `easy_localization` — the host app must initialize it or wrap `MyApp` with `EasyLocalization` (as done in `my_app.dart:myMain()`).
- iOS minimum deployment target: 13.0. Android minimum SDK: 21.
