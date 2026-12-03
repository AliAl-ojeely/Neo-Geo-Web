<div align="center">

<img src="assets/Neo%20Geo%20Logo.png" alt="Neo Geo Web Port logo" width="110">

# Neo-Geo Web Port

### Your Neo Geo library, redesigned for the browser.

[![Version](https://img.shields.io/badge/Version-0.1.5.1-e55353?style=for-the-badge)](https://github.com/AliAl-ojeely/Neo-Geo-Web)
[![EmulatorJS](https://img.shields.io/badge/EmulatorJS-4.2.3-725ac1?style=for-the-badge)](https://github.com/EmulatorJS/EmulatorJS)
[![FBNeo](https://img.shields.io/badge/Core-FBNeo%20WebAssembly-008f9b?style=for-the-badge)](https://github.com/finalburnneo/FBNeo)
[![Boot-tested](https://img.shields.io/badge/Boot%20tested-160%20games-239e70?style=for-the-badge)](#game-compatibility)
[![Localization](https://img.shields.io/badge/Languages-English%20%7C%20Arabic-efbb33?style=for-the-badge)](#english--arabic)
[![License](https://img.shields.io/badge/Frontend-GPL--3.0--or--later-467a36?style=for-the-badge)](LICENSE)

<br>

**Neo-Geo Web Port** is an independent, bilingual, dark-themed frontend for browsing and launching a private Neo Geo game library using **EmulatorJS + FBNeo/WebAssembly**. Its public website is a static frontend; users choose their own legally obtained game and BIOS files.

**Status: Active development · Partial validation · Noncommercial core restrictions apply**

[**Source code**](https://github.com/AliAl-ojeely/Neo-Geo-Web) · [**Fully Offline / دون إنترنت**](#fully-offline-emulator) · [**Setup guide**](#installation--local-development) · [**Browser help**](#browser-compatibility--saved-library-access) · [**Game catalog**](#160-boot-verified-catalog-titles) · [**Report an issue**](https://github.com/AliAl-ojeely/Neo-Geo-Web/issues)

</div>

---

## Game Preview Gallery

Four featured games from the project's local Neo Geo catalog. The images are included in the README **only after** the corresponding local previews have been imported into `assets/readme/` and permission to publish them has been confirmed.

<div align="center">

<table>
  <tr>
    <td align="center" width="50%"><img src="assets/readme/kof98.png" alt="The King of Fighters '98 gameplay preview" width="400"><br><strong>The King of Fighters ’98</strong></td>
    <td align="center" width="50%"><img src="assets/readme/metal-slug.png" alt="Metal Slug gameplay preview" width="400"><br><strong>Metal Slug</strong></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="assets/readme/samurai-shodown-ii.png" alt="Samurai Shodown II gameplay preview" width="400"><br><strong>Samurai Shodown II</strong></td>
    <td align="center" width="50%"><img src="assets/readme/baseball-stars-2.png" alt="Baseball Stars 2 gameplay preview" width="400"><br><strong>Baseball Stars 2</strong></td>
  </tr>
</table>

<sub>Game names, characters, and artwork belong to their respective rightsholders. Preview imagery is not bundled with the application source by default.</sub>

</div>

---

## What's Inside v0.1.5.1

The official project version is **0.1.5.1**. **Arcade Renaissance v2.5** identifies the current interface design milestone.

| Area | Capabilities |
| :--- | :--- |
| **The library** | Search, categories, favorites, previews, catalog-driven game launch, and a rescan/reconnect workflow |
| **The player** | EmulatorJS 4.2.3, pinned FBNeo WebAssembly, BIOS selection policy, runtime diagnostics, and `Tab` pause/resume |
| **Local sources** | Browser file pickers plus an optional loopback-only Python companion for persistent directory references |
| **Controls** | Two-player keyboard layout, customizable bindings, and simultaneous multi-button macro shortcuts |
| **Languages** | English by default, Arabic as an option, RTL/LTR layouts, and saved display-language preferences |
| **Fully Offline Emulator** | Consent-based offline website + FBNeo runtime, SHA-256 verified install/update, selective removal, and bilingual guidance |
| **UI design** | Arcade Renaissance v2.5 homepage, cinematic featured-game transitions, responsive cards, and mobile touch controls |
| **Quality checks** | Node.js/Python regression tests, static build verification, and a GitHub Pages asset audit |

### Current progress

| Metric | Evidence-based status |
| :--- | :--- |
| **127 historical boot-tested games** | Verified during the original assessment of 191 candidates |
| **33 recovered games** | Subsequent additions with boot evidence |
| **160 current catalog games** | 127 historical boot passes plus 33 verified recoveries |
| **31 deferred candidates** | Outside the active catalog pending further compatibility, archive, or driver investigation |
| **22/22 priority series entries** | Browser boot coverage for KOF (10/10), Metal Slug (6/6), and Samurai Shodown (6/6) |
| **Complete gameplay** | **Not verified across all 160 games**; boot success is not a guarantee of playable sessions |
| **Public hosting** | GitHub Pages preparation is available; the published deployment requires its own acceptance checks |
| **Offline browser testing** | 160/160 previews in each tested desktop browser with the local server stopped. Gameplay evidence covers specific samples. |

---

## Key Features

### Premium Arcade Homepage

Arcade Renaissance v2.5 adapts the library to desktop, tablet, and mobile layouts. The featured-game carousel uses cinematic transitions and respects reduced-motion preferences. [**Download Assets (PREVIEWS)**](https://drive.google.com/uc?export=download&id=1avaXJEF1TbgGBvr1Gu9GDiJJ4AbOeROo) in the navigation requests the game preview archive from Google Drive directly (internet required). Extract the archive and select the PREVIEWS folder in Local Library Manager. The archive contains preview images only, not ROMs or BIOS files. Google Drive may require additional download confirmation.

### Mobile Landscape Gaming

The player supports landscape and portrait layouts with a customizable virtual gamepad. Adjust joystick, action and auxiliary button sizes, spacing, opacity, and position. **Insert Coin** sends the arcade credit input, and the **Player 1 / Player 2** selector routes touch controls to the selected local player.

### Improved Preview Rendering

The library validates image decoding, shares concurrent requests for the same preview, and releases object URLs after use. The featured carousel keeps the previous image visible while the next one loads.

### Play offline with local files

Install the website and pinned FBNeo runtime once, then use your own local ROM, BIOS, and preview files. See [Fully Offline Emulator](#fully-offline-emulator) for setup and scope.

### 🎮 Local library and discovery

Browse titles by genre, search by game name or ROM filename, inspect image previews, and keep favorites. The catalog maps a game to a selected ROM identity and known metadata. Selecting a game does not require uploading ROM data to a remote application server.

### 🗂️ ROM, PREVIEWS, and BIOS linking

The **Local Library Manager** can link three separate source types: local ROM ZIP files, preview images, and a valid inner `neogeo.zip`. Source availability and hash/size checks are part of the launch path where applicable. The **Rescan** action can request fresh listings from the local companion instead of merely reusing an in-memory inventory.

### ⌨️ Custom two-player controls

Keyboard assignments can be changed and persisted locally. The default profile includes fighting-game-friendly combined-button macros with safeguards for overlapping key presses and releases. It does **not** modify ROM files or the underlying third-party core.

### English & Arabic

The first-party interface uses `web/languages.js` for translations. A new user sees **English** by default; selecting **Arabic** switches the interface to RTL. The chosen language is restored on later visits to the same browser origin. The website language and EmulatorJS's own internal menu language are **separate settings**.

### 🔒 Privacy-conscious design

ROMs and BIOS files are provided by the user. The generated static site includes app code and public metadata, not the user's commercial game library. Optional localhost integration is not a remote cloud service. Browser storage is specific to the origin, browser, and profile used.

---


## Fully Offline Emulator

Use **Offline Manager** under **Settings → More options** to prepare the public website and its pinned EmulatorJS/FBNeo runtime **once while connected**. You can then reopen the same site and run supported games using **your own local ROM and BIOS files**. The manager shows the installed and published builds, package size and file count, verification status, and download progress. The package is stored in this browser's Cache Storage.

**العربية:** يتيح **مدير التشغيل دون إنترنت** تجهيز ملفات الموقع والمحاكي أثناء الاتصال، ثم فتح الموقع نفسه وتشغيل الألعاب المدعومة باستخدام ملفات ROM وBIOS المحلية. ستجده في **الإعدادات ← خيارات إضافية**. تُحفظ حزمة الموقع والمحاكي في ذاكرة المتصفح المحلية.

### English — user guide

**What is saved:** The static website (pages, styles, JavaScript, both UI languages, catalog and bundled public assets) plus the emulator loader and pinned FBNeo/WebAssembly runtime required by the published build. The exact list and size come from `offline-manifest.json`. A tested build contained **67 offline files totaling about 10.23 MiB**; these figures can change whenever the website is rebuilt. **ROM ZIPs, `neogeo.zip` BIOS, local save files and private libraries are never copied into the offline package.**

**Install, update, remove:**

1. Open the [hosted website](https://alial-ojeely.github.io/Neo-Geo-Web/) while online and choose **Settings → More options → Offline Manager**.
2. Select **Install** (Arabic: **تثبيت**). The confirmation shows what the package contains, its size, and the number of files. The download starts after approval.
3. Approve the download. Wait for the verified completion message; interrupting the installation does **not** certify a partially downloaded pack as ready.
4. Use **Check for Updates** while connected. If a different published build is available, **Install Update** appears. Approve the download to replace the current package after verification. Reload the page after the update.
5. Choose **Remove** to delete only the caches owned by this feature (including incomplete package remnants), after confirmation. It **does not** clear other browser caches, IndexedDB, local library references, site preferences, save data, or your ROM/BIOS files. The Service Worker may remain registered, but no offline app files remain available from this package; reconnect to reinstall.

**Where are the files?** Expand **Storage, Privacy & Troubleshooting** in Offline Manager. The downloaded assets reside in the current browser profile's **Cache Storage**, associated with this website's origin and Service Worker scope. They are **not** stored in your Downloads folder and no portable ZIP is created. Inspect them using browser developer tools: **F12 → Application → Cache Storage** (the exact tab label depends on the browser). The browser chooses its own on-disk directory; there is no universal Windows folder path. **Chrome, Brave, Edge, different browser profiles, `localhost`, and GitHub Pages do not automatically share offline packages.** Even changing the local test port changes the origin.

**Playing completely offline:** First install the package online and connect your legally obtained ROMs and BIOS using the Local Library Manager. Verify a game starts, then disconnect the network, reload the **same site URL** and launch it again. Browser File System Access permissions may need renewal after restart, including while offline, and the browser may not provide permanent file access. Keep your game files on your own device. The feature is designed to serve verified app/runtime files locally and avoid unexpected app network requests once enabled; **it does not control the browser's own update checks or guarantee permanent storage**, nor does one successful game certify the entire catalog.

**Integrity and privacy:** Each package entry is checked against its manifest **size and SHA-256 digest**. Incomplete or incorrect files cannot activate a supposedly complete install. Updates stage a new verified cache before replacing the active package; bounded retries can recover from temporary download failures. The **Remove** action targets only caches bearing the feature's dedicated namespace. Initial download and updates require an internet connection and user consent. Site data clearing, private browsing, browser storage eviction or profile deletion may remove the offline installation.

**Troubleshooting:** If installation reports `OFFLINE_ASSET_CHECKSUM_MISMATCH`, a browser download interception may be involved. Temporarily disable **Internet Download Manager (IDM)** browser integration or other download-manager extensions, retry **Install/Update**, and re-enable them afterward. Do **not** disable checksum verification. If the website opens offline but a game does not start, check the local ROM/BIOS permissions and player diagnostics and ensure you have updated to a build containing the offline `GET`-based FBNeo preflight fix. An online page working by itself does not prove offline gameplay.

### العربية — دليل المستخدم

**ما الذي يُحفظ؟** تُخزَّن صفحات الموقع وملفات التنسيق وJavaScript والترجمتان العربية والإنجليزية وفهرس الألعاب والموارد العامة، إضافةً إلى ملفات تحميل المحاكي ومحرك FBNeo/WebAssembly اللازمة للبناء المنشور. تُستمد القائمة والحجم من `offline-manifest.json`. احتوت إحدى النسخ المختبرة على **67 ملفًا بحجم يقارب 10.23 ميبيبايت**، وقد يتغير العدد والحجم في الإصدارات التالية. **لا تُنسخ ملفات ROM أو BIOS (`neogeo.zip`) أو ملفات الحفظ أو مكتبتك الشخصية ضمن الحزمة.**

**التثبيت والتحديث والإزالة:**

1. افتح [الموقع الفعلي](https://alial-ojeely.github.io/Neo-Geo-Web/) أثناء الاتصال بالإنترنت، ثم انتقل إلى **الإعدادات ← خيارات إضافية ← مدير التشغيل دون إنترنت**. يعرض المدير الإصدار المثبّت والمنشور، وحجم الحزمة وعدد الملفات، وحالة التحقق.
2. اضغط **تثبيت (Install)** وراجع محتوى الحزمة وحجمها وعدد ملفاتها في نافذة الموافقة. يبدأ التنزيل بعد موافقتك.
3. وافق وانتظر رسالة اكتمال التنزيل والتحقق. لا تُعدّ الحزمة جاهزة إذا كان التنزيل ناقصًا أو فشل التحقق.
4. استخدم **التحقق من التحديثات** أثناء الاتصال. عند توفر إصدار مختلف يظهر زر **تثبيت التحديث**. وافق على التنزيل، ثم أعد تحميل الصفحة بعد اكتمال التحقق والتثبيت.
5. يتيح زر **إزالة**، بعد رسالة تأكيد، حذف **ذاكرة التخزين الخاصة بهذه الميزة فقط**، بما فيها بقايا التنزيلات غير المكتملة. لا يحذف ذاكرة المتصفح الأخرى أو IndexedDB أو مراجع ملفات الألعاب المحفوظة أو الإعدادات أو ملفات الحفظ أو ROM وBIOS. قد يظل Service Worker مسجّلًا، لكن ملفات التشغيل دون إنترنت تكون قد أُزيلت؛ وتحتاج إلى الاتصال لإعادة تثبيتها.

**أين تُحفظ الحزمة؟** افتح **التخزين والخصوصية وحل المشكلات** داخل المدير. تُحفظ الحزمة في **Cache Storage** الخاص بالمتصفح وملف المستخدم وعنوان الموقع ونطاق Service Worker؛ **وليست في Downloads ولا في ملف ZIP مستقل**. لمعاينتها افتح أدوات المطور **F12 ← Application ← Cache Storage** (قد تختلف التسميات بين المتصفحات). يختار المتصفح المسار الفعلي على القرص، ولا يوجد مجلد Windows ثابت يصلح لكل المستخدمين. التخزين منفصل بين Chrome وBrave وEdge وملفات المستخدمين المختلفة، وكذلك بين `localhost` وموقع GitHub Pages. حتى تغيير منفذ الخادم المحلي قد ينشئ نطاق تخزين مختلفًا.

**التشغيل دون إنترنت فعليًا:** ثبّت الحزمة أثناء الاتصال، ثم اربط ملفات ROM وBIOS التي تملك حق استخدامها من **مدير المكتبة المحلية**. تأكد أولًا من تشغيل لعبة، ثم افصل الإنترنت وأعد تحميل **عنوان الموقع نفسه** وشغّل اللعبة مجددًا. قد يطلب المتصفح تجديد صلاحية قراءة المجلدات بعد إعادة تشغيله، حتى دون إنترنت. صُممت الميزة لتقديم ملفات الموقع والمحرك من التخزين المحلي وتجنب طلبات الشبكة غير المتوقعة من التطبيق بعد تفعيلها؛ لكنها **لا تتحكم في فحوص تحديث المتصفح نفسه ولا تضمن بقاء التخزين إلى الأبد**، ولا يعني نجاح لعبة واحدة توافق جميع الألعاب.

**السلامة والخصوصية:** يتحقق المثبّت من **حجم كل ملف وبصمته SHA-256** وفق القائمة المعتمدة. لا تُفعَّل الحزمة إذا كانت الملفات ناقصة أو متضررة. تُجهّز التحديثات في مساحة منفصلة وتُفحَص قبل استبدال الحزمة الحالية، مع محاولات محدودة لمعالجة انقطاع التنزيل. يحذف زر **إزالة** الذاكرات التي تحمل أسماء هذه الميزة فقط. قد تؤدي إزالة بيانات الموقع أو حذف ملف المتصفح أو التصفح الخفي أو سياسات إخلاء التخزين إلى فقدان الحزمة.

**حل المشكلات:** إذا ظهر `OFFLINE_ASSET_CHECKSUM_MISMATCH`، فقد تكون إضافة **Internet Download Manager (IDM)** أو إضافة أخرى لإدارة التنزيلات قد اعترضت الملف. عطّل الإضافة مؤقتًا، وأعد محاولة **تثبيت/تحديث** ثم فعّلها مجددًا. **لا تعطّل التحقق من SHA-256**. وإذا فتح الموقع دون إنترنت ولم تبدأ اللعبة، راجع صلاحيات ROM/BIOS وسجل التشخيص، وتأكد من تحديث الحزمة إلى نسخة تتضمن إصلاح فحص ملفات FBNeo باستخدام `GET` أثناء التشغيل دون إنترنت. فتح الواجهة وحده لا يثبت نجاح تشغيل الألعاب.

### Implementation, testing & acceptance | التنفيذ والاختبارات

- **Offline Manager v1.0 acceptance:** Isolated Windows profiles in Brave and Microsoft Edge passed a fresh install, an up-to-date check, update discovery and installation, reopening Settings with network disabled, and selective removal. A deliberately corrupted download was rejected while the previous package remained ready. Removal preserved unrelated cache and IndexedDB data, the saved controls profile, and a test library reference in both browsers. In Brave, **Metal Slug** booted from the updated offline package using local game files stored in the test profile. Its save state was created and loaded offline, then matched byte-for-byte after removal.
- **Implementation / التنفيذ:** `web/offline/offline-ui.js` (bilingual opt-in controls), `tools/offline-sw.template.js` (install, update, selective remove, cache-only runtime), `app/web_distribution.py` (build/manifest), `web/languages.js` (translations), `web/player.js` (offline-safe core preflight). The generated `dist/github-pages/` files must be rebuilt rather than edited directly.
- **Local commands / أوامر محلية** (each PowerShell command is on one line):

```powershell
py -3 manage.py web build; if ($LASTEXITCODE -eq 0) { py -3 manage.py web verify }
node --test tests/fully_offline.test.cjs tests/offline_remove.test.cjs tests/offline_bootstrap_get.test.cjs
```

- **Historical evidence / الأدلة السابقة:** The recorded earlier local run passed **20/20** offline-related tests and **4/4** focused bootstrap/build checks. A **November 10, 2026** GitHub Pages session demonstrated `breakrev.zip` gameplay after the offline bootstrap fix. That session covered one game during the 127-title catalog phase. See [Web Browser Compatibility](#web-browser-compatibility) for the current desktop preview and gameplay sample coverage.
- **Release safety / سلامة النشر:** The published build must never bundle proprietary ROM or BIOS archives, local files, backup folders or private diagnostics. Keep third-party license and redistribution checks separate from functional offline testing.

---

## Technology Stack

| Component | Technology / implementation |
| :--- | :--- |
| **Browser frontend** | HTML5, CSS3, vanilla JavaScript |
| **Web emulation runtime** | Pinned EmulatorJS `4.2.3` |
| **Emulator core** | Pinned FBNeo/WebAssembly build with documented BIOS-related patches |
| **Local tooling** | Python, project CLI (`manage.py`), loopback-only companion |
| **Storage** | Local preferences, IndexedDB/file handles, and opt-in Cache Storage for the Fully Offline Emulator |
| **Localization** | Centralized `web/languages.js`, English/Arabic, LTR/RTL |
| **Controls** | RetroPad mapping and keyboard macro adapter |
| **Testing** | Node.js test runner, Python unittest, local HTTP and distribution verification |
| **Hosting target** | GitHub Pages (static output from `dist/github-pages/`) |
| **Licensing** | First-party GPL-3.0-or-later additions; separate EmulatorJS/FBNeo/other component terms |

---

## Project Architecture

```text
Neo-Geo-Web/
├── .github/
│   └── workflows/                 # Static validation and manually triggered Pages workflow
├── app/                            # Catalog, build, release and diagnostic Python modules
├── assets/                         # Repository visuals and README screenshot assets
│   └── readme/                     # Optional authorized gameplay previews for README
├── docs/                           # Guides, implementation notes, and release reports
├── tests/                          # JS/CJS and Python regression tests
├── tools/                          # Local companion, preview and preflight tools
├── web/                            # First-party frontend source
│   ├── controls/                   # Custom controls, UI and Tab pause
│   ├── data/catalog.json           # 160 boot-verified catalog entries and identities
│   ├── library/                    # Source linking, storage, validation and recovery
│   ├── offline/                    # Install, update and selective removal UI
│   ├── media/                      # Frontend icon/logo assets
│   ├── ui/                         # Shared message boxes and site interactions
│   ├── index.html                  # Library home page
│   ├── player.html                 # Emulator/player page
│   ├── settings.html               # Settings and language selectors
│   ├── app.js                      # Library UI application
│   ├── player.js                   # Emulator integration
│   ├── settings.js                 # Settings and controls integration
│   ├── languages.js                # Central bilingual translation catalog
│   └── style.css                   # Shared visual design
├── vendor/                         # Third-party code/core (redistribution review required)
├── dist/github-pages/              # Generated static build; do not edit directly
├── backups/                         # LOCAL-ONLY backups; never publish
├── manage.py                       # Main Python CLI
├── LICENSE
├── THIRD_PARTY_NOTICES.md
└── README.md
```

Some paths are local-only or generated. A source-only checkout may not contain all developer assets or third-party binaries; the runtime build requires the appropriate pinned dependencies.

---

## Installation & Local Development

### 1. Clone the source

```powershell
git clone https://github.com/AliAl-ojeely/Neo-Geo-Web.git
Set-Location .\Neo-Geo-Web
```

You can use any local checkout directory; the repository name does not need to match your Windows development folder.

### 2. Run the tests

```powershell
py -3 manage.py test
node --test tests/*.test.cjs
```

### 3. Build and verify the website

```powershell
py -3 manage.py web build
py -3 manage.py web verify
py -3 manage.py github audit
```

The generated website appears in `dist/github-pages/`. The audit checks selected privacy and artifact integrity conditions; it is **not** a substitute for confirming distribution rights.

### 4. Preview locally

```powershell
py -3 tools/static_preview_v015.py
```

Open the URL printed in the terminal. This serves the generated static files but does not automatically connect your library folders.

### 5. Optional persistent local companion

Configure paths for files you are legally permitted to use:

```powershell
py -3 tools/local_companion_v032.py configure --roms "D:\NeoGeo\ROMs" --previews "D:\NeoGeo\PREVIEWS" --bios "D:\NeoGeo\BIOS"
py -3 -u tools/local_companion_v032.py serve --port 8777
```

Then open `http://127.0.0.1:8777/Neo-Geo-Web/`. The companion is bound to loopback and should **not** be exposed to the internet. It uses local machine configuration and cannot run inside GitHub Pages.

**Note:** A public GitHub Pages visitor must select their own files through available browser APIs. Library permissions and preferences do not transfer automatically from `localhost` to `github.io` because the origin changes.

---

## Web Browser Compatibility

The desktop checks below were run on Windows. The browser engine versions come from the captured browser evidence. A full library-rendering check covers catalog cards and their previews. The gameplay checks apply to the listed samples.

| Browser | Library rendering | Preview rendering | Game boot | Local library integration | Offline mode | Save / Load | Input validation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Google Chrome** (Chromium 158.0.8127.88) | 160 cards | 160/160 | KOF ’98 sample | Companion and local session files | 160 previews with the local server stopped; KOF ’98 sample boot | KOF ’98 sample | Keyboard sample; emulated multi-touch/rotation on KOF ’98 |
| **Brave Browser** (Chromium 158.0.8127.42) | 160 cards | 160/160 | Metal Slug sample | Companion and local session files | 160 previews with the local server stopped | Metal Slug sample | Keyboard sample |
| **Microsoft Edge** (158.0.4370.33) | 160 cards | 160/160 | Samurai Shodown IV sample | Companion and local session files | 160 previews with the local server stopped | Samurai Shodown IV sample | Keyboard sample |

The preview checks use the local library and the installed offline package. Native directory permission retention can vary by device, browser settings and installation. The table records the v2.0 gameplay samples and the v2.2–v2.3 library and offline checks.

### Playing with touch controls

Desktop play uses the native EmulatorJS toolbar at the bottom of the game frame. Phones and touch-first tablets open the virtual gamepad automatically. On a touch-enabled laptop, use **Touch controls** in the player header to enable it and **Switch to desktop controls** in the touch panel to return.

1. Open a game and tap **Start Game**. On compatible mobile browsers the player requests fullscreen and landscape. Rotate the device manually if prompted, or continue in portrait.
2. Select **Player 1** or **Player 2** in the touch toolbar. A new session starts with Player 1. The selector changes only the local touch controller port.
3. In arcade modes that request credits, tap **Insert Coin**, then **Start P1** or **Start P2**. Insert Coin uses the original Neo Geo Select input. A game may use shared credits or require an additional credit or a specific screen for the second player to join. AES modes may start without coins.
4. Open **Touch controls** to adjust joystick, action and auxiliary button sizes, spacing, opacity, or position. Changes apply while playing and are saved locally.

### Mobile Browser Testing

The v2.6 player layout checks used **Metal Slug 3** in Chrome, Brave, and Edge on Windows. They verified the native toolbar at the bottom edge in desktop and fullscreen layouts, and checked that it left the joystick, action buttons, Insert Coin, and Start reachable in emulated touch layouts. Chrome also verified manually switching modes on an emulated hybrid laptop and booting the game from the updated offline package with the network disabled.

The v2.5 desktop touch checks used emulated input in Chrome (KOF ’98), Brave (Metal Slug), and Edge (Samurai Shodown IV). In KOF ’98, Insert Coin increased the credit counter and both players reached team order selection. In Metal Slug, both players entered a stage. In Samurai Shodown IV, both ports received input and the versus screen appeared. All three sessions exercised in-session save/load and return to the library. The v2.5 offline check covered all 160 previews in each browser with the local server stopped. A full offline gameplay session with the new touch controls remains **Not Yet Verified**.

The v2.3 portrait, landscape, fullscreen and rotation checks ran in **Chrome Desktop with Android device emulation**. **Not Yet Verified** on physical devices: Chrome Android, Brave Android, Edge Android, Safari on iOS, tablets, touch-enabled laptops, and native screen orientation lock.

### Future Browser Validation

Future coverage may include Mozilla Firefox, Opera and Opera GX, Apple Safari, Samsung Internet, and additional Android and iOS browsers. Compatibility of an untested browser remains open.

## Browser Compatibility & Saved Library Access

**Browser testing scope (Windows):** The project has been tested with **Google Chrome, Brave, and Microsoft Edge**. These are the only browsers in the project's reported manual browser-testing scope so far; the Node.js/Python tests are not a substitute for browser-by-browser gameplay verification. **Firefox, Safari, Opera, Vivaldi, and other browsers have not been verified**. Additional browser testing is planned for future releases. Support and permission behavior may also differ across browser versions, operating systems, and privacy settings.

### Why ROMs or BIOS might need to be selected again

The public [GitHub Pages site](https://alial-ojeely.github.io/Neo-Geo-Web/) **never bundles or uploads your ROMs or BIOS**. When a browser supports the native File System Access API, the Local Library Manager stores your selected ROMs, PREVIEWS, and BIOS file/folder handles in the site's **IndexedDB**. However, saving a handle is **not the same as granting permanent permission**: browsers may require renewed read permission after restarting, and private sessions, cleared site data, or ordinary file-input fallback selections may not persist.

**First-time setup:** Open the public website, choose your own ROMs folder and matching `neogeo.zip` BIOS (and optionally PREVIEWS), then click **Save Library**. On subsequent visits, do **not** immediately select the paths again. If the source cards say **Permission renewal required**, click **Reconnect Saved Sources** and approve access to the already-saved sources. When your browser offers **Allow on every visit**, choose it if you want recurring access on this device. You can later revoke permissions in your browser's site settings. If the cards say the sources are missing rather than requiring permission, see the checks below.

| Browser | Tested scope | Reopening the saved library |
| :--- | :--- | :--- |
| **Google Chrome** | Tested on Windows | Supports saving native handles; the **Allow on every visit** permission resolved the repeated-selection issue in project testing. If prompted, use **Reconnect Saved Sources** and choose that option. |
| **Brave** | Tested on Windows | Some versions disable the native File System Access API by default, causing temporary session-only selection. See the Brave steps below. Once enabled, select the folders and **Save Library** again; permanent access depends on the browser's available permission options. |
| **Microsoft Edge** | Included in the Windows browser testing scope | Uses Chromium file-access permissions. Select and save sources, reconnect when needed, and use persistent permission if Edge offers it. This is **not a guarantee** that every Edge version will retain permission permanently. |
| **Firefox, Safari, and other browsers** | **Not tested / not verified** | Compatibility, native directory-picker support, and saved permission behavior remain unverified. The site may fall back to session-only file selection. |

### Brave: enable native directory access when unavailable

1. Open `brave://flags/#file-system-access-api` in Brave's address bar.
2. If **File System Access API** is available and currently **Default** or **Disabled**, change it to **Enabled**, then click **Relaunch**. This is an **experimental browser-wide setting** and may affect security/privacy; enable it only if you accept that trade-off. The flag may be absent or behave differently in some Brave versions.
3. Reopen the GitHub Pages website; select ROMs, PREVIEWS (optional), and BIOS; click **Save Library**.
4. Close and reopen the browser to test persistence. If permission is requested again, use **Reconnect Saved Sources** and choose a persistent/always-allow option **only if Brave provides one**.

### Chrome and Edge: prefer persistent site permission

1. After saving your sources, reopen the website. If a file-access prompt lists previously selected files/folders, select **Allow on every visit** when available, rather than **Allow this time**.
2. If the site shows **Permission renewal required**, click **Reconnect Saved Sources**. This should request access to saved handles without opening the original folder picker.
3. Check that your browser is **not clearing site data on exit** for `alial-ojeely.github.io`; avoid private/incognito sessions for persistent library setup. Do not clear this site's IndexedDB unless you intend to forget the saved references.

**Troubleshooting:** If source cards show **Not connected**, check whether your browser exposes `window.showDirectoryPicker` and `window.showOpenFilePicker` (both should be functions for native selection). If they are unavailable, the site's fallback file input only lasts for that session. **Protect Browser Storage** can request more durable storage, but does **not** grant file-system permission. Permissions are browser-, profile-, and origin-specific: granting access in Chrome does not automatically grant it in Brave or Edge, and `localhost` settings do not migrate to GitHub Pages.

**References:** [Chrome persistent permissions](https://developer.chrome.com/blog/persistent-permissions-for-the-file-system-access-api) · [File System Access API](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access) · [Brave compatibility discussion](https://github.com/brave/brave-browser/issues/29411)

---

## Keyboard Controls

| Action | Player 1 | Player 2 |
| :--- | :---: | :---: |
| Up / down / left / right | Arrow keys | NumPad `8` / `2` / `4` / `6` |
| Neo Geo A | `A` | `J` |
| Neo Geo B | `S` | `K` |
| Neo Geo C | `D` | `L` |
| Neo Geo D | `F` | `P` |
| A+B | `Q` | `Y` |
| A+B+C | `R` | `U` |
| C+D | `E` | `I` |
| START | `1` | `2` |
| COIN / SELECT | `3` | `4` |

`W` and `O` are intentionally unassigned in the default profiles. The `Tab` key controls the project's pause/resume overlay while playing. Specific move effects vary by game; mapping A–D to light/heavy attacks describes titles such as *The King of Fighters ’98*, not every game.

---

## Game Compatibility

The catalog contains **160 titles with boot evidence**. The historical assessment verified 127 boots. 33 subsequent recoveries used locally derived archives with SHA-256 values recorded in the catalog. Of 191 assessed candidates, 31 remain deferred. Full gameplay testing is incomplete across the catalog. Metal Slug 3 (NGH-2560) has additional static-site evidence in Chrome, Brave, and Edge for keyboard input, digital audio, save/load, return to library, and offline boot and save restoration with the preview server stopped.

The project’s completion target is the **22 original Neo Geo entries in The King of Fighters, Metal Slug, and Samurai Shodown**. Current browser boot coverage is **22/22** (KOF 10/10, Metal Slug 6/6, Samurai Shodown 6/6). Full acceptance includes in-game controls, graphics and digital audio, save/load, offline reopen, and stability in Chrome, Brave, and Edge. Physical audio and controller checks are tracked separately. The release remains **PARTIAL_VALIDATION**. KOF 2003 and Metal Slug 5 passed three-browser runtime and offline checks, including 120-second sessions. The Offline Manifest generator now derives the service worker build ID, asset hashes, and byte totals in one build step.

To verify an authorized local cartridge, use [the local priority importer](import_priority_games.py) with authorized sources:

```powershell
py -3 import_priority_games.py "D:\path\to\owned-files" --game mslug4
py -3 import_priority_games.py "D:\path\to\owned-files" --game mslug4 --output "work\priority-import"
```

The default mode audits loose files, ZIPs, and one layer of nested ZIPs. The output option writes a complete, verified cartridge only when all required members are present. Pass `--project-layouts` and explicitly include the legacy source archive to reuse audited project conversions. Imported archives still need browser validation with the project's BIOS.

### 160 Boot-Verified Catalog Titles

The entries below were extracted from `web/data/catalog.json`, retaining the project's actual titles and driver identifiers. Open any category to see every title. These groupings reflect the catalog's classifications, not necessarily original publisher genres.

<details>
<summary><strong>Fighting — 49 games</strong></summary>

| Game title | ROM / driver ID | Current evidence |
| :--- | :--- | :--- |
| Garou: Mark of the Wolves | `garou` | Three-browser runtime and offline PASS |
| SNK vs. Capcom: SVC Chaos | `svc` | Three-browser runtime and offline PASS |
| Rage of the Dragons | `rotd` | Three-browser runtime and offline PASS |
| Power Instinct Matrimelee | `matrim` | Three-browser runtime and offline PASS |
| Voltage Fighter Gowcaizer | `gowcaizr` | Three-browser runtime and offline PASS |
| Fight Fever | `fightfev` | Three-browser runtime and offline PASS |
| Aggressors of Dark Kombat | `aodk` | Boot PASS only |
| The King of Fighters '99 | `kof99` | Three-browser runtime and offline PASS |
| The King of Fighters 2000 | `kof2000` | Three-browser runtime and offline PASS |
| The King of Fighters 2003 | `kof2k3fd` | Three-browser runtime and offline PASS |
| Art of Fighting 2 | `aof2` | Boot PASS only |
| Art of Fighting 3 | `aof3` | Boot PASS only |
| Art of Fighting | `aof` | Boot PASS only |
| Breakers Revenge | `breakrev` | Boot PASS only |
| Breakers | `breakers` | Gameplay check recorded |
| Double Dragon | `doubledr` | Boot PASS only |
| Fatal Fury 2 | `fatfury2` | Boot PASS only |
| Fatal Fury 3 | `fatfury3` | Boot PASS only |
| Fatal Fury Special | `fatfursp` | Boot PASS only |
| Fatal Fury | `fatfury1` | Boot PASS only |
| Galaxy Fight | `galaxyfg` | Boot PASS only |
| Kabuki Klash | `kabukikl` | Boot PASS only |
| Karnov’s Revenge | `karnovr` | Boot PASS only |
| Kizuna Encounter | `kizuna` | Boot PASS only |
| Ninja Master’s | `ninjamas` | Boot PASS only |
| Ragnagard | `ragnagrd` | Boot PASS only |
| Real Bout Fatal Fury 2 | `rbff2` | Boot PASS only |
| Real Bout Fatal Fury Special | `rbffspec` | Boot PASS only |
| Real Bout Fatal Fury | `rbff1` | Boot PASS only |
| Samurai Shodown II | `samsho2` | Boot PASS only |
| Samurai Shodown III (NGH-087) | `samsho3h` | Boot PASS only |
| Samurai Shodown IV | `samsho4` | Boot PASS only |
| Samurai Shodown V (NGH-270) | `samsho5h` | Boot PASS only |
| Samurai Shodown V Special | `samsh5sp` | Boot PASS only |
| Samurai Shodown | `samsho` | Boot PASS only |
| Savage Reign | `savagere` | Boot PASS only |
| The King of Fighters 2001 | `kof2001` | Boot PASS only |
| The King of Fighters 2002 | `kof2002` | Boot PASS only |
| The King of Fighters ’94 | `kof94` | Boot PASS only |
| The King of Fighters ’95 | `kof95` | Boot PASS only |
| The King of Fighters ’96 | `kof96` | Boot PASS only |
| The King of Fighters ’97 | `kof97` | Boot PASS only |
| The King of Fighters ’97 · Mod | `kof97-5a` | Boot PASS only |
| The King of Fighters ’98 | `kof98` | Boot PASS only |
| Waku Waku 7 | `wakuwak7` | Boot PASS only |
| World Heroes 2 Jet | `wh2j` | Boot PASS only |
| World Heroes 2 | `wh2` | Boot PASS only |
| World Heroes Perfect | `whp` | Boot PASS only |
| World Heroes | `wh1` | Boot PASS only |

</details>

<details>
<summary><strong>Action — 31 games</strong></summary>

| Game title | ROM / driver ID | Current evidence |
| :--- | :--- | :--- |
| Sengoku 3 | `sengoku3` | Three-browser runtime and offline PASS |
| Blue’s Journey | `bjourney` | Boot PASS only |
| Burning Fight | `burningf` | Boot PASS only |
| Crossed Swords | `crsword` | Boot PASS only |
| Cyber-Lip | `cyberlip` | Boot PASS only |
| Eight Man | `eightman` | Boot PASS only |
| Ganryu | `ganryu` | Boot PASS only |
| King of the Monsters 2 | `kotm2` | Boot PASS only |
| King of the Monsters | `kotm` | Boot PASS only |
| Magician Lord | `maglord` | Boot PASS only |
| Metal Slug 2 | `mslug2` | Boot PASS only |
| Metal Slug 4 | `mslug4` | Three-browser runtime and offline PASS |
| Metal Slug 5 | `mslug5fd` | Three-browser runtime and offline PASS |
| Metal Slug 3 (NGH-2560) | `mslug3h` | Browser gameplay check recorded |
| Metal Slug 6 (Metal Slug 3 bootleg) | `mslug3b6` | Boot PASS only |
| Metal Slug X | `mslugx` | Boot PASS only |
| Metal Slug | `mslug` | Gameplay check recorded |
| Mutation Nation | `mutnat` | Boot PASS only |
| Neo Bomberman | `neobombe` | Boot PASS only |
| Ninja Combat | `ncombat` | Boot PASS only |
| Ninja Commando | `ncommand` | Boot PASS only |
| Robo Army | `roboarmy` | Boot PASS only |
| Sengoku 2 | `sengoku2` | Boot PASS only |
| Sengoku | `sengoku` | Boot PASS only |
| Shock Troopers | `shocktro` | Boot PASS only |
| Shock Troopers: 2nd Squad | `shocktr2` | Boot PASS only |
| Spin Master | `spinmast` | Boot PASS only |
| The Last Blade 2 | `lastbld2` | Boot PASS only |
| The Last Blade | `lastblad` | Boot PASS only |
| The Super Spy | `superspy` | Boot PASS only |
| Top Hunter | `tophuntr` | Boot PASS only |

</details>

<details>
<summary><strong>Shooters — 14 games</strong></summary>

| Game title | ROM / driver ID | Current evidence |
| :--- | :--- | :--- |
| Pulstar | `pulstar` | Three-browser runtime and offline PASS |
| Andro Dunos | `androdun` | Three-browser runtime and offline PASS |
| Aero Fighters 2 | `sonicwi2` | Boot PASS only |
| Aero Fighters 3 | `sonicwi3` | Boot PASS only |
| Alpha Mission II | `alpham2` | Boot PASS only |
| Blazing Star | `blazstar` | Boot PASS only |
| Ghost Pilots | `gpilots` | Boot PASS only |
| Last Resort | `lresort` | Boot PASS only |
| NAM-1975 | `nam1975` | Boot PASS only |
| Prehistoric Isle 2 | `preisle2` | Boot PASS only |
| Strikers 1945 Plus | `s1945p` | Boot PASS only |
| Twinkle Star Sprites | `twinspri` | Boot PASS only |
| Viewpoint | `viewpoin` | Boot PASS only |
| Zed Blade | `zedblade` | Boot PASS only |

</details>

<details>
<summary><strong>Sports — 24 games</strong></summary>

| Game title | ROM / driver ID | Current evidence |
| :--- | :--- | :--- |
| 2020 Super Baseball | `2020bb` | Boot PASS only |
| 3 Count Bout | `3countb` | Boot PASS only |
| Baseball Stars 2 | `bstars2` | Boot PASS only |
| Baseball Stars Professional | `bstars` | Boot PASS only |
| Goal! Goal! Goal! | `goalx3` | Boot PASS only |
| Jockey Grand Prix | `jockeygp` | Boot PASS only |
| League Bowling | `lbowling` | Boot PASS only |
| Neo Drift Out | `neodrift` | Boot PASS only |
| Neo Geo Cup '98: The Road to the Victory | `neocup98` | Boot PASS only |
| Neo Turf Masters | `turfmast` | Boot PASS only |
| Over Top | `overtop` | Boot PASS only |
| Pleasure Goal | `pgoal` | Gameplay check recorded |
| Power Spikes II | `pspikes2` | Boot PASS only |
| Riding Hero | `ridhero` | Boot PASS only |
| Soccer Brawl | `socbrawl` | Boot PASS only |
| Stakes Winner 2 | `stakwin2` | Boot PASS only |
| Stakes Winner | `stakwin` | Boot PASS only |
| Street Hoop | `strhoop` | Boot PASS only |
| Super Sidekicks 2 | `ssideki2` | Boot PASS only |
| Super Sidekicks 3 | `ssideki3` | Boot PASS only |
| Super Sidekicks | `ssideki` | Boot PASS only |
| The Ultimate 11 | `ssideki4` | Boot PASS only |
| Top Player’s Golf | `tpgolf` | Boot PASS only |
| Windjammers | `wjammers` | Boot PASS only |

</details>

<details>
<summary><strong>Puzzles — 14 games</strong></summary>

| Game title | ROM / driver ID | Current evidence |
| :--- | :--- | :--- |
| Neo Mr. Do! | `neomrdo` | Three-browser runtime and offline PASS |
| Gururin | `gururin` | Three-browser runtime and offline PASS |
| Bang Bead | `bangbead` | Boot PASS only |
| Battle Flip Shot | `flipshot` | Boot PASS only |
| Captain Tomaday | `ctomaday` | Boot PASS only |
| Magical Drop II | `magdrop2` | Gameplay check recorded |
| Magical Drop III | `magdrop3` | Boot PASS only |
| Money Puzzle Exchanger | `miexchng` | Boot PASS only |
| Panic Bomber | `panicbom` | Boot PASS only |
| Pop ’n Bounce | `popbounc` | Boot PASS only |
| Puzzle Bobble 2 | `pbobbl2n` | Boot PASS only |
| Puzzle Bobble | `pbobblen` | Boot PASS only |
| Puzzle De Pon! R! | `puzzldpr` | Boot PASS only |
| Puzzle de Pon! | `puzzledp` | Boot PASS only |

</details>

<details>
<summary><strong>Other — 28 games</strong></summary>

| Game title | ROM / driver ID | Current evidence |
| :--- | :--- | :--- |
| Pochi and Nyaa | `pnyaaa` | Three-browser runtime and offline PASS |
| Janshin Densetsu: Quest of Jongmaster | `janshin` | Three-browser runtime and offline PASS |
| Bakatonosama Mahjong Manyuki | `bakatono` | Boot PASS only |
| Bang Bang Busters | `bbbuster` | Boot PASS only |
| Crouching Tiger Hidden Dragon | `cnbe` | Boot PASS only |
| Digger Man (prototype) | `diggerma` | Boot PASS only |
| fbfrenzy | `fbfrenzy` | Boot PASS only |
| frogfest | `frogfest` | Boot PASS only |
| Ghostlop | `ghostlop` | Boot PASS only |
| joyjoy | `joyjoy` | Boot PASS only |
| Legend of Success Joe | `legendos` | Boot PASS only |
| ltorb1 | `ltorb1` | Boot PASS only |
| Mahjong Kyo Retsuden | `mahretsu` | Boot PASS only |
| marukodq | `marukodq` | Boot PASS only |
| minasan | `minasan` | Boot PASS only |
| mosyougi | `mosyougi` | Boot PASS only |
| ncolumns | `ncolumns` | Boot PASS only |
| neonopon | `neonopon` | Boot PASS only |
| neopong | `neopong` | Boot PASS only |
| poknight | `poknight` | Boot PASS only |
| quizdai2 | `quizdai2` | Boot PASS only |
| quizdais | `quizdais` | Boot PASS only |
| quizkof | `quizkof` | Boot PASS only |
| sdodgeb | `sdodgeb` | Boot PASS only |
| trally | `trally` | Boot PASS only |
| tws96 | `tws96` | Boot PASS only |
| vliner | `vliner` | Boot PASS only |
| zintrkcd | `zintrkcd` | Boot PASS only |

</details>

### Still under investigation

The **31 deferred candidates** remain outside the active catalog. Further research includes ROM composition and dependencies, driver mapping, BIOS compatibility, boot validation, and real-browser play testing. They will be added only after evidence supports the change. **No date or blanket compatibility guarantee is implied.**

---

## Validation & Maintenance

| Arcade Renaissance v2.5 acceptance check | Recorded result |
| :--- | :--- |
| Node.js | 265/265 after Player Layout Refinement v2.6 |
| Python | 12/12 |
| Online preview rendering | 160/160 per browser in Chrome, Brave, and Edge |
| Offline preview rendering | 160/160 per browser in Chrome, Brave, and Edge with the local server stopped |
| Web Build | PASS |
| Web Verify | PASS |
| GitHub Audit | PASS |

Development workflows include:

- JavaScript syntax validation and Node.js tests covering keyboard inputs, macro overlaps, localization, player layout, saved sources and recovery.
- Fully Offline Emulator tests for verified cache installation, offline-only runtime serving, safe selective removal, and GET-based offline core preflight.
- Python tests for installer safety, companion routes, path validation, and local HTTP behavior.
- `manage.py web build`, `manage.py web verify`, and `manage.py github audit` for static artifacts.
- Manual browser acceptance for actual gameplay, visuals, audio, and user permissions.

**What the checks do not prove:** entire-game compatibility, permission persistence in every browser, flawless audio/video, or redistribution eligibility for binaries.

If a game does not start, verify the correct ROM and BIOS, review the available diagnostics, and open an [issue](https://github.com/AliAl-ojeely/Neo-Geo-Web/issues) with a reproducible description. Do not attach ROMs, BIOS, save states with private information, or copyrighted preview collections.

---

## AI-Assisted Analysis & Development

**Artificial intelligence supported parts of this project's engineering and analysis**, especially the work of studying how the classic emulator environment, ROM/BIOS relationships, and a modern WebAssembly browser frontend fit together.

AI-assisted tasks included:

- Inspecting emulator integration paths and explaining how EmulatorJS, FBNeo, browser memory and the player interface interact.
- Examining ROM layouts, driver identifiers, archive dependencies, file sizes and checksums to guide compatibility testing.
- Helping design repeatable boot checks, regression tests and diagnostic reporting across many game candidates.
- Comparing test outcomes, identifying suspicious source-handling behavior, and supporting debugging of permissions, session recovery and game launch.
- Organizing code into readable modules, documenting functions in English and assisting with English/Arabic localization.
- Reviewing build outputs, site packaging and privacy boundaries before GitHub deployment.

AI contributions are **assistive, not a replacement for the emulator core or independent validation**. The emulation engine comes from its credited third-party authors; project decisions, acceptance criteria, local testing, and final publication remain human responsibilities. Historical boot evidence does not establish full gameplay compatibility. **Additional games and known compatibility limitations are still being investigated and improved.**

---

## Privacy, Copyright & Redistribution

- The website **does not include ROMs, BIOS archives, or a downloadable game pack**.
- A file being available online, or having been modified, does **not** automatically grant redistribution rights.
- Game images displayed in this README must come from material the publisher is authorized to share; the preview import utility does not upload anything by itself.
- Never publish private configuration, browser storage exports, local backups, personal logs or save files.
- The first-party frontend additions are identified as **GPL-3.0-or-later**; EmulatorJS, FBNeo, RetroArch and embedded components retain their own terms.
- The pinned FBNeo component has **noncommercial restrictions** and requirements around source changes and redistribution. See `THIRD_PARTY_NOTICES.md` and the actual component licenses.
- Before a public binary release, verify complete corresponding-source availability, applicable embedded licenses and any required notices. A successful CI build or license badge is not legal clearance.

---

## Known Limitations & Roadmap

**Current limitations**

- Not all 191 historically investigated candidates can launch through the currently selected driver/archive path.
- Passing boot tests does not prove that gameplay, sound and controls are perfect for every listed title.
- Native folder access and persistence depend on browser permissions. Brave may require enabling the File System Access API flag; see [Browser Compatibility & Saved Library Access](#browser-compatibility--saved-library-access).
- GitHub Pages is static hosting: it cannot run the local Python companion or access a visitor's disk without user permission.
- Browser saved preferences and library handles are origin-specific.
- Fully Offline Emulator requires initial consent/download; cached assets may be evicted, and user ROM/BIOS access remains subject to browser permissions. See [Fully Offline Emulator](#fully-offline-emulator).
- Public deployment, licensing and corresponding-source verification require separate acceptance before declaring an unconditional release.

**Planned improvements**

- Track further gameplay validation across the full catalog, including physical controller and audible audio checks.
- Expand real-game audio, input, rendering and save-state testing.
- Improve recovery and permission feedback in supported browsers.
- Polish localization, accessibility and mobile layout behavior.
- Maintain clear compatibility reports and safe public build checks.

---

## Developer & Contact

<div align="center">

**Ali Nasser Al-ojeely (Mr.Ghost)**
*Software Developer · Frontend & Emulator Integration*

[![GitHub](https://img.shields.io/badge/GitHub-AliAl--ojeely-181717?logo=github&style=for-the-badge)](https://github.com/AliAl-ojeely)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?logo=gmail&style=for-the-badge)](mailto:alialojeely@gmail.com)

**Suggestions and reproducible bug reports are welcome via [GitHub Issues](https://github.com/AliAl-ojeely/Neo-Geo-Web/issues).**

</div>

### Credits

- [EmulatorJS](https://github.com/EmulatorJS/EmulatorJS) — browser emulation framework/runtime.
- [FinalBurn Neo (FBNeo)](https://github.com/finalburnneo/FBNeo) — arcade emulator core.
- [libretro / RetroArch](https://github.com/libretro/RetroArch) — relevant ecosystem and dependencies.
- AI assistants — analysis, test support, source readability and documentation, under human review.

See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for the exact licensing scope.

---

<div align="center">

<sub>Neo-Geo Web Port is an independent fan/engineering project, not an official SNK product. All game names, trademarks and imagery belong to their respective owners. Compatibility and distribution eligibility depend on the specific assets and build.</sub>

</div>
