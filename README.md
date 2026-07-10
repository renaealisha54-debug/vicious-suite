# Vicious Suite

One Android app (Capacitor-based) combining three tools that were previously
separate projects: **Æther**, **Spark**, and **Script**. Built and installed
entirely on-device via Termux — no Android Studio, no ADB.

## Tabs

### Æther
Local project/save vault. Not AI-powered — just organized storage.
- Fill in Project ID / Name / Version, paste content, tap sync/save
- Load a project back later by its Project ID
- Everything lives in this app's localStorage (`ViciousSuite_Aether_<projectId>`)
- Baserow cloud sync has been fully removed — local-only by design

### Spark
UI component generator, powered by Groq.
- Paste your Groq API key once in ⚙ Settings (stored in this device's local
  storage only — never sent anywhere but Groq)
- Describe a component in plain English → Generate
- Shows a real rendered **Preview** (iframe) and the raw **Code**
- **💾 Save to Æther** writes the result into Æther's vault

### Script
Code generation & error explanation, powered by Groq.
- Same Settings panel (separate key entry from Spark)
- Paste code/errors → **Explain Error**, or describe what you want → **Generate Code**
- **💾 Save to Æther** same as Spark

All three tabs are real screens in one WebView (via `<iframe>`), not separate
apps — tapping a tab, or a nav pill inside any screen, switches instantly.
No Android intents, no manifest schemes, no "is the other app installed" risk.

## Project structure

```
vicious-suite-master/
├── www/
│   ├── index.html      ← tab shell (loads the 3 screens as iframes)
│   ├── aether.html      ← Æther screen
│   ├── spark.html       ← Spark screen
│   └── script.html      ← Script screen
├── android/              ← Capacitor-generated native project
├── node_modules/         ← installed dependencies
├── package.json
└── capacitor.config.json
```

> **Note:** This `master` branch's `www/index.html`, `www/spark.html`, and
> `www/script.html` are behind the `main` branch — `main` has a newer Spark
> (with a Preview/Code toggle and live iframe rendering) and Script. Pull the
> latest `www/` files from `main` before building if you want current
> behavior; `aether.html` is unchanged between branches.

## Building (Termux)

```bash
export JAVA_HOME=/data/data/com.termux/files/usr/lib/jvm/java-21-openjdk
export PATH=$JAVA_HOME/bin:$PATH

npx cap sync android
cd android
./gradlew clean assembleDebug --no-daemon
cp app/build/outputs/apk/debug/app-debug.apk /storage/emulated/0/Download/vicious-suite.apk
```

Known environment fixes already baked into `android/gradle.properties`:
- `android.aapt2FromMavenOverride` — Termux's Gradle cache pulls an x86-64
  `aapt2` binary that can't run on ARM64; this points it at Termux's own
  native `aapt2` package instead (`pkg install aapt2`)
- Requires JDK 21 (`pkg install openjdk-21`) — Capacitor's Android module
  needs it even if your default `java` is older

## API keys

Groq keys are entered per-tab (Spark and Script each have their own) via the
in-app Settings panel and stored in that app's local storage — never
hardcoded in source, never passed through a build script or `.env` file,
since this is a client-only app with no server.

## History

Previously three separate repos/APKs (Vicious Aether, Vicious Spark, Vicious
Script), each a standalone Next.js + Genkit project using Baserow (Aether)
and Gemini (all three, via Genkit). Migrated off Baserow to local-only
storage and off Gemini to Groq, then merged into this single Capacitor app
for reliability (one build to maintain, guaranteed tab-switching instead of
fragile inter-app intents, one shared save destination).
