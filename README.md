# SaveGuard — Halal Digital Wellbeing, DNS Guard & Parental Control

SaveGuard is a local-first **Kotlin + Jetpack Compose (Material 3)** Android application built with a modern **Obsidian Emerald / Pearl Teal New UX** design system.

## Implemented Features

1. **Home Protection Hub (`HomeScreen.kt`)**
   - Animated Protection Shield Ring with one-tap DNS Shield activation/pause
   - Today's Impact Strip (Blocks Today, Mindful Pauses, Active Guards)
   - Quick module shortcuts and System Permission Health Checklist (VPN, Accessibility, Usage Stats, Do Not Disturb, Battery Optimization, Device Admin, Notifications)

2. **Safe Internet & Local DNS Filtering (`DnsSafeInternetScreen.kt`, `SaveGuardVpnService.kt`, `DnsPacketParser.kt`)**
   - Local TUN `VpnService` intercepting IPv4 UDP DNS queries offline (no root, no paid server required)
   - Protection Levels: **Strict Halal Guard**, **Balanced Family Shield**, **Ad & Threat Shield**, **Custom**
   - Category filters: Adult, Gambling, Ads, Malware, Phishing, Trackers, Safe Search, Kid-Safe YouTube
   - Android Private DNS (DoT) hostname copy & system settings guide

3. **Guards: Apps, Social Reels, Mindful Pause & Websites (`GuardsScreen.kt`, `SaveGuardAccessibilityService.kt`)**
   - **App Blocker**: Search installed apps, view today's foreground usage, block Always / 15m / 1h / Until 6 AM
   - **Social & Distraction Guard**: Block YouTube Shorts, Facebook Reels, Instagram Reels, WhatsApp Status, Telegram Global Search, VPN & Tor bypass apps, and YouTube Comments
   - **Mindful Pause & Daily Limits**: Configurable 3–30s reflection overlay (`BlockOverlayActivity.kt`) + per-app daily usage caps
   - **Websites & Risky Words**: Blocklist vs Strict Allowlist mode, domain-only browsing reports, and custom risky keyword blocking

4. **Salat Auto-Silence & Daily Habits (`SalatHabitsScreen.kt`, `SalatTimeCalculator.kt`, `SalatSilenceReceiver.kt`)**
   - Pure Kotlin astronomical prayer time calculator (Fajr, Dhuhr, Asr, Maghrib, Isha) supporting MWL, Karachi, ISNA, Umm al-Qura, and Egypt methods
   - Automatic Do Not Disturb (DND) activation during prayer windows with automatic restoration
   - Daily Habits & Prayer Sub-Habits Tracker (Masjid, Adhkar, Ayatul Kursi, streaks, custom habits)

5. **Insights & Alerts (`InsightsAlertsScreen.kt`)**
   - 7-Day Blocks Canvas Bar Chart + Today / 7D / 14D / 28D range selector
   - Top Blocked Domains/Distractions & Live `UsageStatsManager` screen-time breakdown
   - Alerts & Notification History feed

6. **Security, Parental Control & Multi-Language (`MoreSecurityScreen.kt`, `StringsProvider.kt`)**
   - **Tamper & Uninstall Guard**: `SaveGuardDeviceAdminReceiver` + Accessibility Settings protection
   - **Parent Mode**: 4–6 digit SHA-256 hashed PIN lock, Emergency 6-digit Unlock Code, Cooling-off Lock duration (1h / 24h / 7d), Policy JSON export
   - **Themes & Languages**: Dark, Light, System themes + instant **English (EN)**, **Bengali (বাংলা)**, and **Arabic (العربية RTL)** switching

## Interactive UI/UX Prototype

Open `ux-prototype/index.html` in any browser to preview and test all 6 screens, Dark/Light themes, and EN/BN/AR localization interactively.

## Building the Android APK (CodeAssist / Android Studio / GitHub Actions)

This project is pre-configured for **CodeAssist (Android IDE)** as well as **Android Studio** and **GitHub Actions**:
- Zero `ksp`/`kapt` annotation processors (pure Android `SQLiteOpenHelper` + `SharedPreferences` reactive flows)
- Memory-optimized `gradle.properties` (`-Xmx1536m`, `org.gradle.parallel=false`)
- Direct plugin declarations (`AGP 8.7.3`, `Kotlin 2.0.21`, `Compose Compiler 2.0.21`)

1. **In CodeAssist App**: Import/extract `SaveGuard_CodeAssist.zip`, open the `SaveGuard` project folder, and tap **Run / Build APK**.
2. **In Android Studio**: Open `/SaveGuard` and run **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. **GitHub Actions**: Push to GitHub to build `SaveGuard-debug-apk` via `.github/workflows/build-apk.yml`.
