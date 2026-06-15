<div align="center">

<img src="https://paspo.id/favicon.ico" width="80" alt="Paspo ID Logo" />

# Paspo ID

**One app to sign in anywhere — Face ID, Voice ID, no passwords**

[![Website](https://img.shields.io/badge/website-paspo.id-3D5AFE?style=flat-square)](https://paspo.id)
[![Google Play](https://img.shields.io/badge/Google_Play-available-3D5AFE?style=flat-square&logo=google-play)](https://play.google.com/store/apps/details?id=paspo.id)
[![App Store](https://img.shields.io/badge/App_Store-available-3D5AFE?style=flat-square&logo=apple)](https://apps.apple.com)

</div>

---

## What is Paspo ID?

Paspo ID is a universal biometric authentication platform. Users register once and can sign in to any connected service using **Face ID**, **Voice ID**, or **Push notification** — no passwords, no SMS codes, no friction.

- 🔐 **Biometric auth** — Face ID and Voice ID, processed on-device
- 📱 **One app** — manage all your services in one place
- 🔒 **SIM protection** — account bound to your physical SIM card
- ⚡ **One tap** — instant login to any connected service
- 🌍 **Global** — available worldwide

---

## Integration SDKs

Add Paspo ID authentication to your app or service in minutes.

| Platform | Repository | Description |
|----------|-----------|-------------|
| 🤖 Android | [paspoid/android](https://github.com/paspoid/android) | Kotlin library for Android apps |
| 🍎 iOS | [paspoid/ios](https://github.com/paspoid/ios) | Swift library for iOS apps |
| 🌐 Web / QR | [paspoid/qr-sdk](https://github.com/paspoid/qr-sdk) | JS library — QR code auth on websites |
| ⚙️ Server API | [paspoid/server-api](https://github.com/paspoid/server-api) | Backend API integration |
| 📚 Examples | [paspoid/examples](https://github.com/paspoid/examples) | Android, iOS and backend examples |

---

## Quick Start

### Android

```kotlin
// build.gradle
dependencies {
    implementation 'id.paspo:sdk-android:1.0.0'
}
```

```kotlin
// Initialize
PaspoID.init(context, clientId = "YOUR_CLIENT_ID")

// Authenticate
PaspoID.authenticate(activity) { result ->
    when (result) {
        is AuthResult.Success -> // user authenticated
        is AuthResult.Error   -> // handle error
    }
}
```

→ Full docs: [github.com/paspoid/android](https://github.com/paspoid/android)

---

### iOS

```swift
// Package.swift
.package(url: "https://github.com/paspoid/ios", from: "1.0.0")
```

```swift
// Authenticate
PaspoID.shared.authenticate(from: viewController) { result in
    switch result {
    case .success(let token): // user authenticated
    case .failure(let error): // handle error
    }
}
```

→ Full docs: [github.com/paspoid/ios](https://github.com/paspoid/ios)

---

### Web (QR Code)

```html
<script src="https://cdn.paspo.id/qr-sdk.js"></script>
```

```javascript
const paspo = new PaspoQR({
  clientId: 'YOUR_CLIENT_ID',
  container: '#qr-container',
  onSuccess: (token) => { /* user authenticated */ }
})

paspo.render()
```

→ Full docs: [github.com/paspoid/qr-sdk](https://github.com/paspoid/qr-sdk)

---

### Server API

```bash
# Verify authentication token
curl -X POST https://api.paspo.id/v1/verify \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"token": "USER_AUTH_TOKEN"}'
```

→ Full docs: [github.com/paspoid/server-api](https://github.com/paspoid/server-api)

---

## How It Works

```
User opens your app
        ↓
Tap "Sign in with Paspo ID"
        ↓
Paspo ID app opens → Face ID / Voice ID
        ↓
Biometric confirmed on-device
        ↓
Secure token sent to your server
        ↓
User is authenticated ✓
```

---

## Links

- 🌐 [paspo.id](https://paspo.id) — website
- 📱 [Google Play](https://play.google.com/store/apps/details?id=paspo.id) — Android app
- 🍎 App Store — iOS app
- 📧 support@paspo.id — support

---

<div align="center">
  <sub>Built by <a href="https://github.com/paspoid">PingOcean</a></sub>
</div>
