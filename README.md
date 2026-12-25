# Tawkit Desktop — Java Swing Prayer Times App

A free, offline-first **prayer times display app for mosques and homes**, built in
**pure Java + Swing** (no JEE, no external libraries). Inspired by
[tawkit.net](https://tawkit.net) — same features, desktop kiosk style.

> وَأَقِيمُوا الصَّلَاةَ — «Et accomplissez la prière»

 
## Features

| Area | What it does |
|---|---|
| **Prayer times** | 5 prayers + Shuruq (sunrise), computed **inside the app** (offline) with the PrayTimes.org astronomical algorithm; 7 calculation methods; Standard/Hanafi Asr; ±30 min manual adjustment per prayer; timezone sanity-check derived from coordinates (DST-aware) |
| **Monthly table** | **Monthly prayer-times dialog** (☰ menu or Ctrl+M) — every day of the month + Hijri date, with a Print button to pin it on the mosque wall |
| **Jumu'a mode** | Separate Friday khutba time replaces the Dhuhr iqama; ticker reminder + on-screen alert 30 min before khutba |
| **Iqama** | Countdown to iqama with circular progress ring; per-prayer offset (minutes after adhan) or fixed clock times |
| **Next prayer** | Large countdown (HH:MM:SS) + progress ring; next prayer highlighted in green; past prayers shown in a softer color |
| **Clock & dates** | Big digital clock (12/24h, seconds on/off), Hijri + Gregorian dates, Hijri day offset (±3), Ramadan countdown, Monday/Thursday fasting reminders |
| **Hijri events** | Ramadan, Eid al-Fitr, Eid al-Adha, Arafah, Ashura, Mawlid & Islamic New Year auto-detected and announced in the ticker (≤30 days ahead) |
| **Adhan & alerts** | Plays bundled WAV/MP3 files (adhan, iqama, alert) — or synthesized chimes if files are missing, so sound always works; **230+ named adhan recordings** (Makkah, Madinah, Al-Aqsa, Cairo, Istanbul, Morocco and many more) in a searchable Settings list, plus **custom WAV/MP3 per prayer**; volume control; pre-Fajr alert |
| **Reminders** | Tawkit keyword syntax: `15.BEFORE.FAJR.(message)`, `10.AFTER.MAGHRIB.(msg)`, `NISF.(msg)` (midnight), `TULT.(msg)` (last third of night). 12-second on-screen message + beep |
| **Content** | Rotating Qur'an verses, hadith and adhkar (Arabic + translation + reference); azkar shown after each prayer; **verse-of-the-day corner widget** (changes once per day) |
| **Slides** | Your own slides (text with `\|` line breaks, `.jpg/.png` files, URLs) shown between prayers — folder: `~/.tawkit/slides/` |
| **Ticker** | Scrolling announcements bar (click to pause/resume); custom announcements + auto Ramadan countdown + Hijri event highlights |
| **Weather** | Current conditions + 7-day forecast from Open-Meteo.com (no API key); refreshes at startup and at midnight; keeps last data offline |
| **Auto-location** | On first launch the city is guessed from the public IP (ipwho.is, no key) so the app is usable immediately; the city picker stays available |
| **City database** | 130+ built-in cities (Morocco, Algeria, Saudi, Europe, Americas, Africa, Asia…), country → city picker, coordinates editable |
| **Display** | Full-screen kiosk (F11), background themes (night / green / blue) or your own image, screen dimming during prayer, **fade transitions** between content items, **live preview** of the dashboard in Settings, high-DPI font scaling for 4K screens |
| **Languages** | English, Français, العربية (RTL) — property bundles in `i18n/` |
| **Settings backup** | Export/import settings to a file (`settings.properties`) to copy to another screen |
| **Persistence** | All settings saved to `~/.tawkit/settings.properties` and restored on startup |
| **Robustness** | Single-instance lock (no two kiosks fighting), file logging to `~/.tawkit/logs/`, graceful fallbacks for every bundled resource, **JUnit test suite** for the astronomy/calendar/timezone core |
| **Installer** | `scripts/package-windows.ps1` / `scripts/package-linux.sh` build a real `.exe`/`.msi`/`.deb` installer with a bundled JRE via `jpackage` |

## Run

```bash
# Run directly
mvn compile exec:java

# Or build and run the JAR
mvn package
java -jar target/tawkit-desktop-1.0-SNAPSHOT.jar

# Run the test suite
mvn test

# Build a Windows installer (.exe with bundled JRE)
powershell -ExecutionPolicy Bypass -File scripts\package-windows.ps1
```

Requires **Java 21+** (tested with Maven 3.9).

## Controls

- **F11** — full screen / **ESC** — exit full screen
- **Ctrl+M** — monthly prayer-times table (also in the ☰ menu)
- **Ctrl+Q** — quit
- Click the **☰ button** — menu: Settings, Monthly times, Full screen, Quit
- Click the **next-prayer ring** to enlarge it
- Click the **ticker** to pause/resume scrolling

## Adhan sounds (optional)

Open **Settings → Audio** and pick a recording by name from *Adhan recitation*
(230+ recordings from Makkah, Madinah, Al-Aqsa, Cairo, Istanbul, Morocco and
many more) — it applies to every prayer. Type in *Find adhan* to narrow the
list. You can also choose a different WAV/MP3 file per prayer; the selected
recording is used when no per-prayer file is set.

Bundled audio files live in `src/main/resources/assets/audio/`:

```
assets/audio/adhan/adhan.wav              default adhan
assets/audio/adhan/catalog.txt            list shown in Settings
assets/audio/adhan/curated/*.mp3          featured recordings
assets/audio/adhan/library/*.mp3          the full collection
assets/audio/adhan/adhan_fajr.wav         Fajr adhan (optional)
assets/audio/adhan/short_adhan.wav        short adhan (optional)
assets/audio/iqama/short_iqama.wav        iqama call
assets/audio/alerts/alert.wav             alert sound
```

If a file is missing, a synthesized chime plays instead — sound always works.
The recordings come from the
[Kiwifu/adhan-mp3](https://github.com/Kiwifu/adhan-mp3) collection; see
`assets/audio/adhan/README.txt` for details.

## Add your own slides

In `~/.tawkit/slides/`:
- `slides.txt` — one slide per line: text (use `|` for line breaks), a URL, or an image filename
- drop `.jpg/.png` files directly in the folder — they are picked up automatically

## Project structure (MVC)

```
src/main/java/com/tawkit/
├── Main.java                     entry point (single-instance lock, UI scaling)
├── GenerateIcon.java             one-shot generator for assets/icon.png
├── controller/AppController      wires everything together
├── model/                        plain data classes (prayer, settings, content, weather)
├── view/                         Swing UI (MainFrame, TawkitScreen, MonthlyTimesDialog,
│                                 SettingsDialog + live preview, SlidesPanel, UiScale, Icons…)
│   └── render/                   dashboard elements incl. VerseOfDayElement
├── service/
│   ├── prayer/                   PrayerTimeCalculator (astronomy), PrayerScheduler,
│   │                             HijriCalendarService (+ events), TimezoneCheck
│   ├── audio/                    AudioService (WAV + synth fallback + custom per-prayer files)
│   ├── weather/                  WeatherService (Open-Meteo, hand-rolled JSON parsing)
│   ├── location/                 GeoLocationService (IP auto-location, first launch)
│   ├── content/                  ContentService (verses/hadith/azkar/slides/verse-of-day)
│   ├── settings/                 SettingsService (persistence + export/import)
│   ├── scheduler/                ReminderService (custom alerts)
│   ├── city/                     CityService (built-in city database)
│   └── localization/             Messages (i18n EN/FR/AR + RTL, hardened fallbacks)
└── infrastructure/               Log (java.util.logging → ~/.tawkit/logs),
                                  ToneGenerator, SingleInstanceLock (FileLock)

src/test/java/                    JUnit 5: astronomy vs published references,
                                  Hijri conversions, timezone sanity, settings round-trip
scripts/                          package-windows.ps1 / package-linux.sh (jpackage)
```

Bundled data lives in `src/main/resources/`: `data/` (Qur'an, hadith, azkar, announcements, cities),
`i18n/` (language bundles), `assets/audio/` (sound folders).

## Architecture

### High-level architecture

```mermaid
flowchart LR
    USER["Utilisateur / fidèles"]

    subgraph CLIENT["1. Interface desktop — Java Swing"]
        direction TB
        UI["Application kiosque<br/>tableau de bord · plein écran<br/>réglages · horaires mensuels · villes · slides"]
    end

    subgraph CONTROL["2. Contrôle — MVC"]
        direction TB
        MAIN["Main<br/>démarrage · instance unique"]
        APP["AppController<br/>coordination de l'application"]
    end

    subgraph SERVICES["3. Grands services métier"]
        direction TB
        PRAYER["Prières<br/>calcul astronomique · scheduler · iqama"]
        CONTENT["Contenu et calendrier<br/>versets · adhkar · hijri · rappels"]
        AUDIO["Audio<br/>adhan · iqama · alertes"]
        ENV["Météo et localisation<br/>villes · GPS · prévisions"]
        CONFIG["Configuration<br/>réglages · langue · sauvegarde"]
    end

    subgraph MODEL["4. Modèle métier"]
        direction TB
        DATA["Données de l'application<br/>réglages · localisation · horaires<br/>météo · contenu"]
    end

    subgraph STORAGE["5. Données et ressources — local / offline-first"]
        direction TB
        LOCAL[("Stockage local<br/>~/.tawkit/<br/>réglages · slides · logs · audio")]
        BUNDLED[("Ressources embarquées<br/>textes · langues · adhan<br/>images · polices")]
    end

    subgraph EXTERNAL["6. Système et services externes"]
        direction TB
        APIS["APIs externes<br/>météo · géocodage<br/>IP · fuseau horaire"]
        SYSTEM["Système et périphériques<br/>audio · impression<br/>GPS Windows · fichiers"]
    end

    USER -->|"utilise"| UI

    MAIN -->|"crée"| UI
    MAIN -->|"démarre"| APP
    UI <-->|"actions · état"| APP

    APP -->|"coordonne"| PRAYER
    APP -->|"coordonne"| CONTENT
    APP -->|"coordonne"| AUDIO
    APP -->|"coordonne"| ENV
    APP -->|"coordonne"| CONFIG

    PRAYER -->|"horaires"| DATA
    CONTENT -->|"contenus"| DATA
    ENV -->|"météo · lieu"| DATA
    CONFIG -->|"réglages"| DATA

    CONTENT --> BUNDLED
    CONTENT -->|"slides"| LOCAL
    AUDIO --> BUNDLED
    AUDIO -->|"lecture"| SYSTEM
    ENV --> APIS
    CONFIG --> LOCAL

    classDef client fill:#17233f,stroke:#6fa7e8,color:#ffffff;
    classDef api fill:#241d38,stroke:#b4a8f5,color:#ffffff;
    classDef service fill:#132c27,stroke:#4cc38a,color:#ffffff;
    classDef model fill:#1c2a33,stroke:#7dc4e4,color:#ffffff;
    classDef database fill:#302516,stroke:#f2b03d,color:#ffffff;
    classDef external fill:#3a1b1b,stroke:#ef7d7d,color:#ffffff;
    classDef os fill:#0f2c30,stroke:#5ad0e8,color:#ffffff;

    class USER,UI client;
    class MAIN,APP api;
    class PRAYER,CONTENT,AUDIO,ENV,CONFIG service;
    class DATA model;
    class LOCAL,BUNDLED database;
    class APIS external;
    class SYSTEM os;

    linkStyle default stroke:#8a8fa3,stroke-width:2px,stroke-dasharray:9 5,stroke-dashoffset:900,animation: dash 25s linear infinite;
```

### Services et modules du projet

![Architecture du projet : services et modules](les_services.webp)

### Interactions entre AppController et les services

```mermaid
flowchart LR
    subgraph SERVICES["Services"]
        direction TB
        SETTINGS_SVC["SettingsService"]
        SCHEDULER["PrayerScheduler"]
        CALCULATOR["PrayerTimeCalculator"]
        REMINDERS["ReminderService"]
        AUDIO["AudioService"]
        CONTENT["ContentService"]
        HIJRI["HijriCalendarService"]
        WEATHER["WeatherService"]
        LOCATION["PreciseLocationService"]
        GEOCODING["GeocodingService"]
    end

    subgraph CONTROLLER["AppController — coordination"]
        direction TB
        CONFIG["start() · settingsChanged()<br/>configuration des services"]
        TICK["onTick(snapshot)<br/>horaires · compte à rebours<br/>rappels · alertes"]
        PRAYER["onAdhan() · onIqama()<br/>événements de prière"]
        DAY["onDayChanged()<br/>dates · contenu du jour"]
        LOCATION_RESULT["résultat de localisation<br/>applyDetectedLocation()"]
        WEATHER_RESULT["WeatherService.Listener<br/>loading · updated · error"]
        DATE_CONTENT["updateDates()<br/>buildTickerMessages()"]
        ACTIONS["actions du menu<br/>localisation · météo · réglages"]
    end

    subgraph UI["Interface"]
        direction TB
        FRAME["MainFrame<br/>tableau de bord · alertes"]
        SETTINGS_UI["SettingsDialog<br/>onApply"]
        CITY_UI["CitySearchDialog<br/>ville choisie"]
    end

    CONFIG -->|"load() · save()"| SETTINGS_SVC
    SETTINGS_SVC -->|"AppSettings chargés"| CONFIG
    CONFIG -->|"crée avec AppSettings + calculateur"| SCHEDULER
    SCHEDULER -->|"calcule les horaires"| CALCULATOR
    CONFIG -->|"préférences audio"| AUDIO
    CONFIG -->|"règles de rappel"| REMINDERS
    CONFIG -->|"charge le contenu initial"| CONTENT
    CONTENT -->|"versets · hadiths · adhkâr"| CONFIG
    CONFIG -->|"décalage Hijri"| HIJRI
    SCHEDULER -->|"onTick(snapshot)"| TICK
    SCHEDULER -->|"onAdhan(prayer)"| PRAYER
    SCHEDULER -->|"onIqama(prayer)"| PRAYER
    SCHEDULER -->|"onDayChanged(date)"| DAY
    TICK -->|"check(heure, date, horaires)"| REMINDERS
    REMINDERS -->|"messages dus"| TICK
    TICK -->|"alertes personnalisées · Fajr · Jumu'a"| AUDIO
    TICK -->|"restaure le contenu hors période de prière"| CONTENT
    PRAYER -->|"play(Adhan / iqama), si activé"| AUDIO
    PRAYER -->|"getAdhkar() après l'Adhan"| CONTENT
    CONTENT -->|"liste d'adhkâr"| PRAYER
    DAY --> DATE_CONTENT
    DATE_CONTENT -->|"date · événements à calculer"| HIJRI
    HIJRI -->|"dates · fêtes · jours de jeûne"| DATE_CONTENT
    DATE_CONTENT -->|"verset du jour · annonces à charger"| CONTENT
    CONTENT -->|"éléments du jour"| DATE_CONTENT

    CONFIG -->|"localise au démarrage si aucun lieu"| LOCATION
    LOCATION -->|"callback Fix / échec"| LOCATION_RESULT
    LOCATION_RESULT -->|"persiste la localisation"| SETTINGS_SVC
    LOCATION_RESULT -->|"applique les nouveaux réglages"| CONFIG
    CONFIG -->|"refreshAsync(lat, lon) si météo activée + lieu connu"| WEATHER
    TICK -->|"refresh toutes les 30 min si météo activée + lieu connu"| WEATHER
    WEATHER -->|"callbacks loading · updated · error"| WEATHER_RESULT
    DAY -->|"actualise si activée + lieu connu"| WEATHER

    SETTINGS_UI -->|"settingsChanged()"| CONFIG
    CITY_UI -->|"onPick : persiste ville · settingsChanged()"| CONFIG
    FRAME --> ACTIONS
    ACTIONS -->|"Use my location"| LOCATION
    ACTIONS -->|"Search city"| CITY_UI
    ACTIONS -->|"Open settings"| SETTINGS_UI
    ACTIONS -->|"Refresh weather"| WEATHER
    ACTIONS -->|"Settings · température"| CONFIG
    CONFIG -->|"applique les réglages"| FRAME
    TICK -->|"horaires · compte à rebours · alertes"| FRAME
    PRAYER -->|"contenu des adhkâr"| FRAME
    DATE_CONTENT -->|"dates · ticker · verset du jour"| FRAME
    WEATHER_RESULT -->|"état et données météo"| FRAME

    GEOCODING -->|"recherche de villes"| CITY_UI

    classDef service fill:#173d35,stroke:#55c99a,color:#ffffff;
    classDef controller fill:#392d5c,stroke:#b8a2f5,color:#ffffff;
    classDef ui fill:#193b56,stroke:#71c7ec,color:#ffffff;

    class SETTINGS_SVC,SCHEDULER,CALCULATOR,REMINDERS,AUDIO,CONTENT,HIJRI,WEATHER,LOCATION,GEOCODING service;
    class CONFIG,TICK,PRAYER,DAY,LOCATION_RESULT,WEATHER_RESULT,DATE_CONTENT controller;
    class FRAME,SETTINGS_UI,CITY_UI ui;
```

La recherche de ville utilise `GeocodingService` dans `CitySearchDialog` ; le contrôleur reçoit la ville sélectionnée par callback.

### Sequence diagram: Weather refresh

```mermaid
sequenceDiagram
    actor Utilisateur
    participant MainFrame
    participant AppController
    participant WeatherService

    Utilisateur->>MainFrame: Clique sur « Actualiser la météo »
    MainFrame->>AppController: Transmet l'action
    AppController->>WeatherService: refreshAsync(latitude, longitude)
    WeatherService-->>AppController: onWeatherUpdated(données météo)
    AppController->>MainFrame: Affiche les nouvelles données
    MainFrame-->>Utilisateur: Météo actualisée
```

### Sequence diagram: Adhan at prayer time

Sequence from the prayer scheduler through the controller to the audio service:

![Adhan sequence: PrayerScheduler, AppController, and AudioService](docs/sequence-adhan.svg)

[Open the interactive diagram](docs/sequence-adhan.html).

```mermaid
sequenceDiagram
    autonumber

    participant PrayerScheduler as Planificateur
    participant AppController as Contrôleur
    participant AudioService as Service audio
    participant ContentService as Service de contenu
    participant MainFrame as Interface

    PrayerScheduler->>AppController: onAdhan(prière)

    alt Adhan désactivé dans les paramètres
        Note over AppController: L'événement est ignoré
    else Adhan activé
        alt C'est la prière de Fajr
            AppController->>AudioService: Joue l'Adhan de Fajr
        else Autre prière
            AppController->>AudioService: Joue l'Adhan standard
        end

        Note over AudioService: La lecture se fait en arrière-plan

        opt Des adhkar sont disponibles
            AppController->>ContentService: Récupère les adhkar
            ContentService-->>AppController: Liste des adhkar
            AppController->>MainFrame: Affiche les adhkar
        end
    end
```

### Detailed architecture

```mermaid
flowchart LR
    USER["Utilisateur / fidèles<br/>Mosquée · domicile · écran kiosque"]

    subgraph CLIENT["1. Application desktop — Java Swing (Vue)"]
        direction TB
        FRAME["MainFrame<br/>kiosque · F11 / ESC · CardLayout<br/>voile de prière · alerte 12 s"]
        SCREEN["TawkitScreen<br/>tableau de bord composite<br/>horloge · prières · météo · ticker"]
        PREVIEW["Aperçu des réglages<br/>TawkitScreen miniature"]
        RENDER["DashboardElement — Strategy<br/>fond · en-tête · dates · horloge<br/>compte à rebours · horaires · verset · pied"]
        SLIDES_UI["SlidesPanel<br/>texte · images · URL<br/>rotation entre les prières"]
        SETTINGS_UI["SettingsDialog<br/>8 rubriques · aperçu live<br/>import / export"]
        MONTHLY_UI["MonthlyTimesDialog<br/>tableau mensuel · dates hijri<br/>impression"]
        CITY_UI["CitySearchDialog<br/>recherche de ville<br/>coordonnées · drapeau"]
        MENU_UI["WeatherMenu<br/>météo · localisation<br/>réglages · plein écran · quitter"]
        THEME_UI["TawkitTheme · UiScale · Icons<br/>thèmes · polices Amiri<br/>high-DPI · icônes"]

        FRAME --> SCREEN
        FRAME --> SLIDES_UI
        SCREEN --> RENDER
        SETTINGS_UI --> PREVIEW
        PREVIEW --> RENDER
        RENDER --> THEME_UI
    end

    subgraph CONTROL["2. Démarrage et contrôle — MVC / Composition root"]
        direction TB
        MAIN["Main<br/>point d'entrée Java 21<br/>EDT · lock unique · gestion erreurs"]
        APP["AppController<br/>câble vue + services<br/>PrayerScheduler.Listener<br/>WeatherService.Listener"]
        HANDLERS["Actions utilisateur<br/>localiser · chercher une ville<br/>météo · réglages · quitter"]

        MAIN --> APP
        APP --> HANDLERS
    end

    subgraph SERVICES["3. Services métier"]
        direction TB
        SCHED["PrayerScheduler<br/>Timer Swing 1 s<br/>prochaine prière · adhan · iqama<br/>changement de jour"]
        CALC["PrayerTimeCalculator<br/>algorithme astronomique PrayTimes<br/>5 prières + Shuruq · hors ligne"]
        HIJRI["HijriCalendarService<br/>calendrier tabulaire<br/>Ramadan · fêtes · jeûne"]
        TZ["TimezoneCheck<br/>déduction UTC par coordonnées<br/>système · DST · longitude"]
        REMIND["ReminderService<br/>BEFORE · AFTER<br/>NISF · TULT"]
        AUDIO["AudioService + AdhanCatalog<br/>WAV / MP3 · volume<br/>231 adhan · audio par prière"]
        CONTENT["ContentService<br/>Coran · hadith · adhkar<br/>annonces · slides · verset du jour"]
        WEATHER["WeatherService<br/>conditions + prévisions 7 jours<br/>thread daemon · cache hors ligne"]
        CITY["CityService + CountryCodes<br/>130+ villes · recherche locale<br/>pays → code ISO"]
        GEO["GeoLocationService<br/>géolocalisation par IP"]
        PRECISE["PreciseLocationService<br/>GPS Windows → réseau<br/>reverse geocoding · fuseau"]
        GEOCODE["GeocodingService<br/>recherche mondiale de villes"]
        SETTINGS_SVC["SettingsService<br/>load · save · normalisation<br/>export · import"]
        I18N["Messages<br/>EN · FR · AR<br/>RTL et repli linguistique"]
        FORMAT["TimeText · TemperatureCurve<br/>formatage des heures<br/>interpolation des températures"]
    end

    subgraph MODELS["4. Modèle — données"]
        direction TB
        MSET["AppSettings<br/>langue · thème · audio<br/>iqama · rappels · affichage"]
        MLOC["Location<br/>ville · pays · latitude<br/>longitude · fuseau · ISO"]
        MPRAYER["DailyPrayerTimes · PrayerEntry<br/>PrayerType · CalculationMethod<br/>AsrMethod · IqamaSettings"]
        MWEATHER["WeatherData<br/>WeatherConditions<br/>WeatherDay · prévisions"]
        MCONTENT["ContentItem · Slide<br/>ContentType<br/>TEXT · IMAGE · URL"]
        MHIJRI["HijriDate<br/>HijriMonthNames"]
    end

    subgraph INFRA["5. Infrastructure transversale"]
        direction TB
        LOG["Log<br/>java.util.logging<br/>journal rotatif"]
        LOCK["SingleInstanceLock<br/>FileLock<br/>une seule instance kiosque"]
        TONE["ToneGenerator<br/>carillons synthétisés<br/>repli audio"]
    end

    subgraph STORAGE["6. Stockage local — dossier utilisateur"]
        direction TB
        CONF[("settings.properties<br/>configuration persistée<br/>exports / imports")]
        LOGS[("logs/tawkit0.log*<br/>journal rotatif")]
        LOCKF[("tawkit.lock<br/>verrou d'instance unique")]
        SLIDES[("slides/<br/>slides.txt · images JPG / PNG")]
        ENC[("audio personnalisé<br/>WAV / MP3 par prière")]
    end

    subgraph RES["7. Ressources embarquées — Classpath / JAR"]
        direction TB
        RDATA[("data/<br/>Coran · hadith · adhkar<br/>annonces · cities.csv")]
        RI18N[("i18n/<br/>messages_en / fr / ar")]
        RAUDIO[("assets/audio/<br/>231 MP3 + WAV<br/>catalog.txt · iqama · alertes")]
        RASSETS[("assets/<br/>polices Amiri · drapeaux<br/>fond · icône")]
    end

    subgraph EXT["8. APIs externes optionnelles"]
        direction TB
        METEO["Open-Meteo<br/>météo · géocodage"]
        IPWHO["ipwho.is<br/>géolocalisation IP"]
        BDCLOUD["BigDataCloud<br/>reverse geocoding"]
        TIMEAPI["timeapi.io<br/>fuseau par coordonnées"]
    end

    subgraph OS["9. Système et périphériques"]
        direction TB
        WINLOC["Windows.Devices.Geolocation<br/>PowerShell + WinRT<br/>GPS · Wi-Fi positioning"]
        AUDIODEV["Sortie audio<br/>javax.sound<br/>JLayer MP3"]
        PRINTER["Imprimante<br/>tableau mensuel"]
        FILES["Sélecteur de fichiers<br/>réglages · audio · fond"]
        WINSET["Paramètres Windows<br/>autorisation de localisation"]
    end

    subgraph QUALITY["10. Build, packaging et qualité"]
        direction TB
        BUILD["Maven · Java 21<br/>compilation · JAR<br/>JLayer 1.0.1"]
        TEST["JUnit 5 — 8 classes<br/>astronomie · hijri · fuseau<br/>météo · villes · géocodage<br/>réglages · catalogue audio"]
        PACKAGE["Scripts jpackage<br/>Windows · Linux<br/>JRE embarqué"]
    end

    USER -->|"consulte · configure"| FRAME

    MAIN -->|"crée"| FRAME
    MAIN -->|"instancie"| APP
    MAIN -->|"acquiert"| LOCK
    MAIN -.->|"mise à l'échelle HiDPI"| THEME_UI

    FRAME <-->|"état · callbacks sur EDT"| APP
    FRAME -.->|"ouvre"| SETTINGS_UI
    FRAME -.->|"ouvre"| MONTHLY_UI
    MENU_UI -->|"actions"| HANDLERS
    SETTINGS_UI -->|"onApply → settingsChanged"| APP
    CITY_UI -->|"ville choisie"| APP

    APP -->|"démarre · recalcule"| SCHED
    APP -->|"adhan · iqama · alertes"| AUDIO
    APP -->|"contenus · annonces · slides"| CONTENT
    APP -->|"dates hijri · événements"| HIJRI
    APP -->|"règles de rappel"| REMIND
    APP -->|"météo · refresh 30 min"| WEATHER
    APP -->|"charger · sauver"| SETTINGS_SVC
    APP -->|"localiser"| PRECISE
    APP -->|"recherche ville"| GEOCODE
    APP -->|"langue · libellés"| I18N
    APP -->|"drapeaux ISO"| CITY
    APP -->|"formatage heures"| FORMAT
    APP -->|"journal"| LOG
    APP -->|"aide permissions"| WINSET

    SCHED -.->|"TickSnapshot · onAdhan<br/>onIqama · onDayChanged"| APP
    WEATHER -.->|"loading · updated · error"| APP
    PRECISE -.->|"Fix · callbacks EDT"| APP

    SCHED -->|"date · coordonnées · UTC<br/>méthode · Asr"| CALC
    SCHED -->|"ajustements · iqama · Jumu'a"| MPRAYER
    SCHED --> MSET
    SCHED --> MLOC
    CALC -->|"heures brutes"| MPRAYER
    REMIND -->|"échéances"| MPRAYER

    HIJRI --> MHIJRI
    CONTENT --> RDATA
    CONTENT --> SLIDES
    CONTENT --> MCONTENT
    WEATHER --> METEO
    WEATHER -->|"dernières données en mémoire"| MWEATHER
    CITY --> RDATA
    CITY -->|"City → Location"| MLOC
    I18N --> RI18N
    SETTINGS_SVC --> CONF
    SETTINGS_SVC --> MSET
    RENDER -->|"interpolation températures"| FORMAT

    SETTINGS_UI -->|"save · export · import"| SETTINGS_SVC
    SETTINGS_UI -->|"sauvegarde / restauration"| FILES
    SETTINGS_UI -.->|"aperçu sonore"| AUDIO
    SETTINGS_UI -.->|"aperçu des horaires"| CALC
    SETTINGS_UI -.->|"aperçu hijri"| HIJRI

    AUDIO --> RAUDIO
    AUDIO --> ENC
    AUDIO --> AUDIODEV
    AUDIO -.->|"repli si fichier absent"| TONE

    PRECISE --> WINLOC
    PRECISE -.->|"repli réseau"| GEO
    PRECISE --> BDCLOUD
    PRECISE --> TIMEAPI
    PRECISE -->|"ville locale la plus proche"| CITY
    PRECISE -->|"repli fuseau"| TZ
    PRECISE -->|"fix enrichi"| MLOC
    GEO --> IPWHO
    GEO -->|"localisation IP"| MLOC
    GEOCODE --> METEO

    LOCK --> LOCKF
    LOG --> LOGS

    MONTHLY_UI --> CALC
    MONTHLY_UI --> HIJRI
    MONTHLY_UI --> PRINTER
    CITY_UI --> GEOCODE
    SLIDES_UI --> SLIDES
    THEME_UI --> RASSETS

    BUILD -->|"mvn test"| TEST
    BUILD -->|"JAR + dépendances"| PACKAGE
    PACKAGE -.->|".exe / .msi / .deb"| FRAME

    TEST -.->|"vérifie"| CALC
    TEST -.->|"vérifie"| HIJRI
    TEST -.->|"vérifie"| TZ
    TEST -.->|"vérifie"| MWEATHER
    TEST -.->|"vérifie"| CITY
    TEST -.->|"vérifie"| GEOCODE
    TEST -.->|"vérifie"| SETTINGS_SVC
    TEST -.->|"vérifie"| AUDIO

    classDef client fill:#17233f,stroke:#6fa7e8,color:#ffffff;
    classDef api fill:#241d38,stroke:#b4a8f5,color:#ffffff;
    classDef service fill:#132c27,stroke:#4cc38a,color:#ffffff;
    classDef model fill:#1c2a33,stroke:#7dc4e4,color:#ffffff;
    classDef infra fill:#26262b,stroke:#9aa0b4,color:#ffffff;
    classDef database fill:#302516,stroke:#f2b03d,color:#ffffff;
    classDef external fill:#3a1b1b,stroke:#ef7d7d,color:#ffffff;
    classDef os fill:#0f2c30,stroke:#5ad0e8,color:#ffffff;
    classDef test fill:#2f2030,stroke:#e08ad4,color:#ffffff;

    class USER,FRAME,SCREEN,PREVIEW,RENDER,SLIDES_UI,SETTINGS_UI,MONTHLY_UI,CITY_UI,MENU_UI,THEME_UI client;
    class MAIN,APP,HANDLERS api;
    class SCHED,CALC,HIJRI,TZ,REMIND,AUDIO,CONTENT,WEATHER,CITY,GEO,PRECISE,GEOCODE,SETTINGS_SVC,I18N,FORMAT service;
    class MSET,MLOC,MPRAYER,MWEATHER,MCONTENT,MHIJRI model;
    class LOG,LOCK,TONE infra;
    class CONF,LOGS,LOCKF,SLIDES,ENC,RDATA,RI18N,RAUDIO,RASSETS database;
    class METEO,IPWHO,BDCLOUD,TIMEAPI external;
    class WINLOC,AUDIODEV,PRINTER,FILES,WINSET os;
    class BUILD,TEST,PACKAGE test;

    linkStyle default stroke:#8a8fa3,stroke-width:2px,stroke-dasharray:9 5,stroke-dashoffset:900,animation: dash 25s linear infinite;
```

### Design patterns

```mermaid
flowchart LR
    subgraph ARCH["1. Architecture et coordination"]
        direction TB
        MVC["MVC<br/>MainFrame / TawkitScreen<br/>AppController · modèles"]
        MED["Mediator / Facade<br/>AppController<br/>centralise vue ↔ services"]
        DI["Composition Root + DI<br/>Main + AppController<br/>assemble les dépendances"]
    end

    subgraph STRUCT["2. Patterns de structure"]
        direction TB
        COMP["Composite<br/>TawkitScreen<br/>liste ordonnée de DashboardElement"]
        DEC["Decorator<br/>VolumeAudioDevice<br/>délègue à AudioDevice et ajoute le volume"]
    end

    subgraph BEHAV["3. Patterns de comportement"]
        direction TB
        STRAT["Strategy<br/>DashboardElement<br/>CalculationMethod · AsrMethod"]
        OBS["Observer<br/>PrayerScheduler.Listener<br/>WeatherService.Listener"]
        STATE["State<br/>PrayerScheduler.State<br/>HeaderLeftElement.WeatherState"]
        CMD["Command<br/>AbstractAction<br/>actions du menu"]
    end

    subgraph CREATE["4. Pattern de création"]
        direction TB
        FACTORY["Simple Factory<br/>Slide.parse<br/>crée TEXT · IMAGE · URL"]
    end

    DI -->|"construit"| MED
    MED <-->|"actions · état"| MVC

    MED -.->|"s'abonne"| OBS
    OBS -.->|"notifie"| MED
    MED -->|"réagit à"| STATE
    CMD -->|"déclenche"| MED

    COMP -->|"compose des stratégies"| STRAT

    classDef architecture fill:#241d38,stroke:#b4a8f5,color:#ffffff;
    classDef structural fill:#17233f,stroke:#6fa7e8,color:#ffffff;
    classDef behavioral fill:#132c27,stroke:#4cc38a,color:#ffffff;
    classDef creational fill:#302516,stroke:#f2b03d,color:#ffffff;

    class MVC,MED,DI architecture;
    class COMP,DEC structural;
    class STRAT,OBS,STATE,CMD behavioral;
    class FACTORY creational;

    linkStyle default stroke:#8a8fa3,stroke-width:2px,stroke-dasharray:9 5,stroke-dashoffset:900,animation: dash 25s linear infinite;
```

### MVC architecture and flow

```mermaid
flowchart LR
    USER["Utilisateur / fidèles"]

    subgraph VIEW["1. View — Java Swing"]
        direction TB
        FRAME["MainFrame<br/>fenêtre kiosque · menus · alertes"]
        SCREEN["TawkitScreen<br/>tableau de bord · rendu"]
        DIALOGS["Dialogues<br/>réglages · mensuel · villes · slides"]

        FRAME --> SCREEN
        FRAME --> DIALOGS
    end

    subgraph CONTROLLER["2. Controller — coordination MVC"]
        direction TB
        MAIN["Main<br/>démarrage · câblage initial"]
        APP["AppController<br/>actions · listeners · médiation"]

        MAIN -->|"start"| APP
    end

    subgraph SERVICES["3. Services métier — utilisés par le contrôleur"]
        direction TB
        SCHED["PrayerScheduler<br/>ticks · adhan · iqama"]
        BUSINESS["Autres services<br/>météo · audio · contenu<br/>localisation · réglages"]
    end

    subgraph MODEL["4. Model — état et données"]
        direction TB
        SETTINGS["AppSettings<br/>configuration de l'application"]
        DOMAIN["Données métier<br/>Location · DailyPrayerTimes<br/>WeatherData · ContentItem · HijriDate"]
    end

    USER -->|"1. action utilisateur"| VIEW
    VIEW -->|"2. callback Swing"| APP
    APP -->|"3. orchestration"| SERVICES
    SERVICES -.->|"4. événements · résultats"| APP
    APP <-->|"5. lit · met à jour"| MODEL
    APP -.->|"6. nouvel état à afficher"| VIEW
    VIEW -->|"7. rendu"| USER

    classDef client fill:#17233f,stroke:#6fa7e8,color:#ffffff;
    classDef api fill:#241d38,stroke:#b4a8f5,color:#ffffff;
    classDef service fill:#132c27,stroke:#4cc38a,color:#ffffff;
    classDef model fill:#1c2a33,stroke:#7dc4e4,color:#ffffff;

    class USER,FRAME,SCREEN,DIALOGS client;
    class MAIN,APP api;
    class SCHED,BUSINESS service;
    class SETTINGS,DOMAIN model;

    linkStyle default stroke:#8a8fa3,stroke-width:2px,stroke-dasharray:9 5,stroke-dashoffset:900,animation: dash 25s linear infinite;
```

## Team

Oussama, Amine, Oumayma & Karim — Java Swing course project.

Free as in free. Not for sale, like Tawkit.
