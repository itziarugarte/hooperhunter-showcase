<p align="center">
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 8" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/React_Native-0.81-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native" />
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Expo-54-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/SQL_Server-EF_Core_9-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/Stripe-Payments-635BFF?style=for-the-badge&logo=stripe&logoColor=white" alt="Stripe" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
</p>

# 🏀 HooperHunter

**The all-in-one platform connecting basketball players, coaches, and clubs worldwide.**

> ⚠️ **This is a showcase repository.** The source code is private. This repo exists to document the project's scope, architecture, and technical decisions. If you'd like a walkthrough or a demo, feel free to reach out.

🔗 **[Website](https://www.hooperhunter.com/en/)** · **[Platform](https://app.hooperhunter.com/login)** · **[Built by @itziarugarte](https://itziarugarte.com)**

---

## 🔭 Overview

HooperHunter is a full-stack basketball talent management ecosystem — solo-built from scratch. It helps players showcase their skills, coaches discover talent, and clubs manage their operations from a single, unified platform.

**Live with 80+ users from 20+ countries in its first month.**

| User Type | What They Get |
|-----------|---------------|
| **🏀 Players** | Profile creation, stat tracking, highlight videos, game logs, rankings, and visibility to scouts |
| **🧑‍🏫 Coaches** | Talent discovery, team management, game notes, and advanced scouting tools |
| **🏢 Clubs** | Organization management, camp hosting, Stripe-powered billing, and opportunity postings |

The project is composed of **4 independently deployable applications** sharing a common backend API.

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENTS                              │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐ │
│  │  Frontend   │  │  Backoffice │  │  Mobile App          │ │
│  │  React 19   │  │  React 19   │  │  Expo + React Native │ │
│  │  Vite 6     │  │  Vite 6     │  │  iOS & Android       │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬───────────┘ │
│         │                │                     │            │
└─────────┼────────────────┼─────────────────────┼────────────┘
          │                │                     │
          ▼                ▼                     ▼
┌─────────────────────────────────────────────────────────────┐
│                    BACKEND API                              │
│                ASP.NET Core 8.0                             │
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────┐   │
│  │ Auth     │ │ Billing  │ │ Real-    │ │ University    │   │
│  │ JWT+2FA  │ │ Stripe   │ │ time     │ │ Scraper       │   │
│  │ Google   │ │ Connect  │ │ SignalR  │ │ HtmlAgility   │   │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────┘   │
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────┐   │
│  │ Email    │ │ Images   │ │ Notifs   │ │ Analytics     │   │
│  │ SMTP     │ │ Sharp    │ │ Push     │ │ Metrics       │   │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────┘   │
│                         │                                   │
└─────────────────────────┼───────────────────────────────────┘
                          ▼
              ┌───────────────────────┐
              │    SQL Server         │
              │    EF Core 9          │
              └───────────────────────┘
```

---

## 🛠 Tech Stack

### Backend
| Technology | Purpose |
|-----------|---------|
| **ASP.NET Core 8.0** | REST API framework |
| **Entity Framework Core 9** | ORM & database migrations |
| **SQL Server** | Primary database |
| **JWT + BCrypt + OTP.NET** | Auth, password hashing & 2FA |
| **Google.Apis.Auth** | Google OAuth sign-in |
| **Stripe.NET** | Payment processing & Connect |
| **SignalR** | Real-time WebSocket communication |
| **FluentValidation** | Request validation |
| **HtmlAgilityPack** | University roster web scraping |
| **SixLabors.ImageSharp** | Server-side image processing |

### Frontend (Web App)
| Technology | Purpose |
|-----------|---------|
| **React 19 + TypeScript 5.8** | UI framework |
| **Vite 6** | Build tooling & dev server |
| **TanStack Query + Table** | Data fetching & tables |
| **Bootstrap 5 + SASS** | Styling |
| **Recharts + ApexCharts** | Data visualization |
| **Stripe.js** | Client-side payments |
| **react-intl** | Internationalization |

### Backoffice (Admin Panel)
| Technology | Purpose |
|-----------|---------|
| **React 19 + TypeScript 5.8** | Admin panel UI |
| **TanStack Query + Table** | Data management |
| **react-simple-maps + D3** | Geographic visualizations |
| **Recharts** | Admin analytics & charts |

### Mobile (iOS & Android)
| Technology | Purpose |
|-----------|---------|
| **Expo 54 + React Native 0.81** | Cross-platform mobile |
| **NativeWind + Tailwind** | Utility-first styling |
| **Zustand** | State management |
| **Stripe React Native** | In-app payments |
| **RevenueCat** | Subscription management |
| **react-native-maps** | Map integration |
| **i18next** | Internationalization |
| **expo-notifications** | Push notifications |

---

## 📁 Project Structure

```
HooperHunter/
│
├── backend/                    # .NET API server
│   └── HooperHunter.Api/
│       ├── Controllers/        # 69 API controllers
│       ├── Models/             # Entity & DTO models
│       ├── Services/           # Business logic layer (37+ services)
│       ├── Hubs/               # SignalR real-time hubs
│       ├── Authorization/      # Auth policies & handlers
│       └── Data/               # EF Core DbContext & migrations
│
├── frontend/                   # Player/Coach/Club web app
│   └── src/
│       ├── features/           # Feature-based modules (player, coach, club...)
│       ├── app/                # Routing & layouts
│       └── components/         # Shared UI components
│
├── backoffice/                 # Admin dashboard
│   └── src/
│       └── pages/              # Dashboard, CRM, Scouting, Marketing, Ops...
│
└── mobile/                     # iOS & Android app (Expo)
    ├── app/                    # Screens (file-based routing)
    ├── components/             # Reusable components
    ├── hooks/                  # Custom React hooks
    └── lib/                    # API layer, auth, Stripe, storage
```

---

## ✨ Key Features

### For Players
- 📊 **Stat Tracking & Rankings** — Log games, track PPG/RPG/APG, compete in leaderboards
- 🎬 **Highlight Videos** — Upload and manage basketball highlights
- 🔍 **Discoverability** — Get found by coaches and clubs through the talent network
- 📈 **Profile Analytics** — See who's viewing your profile and engagement metrics

### For Coaches
- 🔭 **Scouting Tools** — Search and filter players by position, height, location, stats
- 📋 **Talent Lists** — Save and organize players into custom watchlists
- 📝 **Game Notes** — Record observations and coaching notes per game
- 🏫 **University Scraping** — Import rosters directly from university websites

### For Clubs
- 🏕 **Camp Management** — Create and manage basketball camps with Stripe payments
- 💰 **Stripe Connect** — Receive payments directly via connected Stripe accounts
- 📢 **Opportunity Postings** — Publish tryouts, scholarships, and camp opportunities

### Platform-Wide
- 🔒 **Security** — JWT auth, 2FA via email, Google OAuth, guardian approval for minors
- 🌍 **Internationalization** — Multi-language support (ES/EN)
- 💳 **Subscription Billing** — Tiered plans via Stripe and RevenueCat
- 🔔 **Real-Time** — Live updates via SignalR and push notifications
- 📱 **Cross-Platform** — Web, iOS, and Android
- 📬 **CRM & Marketing** — Built-in lead management and email campaigns
- 🏢 **Backoffice Suite** — Full admin panel with analytics, user management, and support

---

## 🔌 API Overview

The backend exposes **69 controllers** organized into these domains:

| Domain | Description |
|--------|-------------|
| **Auth** | Multi-strategy authentication (JWT, Google OAuth, 2FA) |
| **Players** | Profiles, stats, videos, game logs, rankings |
| **Coaches** | Profiles, teams, game notes, scouting |
| **Clubs** | Profiles, camps, Stripe Connect billing |
| **Opportunities** | Tryouts, scholarships, camp postings |
| **Social** | Posts, connections, community directory |
| **Billing** | Stripe subscriptions, webhooks, plans |
| **Scouting** | Search engine, recommendations, saved talent |
| **Backoffice** | User management, CRM, metrics, support |
| **Notifications** | Push & in-app notification system |

---

## 🔢 By the Numbers

| Metric | Value |
|--------|-------|
| Active users | 80+ |
| Countries | 20+ |
| API controllers | 69 |
| Backend services | 37+ |
| Client applications | 4 (web, mobile, backoffice, API) |
| Developer | 1 (solo-built) |

---

## 📄 License

This project is proprietary. All rights reserved.  
Source code is not publicly available. For demo requests or technical discussions, reach out via [itziarugarte.com](https://itziarugarte.com).

---

<p align="center">
  Built with 🧡 by <a href="https://github.com/itziarugarte">@itziarugarte</a>
</p>
