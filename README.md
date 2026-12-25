# AI Career Platform — Android Downloads

## Latest Release: v1.2.0 (`versionCode 3`)

- **Direct APK Download:** [ai-career-platform-release.apk](https://github.com/zahmedkia-crypto/ai-career-platform-downloads/raw/main/ai-career-platform-release.apk)
- **File Size:** 12071642 bytes (~11.5 MiB / 12 MB)
- **SHA-256:** `67b61a8e2b190835320dde877a7ed63dc857a920dd42cf00ef11934c90ffe61f`
- **Signature:** Verified APK Signature Scheme v2 (`apksigner verify`)
- **Active Release File:** `ai-career-platform-release.apk` (AAB skipped by request — direct APK installation only).

### What's New in v1.2.0
- **Fixed white native top bar & splash bleed:** Removed premature `EdgeToEdge.enable(this)` call before Capacitor theme switching, applied `NoActionBar` consistently across `MainActivity`, `AndroidManifest.xml`, and `styles.xml`, removed `@drawable/splash` from the launch theme, and added Sapphire & Gold brand colors (`colors.xml`).
- **Deterministic Android SystemBars:** Configured Capacitor 9 `SystemBars` with `insetsHandling: "native"` and `style: "DARK"`, and removed `viewport-fit=cover` from `capacitor.html` so status/navigation bars stay `#0f1d3a` with crisp light icons and zero WebView >= 140 layout jump.
- **Modern mobile-first UI redesign:**
  - Compact Sapphire hero with glass icon buttons (theme, language, settings), high-contrast gold CTA button, 2×2 featured action cards, horizontal scrollable tool chips, and floating glass bottom navigation dock.
  - Polished editor (`/builder`) with glass sticky header, horizontal scrolling pill strip, rounded-2xl section cards, and glass sticky footer.
  - Fixed header safe-area top padding (`.pt-safe`), bottom dock clearance (`.pb-safe`), dark-mode hero contrast, RTL subtitle truncation on Home, stacked mobile standards upgrade buttons in `/templates`, and responsive privacy toggle card in `/ai-center`.
- **Includes everything from v1.1.0:** Phases 1–4 security & free-only AI routing hardening, 2-Tier MarkItDown Document-to-Markdown pipeline + offline Arabic/English OCR, and all 11 CV templates upgraded to global/legal/ATS standards.
