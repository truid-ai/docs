# TruID Android Integration Document

This SDK version captures the customer's **selfie** and **fingerprints** with the phone camera.

## Requirements

| Requirement | Value |
|---|---|
| Minimum Android version | `minSdk 23` (Android 6.0) |
| Compile SDK | `compileSdk 35` or newer |
| Android Gradle Plugin | 8.6 or newer |
| Kotlin | 2.1 or newer |
| Gradle JDK | 17 or newer |
| CPU architectures | `arm64-v8a`, `armeabi-v7a` (ARM phones only) |

- Test on a **physical phone**. x86 and x86_64 emulators are not supported.
- The SDK declares the camera, location and internet permissions in its own manifest; they are
  merged into your app automatically. The SDK asks the user for camera access (and location
  access when `enableLocationCapture` is `true`) when the flow starts.

## Steps

You need to perform the following steps.

1. Add the JitPack repository.

   If your project declares repositories in `settings.gradle`:

   ```groovy
   dependencyResolutionManagement {
       repositories {
           google()
           mavenCentral()
           maven { url 'https://jitpack.io' }
       }
   }
   ```

   Otherwise, add it to your root `build.gradle` at the end of repositories:

   ```groovy
   allprojects {
       repositories {
           ...

           maven { url 'https://jitpack.io' }
       }
   }
   ```

2. Add the dependency

   ```groovy
   dependencies {
       implementation 'com.github.truid-ai:android-sdk:<SDK_VERSION>'
   }
   ```

   TruID shares the `<SDK_VERSION>` value with you. The SDK brings all of its own dependencies
   (camera, networking, face detection), so you do not need to add any of them yourself.

   The SDK requires a minimum SDK version of 23.

3. (Optional) Compressed native libraries for a smaller APK file.

   ```groovy
   android {
       packaging {
           jniLibs {
               useLegacyPackaging = true
           }
       }
   }
   ```

   This replaces the old `android:extractNativeLibs="true"` manifest attribute. It only helps
   APKs you distribute yourself; keep the default for Google Play builds, because the app then
   takes more space on the phone once installed.

4. Enable AndroidX and Jetifier in `gradle.properties`

   ```properties
   android.useAndroidX=true
   android.enableJetifier=true
   ```

5. Get a session token **from your own server**. Your server requests it from TruID with the
   server credentials TruID issued to you, as described in TruID's server API documentation. Keep
   those credentials on your server only, never in the app. Create a new token for every
   verification.

   The app asks **your backend** for the token, never TruID directly. TruID gives you a separate
   base URL for each environment (testing and production); always use the token and the base URL
   of the same environment.

6. Implement a result callback in your activity

   ```kotlin
   private val authenticateUser = registerForActivityResult(AuthenticateWithTruID()) { result ->
       Log.d("TruID", "Session ID: ${result.sessionID}, Status: ${result.verificationStatus}, " +
           "Error: ${result.error}, Status code: ${result.statusCode}")

       if (result.sessionID.isNotEmpty()) {
           // Send result.sessionID to your backend. Your backend reads the verification
           // record from TruID (below) and decides the outcome.
           sendSessionToBackend(result.sessionID)
       } else {
           // The flow ended before a session was created: nothing was captured.
           // Let the user try again with a new token.
       }
   }
   ```

   The result gives you four values:

   | Value | Meaning |
   |---|---|
   | `sessionID` | The TruID session. Empty if the flow ended before a session was created. |
   | `verificationStatus` | An on-device indication only (see below). |
   | `error` | A short reason when the flow ended early, otherwise `null`. It can also be `null` when the flow ended before a session was created. |
   | `statusCode` | Optional. A code for the last request the SDK made. It comes back empty unless TruID has enabled status codes for your account. |

   **Make the decision on your server, not with `verificationStatus`.** `verificationStatus` is
   `true` when the session's report says verified, and also when TruID's server ended the flow
   itself after the allowed attempts (then `error` is set, for example `Retries Exhausted`).

   Error messages you may see in `result.error`:

   | `error` | Meaning |
   |---|---|
   | `user cancelled` | The user left the flow. |
   | `Retries Exhausted` | TruID's server ended the flow after the allowed number of attempts. |
   | `Liveness check failed` | TruID's server ended the fingerprint step on its liveness result. |
   | `Session Expired` | The session expired before the flow finished. |
   | `Integrity check Failed` | The server refused this device or session for a security reason. |
   | `Internet Connection Issue` | The network failed and the user chose to stop. |
   | `Unknown error` | The SDK screen closed without a result (for example, the system ended the app). |

   Do not build logic on the exact `error` text; show it or log it.

   Getting the verification data: **your server** reads the record of the `sessionID` from TruID,
   as described in TruID's server API documentation. The record holds the session's overall status
   (`Verified`, `Not Verified` or `Pending`) and the result of each step. Return to the app only
   what it needs.

