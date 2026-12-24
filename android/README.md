# Ikan Ku Android

A lightweight Android WebView shell for the live Ikan Ku PWA. The app loads the same hosted website as the browser, so web updates are reflected without rebuilding the Android shell.

- Application ID: `id.ikanku.app`
- Minimum Android: 6.0 (API 23)
- Web origin: `https://ristiantowidi1-cmyk.github.io/ikan-ku/`

## Build

GitHub Actions builds a **debug APK** when Android files change or when the workflow is run manually. Download the artifact named `Ikan-Ku-Android-debug` from the Actions run.

This debug APK is for device testing only. Before Play Store publication, create and securely retain an upload keystore, configure signing secrets, build a signed Android App Bundle (AAB), and complete Play Console declarations/testing. Do not lose or share the keystore/password.

The app requires internet access and currently displays the live hosted site; it is not an offline-native rewrite.
