# Contechity fork of in_app_review

Upstream: https://github.com/britannio/in_app_review, based on master after 2.0.12 (ab14e63).

Change, `in_app_review/android/build.gradle` only: no own `apply plugin: "kotlin-android"`, and
`kotlinOptions` replaced by a top-level `kotlin { compilerOptions }` block. On AGP 9 Kotlin is built
in; otherwise (AGP 8, or android.builtInKotlin=false) the Flutter Gradle plugin applies KGP. See
https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin

Go back to pub.dev when upstream releases built-in Kotlin support.
