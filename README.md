<div align="center">

<img src="assets/icon.png" alt="Roamer app icon" width="128" height="128" />

# Roamer

**Past moments at the places they happened.**

A private, map-first iOS app for your friends. Drop photo and video pins on a shared world map. No feed, no algorithm, no follower counts, no real-time tracking.

![Platform](https://img.shields.io/badge/platform-iOS-black?logo=apple)
![Expo](https://img.shields.io/badge/Expo-SDK%2054-000020?logo=expo)
![React Native](https://img.shields.io/badge/React%20Native-0.81-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostGIS-3ECF8E?logo=supabase&logoColor=white)
![Mapbox](https://img.shields.io/badge/Mapbox-GL-000000?logo=mapbox)
![Swift](https://img.shields.io/badge/Swift-native%20modules-F05138?logo=swift&logoColor=white)

</div>

> This repository is a showcase. The app's source code is private.

---

## Screenshots

<p align="center">
  <img src="assets/screenshots/map.png" alt="Home map with friends toggle and capture button" width="30%" />
  &nbsp;
  <img src="assets/screenshots/profile.png" alt="Profile with stats, atlas preview, and adventures" width="30%" />
  &nbsp;
  <img src="assets/screenshots/atlas.png" alt="Your Atlas: clustered photo pins on a world map" width="30%" />
</p>

<p align="center">
  <sub><b>Home map</b>: friends' pins on one shared map &nbsp;·&nbsp; <b>Profile</b>: pins, places, days and adventures &nbsp;·&nbsp; <b>Your Atlas</b>: every pin you've dropped</sub>
</p>

---

## What it does

- **A map, not a feed.** The home screen is a world map. Friends' moments show up as photo pins in each friend's own accent color, and they cluster as you zoom out.
- **Capture and drop.** Take a photo or video (including front and back cameras at once), or pick one from your camera roll. Choose a frame, confirm the place, add a tag and caption. The thumbnail uploads first, so the pin is on the map right away.
- **Quiet reactions.** React with an emoji or a small selfie photo. No like counts anywhere.
- **Your Atlas.** Every pin you've dropped, as a map or a grid, with pin, place and day totals.
- **Profile.** Adventures (pins by type: campsite, café, beach, …), favourite pins, posting streaks and a territory title.
- **Friends.** Find friends through your contacts, send requests, accept or block, and view a friend's own atlas.
- **Privacy built in.** Per-pin precision (exact, neighborhood or city), blackout zones around places like home, and ghost mode. Location is only read when you drop a pin, never in the background.
- **Safety.** Reporting, blocking, a word filter on captions and names, and an admin moderation dashboard. Deleting your account really deletes everything.
- **Light and dark themes.** Map controls stay dark so they're readable over the map.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| **App** | React Native 0.81 (New Architecture) · React 19 · Expo SDK 54 · TypeScript (strict) |
| **Navigation** | Expo Router 6 (file-based) |
| **Maps** | Mapbox via `@rnmapbox/maps` (Outdoors style) · `supercluster` for pin clustering |
| **State** | Zustand 5 (one store per domain: auth, map, pins, friends, uploads, theme) |
| **Data** | TanStack Query v5 · Supabase JS client · Zod 4 for every payload |
| **UI & motion** | Reanimated 4 · Gesture Handler · `@gorhom/bottom-sheet` · `expo-blur` · Rive mascot · Lucide icons · `react-native-svg` |
| **Media** | `expo-camera` · `expo-image-picker` · `expo-media-library` · `expo-video-thumbnails` · `expo-image-manipulator` · `expo-av` |
| **Custom native modules (Swift)** | `roamers-multi-cam`: front and back cameras at once with `AVCaptureMultiCamSession` · `roamers-video`: on-device video compression |
| **Auth** | Supabase Auth · Sign in with Apple · Google Sign-In · tokens in `expo-secure-store` (Keychain) |
| **Backend** | Supabase: PostgreSQL + PostGIS, Row Level Security, Realtime, Storage, `pg_net` |
| **Edge Functions (Deno)** | `push-fanout` · `admin-actions` · `delete-account` |
| **Notifications** | `expo-notifications` → Expo Push → APNs |
| **Admin dashboard** | React 18 + Vite + React Router (users, pins, reports) |
| **Observability** | Sentry (with a PII-scrubbing check) · PostHog (with opt-out) |
| **Build & ship** | EAS Build · TestFlight · App Store |
| **Typography** | Space Grotesk (display) · Inter (body) · JetBrains Mono (coordinates, timestamps) |

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["📱 iOS app (Expo / React Native)"]
        UI["Screens<br/>(Expo Router)"]
        Stores["Zustand stores"]
        Query["TanStack Query"]
        Map["Mapbox + supercluster"]
        Native["Swift modules<br/>multi-cam · video compression"]
        UI --> Stores
        UI --> Query
        UI --> Map
        UI --> Native
    end

    subgraph Supabase["🟢 Supabase"]
        Auth["Auth<br/>Apple · Google"]
        DB[("PostgreSQL + PostGIS<br/>RLS on every table")]
        RT["Realtime"]
        Storage["Storage<br/>thumbnails · video"]
        Push["push-fanout"]
        AdminFn["admin-actions"]
        Del["delete-account"]
    end

    APNs["🔔 Expo Push → APNs"]
    Admin["🛠️ Admin dashboard<br/>React + Vite"]
    Obs["📊 Sentry · PostHog"]

    UI --> Auth
    Query -->|"queries + RPCs"| DB
    Query -->|"upload media"| Storage
    DB -->|"broadcast"| RT
    RT -->|"new pins · reactions"| Stores
    DB -->|"triggers via pg_net"| Push
    Push --> APNs
    Admin -->|"JWT"| AdminFn
    AdminFn --> DB
    UI --> Del
    Del --> DB
    Client -.-> Obs
```

### Dropping a pin

The thumbnail goes up before the video, so the pin is on the map straight away. Privacy and safety rules run inside the database, so they can't be skipped.

```mermaid
sequenceDiagram
    actor U as User
    participant App as iOS app
    participant S as Storage
    participant DB as Postgres + PostGIS
    participant RT as Realtime
    participant P as push-fanout
    participant F as Friends

    U->>App: Capture or pick photo/video
    U->>App: Frame · place · precision · tag · caption
    App->>App: Compress video on device (Swift)
    App->>S: Upload thumbnail
    App->>DB: INSERT pin
    Note over DB: Triggers: word filter, daily limit,<br/>precision fuzzing, geohash
    DB-->>RT: Broadcast new pin
    RT-->>F: Pin drops onto friends' maps
    Note over F: Hidden if inside a blackout zone<br/>or the author is in ghost mode
    DB-)P: Push via pg_net
    P-)F: Notification
    App-)S: Upload video (background)
    App-->>U: Success celebration 🎉
```

### Onboarding

```mermaid
flowchart LR
    A[Welcome] --> B{Sign in}
    B -->|Apple| C[Profile]
    B -->|Google| C
    C --> D[Pick accent color] --> E[Permissions] --> F[Find friends<br/>from contacts] --> G[Map tutorial] --> H((First pin))
```

### App navigation

```mermaid
flowchart TD
    Nav["Floating nav bar"] --> Home["🗺️ Map<br/>friends' pins"]
    Nav --> Capture["➕ Capture"]
    Nav --> You["👤 You"]
    Capture --> Cam["Camera<br/>single or dual"] --> Frame["Frame"] --> Loc["Place + precision"] --> Det["Tag & caption"]
    Home --> Pin["Pin sheet<br/>half → full screen"]
    Pin --> React["Reactions"]
    Pin --> Report["Report"]
    You --> Atlas["Your Atlas<br/>map · grid"]
    You --> Edit["Edit profile"]
    You --> Friends["Friends"] --> FP["Friend profile + atlas"]
    You --> Settings["Settings"] --> Blackout["Blackout zones"]
```

---

## Data model

```mermaid
erDiagram
    profiles ||--o{ pins : drops
    profiles ||--o{ friendships : has
    profiles ||--o{ reactions : leaves
    pins     ||--o{ reactions : receives
    profiles ||--o{ blackout_zones : defines
    profiles ||--o{ device_push_tokens : registers
    profiles ||--o{ reports : files
    pins     ||--o{ reports : "can be reported"

    profiles {
        uuid id PK
        text username
        text accent_color
        bool ghost_mode
        enum default_precision
    }
    pins {
        uuid id PK
        uuid author_id FK
        geography point "true location, never exposed"
        geography fuzzed_point "set by trigger"
        enum precision
        text geohash
        enum tag
        text caption
    }
    friendships {
        uuid requester_id FK
        uuid addressee_id FK
        enum status
    }
    reactions {
        uuid pin_id FK
        uuid user_id FK
        text emoji
        text media_path
    }
    blackout_zones {
        uuid user_id FK
        geography center
        float radius_m
    }
    reports {
        uuid reporter_id FK
        uuid target_pin_id FK
        enum reason
        enum status
    }
```

---

## Engineering highlights

- **The true location never leaves the database.** Each pin stores its real point plus a fuzzed one, set by a trigger from the precision you chose. Friends only ever read the fuzzed point.
- **Rules live in Postgres.** Row Level Security controls every read and write. The word filter and daily pin limit are triggers, and blackout zones and ghost mode are applied in the functions friends read pins through, so calling the API directly can't get around them.
- **Contact discovery stores nothing.** Email addresses are hashed with SHA-256 on the phone, and the server only matches hashes. It never keeps a list of who knows whom.
- **Push without a service-role key.** Database triggers work out who to notify and call `push-fanout` through `pg_net`. The function itself has no database access.
- **Native modules fail safely.** The Swift modules are loaded only when the app build includes them. On older builds, those features switch off instead of crashing the screen.
- **App Store ready.** In-app account deletion, reporting, blocking, a content filter and a moderation dashboard, as App Review requires for apps with user content.

### Palette

| Token | Hex | Use |
| --- | --- | --- |
| Accent | `#1D9E75` | Buttons, active states, brand |
| Accent glow | `#4ADE80` | Pulse rings, live badges |
| Base | `#060F08` | Dark background |
| Surface | `#0D1A0F` | Cards, sheets |
| Elevated | `#131F15` | Inputs, overlays |

---

<div align="center">
<sub>Built by <a href="https://github.com/Bouckley">@Bouckley</a> · All rights reserved</sub>
</div>
