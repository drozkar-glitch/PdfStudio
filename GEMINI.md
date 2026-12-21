# PdfStudio — občanka a deník projektu

## Co aplikace dělá
Mobilní editor PDF pro **Android + iOS** (Kotlin Multiplatform + Compose Multiplatform, Material 3).
- Otevření PDF (výběr souboru, na Androidu i „Otevřít v…“ z jiné aplikace), připojení dalšího PDF.
- **Otevírání PDF chráněných heslem** (dialog pro zadání hesla).
- **Skenování dokumentů fotoaparátem** do nového PDF nebo připojení skenů k otevřenému dokumentu
  (Android: Google ML Kit Document Scanner, iOS: VisionKit `VNDocumentCameraViewController`).
- Úpravy stránek: pero/podpis, zvýrazňovač, zabělení, textová pole (posun prstem), zpět, vymazání stránky.
- Správa stránek: pořadí, mazání, přidání čisté stránky, nový dokument z textu.
- Uložení, sdílení a tisk výsledného PDF.

Stránky se při načtení rastrují do PNG (`PdfPageModel.imageBytes`) a při exportu se skládá **nové** PDF
(úpravy jsou vypálené do stránek, výsledné PDF nemá heslo ani textovou vrstvu).

## Architektura a klíčové soubory
- `settings.gradle.kts` — `rootProject.name = "PdfStudio"`, jediný modul `:composeApp`.
- `composeApp/build.gradle.kts` — KMP modul s `com.android.application` (AGP 8.2.2, Kotlin 2.0.20, Compose 1.6.11, compileSdk 36),
  při konfiguraci maže cizí balíčky mimo `cz/mares/pdfstudio` a staré soubory `PlatformPdfBridge*`, generuje iOS ikonu.
- `composeApp/src/commonMain/.../ui/App.kt` — celé UI (editor, dialogy včetně `PdfPasswordDialog`).
- `composeApp/src/commonMain/.../viewmodel/PdfStateHolder.kt` — stav aplikace (`PdfUiState`, `PdfPasswordRequest`).
- `composeApp/src/commonMain/.../platform/PdfPlatform.kt` — rozhraní `PdfPlatformBridge` a výsledek `PdfLoadResult`.
- `composeApp/src/androidMain/.../platform/PdfPlatform.android.kt` — `PdfRenderer` (heslo: API 35+ `LoadParams`, API 30–34 `PdfRendererPreV` při SDK Extension S ≥ 13), export přes `PdfDocument`.
- `composeApp/src/androidMain/.../MainActivity.kt` — výběr/uložení souboru, tisk, příjem intentů, spuštění skeneru ML Kit (`play-services-mlkit-document-scanner:16.0.0`, bez oprávnění CAMERA).
- `composeApp/src/iosMain/.../platform/PdfPlatform.ios.kt` — PDFKit (`isLocked` / `unlockWithPassword`), skener VisionKit, export přes UIKit PDF kontext.
- `iosApp/iosApp/Info.plist` — obsahuje `NSCameraUsageDescription` (nutné pro skener). `iosApp/iosApp/ContentView.swift` importuje `PDFKit` a `VisionKit`,
  aby se frameworky přilinkovaly (CI ze Stavitele přepisuje `project.yml` bez explicitních frameworků).
- `iosApp/` — Xcode projekt (XcodeGen `project.yml`), `.github/workflows/build.yml` — CI ze Stavitele Aplikací (neměnit svévolně).

## Poslední hotové změny
- 2026-12-21: Skenování dokumentů fotoaparátem (Android ML Kit + iOS VisionKit) — tlačítko v dialogu „Nové PDF“
  a „Naskenovat a připojit“ ve Správě stránek, skeny se ukládají jako JPEG stránky šířky 1240 px.
- 2026-12-20: Podpora PDF chráněných heslem (Android + iOS) — dialog s heslem, rozlišení chybějícího / špatného hesla,
  hláška pro starší Androidy bez podpory. Oprava úniků `PdfRenderer` / `ParcelFileDescriptor` a recyklace bitmap při načítání.

## Plán / TODO
- [ ] Volitelně „Uložit s heslem“ (iOS umí nativně, Android vyžaduje knihovnu).
- [ ] iOS: příjem PDF z „Otevřít v…“ (`IosBridgeHolder.externalPdfFlow` zatím nikdo neplní).
- [ ] Zvážit migraci na Variantu 2 Stavitele (`:composeApp` + `:androidApp`, AGP 9.5.3, Kotlin 2.5.0, Compose 1.13.0, bez `iosX64()`).
- [ ] Úklid: nepoužívaná složka `app/` a pozůstatky `cz/taximares/humorradio`.
