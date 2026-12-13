# StradaOS — Custom Head-Unit Fork (`custom-hu`)

> Fork of **[lordnordic-debug/StradaOS](https://github.com/lordnordic-debug/StradaOS)** licensed under the **GNU General Public License v3.0 ([GPLv3](LICENSE))**.  
> Built and daily-driven on an **MT8163 / AC8227L Android 9 car headunit** (`1024×600` / `1280×720` cockpit launcher). This branch tracks upstream **v2.50.0**.

<p align="center">
  <img src="docs/assets/strada_home.png" alt="StradaOS custom head-unit fork running on dashboard" width="88%">
</p>

## Why This Fork Exists

Upstream StradaOS already breathes new life into low-spec Android automotive headunits. While daily-driving it in a car with offline maps and frequent day/night headlight transitions, four UX and ergonomics gaps stood out on real 1 Hz GPS receivers and compact `1024×600` / `1280×720` screens:

1. **Steppy 1 Hz speedometer jumps** (`62 -> 67 -> 63 km/h` every second) made the gauge needle and readout jittery.
2. **Heading-up map rotation flipped street & POI labels upside down** whenever driving south, making offline vector maps hard to scan at a glance. (Prototyped in this fork as PR #107; now shipped upstream in 2.50.0.)
3. **No quick one-tap Home / Work navigation chips or in-map North ↔ Heading toggle** synced with launcher map orientation settings.
4. **Vehicle photo & config management:** Wanted distinct cached day/night vehicle illustrations that survive launcher updates alongside multi-slot local backup (`Backup.java`).

---

## Key Enhancements Added on Top of Upstream

| Area | Enhancement | Primary Files |
| :--- | :--- | :--- |
| **Day / Night Vehicle Artwork & Backups** | Cached separate **Day photo (Light mode)** and **Night photo (Dark mode)** modes with background removal support, plus multi-slot saved backup/restore | [CarPhoto.java](app/src/main/java/com/stradaos/launcher/CarPhoto.java), [Backup.java](app/src/main/java/com/stradaos/launcher/Backup.java), [Main.java](app/src/main/java/com/stradaos/launcher/Main.java) |
| **Smooth Fix-Paced Speedometer** | Smooth needle and digital speed interpolation paced across 1 Hz GPS updates across gauge styles | [Gauge.java](app/src/main/java/com/stradaos/launcher/Gauge.java), [FaroGauge.java](app/src/main/java/com/stradaos/launcher/FaroGauge.java), [Cockpit.java](app/src/main/java/com/stradaos/launcher/Cockpit.java), [Main.java](app/src/main/java/com/stradaos/launcher/Main.java) |
| **Quick Nav & Orientation Sync** | Dashboard quick navigation shortcuts (**Navigate Home**, **Navigate Work**, **Search address / Save current GPS position**) and live **North ↔ Heading** toggle synced with map orientation preferences | [Main.java](app/src/main/java/com/stradaos/launcher/Main.java), [en.txt](app/src/main/assets/i18n/en.txt) |
| **Upright Offline Vector Map Labels (now upstream)** | Originally prototyped in this fork (PR #107); shipped upstream in 2.50.0 behind *Names always upright* — no longer carried in this fork | Upstream `LiveMapView.java`, `OfflineMap.java` |
| **Reproducible SDK Downloads** | Enabled `android.builder.sdkDownload=true` alongside env-var release signing (`STRADAOS_KEYSTORE*`) | [gradle.properties](gradle.properties), [app/build.gradle](app/build.gradle) |

---

## Download Prebuilt APK

- **Latest release:** [StradaOS v2.50.0 Custom Fork APK + SHA256SUMS.txt](https://github.com/small2cats/StradaOS/releases/latest)
- Upstream documentation, privacy notice, and base requirements: see [README.md](README.md).

## Building from Source

```bash
export STRADAOS_KEYSTORE=/path/to/release.keystore
export STRADAOS_KEYSTORE_PASSWORD=your_store_password
export STRADAOS_KEY_ALIAS=your_alias
export STRADAOS_KEY_PASSWORD=your_key_password

./gradlew assembleRelease
```

Without `STRADAOS_KEYSTORE` set, `./gradlew assembleRelease` produces an unsigned release APK cleanly. Use JDK 17 — newer JDKs currently break the Gradle 8.11 build scripts.

## License

In accordance with **[lordnordic-debug/StradaOS](https://github.com/lordnordic-debug/StradaOS)**, this fork and all custom modifications remain licensed under **GNU General Public License v3.0 (GPLv3)** — see [LICENSE](LICENSE).
