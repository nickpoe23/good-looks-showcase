<img width="640" height="204" alt="logo_v1" src="https://github.com/user-attachments/assets/e4e9bbbf-aa0f-46a6-a171-2f974517d765" />

**PREPARE TO MOG...**

Good Looks is a mobile app that matches your desired look with nearby hair stylists. You don't have to scroll through salons and guess from star
ratings. You upload an inspiration photo and the app finds nearby professionals whose past work
looks most like it.

> **Status:** in active development, launching first in New York City. Not yet publicly
> available. The source code is private.
> This repository has only this overview.

---

## How it works

1. **Upload a photo.** Add one inspiration photo showing your desired hairstyle.
2. **Get ranked matches nearby.** The app compares your photos with the portfolio work of
   nearby stylists and returns the closest matches, ranked and pinned on a map.
3. **Browse and get in touch.** Open a vendor's profile to see its portfolio, stylists and
   contact details. You can also explore every vendor on the map.
4. **Book and prepare to mog.** Book through the business's own website or contact them directly, then prepare to mog. Booking inside the app is planned.

Businesses don't have to sign up before they appear. Listings are created from open business
data, and owners can **claim** their listing in the app (under "For businesses") to manage it,
or **remove** it (removing needs no account).

## Features

| | Today | Planned |
| --- | --- | --- |
| **Photo match** | Category plus inspiration photos, search radius, ranked matches on the map | Better ranking from attributes such as hair length, cut, texture and color; calibrated match scores; prompting a hairstyle on a photo of yourself |
| **Map and profiles** | Nearby businesses on a custom dark map, real portfolio photos, stylist profiles | Availability on profiles |
| **For businesses** | Claim with phone verification, edit the profile, add stylists, remove the listing | Upload photos yourself |
| **Opt-out** | Remove a listing on the web without an app or an account | |
| **Booking** | Hands off to the business's own website | In-app booking, calendar sync, push confirmations |
| **Search** | Owners find their listing by name or postcode | Customer search by service, style or name |

<img width="38" height="69" alt="woman" src="https://github.com/user-attachments/assets/eb838bc5-42f1-42ef-8b08-b52b911c1ac3" />  Good Looks is free for both customers and businesses, and claiming a listing costs nothing.

## Architecture

```mermaid
flowchart LR
  subgraph clients["Clients"]
    app["Mobile app<br/>React Native + Expo"]
    web["Opt-out pages<br/>Next.js"]
  end

  subgraph supabase["Supabase (self-hosted)"]
    fn["Edge Functions"]
    db[("Postgres<br/>PostGIS + pgvector")]
    storage[("Storage")]
  end

  match["Match service<br/>FastAPI + OpenCLIP"]
  jobs["Background jobs<br/>Python"]

  app -- "reads (RLS)" --> db
  app -- "read photos" --> storage
  app -- "photo match, claims, edits" --> fn
  web -- "opt-out" --> fn
  fn -- "embed photos" --> match
  fn -- "search, status changes" --> db
  jobs -- "listings, AI drafts, photos" --> db
  jobs -- "store photos" --> storage
  jobs -- "screen photos" --> match
```

### Photo match

- On the phone, the app shrinks the inspiration photos and sends them to an Edge Function.
- A small internal service turns each photo into a 512-dimension
  [OpenCLIP](https://github.com/mlfoundations/open_clip) embedding. It is stateless: user
  photos stay in memory for the request only and are never stored or logged.
- Postgres does the search. pgvector ranks portfolio photos by visual similarity and PostGIS
  limits them to the search area. Each shop counts once, so a chain's locations can't take up
  every result.
- Results come back with short-lived signed image URLs.
- Before vendor photos are stored, they are screened with the same model. Zero-shot
  classification drops flyers, ads, storefronts and product shots, so only real portfolio work
  is matched.
- Quality is measured offline and judged by people on an internal review tool. We are now
  training per-attribute classifiers (hair length, cut, texture, color and more) on the stored
  embeddings, to catch differences that overall similarity misses.

### Vendor listings

- **Open data first.** Business listings come from
  [Overture Maps](https://overturemaps.org/) Places data and go through automated and manual
  review for duplicates, closures and miscategorized businesses.
- **AI-drafted profiles.** Claude writes a first draft of each profile's headline, bio and
  services from the business's public information.
- **Field-level provenance.** Every field records whether it was imported, drafted by AI or
  edited by the owner. Refreshing the data never overwrites an owner's edits.
- **Photos need permission.** Imported photos start hidden. They appear in the app and in
  matches only once permission is recorded.

### Security and privacy

- Row-level security protects every table, and the mobile app and web pages hold no secrets.
- Listing status changes, such as claiming or removing a listing, happen in Postgres functions
  that only server-side Edge Functions can call, after checking who is asking.
- Ownership is proven with a code sent to the listing's phone number. The same check lets a
  business remove its listing without creating an account.
- Rate limits and quotas are enforced in the database before any expensive work, and storage
  deletions go through a durable queue so removed photos really get deleted.

## Tech stack

| Area | Technology |
| --- | --- |
| Mobile app | React Native, Expo (Expo Router), TypeScript |
| Maps | MapLibre React Native, self-hosted [Protomaps](https://protomaps.com/) vector tiles |
| Web | Next.js |
| Backend | Self-hosted Supabase: Postgres, Auth, PostgREST, Storage, Edge Functions (Deno) |
| Database | PostgreSQL with PostGIS (location) and pgvector (similarity search) |
| Photo matching | Python 3.12, FastAPI, OpenCLIP (ViT-B/32), PyTorch |
| Data pipeline | Python jobs: Overture Maps ingest, photo import and screening, Claude for profile drafts and photo labelling |
| Tooling | npm workspaces monorepo, uv, Jest, SQL tests, GitHub Actions CI |

The code lives in one monorepo: the Expo app, the Next.js pages, the match service, the data
jobs, the Supabase schema and Edge Functions, and a shared TypeScript package that keeps types
the same across the app, the web pages and the backend. Every pull request runs lint, type
checks, app unit tests, Python tests, Edge Function checks and a suite of database tests against
a fresh local Supabase.

## Team

Good Looks is built by Stelio [Tanto](https://github.com/nickpoe23), a two-person team. 

## Acknowledgements

- Business listings from the [Overture Maps Foundation](https://overturemaps.org/)
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, served
  as [Protomaps](https://protomaps.com/) tiles and drawn with [MapLibre](https://maplibre.org/)
- Image embeddings from [OpenCLIP](https://github.com/mlfoundations/open_clip) models trained
  on [LAION](https://laion.ai/) data
- Built on [Supabase](https://supabase.com/) and [Expo](https://expo.dev/)

## License

Copyright © 2026 the Good Looks team. All rights reserved. The application source code is proprietary and not licensed for use,
copying or distribution. This README is public for information only.
