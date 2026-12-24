# Emirat Travel

**A website with an admin panel for the travel agency Emirat Travel in Chisinau, Moldova.**

Visitors browse destinations, switch between three languages and request a call back. Agency staff manage destinations, photos, prices, reviews and call requests in the admin panel.

The project was built by a student team as a university internship in 2023.

> [!IMPORTANT]
> The complete version of the site is in the [`Newbranch`](https://github.com/DmitriiBartash/Wlpj/tree/Newbranch) branch, and this README describes it. The default branch holds an earlier version with unresolved merge conflicts.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Branches](#branches)
- [Limitations](#limitations)
- [Team](#team)

## Features

**Website**
- Responsive landing page with a video header, animations, company facts, reviews and a map.
- Destination slider that loads a country's photos, price and included services without reloading the page.
- Interface in Russian, English and Romanian, switched on the client side.
- Call-back form with name and phone validation.

**Admin panel**
- Sign-in for agency staff.
- Destinations: names in three languages, price, currency and included services.
- Photo upload and removal for each destination.
- Reviews: add, edit and delete.
- Call-back requests: view and delete.

**Security**
- Cookie authentication with `HttpOnly`, `Secure` and `SameSite=Strict`.
- Password verification with BCrypt.
- Rate limits on sign-in attempts and call-back requests.

## How it works

```mermaid
flowchart LR
    V["Visitor"] --> H["HomeController"]
    A["Agency staff"] --> L["LoginController"]
    L -->|"auth cookie"| P["Admin47Controller"]
    H --> E["Entity Framework Core"]
    P --> E
    E --> D[("SQLite")]
    P --> I["wwwroot/content<br/>photos"]
```

The server renders pages with Razor. When a visitor chooses a country, jQuery requests a partial view and replaces only the slider.

## Tech stack

| Area | Technologies |
|---|---|
| Backend | ASP.NET Core MVC (.NET 7), Entity Framework Core 7 |
| Database | SQLite |
| Frontend | Razor, HTML, CSS, JavaScript, jQuery, Slick |
| Security | Cookie authentication, BCrypt.Net, ASP.NET Core rate limiting |
| Assets and deployment | WebOptimizer, Docker |

## Getting started

### Requirements

- [.NET 7 SDK](https://dotnet.microsoft.com/download/dotnet/7.0)
- EF Core command-line tools, only to create a new database

### Run the site

```bash
git clone --branch Newbranch https://github.com/DmitriiBartash/Wlpj.git
cd Wlpj
dotnet dev-certs https --trust
dotnet run --urls "https://localhost:5001;http://localhost:5000"
```

Open `https://localhost:5001`. The site redirects HTTP requests to port 5001, so keep this port when you change the addresses.

The connection string is in `appsettings.json` and points to the SQLite file `test.db`. To create an empty database, change the file name in the connection string and apply the migrations:

```bash
dotnet tool install --global dotnet-ef --version 7.0.11
dotnet ef database update
```

## Project structure

```text
Wlpj/
├── Controllers/    Home page, sign-in and admin panel
├── Data/           Entity Framework Core context
├── Migrations/     Database migrations
├── Models/         Entities and view models
├── Utils/          Country data, language codes and icons
├── Views/          Razor pages: Home, Admin47, Login
├── wwwroot/        Styles, scripts, fonts, photos and video
└── Program.cs      Services and middleware
```

## Branches

| Branch | Contents |
|---|---|
| `Newbranch` | Complete version of the site |
| `Main_final_project` | Earlier version, default branch |
| `Nikita_branch`, `Dima_branch`, `Alex_branch` | Individual work of the team members |
| `Admin_countries`, `swiper` | Early drafts of the admin panel and the slider |

## Limitations

- .NET 7 is no longer supported by Microsoft; the project should be moved to a current version before production use.
- The project has no automated tests.

## Team

- [Dmitrii Bartash](https://github.com/DmitriiBartash)
- [Nichita Reznicenco](https://github.com/NichitaReznicenco): frontend, including page layout, the admin panel interface and the country slider
- [Rtiscev](https://github.com/Rtiscev)
