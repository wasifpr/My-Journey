# MyJourney — Cross-Platform Travel Journal App

> **BSc IT final-year project, Rizvi College, University of Mumbai, 2020 — not published to app stores.**
> Built with Microsoft Xamarin.Forms: one C#/XAML codebase running on Android and iOS, backed by Azure cloud services with offline sync.

![Login](screenshots/01-login.jpg) ![Map](screenshots/06-map-ios.png) ![Profile](screenshots/07-profile-by-venue.png)

## The problem

We visit places and forget the details that matter later — where exactly we went, what we liked, what we learned. Photos alone don't capture location context or personal experience. MyJourney is a private travel journal: log a visited venue, write your experience, and relive it later on a map — synced to the cloud so your memories are available on any device, on either mobile OS.

## Features

- **Login / Register** — email + password authentication validated against Azure cloud
- **History tab** — chronological list of saved journey experiences; add, edit and delete entries
- **Nearby venues** — uses device location coordinates with the **Foursquare API** to suggest nearby venues (with distance) when writing a new experience
- **Write & save experience** — pick a venue, write your experience, save it to the cloud ("Experience successfully inserted")
- **Map tab** — visited places shown as pins on **Google Maps**
- **Profile tab** — post count and experiences grouped/filtered by venue type (e.g. Electronics Store, Building, Trail, Corporate Amenity)
- **Offline-first sync** — local SQLite store syncs with Azure when connectivity returns, so entries aren't lost offline
- **Cross-platform** — single Xamarin.Forms codebase for Android and iOS

Planned future work at the time (not implemented): photos attached to experiences, sharing/liking other users' venue experiences, search, and a companion website reading the same cloud data.

## Screenshots

| Login | History | Nearby venues |
|---|---|---|
| ![Login](screenshots/01-login.jpg) | ![History](screenshots/02-history.png) | ![Venues](screenshots/03-write-experience-nearby-venues.png) |

| Saved | History updated | Map (iOS) |
|---|---|---|
| ![Saved](screenshots/04-experience-saved.png) | ![Updated](screenshots/05-history-updated.png) | ![Map](screenshots/06-map-ios.png) |

| Profile by venue | Data flow | Use case |
|---|---|---|
| ![Profile](screenshots/07-profile-by-venue.png) | ![DFD](screenshots/08-data-flow-diagram.png) | ![Use case](screenshots/09-use-case-diagram.png) |

Full slide deck (recreated from the original project presentation, personal details removed): [`docs/MyJourney-presentation.pdf`](docs/MyJourney-presentation.pdf)

## Architecture

```mermaid
flowchart TD
    subgraph App["Xamarin.Forms app (Android + iOS, one codebase)"]
        V["Views (XAML)<br/>Login · History · Map · Profile"]
        VM["ViewModels (C#)<br/>MVVM + data binding + Commands"]
        M["Models<br/>Post · Users"]
        V <--> VM <--> M
        DB[("SQLite local store<br/>offline sync")]
        M <--> DB
    end
    subgraph Cloud["Microsoft Azure"]
        AMS["Azure Mobile Services<br/>myjourneys.azurewebsites.net"]
        SQL[("Azure SQL Database")]
        AMS <--> SQL
    end
    FS["Foursquare API<br/>nearby venues"]
    GM["Google Maps<br/>map + pins"]
    GPS["Device GPS"]
    DB <-->|"IMobileServiceSyncTable sync"| AMS
    VM --> FS
    V --> GM
    GPS --> VM
```

The app follows **MVVM**: XAML views bind to C# ViewModels (e.g. `HomeVM`, `MainVM`), commands such as `LoginCommand` handle user actions, and models (`Post`, `Users`) are persisted through Azure Mobile Services' sync table backed by a local SQLite store (`MobileServiceSQLiteStore`) for offline use.

## Tech stack

| Layer | Technology |
|---|---|
| Mobile UI | Xamarin.Forms (XAML), TabbedPage (History / Map / Profile) |
| Language / pattern | C#, MVVM, data binding, `ICommand` |
| IDE | Microsoft Visual Studio |
| Backend | Microsoft Azure Mobile Services |
| Cloud database | Azure SQL Database |
| Offline storage | SQLite (`MobileServiceSQLiteStore`, sync tables) |
| Venue data | Foursquare API (venues/search by latitude/longitude) |
| Maps | Google Maps |
| Platforms | Android + iOS from one shared codebase |

## Code excerpts

Original source was not retained in full; the excerpts below survive in the project presentation and are reproduced in [`docs/CODE-EXCERPTS.md`](docs/CODE-EXCERPTS.md):

- `App.xaml.cs` — Azure Mobile Services client + SQLite offline-sync initialisation
- `Home.xaml` — TabbedPage with History / Map / Profile tabs
- `Home.xaml.cs` — ViewModel binding (`HomeVM`)

## What I learned

- Building one cross-platform app for Android and iOS with Xamarin.Forms and XAML data binding
- MVVM architecture in practice — separating Views, ViewModels and Models to keep code manageable
- Cloud-backed mobile development on Azure: Mobile Services, Azure SQL, and designing for offline-first sync with SQLite
- Consuming third-party REST APIs (Foursquare) and mapping SDKs (Google Maps) with real device location
- End-to-end project delivery: requirements, ER/use-case/activity diagrams, UI design, test cases and documentation

## Modernisation path (2026)

Xamarin.Forms reached end of support in May 2024; the natural successor is **.NET MAUI**. A modern rebuild would:

1. Migrate the UI to .NET MAUI (XAML carries over; handlers replace renderers) targeting current Android/iOS
2. Replace Azure Mobile Services (retired) with Azure App Service / Azure Functions + Azure SQL, or a lightweight API with EF Core
3. Keep offline-first with SQLite + a sync layer (e.g. Datasync) and secure auth (Microsoft Entra ID / social login)
4. Swap Foursquare v2 for Foursquare Places API (or Google Places), with API keys in secure storage — never in source
5. Add photo attachments (Azure Blob Storage), sharing, and AI features such as automatic trip summaries

## Author

**Mohammed Wasif Farooqui** — Product Specialist (MEA), Business Applications & AI Automation, Dubai
LinkedIn: [linkedin.com/in/wasifpr](https://www.linkedin.com/in/wasifpr)

*BSc IT final-year project, Rizvi College of Arts, Science and Commerce (University of Mumbai), 2020. Academic project — not published to app stores and not a commercial product.*
