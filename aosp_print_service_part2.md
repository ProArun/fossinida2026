# 🔌 From System Service to SDK: Building the PrintManager & a Sample App

> **Part 2 of the AOSP Hello World series.**
> In [Part 1](https://medium.com/@aruncse2k20/%EF%B8%8F-the-aosp-hello-world-building-your-first-android-system-service-37f557882c4d), we built `PrintService` — a custom system service running inside `system_server` that logs a message via `Log.i()`. We registered it under the name `"print_service"` in `ServiceManager` and verified it with `adb shell service call`.
>
> But that was internal plumbing. A real Android system service is never called directly by apps. Instead, Android wraps it in a **Manager class** — just like `WifiManager`, `AudioManager`, or `SensorManager` — and exposes it through `Context.getSystemService()`. That's exactly what we build in Part 2.

---

## The Target Architecture

Here's what we're building end-to-end, and how it maps to real Android:

```
[Your App]
    └── context.getSystemService("print_service")
              │
              ▼
        [PrintManager]          ← new file we create (public API surface)
              │  wraps
              ▼
        [IPrintService.Stub]    ← AIDL proxy (auto-generated)
              │  Binder IPC
              ▼
        [PrintService]          ← runs inside system_server (from Part 1)
              │
              ▼
          Log.i(TAG, message)
```

**App dev analogy:** `context.getSystemService(Context.WIFI_SERVICE)` → `WifiManager` → `IWifiManager` (AIDL) → `WifiServiceImpl` in `system_server`. We're doing the same pattern for our `PrintService`.

---

## What We'll Touch

| File | Action |
|---|---|
| `frameworks/base/core/java/android/os/IPrintService.aidl` | Already exists from Part 1 |
| `frameworks/base/core/java/android/os/PrintManager.java` | **Create** — public Manager class |
| `frameworks/base/core/java/android/content/Context.java` | **Edit** — add `PRINT_SERVICE` constant |
| `frameworks/base/core/java/android/app/SystemServiceRegistry.java` | **Edit** — register `PrintManager` |
| `frameworks/base/services/core/java/com/android/server/PrintService.java` | **Edit** — add `dumpsys` support |
| Sample App (`PrintDemoApp/`) | **Create** — plain AOSP platform app |

---

## Step 1: Create the PrintManager Class

The Manager class is what your app (or any platform code) actually holds a reference to. It hides the Binder IPC details behind clean Java method calls — exactly like `WifiManager.isWifiEnabled()` hides the AIDL call underneath.

**File:** `frameworks/base/core/java/android/os/PrintManager.java`

```java
package android.os;

import android.annotation.SystemService;
import android.content.Context;
import android.util.Log;

/**
 * Provides access to the system PrintService.
 *
 * <p>Obtain via {@link Context#getSystemService(String)} with
 * {@link Context#PRINT_SERVICE}.
 *
 * @hide
 */
@SystemService(Context.PRINT_SERVICE)
public class PrintManager {

    private static final String TAG = "PrintManager";

    /** @hide */
    public static final String PRINT_SERVICE = "print_service";

    private final IPrintService mService;

    /**
     * @hide — constructed by SystemServiceRegistry, not by apps directly.
     */
    public PrintManager(IPrintService service) {
        mService = service;
    }

    /**
     * Sends a message to the system print service, which logs it.
     *
     * @param message the string to print
     */
    public void print(String message) {
        try {
            mService.printMessage(message);
        } catch (RemoteException e) {
            // If system_server died, surface it as a runtime crash —
            // same pattern used by WifiManager, AudioManager, etc.
            throw e.rethrowFromSystemServer();
        }
    }
}
```

**Key decisions explained:**

- **`@SystemService` annotation** — tells the framework tooling that this class is obtained via `getSystemService()`. This drives lint checks and documentation generation.
- **`@hide` on the constructor** — apps should never call `new PrintManager(...)`. They always go through `Context.getSystemService()`, which is how Android enforces that only one instance per context exists.
- **`rethrowFromSystemServer()`** — this is the idiomatic AOSP way to handle `RemoteException` in Manager classes. It converts the checked exception into an unchecked `RuntimeException` with a clear message pointing to `system_server`.

---

## Step 2: Add the Service Constant to Context

Every system service has a string constant defined in `Context.java`. This is what you pass to `getSystemService()`.

**File:** `frameworks/base/core/java/android/content/Context.java`

Find the block where other service name constants are declared (search for `WIFI_SERVICE` to find the right section), then add:

```java
/**
 * Use with {@link #getSystemService(String)} to retrieve a
 * {@link android.os.PrintManager} for sending messages to the
 * system print service.
 *
 * @see #getSystemService(String)
 * @see android.os.PrintManager
 */
public static final String PRINT_SERVICE = "print_service";
```

> ⚠️ **Note:** Android already has a `android.print.PrintManager` for the printing framework. Name your constant `HELLO_PRINT_SERVICE` or `CUSTOM_PRINT_SERVICE` in a real tree to avoid collision. We keep `PRINT_SERVICE` here for simplicity in this tutorial.

---

## Step 3: Register in SystemServiceRegistry

`SystemServiceRegistry` is the lookup table that maps a service name string to a Manager instance. When you call `context.getSystemService("print_service")`, this is the class that does the wiring.

**File:** `frameworks/base/core/java/android/app/SystemServiceRegistry.java`

Add the import near the top:

```java
import android.os.IPrintService;
import android.os.PrintManager;
```

Then, inside the large `static { ... }` block where all other services are registered, add:

```java
registerService(Context.PRINT_SERVICE, PrintManager.class,
    new CachedServiceFetcher<PrintManager>() {
        @Override
        public PrintManager createService(ContextImpl ctx)
                throws ServiceNotFoundException {
            // Look up the Binder token from ServiceManager
            IBinder b = ServiceManager.getServiceOrThrow(Context.PRINT_SERVICE);
            // Wrap it in the typed AIDL interface
            IPrintService service = IPrintService.Stub.asInterface(b);
            // Hand it to the Manager
            return new PrintManager(service);
        }
    });
```

**What's happening here:**
- `CachedServiceFetcher` ensures only one `PrintManager` instance is created per `ContextImpl` — it's a lazy singleton per context.
- `ServiceManager.getServiceOrThrow()` performs the Binder lookup (via `/dev/binder`). It throws `ServiceNotFoundException` if `PrintService` was never registered in `system_server` — useful for catching boot ordering bugs.
- `IPrintService.Stub.asInterface()` is the AIDL-generated method that wraps the raw `IBinder` token into a typed proxy object. This is the same pattern you use in any AIDL client.

---

## Step 4: Improve PrintService with dumpsys Support

While we have `PrintService` open, let's add `dump()` support. This is a one-method addition that pays huge dividends during debugging — it's how `adb shell dumpsys print_service` works.

**File:** `frameworks/base/services/core/java/com/android/server/PrintService.java`

```java
package com.android.server;

import android.content.Context;
import android.os.IPrintService;
import android.util.Log;
import android.util.Slog;

import java.io.FileDescriptor;
import java.io.PrintWriter;

public class PrintService extends IPrintService.Stub {

    private static final String TAG = "PrintService";
    private int mMessageCount = 0;
    private String mLastMessage = null;

    public PrintService(Context context) {
        // Context available here for future use (e.g., reading settings,
        // registering ContentObservers, etc.)
    }

    @Override
    public void printMessage(String message) {
        mMessageCount++;
        mLastMessage = message;
        Log.i(TAG, "Custom Service Message [#" + mMessageCount + "]: " + message);
    }

    /**
     * Called by `adb shell dumpsys print_service`.
     * Always implement this — it's the first tool you reach for when debugging.
     */
    @Override
    protected void dump(FileDescriptor fd, PrintWriter pw, String[] args) {
        pw.println("PrintService state:");
        pw.println("  Total messages received : " + mMessageCount);
        pw.println("  Last message            : " + 
                   (mLastMessage != null ? mLastMessage : "<none>"));
    }
}
```

---

## Step 5: Build

Because we added a new public-facing constant to `Context.java` and a new class visible to the framework, run `update-api` before building:

```bash
source build/envsetup.sh
lunch <your_rpi5_target>

# Regenerate API stubs — needed whenever you touch @hide APIs
# or add public methods/constants to framework classes
make update-api

# Full build
m -j$(nproc)
```

Flash the updated images to your RPi5 and boot.

---

## Step 6: Verify the Manager is Wired Up

Before writing the sample app, confirm everything is registered correctly:

```bash
# 1. Confirm service is present in ServiceManager
adb shell service check print_service
# Expected: Service print_service: found

# 2. Exercise dumpsys (proves dump() method works)
adb shell dumpsys print_service
# Expected:
# PrintService state:
#   Total messages received : 0
#   Last message            : <none>

# 3. Send a message via service call (same as Part 1)
adb shell service call print_service 1 s16 "hello from adb"

# 4. Check dumpsys again — count should increment
adb shell dumpsys print_service
# Expected:
#   Total messages received : 1
#   Last message            : hello from adb
```

---

## Step 7: Build the Sample Platform App

This app lives **inside the AOSP tree** as a platform app — not an external APK. Platform apps are built with `m` alongside the rest of AOSP, which is how they gain access to `@hide` APIs like our `PrintManager`.

> **App dev note:** A regular APK downloaded from the Play Store cannot call `context.getSystemService("print_service")` to get a `PrintManager` — it doesn't have access to `@hide` classes. Platform apps compiled against the full `framework.jar` can. This is the same reason OEM system apps can call internal APIs that 3rd-party apps cannot.

### Directory Structure

```
frameworks/base/samples/PrintDemoApp/
├── Android.bp
├── AndroidManifest.xml
└── src/
    └── com/example/printdemo/
        └── MainActivity.java
```

### Android.bp

```bp
android_app {
    name: "PrintDemoApp",

    // Compile against the full framework, not just the public SDK.
    // This is what gives us access to @hide APIs like PrintManager.
    platform_apis: true,

    srcs: ["src/**/*.java"],
    resource_dirs: ["res"],

    // Install to /system/app/ so it's part of the system image
    certificate: "platform",
}
```

### AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.printdemo">

    <application
        android:label="PrintDemo"
        android:theme="@android:style/Theme.DeviceDefault">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>
</manifest>
```

### MainActivity.java

```java
package com.example.printdemo;

import android.app.Activity;
import android.os.Bundle;
import android.os.PrintManager;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;

public class MainActivity extends Activity {

    private static final String TAG = "PrintDemoApp";

    private PrintManager mPrintManager;
    private EditText mInputField;
    private TextView mStatusText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // getSystemService() → SystemServiceRegistry lookup
        //                    → CachedServiceFetcher.createService()
        //                    → ServiceManager.getServiceOrThrow("print_service")
        //                    → new PrintManager(IPrintService.Stub.asInterface(binder))
        //
        // From your app's perspective: just like getSystemService(WIFI_SERVICE).
        mPrintManager = (PrintManager) getSystemService("print_service");

        if (mPrintManager == null) {
            Log.e(TAG, "PrintManager not available — is PrintService registered?");
            return;
        }

        // Simple UI
        setContentView(R.layout.activity_main);
        mInputField  = findViewById(R.id.input_message);
        mStatusText  = findViewById(R.id.status_text);
        Button sendButton = findViewById(R.id.btn_send);

        sendButton.setOnClickListener(v -> {
            String message = mInputField.getText().toString().trim();
            if (message.isEmpty()) {
                mStatusText.setText("Please enter a message.");
                return;
            }

            // This call crosses the Binder boundary into system_server
            mPrintManager.print(message);

            mStatusText.setText("Sent: \"" + message + "\"");
            Log.d(TAG, "Called mPrintManager.print() with: " + message);
        });
    }
}
```

### res/layout/activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="24dp"
    android:gravity="center_horizontal">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="AOSP Hello World — Part 2"
        android:textSize="18sp"
        android:layout_marginBottom="24dp" />

    <EditText
        android:id="@+id/input_message"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter a message to print"
        android:inputType="text" />

    <Button
        android:id="@+id/btn_send"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Send to PrintService"
        android:layout_marginTop="16dp" />

    <TextView
        android:id="@+id/status_text"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:textColor="@android:color/holo_green_dark" />

</LinearLayout>
```

