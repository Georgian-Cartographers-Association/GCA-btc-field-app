# ბტკ საველე აპლიკაცია · NTC Field App

[![Launch NTC Web](https://img.shields.io/badge/Launch-NTC%20Web-2D8653?logo=googlechrome&logoColor=white)](https://btc.qgis.ge)
[![Google Play](https://img.shields.io/badge/Google%20Play-ge.btc.field__app-414141?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=ge.btc.field_app)
[![GCA GitHub](https://img.shields.io/badge/Georgian%20Cartographers%20Association-GitHub-181717?logo=github&logoColor=white)](https://github.com/Georgian-Cartographers-Association)
[![Build & Release](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/actions/workflows/release.yml/badge.svg)](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/actions/workflows/release.yml)
[![Version](https://img.shields.io/github/v/release/Georgian-Cartographers-Association/GCA-btc-field-app?label=version&color=brightgreen)](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Georgian-Cartographers-Association/GCA-btc-field-app/total?label=downloads&color=blue)](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases)
[![Android](https://img.shields.io/badge/Android-APK%20%7C%20AAB-3DDC84?logo=android&logoColor=white)](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-Setup%20%7C%20Portable-0078D4?logo=windows&logoColor=white)](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases/latest)
[![Linux AppImage](https://img.shields.io/badge/Linux-AppImage-FCC624?logo=linux&logoColor=black)](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases/latest)
[![Debian/Ubuntu](https://img.shields.io/badge/.deb-Debian%20%7C%20Ubuntu-A81D33?logo=debian&logoColor=white)](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases/latest)
[![Fedora/RHEL](https://img.shields.io/badge/.rpm-Fedora%20%7C%20RHEL-EE0000?logo=redhat&logoColor=white)](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases/latest)
[![Flutter](https://img.shields.io/badge/Flutter-3.41.7-027DFD?logo=flutter&logoColor=white)](https://flutter.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-22863A)](LICENSE)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22171694.svg)](https://doi.org/10.5281/zenodo.22171694)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/Georgian-Cartographers-Association/GCA-btc-field-app)

თბილისის სახელმწიფო უნივერსიტეტისა და **[საქართველოს კარტოგრაფთა ასოციაციის](https://github.com/Georgian-Cartographers-Association)** ერთობლივი პროექტი — **ბუნებრივ-ტერიტორიული კომპლექსების (ბტკ) საველე კვლევის ღია კოდის პლატფორმა.** მუშაობს ვებ-ბრაუზერში, Android ტელეფონზე, Windows-სა და Linux-ზე — მონაცემები ნაგულისხმევად მოწყობილობაზე რჩება, ღრუბლოვანი სინქრონიზაცია არასავალდებულოა.

A joint project of Tbilisi State University and the **Georgian Cartographers Association** — a free, open-source field survey platform for **landscape natural-territorial complexes (NTC)**. Runs on the web, Android, Windows, and Linux, with your data stored locally by default and optional cloud sync.

- **[Launch NTC Web](https://btc.qgis.ge)** — სრული აპლიკაცია ბრაუზერში, ინსტალაცია არ სჭირდება
- **[Google Play](https://play.google.com/store/apps/details?id=ge.btc.field_app)** — Android-ის ვერსია, ავტომატური განახლებებით
- **[Download the app](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases/latest)** — Android APK, Windows Setup/Portable, Linux AppImage/.deb/.rpm
- **[ბტკ ბლანკი](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases/latest)** — 6-სექციანი ფიზიკურ-გეოგრაფიული ბლანკი GPS-ით, კოორდინატების კონვერტერით, ფოტოებით
- **[Import / Export](https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app/releases/latest)** — .ntc, .ntcz (ფოტო+GPS; ძველი .btk, .btkz-იც), PDF, Excel, KML, GeoJSON, CSV, GPX
- **[სტატისტიკა და ანალიზი](https://btc.qgis.ge)** — ბტკ-ების შედარება, მცენარეულობა, ნიადაგი, გეომასები, სიმაღლის ზოლები, შედეგების PDF
- **ორენოვანი ჩანაწერი** — ბლანკის შევსება ქართულად, ინგლისურად ან ორივე ენაზე
- **[GPS ტრეკი](https://btc.qgis.ge)** — ჩაწერა → GPX ექსპორტი → .ntcz-ში ავტოჩართვა
- **[რუქის ინსტრუმენტები](https://btc.qgis.ge)** — მანძილისა და ფართობის გაზომვა, ძიება, ამინდი, საკუთარი WMS/XYZ სერვისები

## Screenshots

<table>
  <tr>
    <td width="33%"><a href="docs/screenshots/play/1_map_layers.png"><img src="docs/screenshots/play/1_map_layers.png" alt="რუქის ფენები"></a></td>
    <td width="33%"><a href="docs/screenshots/play/2_record_form.png"><img src="docs/screenshots/play/2_record_form.png" alt="ბტკ ბლანკი"></a></td>
    <td width="33%"><a href="docs/screenshots/play/3_records_list.png"><img src="docs/screenshots/play/3_records_list.png" alt="ჩანაწერების სია"></a></td>
  </tr>
  <tr>
    <td align="center"><b>რუქის ფენები</b></td>
    <td align="center"><b>ბტკ ბლანკი</b></td>
    <td align="center"><b>ჩანაწერები</b></td>
  </tr>
  <tr>
    <td width="33%"><a href="docs/screenshots/play/4_settings.png"><img src="docs/screenshots/play/4_settings.png" alt="პარამეტრები"></a></td>
    <td width="33%"><a href="docs/screenshots/desktop_map_measure.png"><img src="docs/screenshots/desktop_map_measure.png" alt="ფართობის გაზომვა, Linux"></a></td>
    <td width="33%"><a href="docs/screenshots/desktop_coord_converter.png"><img src="docs/screenshots/desktop_coord_converter.png" alt="კოორდინატების კონვერტერი, Linux"></a></td>
  </tr>
  <tr>
    <td align="center"><b>პარამეტრები</b></td>
    <td align="center"><b>გაზომვა (Linux)</b></td>
    <td align="center"><b>კონვერტერი (Linux)</b></td>
  </tr>
</table>

## რა არის ბტკ?

> **ბტკ = ბუნებრივ-ტერიტორიული კომპლექსი** · English: **NTC = natural-territorial complex**
> ლანდშაფტური გეოგრაფიის ფუნდამენტური სტრუქტურული ერთეული — ტერიტორიის ის ნაწილი, სადაც **რელიეფი, ნიადაგი, მცენარეულობა, ჰიდროლოგია და მიკროკლიმატი** ერთიან, ურთიერთდაკავშირებულ სისტემას ქმნიან.

**სახელი:** ქართულად — *ბუნებრივ-ტერიტორიული კომპლექსების საველე აპლიკაცია*, ინგლისურად — *natural-territorial complex field app*, მოკლედ **NTC Field App**. 1.22-მდე აპს ინგლისურად BTC Field App ერქვა (ბტკ-ს ლათინური ჩანაწერი); პაკეტის სახელი `ge.btc.field_app` და ვებ-მისამართი btc.qgis.ge უცვლელია.

ეს აპლიკაცია გამიზნულია **პირდაპირ ველში** ბტკ-ების კომპონენტების აღწერისა და გაზომვებისთვის, ნ. ბერუჩაშვილის **ლანდშაფტურ-გეოფიზიკური კვლევის** მეთოდიკის მიხედვით.

## ჩამოტვირთვა

| პლატფორმა | ფაილი | შენიშვნა |
|---|---|---|
| **Android** | **[Google Play](https://play.google.com/store/apps/details?id=ge.btc.field_app)** | რეკომენდებული, ავტომატური განახლებით |
| **Android** | `btk-android-arm64.apk` | თანამედროვე ტელეფონები |
| **Android** | `btk-android-arm32.apk` | ძველი ტელეფონები |
| **Android** | `btk-android-x86_64.apk` | ემულატორები |
| **Android** | `app-release.aab` | CI-ის არტეფაქტი; Google Play-ზე იტვირთება ლოკალურად აწყობილი AAB ([docs/release](docs/release/ANDROID_RELEASE_BUILD.md)) |
| **Windows** | `btk-windows-setup-X.Y.Z.exe` | ინსტალერი (Start Menu) |
| **Windows** | `btk-windows.zip` | Portable — unzip და გაუშვი |
| **Linux** | `btk-linux-X.Y.Z.AppImage` | ნებისმიერი distro — `chmod +x` |
| **Linux** | `btk-linux-X.Y.Z.deb` | Debian / Ubuntu / Mint |
| **Linux** | `btk-linux-X.Y.Z.rpm` | Fedora / RHEL / openSUSE |
| **iOS** | `btk-ios-unsigned.ipa` | ტესტირებისთვის, sideload-ით, ანგარიშისა და სინქრონიზაციის გარეშე — [ინსტრუქცია](docs/release/IOS_SIDELOAD.md) |
| **Web** | — | **[btc.qgis.ge](https://btc.qgis.ge)** |

SHA256 checksums: `checksums-android.txt` · `checksums-windows.txt` · `checksums-linux.txt`

**Google Play:** [NTC Field App](https://play.google.com/store/apps/details?id=ge.btc.field_app) (`ge.btc.field_app`) საჯაროდ ხელმისაწვდომია. Android-ზე რეკომენდებულია Play-დან დაყენება: განახლებები ავტომატურად მოდის.

> [!NOTE]
> ახალი ფუნქციები (სტატისტიკა და ანალიზი, Excel, რუკა PDF-ში, სინქრონიზაციის სტატუსი, ორენოვანი ჩანაწერი, ინგლისური გზამკვლევი) ჯერ ვებ-ვერსიაშია ([btc.qgis.ge](https://btc.qgis.ge)). Google Play-ზე და GitHub Releases-ზე ისინი 1.22 ვერსიით გამოჩნდება.

> [!IMPORTANT]
> Android-ის პაკეტის სახელი შეიცვალა: `ge.cartographers.btk_field_app` → `ge.btc.field_app`. ახალი ვერსია ძველ APK-ს (v1.20.2 და უფრო ძველი) ვერ განაახლებს და ცალკე აპლიკაციად დაყენდება. ადგილობრივი ჩანაწერების გადასატანად ძველ აპლიკაციაში გააკეთეთ `.btkz` ექსპორტი, ახალში კი იმპორტი.

<details>
<summary>ინსტალაციის ინსტრუქციები</summary>

**Android** — `Settings → Install unknown apps → ჩართეთ → APK გაუშვეთ`

**Linux (AppImage)**
```bash
chmod +x btk-linux-*.AppImage && ./btk-linux-*.AppImage
```

**Linux (Debian/Ubuntu)**
```bash
sudo dpkg -i btk-linux-*.deb && sudo apt-get install -f
```

</details>

## ფუნქციები

### ბტკ ბლანკი — 6 სექცია + ფოტოები

| # | სექცია | ველები |
|---|---|---|
| 1 | **ძირითადი** | ID, სახელი, ჯგუფი, თარიღი, შევსების ენა (ქართ. / ინგლ. / ორივე), GPS კოორდინატები, სიმაღლე, ექსპოზიცია, ლოკაცია, კოორდინატების კონვერტერი |
| 2 | **ფიზ.-გეოგ.** | გეოლ. ფორმაცია, რელიეფი, მორფ. დახასიათება, მიგრ. რეჟიმი, ტენიანობა |
| 3 | **მცენარეულობა** | ვ.სტრუქტ. ტიპი/ინდ., იარუსები, სახეობები, სიმ./სიმძლ./ფენოფაზა |
| 4 | **ნიადაგი** | ტიპი, ჰორიზონტები, გეოჰ. ინდ., ზ.ფენ. ფორმ. + ფოტოები |
| 5 | **გეომასა** | სექციები — პედო / ლითო / ჰიდრო / ფიტომასა |
| 6 | **ვ.სტრუქტურა** | ტიპი, ინდ., სიმ., აღწ. + ფოტოები |
| + | **ფოტოები** | ჩანაწერის ყველა ფოტო, კამერიდან ან გალერეიდან (ვებ-ვერსიაში არ არის) |

### ექსპორტი და იმპორტი

| ფორმატი | შიგთავსი | |
|---|---|---|
| **.ntc** | JSON — ჩანაწერების სრული მონაცემები (ძველი **.btk** ფაილებიც იხსნება) | import ✓ · export ✓ |
| **.ntcz** | ZIP — ჩანაწერები + ფოტოები + GPS ტრეკები (ძველი **.btkz** ფაილებიც იხსნება) | import ✓ · export ✓ |
| **PDF** | A4, ქართული ფონტი (Noto Sans Georgian), ფოტოები, ყველა ცხრილი, ადგილმდებარეობის რუკა (ინტერნეტით); ქართულად, ინგლისურად ან ორივეზე | export · share |
| **Excel** | .xlsx — ჩანაწერები და ყველა ცხრილი ცალკე ფურცლებზე | export · share |
| **KML** | Google Earth / QGIS / ArcGIS | export · share |
| **GeoJSON** | QGIS / Mapbox / Leaflet | export · share |
| **CSV** | Excel / Sheets — 5 კოორდინატთა ფორმატი | export · share |
| **GPX** | GPS ტრეკი — Garmin / OsmAnd / Strava | export · share |

ყველა ფორმატი **Android, Windows და Linux**-ზე სრულად მუშაობს.

### სტატისტიკა და ანალიზი

- **ბტკ-ების შედარება** გვერდიგვერდ
- **მცენარეულობის სტრუქტურა**, **ნიადაგის ჰორიზონტები** და **გეომასები** ყველა ჩანაწერში
- დაჯგუფება **სიმაღლის ზოლებით** (100 / 250 / 500 მ) და **წლებით**, განმეორებით აღწერილი ადგილები
- მასის გრაფიკი სიმაღლის ან დროის მიხედვით
- **ფილტრები** და შედეგების ექსპორტი **PDF**-ად (გრაფიკებით) და **CSV**-ად
- მხოლოდ რაოდენობები ჩანაწერების რიცხვით: საშუალოები და დასკვნები არასაკმარისი მონაცემებიდან არ კეთდება

### რუქა და GPS

- **OpenStreetMap** + **OpenTopoMap** tile overlay-ები
- მზა სერვისები: **Esri** (Satellite, World Topo, World Street, NatGeo) და **CARTO** (Voyager, Light, Dark)
- საკუთარი **WMS / XYZ** სერვისების დამატება
- **გაზომვა რუქაზე** — კოორდინატი, მანძილი, ფართობი და პერიმეტრი
- **ადგილების ძიება** (Nominatim / OpenStreetMap)
- **ამინდის პროგნოზი** (api.met.no) და **კომპასი**
- ლოკალური **რასტრული რუქები** — Bounding Box + გამჭვირვალობა (ნიადაგი, ლანდშაფტი, რელიეფი)
- საქართველოს ადმინ. საზღვრები (GeoJSON) — რეგიონები, მუნიციპალიტეტები
- **GPS ტრეკის ჩაწერა** — ტრეკის ისტორია, GPX ექსპორტი, სიზუსტის მაჩვენებელი, ჩანაწერის ტრეკთან დაკავშირება. 1.22-დან Android-ზე ჩაწერა ეკრანის ჩაქრობისასაც გრძელდება (შეტყობინებით)
- **ჩანაწერები რუქაზე** — ჯგუფების ფერებით, ფილტრით, ხილულ არეში მყოფი ჩანაწერებით
- ტრეკი **ავტომატურად .ntcz-ში** — ჩანაწერების მიმდებარე დღის ტრეკები

### UX

| ფუნქცია | |
|---|---|
| Long-press → multi-select | batch export / batch PDF / batch წაშლა |
| Record duplication | "(ასლი)" სუფიქსით |
| Discard dialog | unsaved changes გაფრთხილება |
| Auto-update banner | GitHub Releases-ს ამოწმებს, ახალი ვერსია → banner (Android-ზე არა: განახლება Play-დან ხდება) |
| სტატისტიკა / Dashboard | bar chart, სიხშირე, mini-map |
| ღია / მუქი ფონი | Material 3 theming |
| ქართული / English | ენის გადართვა პარამეტრებიდან |
| კოორდინატთა ფორმატები | DD, DM, DMS, UTM 37N, UTM 38N |
| ეკრანი ნუ ჩაქრება | რუქაზე მუშაობისას |
| ჩანაწერის გაგზავნა | ელფოსტით, ბლანკიდან |
| მეთოდიკა | ქართული მეთოდიკა (PDF) აპლიკაციის შიგნით; ინგლისურ ენაზე — მოკლე საველე გზამკვლევი |
| შაბლონები და დაუსრულებელი ჩანაწერები | წინა ჩანაწერის მონაცემების გამოყენება, სავალდებულო ველების შემოწმება |
| რჩევები | პარამეტრებში: მაგ., ხმოვანი აკრეფა კლავიატურის მიკროფონით (Gboard) |

### შენახვის რეჟიმები

| რეჟიმი | |
|---|---|
| **Local** | SQLite — მოწყობილობაზე, ინტერნეტი არ სჭირდება |
| **Cloud** | Firebase Firestore — real-time sync; საჭიროა ანგარიში |
| **Expedition** | გუნდური — ექსპედიციის კოდით; საჭიროა ანგარიში |

Cloud და Expedition რეჟიმები **offline-first**-ია: ჩანაწერი ჯერ მოწყობილობაზე ინახება და ინტერნეტის დაბრუნებისას იგზავნება. ჩანაწერების ეკრანზე **სინქრონიზაციის სტატუსი** ჩანს (შემოწმება / სინქრონიზებულია / იგზავნება / offline). თუ ერთი და იგივე ჩანაწერი ორ მოწყობილობაზე შეიცვალა, არცერთი ვერსია არ იკარგება: შეცვლილი ვერსია მოწყობილობაზე ინახება და მომხმარებელი თავად ირჩევს, რომელი დატოვოს.

რეგისტრაცია შეზღუდულია: ელფოსტა ადმინისტრატორმა უნდა დაამატოს ნებადართულთა სიაში (`allowed_users`).

### ანგარიში და კონფიდენციალურობა

- **ანგარიშის წაშლა აპლიკაციიდან:** პარამეტრები → მონაცემების შენახვა → ანგარიშის წაშლა. იშლება ანგარიში და ღრუბელში შენახული ჩანაწერები. მოწყობილობაზე შენახული და ექსპედიციაში გაზიარებული ჩანაწერები რჩება.
- **[Privacy Policy](https://btc.qgis.ge/privacy.html)** — რა მონაცემებს ამუშავებს აპლიკაცია და რატომ.

## Development

```bash
git clone https://github.com/Georgian-Cartographers-Association/GCA-btc-field-app.git
cd GCA-btc-field-app
flutter pub get
flutter gen-l10n
flutter run                                        # OS auto-detect
flutter run -d windows                             # Windows desktop
flutter build apk --split-per-abi --release        # Android APKs (arm64, arm32, x86_64)
flutter build appbundle --release                  # AAB (Google Play)
flutter build windows --release                    # Windows
flutter build linux --release                      # Linux
flutter build web --release                        # Web
```

Linux-ზე აწყობისთვის (Ubuntu/Debian, clang 18):

```bash
sudo apt-get install -y clang ninja-build lld-18 libgtk-3-dev libblkid-dev liblzma-dev libsecret-1-dev libjsoncpp-dev
flutter run -d linux
```

### Google Play გამოშვება

აპლიკაცია იყენებს Play App Signing-ს ცალკე upload key-ით. გასაღები რეპოში არ ინახება, ხოლო release build გასაღების გარეშე შეცდომით ჩერდება.

- [Upload key setup](docs/release/UPLOAD_KEY_SETUP.md)
- [Android release build](docs/release/ANDROID_RELEASE_BUILD.md)
- [Key backup and recovery](docs/release/KEY_BACKUP_AND_RECOVERY.md)
- [iOS sideload build](docs/release/IOS_SIDELOAD.md)
- Store-ის გრაფიკა: [`docs/store/`](docs/store) (`generate_art.py` ხელახლა ქმნის ხატულებს), სურათები: [`docs/screenshots/play/`](docs/screenshots/play)

## CI/CD

| Job | Trigger | Artifacts |
|---|---|---|
| `ci.yml` | ყოველი pull request | analyze, ტესტები (ძველი `.btk` ფაილების ჩატვირთვის ჩათვლით), Android release AAB build, Web build — არტეფაქტები არ ინახება |
| `ios.yml` | pull request (iOS ფაილები) | Unsigned iOS build |
| `build-apk` | `git tag v*` | arm64 / arm32 / x86_64 APK + AAB + SHA256 |
| `build-windows` | `git tag v*` | Setup .exe + Portable .zip + SHA256 |
| `build-linux` | `git tag v*` | AppImage + .deb + .rpm + SHA256 |
| `build-ios` | `git tag v*` | Unsigned IPA for sideloading, [not yet run](docs/release/IOS_SIDELOAD.md) |
| `pages.yml` | push to `main` | Web build → [btc.qgis.ge](https://btc.qgis.ge), მათ შორის `privacy.html` |

```bash
git tag v1.20.0 && git push origin v1.20.0
```

## არქიტექტურა

```
lib/
├── main.dart · router.dart          # Entry point, GoRouter
├── models/                          # BtkRecord, GpsTrack, Photo, …
├── database/btk_database.dart       # SQLite (sqflite_common_ffi)
├── data/
│   ├── repositories/                # Local / Cloud / Expedition / User
│   ├── sync/                        # Version vectors, conflict guard, kept versions, sync status
│   └── services/
│       ├── export_service.dart      # .ntc .ntcz (.btk .btkz) PDF KML GeoJSON CSV GPX
│       ├── records_workbook.dart    # Excel (.xlsx) export
│       ├── statistics_pdf.dart      # Statistics results PDF with charts
│       ├── pdf_map.dart             # Location map image for the PDF
│       ├── template_service.dart    # Record templates
│       ├── account_service.dart     # In-app account deletion
│       ├── sync_service.dart        # Cloud ⇄ local sync
│       ├── weather_service.dart     # api.met.no forecast
│       ├── analytics_service.dart   # Firebase Analytics events
│       └── update_service.dart      # GitHub Releases auto-update check
├── utils/                           # Coordinate conversion, UTM, measurement
└── features/
    ├── map/                         # FlutterMap, tile layers, measurement, search, weather
    ├── form/                        # 6-section NTC form + photo panels
    ├── records/                     # List, search, batch ops, import/export
    ├── stats/                       # Statistics, comparison, analysis, results export
    ├── sync/                        # Sync status, kept versions review
    ├── gps/                         # Track recording + history
    ├── auth/                        # Firebase Auth
    ├── expedition/                  # Expedition mode
    ├── settings/                    # Storage mode, theme, locale, coord fmt
    ├── layers/                      # Raster and WMS/XYZ layer manager
    ├── raster/                      # Raster layer state
    └── pdf/                         # Methodology viewer: Georgian PDF (164 გვ.), English field guide
```

## Tech Stack

| Package | |
|---|---|
| `flutter_map` + `flutter_map_cache` + `dio` | Tile layers with caching + raster overlay |
| `flutter_riverpod` | State management |
| `sqflite` + `sqflite_common_ffi` | SQLite (Android + Desktop) |
| `firebase_core` + `firebase_auth` + `cloud_firestore` | Accounts + cloud sync |
| `firebase_analytics` | Usage analytics |
| `geolocator` + `flutter_compass` | GPS, track recording, compass |
| `image_picker` | Photos from camera or gallery |
| `wakelock_plus` | Keep screen on |
| `file_picker` | File import / Save As dialog |
| `pdf` + `printing` | PDF export (Noto Sans Georgian) |
| `archive` | .ntcz ZIP encoding/decoding |
| `share_plus` | Share files (mobile, desktop, web) |
| `http` | GitHub Releases API + weather |
| `package_info_plus` | Version for update check |
| `url_launcher` | Open release page |
| `go_router` | Navigation |
| `flex_color_scheme` | Material 3 theming |

## ციტირება · Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22171694.svg)](https://doi.org/10.5281/zenodo.22171694)

**ავტორი · Author:** გიორგი კაპანაძე / Giorgi Kapanadze  
**აფილიაცია · Affiliation:** ასოცირებული პროფესორი, Business and Technology University (BTU)  
**ორგანიზაცია · Organization:** [საქართველოს კარტოგრაფთა ასოციაცია / Georgian Cartographers Association](https://github.com/Georgian-Cartographers-Association)

პროგრამა შექმნილია სტუდენტებისთვის — ლანდშაფტური გეოგრაფიის საველე კვლევების სასწავლო და სამეცნიერო პრაქტიკისათვის.

თუ ამ პროგრამას კვლევაში იყენებთ, გთხოვთ, მიუთითოთ. GitHub-ის **"Cite this repository"** ღილაკი ([`CITATION.cff`](CITATION.cff)) APA და BibTeX ფორმატებს ავტომატურად გასცემს.

If you use this software, please cite it. Use GitHub's **"Cite this repository"** button ([`CITATION.cff`](CITATION.cff)) for a ready-made APA or BibTeX entry.

```bibtex
@software{kapanadze_btk_2026,
  author       = {Kapanadze, Giorgi},
  title        = {{BTK Field App} -- ბტკ საველე აპლიკაცია},
  year         = {2026},
  publisher    = {Zenodo},
  institution  = {{Business and Technology University (BTU)}},
  note         = {Member, Georgian Cartographers Association},
  doi          = {10.5281/zenodo.22171694},
  url          = {https://doi.org/10.5281/zenodo.22171694}
}
```

> Kapanadze, G. (2026). *BTK Field App — ბტკ საველე აპლიკაცია* [Computer software]. Business and Technology University (BTU); Georgian Cartographers Association. https://doi.org/10.5281/zenodo.22171694

## მადლობა · Acknowledgements

ეს პროგრამა აგებულია ღია კოდის გეოსივრცული და Flutter-ის საზოგადოებებზე, მათ შორის: flutter_map, OpenStreetMap, OpenTopoMap, Firebase, sqflite, Riverpod, GoRouter, Noto Sans Georgian, და სხვა. სრული სია `pubspec.yaml`-ში.

## ლიტერატურა

- ბერუჩაშვილი ნ. *საველე ლანდშაფტურ-გეოფიზიკური კვლევა და ლანდშაფტური კარტოგრაფირება.* თბ., 2024
- ბერუჩაშვილი ნ. *ბუნებრივ-ტერიტორიული კომპლექსების ლანდშაფტურ-გეოფიზიკური კვლევისა და მდგომარეობათა კარტოგრაფირების მეთოდიკა.* თბ., 1983
- გორდეზიანი თ. *ლანდშაფტური კარტოგრაფიის თეორიული საფუძვლები.* თბ., 2014

## License

[MIT](LICENSE)

---

<div align="center">

[Georgian Cartographers Association](https://github.com/Georgian-Cartographers-Association) · [Tbilisi State University](https://tsu.ge/) · [Business and Technology University](https://btu.edu.ge/) · 2024–2026

</div>
