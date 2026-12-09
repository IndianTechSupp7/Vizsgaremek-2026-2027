

# 🪄 Wingardium Trakiosa – Mezőgazdasági Drón- és Munkagép-követő Rendszer

> *"Ünnepélyesen esküszöm, hogy rosszban sántikálok... vagy csak pontosan lepermetezem a kukoricást."*

A **Wingardium Trakiosa** egy modern, valós idejű webalkalmazás mezőgazdasági drónok (permetező, térképező drónok) és egyéb szántóföldi munkagépek (traktorok, kombájnok) varázslatosan egyszerű vezérlésére, telemetriai adatainak gyűjtésére és GPS-alapú lekövetésére.

## 📋 Tartalomjegyzék

* [Főbb funkciók](#-főbb-funkciók)
* [Technológiai Stack](#-technológiai-stack)
* [Előfeltételek](#-előfeltételek)
* [Telepítés és indítás](#-telepítés-és-indítás)
* [Környezeti változók (.env)](#-környezeti-változók-env)
* [Adatbázis séma és ER modell (MySQL)](#-adatbázis-séma-és-er-modell-mysql)
* [Mappastruktúra](#-mappastruktúra)
* [Közreműködés](#-közreműködés)
* [Készítők](#-készítők)

## ✨ Főbb funkciók

* **Tekergők Térképe (Valós idejű GPS követés):** Interaktív térképes nézet az összes aktív drón és munkagép pontos pozíciójáról, sebességéről és haladási irányáról.
* **Drón vezérlés és útvonaltervezés:** Permetezési és felmérési repülési útvonalak (waypointok) kijelölése, indítása és vészhelyzeti visszahívása (RTH - Return to Home).
* **Telemetria és szenzoradatok:** Élő adatok megjelenítése (akkumulátor töltöttség, üzemanyagszint, permetlé-tartály telítettség, szélsebesség, hőmérséklet).
* **Munkagép-flotta menedzsment:** Gépek karbantartási naplója, üzemóra-nyilvántartás és gépkezelők hozzárendelése.
* **Történeti adatok és riportok:** Korábbi munkavégzések (lepermetezett területek, megtett útvonalak) visszajátszása és exportálása.

## 🛠 Technológiai Stack

* **Frontend & Backend:** [Next.js](https://nextjs.org/) (App Router, Server Actions, API Routes)
* **Programozási nyelv:** TypeScript / JavaScript
* **Adatbázis:** [MySQL](https://www.mysql.com/)
* **ORM (Adatbázis-kezelő):** Prisma / Drizzle ORM *(válaszd ki a projektben használtat)*
* **Stílusozás:** Tailwind CSS
* **Térképkezelés:** Leaflet / Mapbox GL JS *(opcionális)*

## ⚙️ Előfeltételek

A projekt futtatásához az alábbi eszközök telepítése szükséges a gépedre:

* [Node.js](https://nodejs.org/) (v18.17.0 vagy újabb ajánlott)
* [MySQL Server](https://dev.mysql.com/downloads/) (v8.0 vagy újabb)
* `npm`, `yarn` vagy `pnpm` csomagkezelő

## 🚀 Telepítés és indítás

Kövesd az alábbi lépéseket a projekt helyi környezetben történő elindításához:

1. **Repository klónozása:**
   ```bash
   git clone https://github.com/felhasznaloneved/wingardium-trakiosa.git
   cd wingardium-trakiosa
   ```

2. **Függőségek telepítése:**
   ```bash
   npm install
   # vagy
   yarn install
   ```

3. **Környezeti változók beállítása:**
   Másold le a `.env.example` fájlt `.env` néven, és töltsd ki a saját MySQL adataiddal (részletek lentebb).
   ```bash
   cp .env.example .env
   ```

4. **Adatbázis migráció futtatása:**
   *(Ha Prismát használsz)*
   ```bash
   npx prisma migrate dev --name init
   ```

5. **Fejlesztői szerver indítása:**
   ```bash
   npm run dev
   ```
   Az alkalmazás elérhetővé válik a <http://localhost:3000> címen.

## 🔐 Környezeti változók (.env)

Hozd létre a `.env` fájlt a projekt gyökérkönyvtárában az alábbi tartalommal:

```env
# MySQL Adatbázis kapcsolat
DATABASE_URL="mysql://FELHASZNALONEV:JELSZO@localhost:3306/wingardium_trakiosa_db"

# Alkalmazás beállítások
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Térkép API kulcs (ha használsz pl. Mapboxot vagy Google Maps-et)
NEXT_PUBLIC_MAP_API_KEY="sajat_terkep_api_kulcsod"

# Hitelesítés (pl. NextAuth)
NEXTAUTH_SECRET="nagyon_titkos_generalt_kulcs"
NEXTAUTH_URL="http://localhost:3000"
```

## 🗄️ Adatbázis séma és ER modell (MySQL)

A rendszer **7 fő táblára** épül, amelyek lefedik a felhasználókat, a gépparkot, a földterületeket, a küldetéseket, az élő telemetriát, a karbantartásokat és a riasztásokat.

### Vizuális ER Diagram (Mermaid)

```mermaid
erDiagram
    USERS ||--o{ MISSIONS : "irányít / létrehoz"
    USERS ||--o{ MAINTENANCE_LOGS : "rögzít"
    FIELDS ||--o{ MISSIONS : "területén zajlik"
    VEHICLES ||--o{ MISSIONS : "végrehajt"
    VEHICLES ||--o{ TELEMETRY_LOGS : "küld"
    VEHICLES ||--o{ MAINTENANCE_LOGS : "átesik rajta"
    VEHICLES ||--o{ ALERTS : "generál"
    MISSIONS ||--o{ TELEMETRY_LOGS : "rögzít alatta"

    USERS {
        int id PK
        string name
        string email
        string role
        datetime created_at
    }
    FIELDS {
        int id PK
        string name
        float area_hectares
        string crop_type
        json boundary_coords
    }
    VEHICLES {
        int id PK
        string name
        string type
        string serial_number
        string status
        float max_capacity
    }
    MISSIONS {
        int id PK
        int user_id FK
        int vehicle_id FK
        int field_id FK
        string mission_type
        string status
        datetime started_at
        datetime completed_at
    }
    TELEMETRY_LOGS {
        bigint id PK
        int vehicle_id FK
        int mission_id FK
        float latitude
        float longitude
        float altitude
        float speed
        float battery_or_fuel
        datetime recorded_at
    }
    MAINTENANCE_LOGS {
        int id PK
        int vehicle_id FK
        int performed_by FK
        string description
        float cost
        datetime service_date
    }
    ALERTS {
        int id PK
        int vehicle_id FK
        string severity
        string message
        boolean is_resolved
        datetime created_at
    }
```

### Táblák és kapcsolatok összefoglaló táblázata

| Tábla neve | Leírás | Elsődleges kulcs (PK) | Idegen kulcsok (FK) | Kapcsolatok (Relációk) |
| :--- | :--- | :--- | :--- | :--- |
| **`users`** | Rendszeradminisztrátorok és gépkezelők adatai | `id` | – | **1:N** kapcsolat a `missions` és `maintenance_logs` táblákkal (egy felhasználó több küldetést és szervizt kezelhet). |
| **`fields`** | Szántóföldek, parcellák térképes határai és növénykultúrái | `id` | – | **1:N** kapcsolat a `missions` táblával (egy földterületen több munkavégzés is történhet). |
| **`vehicles`** | Drónok és mezőgazdasági munkagépek törzsadatai | `id` | – | **1:N** kapcsolat a `missions`, `telemetry_logs`, `maintenance_logs` és `alerts` táblákkal. |
| **`missions`** | Kiosztott feladatok, permetezési és művelési tervek | `id` | `user_id` (`users.id`)<br>`vehicle_id` (`vehicles.id`)<br>`field_id` (`fields.id`) | **N:1** kapcsolat a felhasználóval, géppel és földterülettel; **1:N** kapcsolat a `telemetry_logs` táblával. |
| **`telemetry_logs`** | Valós idejű GPS koordináták, sebesség, töltöttség | `id` | `vehicle_id` (`vehicles.id`)<br>`mission_id` (`missions.id`, *opcionális*) | **N:1** kapcsolat a `vehicles` és `missions` táblákkal (egy gép másodpercenként több adatpontot küld). |
| **`maintenance_logs`** | Gépek szerviztörténete, alkatrészcserék, üzemórák | `id` | `vehicle_id` (`vehicles.id`)<br>`performed_by` (`users.id`) | **N:1** kapcsolat a `vehicles` és a szervizt rögzítő `users` táblával. |
| **`alerts`** | Rendszerriasztások (pl. alacsony akku, szélvihar, hiba) | `id` | `vehicle_id` (`vehicles.id`) | **N:1** kapcsolat a `vehicles` táblával (minden riasztás egy adott géphez tartozik). |

## 📁 Mappastruktúra

```text
├── prisma/               # Adatbázis séma és migrációk
├── public/               # Statikus fájlok, ikonok, térkép jelölők
├── src/
│   ├── app/              # Next.js App Router oldalak és API végpontok
│   │   ├── api/          # Backend API (telemetria fogadás, vezérlés)
│   │   ├── dashboard/    # Irányítópult és élő térkép nézet
│   │   └── fleet/        # Géppark kezelése
│   ├── components/       # Újrafelhasználható UI komponensek (Térkép, Vezérlőpult)
│   ├── lib/              # Adatbázis kapcsolat (MySQL kliens) és segédfüggvények
│   └── types/            # TypeScript típusdefiníciók (Drón, Munkagép, Telemetria)
├── .env                  # Környezeti változók
├── next.config.mjs       # Next.js konfiguráció
└── package.json          # Projekt függőségek és szkriptek
```

## 🤝 Közreműködés

1. Készíts egy *Fork*-ot a projektről.
2. Hozz létre egy új *Feature Branch*-et (`git checkout -b feature/UjVarazsige`).
3. *Commit*-old a változtatásaidat (`git commit -m 'Új bűbáj hozzáadása'`).
4. *Push*-old a branch-et (`git push origin feature/UjVarazsige`).
5. Nyiss egy *Pull Request*-et.

## 👥 Készítők
Vasas Vencel Dániel,
Szommer Dávid Zétény,
Kajdel Bence Ádám



*Készült ❤️-tel és egy csipet varázslattal a modern precíziós mezőgazdaságért.*