---

## Step 8: Include the App in the Build

Tell your device's `device.mk` to include `PrintDemoApp` in the system image:

```makefile
# device/brcm/rpi5/device.mk  (or your equivalent)
PRODUCT_PACKAGES += \
    PrintDemoApp
```

Then rebuild and flash:

```bash
m -j$(nproc)
# Flash system.img to your RPi5
```

---

## Step 9: End-to-End Verification

After boot, open the **PrintDemo** app from the launcher. Type a message, tap **Send**, then:

```bash
# 1. Check logcat for the service-side log
adb logcat -s PrintService
# Expected: I PrintService: Custom Service Message [#1]: <your message>

# 2. Check dumpsys to see the state was updated
adb shell dumpsys print_service
# Expected:
# PrintService state:
#   Total messages received : 1
#   Last message            : <your message>
```

The full call chain you just exercised:

```
Button.onClick()
  → mPrintManager.print("hello")       [PrintManager.java — your process]
      → mService.printMessage("hello")  [IPrintService proxy — Binder IPC]
          → /dev/binder
              → PrintService.printMessage() [system_server process]
                  → Log.i(TAG, ...)
```

---

## What We Built — Summary

| Component | File | Role |
|---|---|---|
| AIDL contract | `IPrintService.aidl` | Defines the IPC interface (from Part 1) |
| Service impl | `PrintService.java` | Runs in `system_server`, does real work |
| Manager class | `PrintManager.java` | App-facing API, hides Binder details |
| Service constant | `Context.PRINT_SERVICE` | String key for `getSystemService()` lookup |
| Registry entry | `SystemServiceRegistry.java` | Wires constant → Manager → IBinder |
| Sample app | `PrintDemoApp` | Platform app that calls `PrintManager` |

---

## What's Next?

In **Part 3**, we'll properly harden this service:

- Add real **SELinux policy** (`.te` file + `service_contexts` entry) so the service can run in enforcing mode — no more `androidboot.selinux=permissive`
- Add a **custom permission** (`android.permission.USE_PRINT_SERVICE`) and enforce it with `enforceCallingPermission()` inside `PrintService`
- Wire up `android:permission` in the app's manifest

That's where system service development stops being a tutorial and starts being production AOSP work.

---

*Part of the SiliconToSystem series — Where Hardware Meets the OS.*
*GitHub: [android_vendor_myoem](https://github.com/ProArun/android_vendor_myoem)*