7. Launch the activity by passing the token into it

   ```kotlin
   fun launchTruID() {
       getTokenFromYourBackend( // your own server call from step 5
           onSuccess = { token ->
               // setting theme colors here
               TruID.setThemeColor(96, 22, 235)
               TruID.setSecondaryThemeColor(96, 22, 235)
               TruID.setPassedColor(21, 255, 161)
               TruID.setFailedColor(249, 78, 78)

               // Required: base URL of the same environment as the token
               try {
                   TruID.setAPILink("<TRUID_API_BASE_URL>") // the base URL TruID gave you
               } catch (e: IllegalArgumentException) {
                   // Not https, or not a TruID server allowed for this SDK
                   return@getTokenFromYourBackend
               }

               // passing token and configuring what steps to run here
               authenticateUser.launch(
                   AuthenticateWithTruID.Input(
                       token = token,

                       // steps in this SDK version
                       enableFaceLiveness = true,
                       enableFingerprintCapture = true,
                       enableFingerSelection = false,

                       // only if TruID has set them up for your account
                       enableVerisysVerification = false,
                       enablePersonalInformationVerification = false,
                       enableMobileNumberVerification = false,
                       enableUndertaking = false,
                       enableAgentVerification = false,

                       displayHelpScreens = true,
                       fingerprintOptions = FingerprintOptions(
                           fingersToScan = FingersToScan.LEFT_4_Right_4,
                           displayFingerprintResults = false
                       ),
                       enableReportScreen = false,
                       enableLocationCapture = false,
                       displayFingerprintHelpPopup = true,
                       shouldShowStartScreen = false
                   )
               )
           },
           onError = { error ->
               ...
               //handle errors here
           }
       )
   }
   ```

   Register `authenticateUser` as a property of the Activity or Fragment (as in step 6), not
   inside a click handler.

   About `TruID.setAPILink`:

   - It must be an `https` URL with no query string, and it cannot be empty. The old
     `TruID.setAPILink("")` now throws `IllegalArgumentException`.
   - A release build of the SDK only connects to the TruID servers approved for it. Use exactly
     the URL TruID gives you for each environment.

   If you want to switch between English/Urdu languages, you have to add the following lines to
   your app's `build.gradle` file:

   ```groovy
   android {
       bundle {
           language {
               enableSplit = false
           }
       }
   }
   ```

   Every parameter except `token` has a default value, so you only need to pass the ones you want
   to change. **Most steps default to `true`**, so pass `false` for every step you do not want.

   | parameter | default | description |
   |---|---|---|
   | `enableFaceLiveness` | `true` | Selfie capture. Liveness is judged by TruID's server. |
   | `enableFingerprintCapture` | `true` | Contactless fingerprint capture. |
   | `enableFingerSelection` | `true` | Let the user choose the hand or thumbs on screen. |
   | `displayHelpScreens` | `true` | Show the help screen before the selfie and fingerprint steps. |
   | `displayFingerprintHelpPopup` | `true` | Show the instruction popup before each fingerprint scan. |
   | `enableReportScreen` | `true` | Show the summary screen at the end of the flow. |
   | `enableLocationCapture` | `true` | Capture the device location before the flow starts. The user must allow location access and have location turned on. |
   | `shouldShowStartScreen` | `false` | Show a start screen before the first step. |

### Finger selection options

Pass the fingers you need through `fingerprintOptions.fingersToScan`:

| Option | `FingersToScan` value |
|---|---|
| Right hand, four fingers | `FingersToScan.RIGHT_4_FINGERS` (default) |
| Left hand, four fingers | `FingersToScan.LEFT_4_FINGERS` |
| Both hands, four fingers each | `FingersToScan.LEFT_4_Right_4` |
| Right Thumb | `FingersToScan.RIGHT_THUMB` |
| Left Thumb | `FingersToScan.LEFT_THUMB` |
| Left Thumb and Right Thumb | `FingersToScan.LEFT_THUMB_RIGHT_THUMB` |

```kotlin
fingerprintOptions = FingerprintOptions(
  fingersToScan = FingersToScan.LEFT_THUMB_RIGHT_THUMB,
  displayFingerprintResults = false
)
```

You can also optionally enable or disable specific steps by passing boolean values. Furthermore
you can disable help screens by passing false to the `displayHelpScreens` parameter.

### Status codes (optional)

When TruID enables status codes for your account, `result.statusCode` holds the code of the last
request. Codes starting with `1` mean success, codes starting with `2` mean failure. Use them for
logging and support only.

| Code | Meaning |
|---|---|
| `1000` | Last request succeeded |
| `2006` / `2007` | Selfie upload failed |
| `2008` | Fingerprint upload failed, or TruID's server ended the fingerprint step |
| `2009` | Thumb upload failed |
| `2014` | Session expired |
| `2016` | Request made without a session |
| `2017` | User cancelled |
| `2022` | TruID's server ended the selfie step after its retries |
| `2027` | The server refused this device during the session |

### Release build

- **R8 / ProGuard:** the SDK ships its own keep rules; nothing to add.
- Confirm that the release app contains no server credentials and uses the production base URL
  TruID gave you.

**DexGuard** (or any tool that renames native libraries): keep the SDK's native libraries
unchanged:

```
-keepresourcefiles **/libsdk.so
-keepresourcefiles **/libopencv_java4.so
-keepresourcefiles **/libtensorflowlite_c.so
-keepresourcefiles **/libc++_shared.so
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `Could not resolve com.github.truid-ai:android-sdk` | JitPack is missing from the repositories Gradle uses. With `dependencyResolutionManagement` in `settings.gradle`, add it there. Check the version too. |
| `IllegalArgumentException` from `TruID.setAPILink` | The URL is empty, not `https`, or not a TruID server allowed for this SDK. Use the URL TruID gave you. |
| Empty `sessionID` and no `error` | The flow ended before a session existed: a permission was refused, location was off, or the token was invalid or from another environment. Create a new token and try again. |
| `UnsatisfiedLinkError` at start | The phone or emulator is x86/x86_64, or a protection tool renamed the SDK's native libraries. |
| `2 files found with path 'lib/arm64-v8a/libc++_shared.so'` | Another library ships the same file. Add `packaging { jniLibs { pickFirsts += ['lib/*/libc++_shared.so'] } }`. |
| `Duplicate class org.opencv...` | Your app already includes OpenCV, which the SDK carries itself. Contact TruID. |
| Language switch missing in the Play Store build | Add the `enableSplit = false` setting of step 7. |

When you contact TruID, include the SDK version, the phone model and Android version, the
`sessionID`, the `error` and the `statusCode`.
