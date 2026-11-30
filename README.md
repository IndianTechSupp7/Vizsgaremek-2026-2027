# 🪄🚜 WingardiumTrakiosa – Mezőgazdasági Drón- és Munkagép-követő Rendszer

Egy modern, valós idejű webalkalmazás mezőgazdasági drónok (permetező, térképező drónok) és egyéb szántóföldi munkagépek (traktorok, kombájnok) vezérlésére, telemetriai adatainak gyűjtésére és GPS-alapú lekövetésére.

## 📋 Tartalomjegyzék
- [Főbb funkciók](#-főbb-funkciók)
- [Technológiai Stack](#-technológiai-stack)
- [Előfeltételek](#-előfeltételek)
- [Telepítés és indítás](#-telepítés-és-indítás)
- [Környezeti változók (.env)](#-környezeti-változók-env)
- [Adatbázis séma (MySQL)](#-adatbázis-séma-mysql)
- [Mappastruktúra](#-mappastruktúra)
- [Közreműködés](#-közreműködés)

---

## ✨ Főbb funkciók

* **Valós idejű GPS követés:** Interaktív térképes nézet az összes aktív drón és munkagép pontos pozíciójáról, sebességéről és haladási irányáról.
* **Drón vezérlés és útvonaltervezés:** Permetezési és felmérési repülési útvonalak (waypointok) kijelölése, indítása és vészhelyzeti visszahívása (RTH - Return to Home).
* **Telemetria és szenzoradatok:** Élő adatok megjelenítése (akkumulátor töltöttség, üzemanyagszint, permetlé-tartály telítettség, szélsebesség, hőmérséklet).
* **Munkagép-flotta menedzsment:** Gépek karbantartási naplója, üzemóra-nyilvántartás és gépkezelők hozzárendelése.
* **Történeti adatok és riportok:** Korábbi munkavégzések (lepermetezett területek, megtett útvonalak) visszajátszása és exportálása.

---

## 🛠 Technológiai Stack

* **Frontend & Backend:** [Next.js](https://nextjs.org/) (App Router, Server Actions, API Routes)
* **Programozási nyelv:** TypeScript / JavaScript
* **Adatbázis:** [MySQL](https://www.mysql.com/)
* **ORM (Adatbázis-kezelő):** Prisma / Drizzle ORM *(válaszd ki a projektben használtat)*
* **Stílusozás:** Tailwind CSS
* **Térképkezelés:** Leaflet / Mapbox GL JS *(opcionális)*

---

## ⚙️ Előfeltételek

A projekt futtatásához az alábbi eszközök telepítése szükséges a gépedre:
* [Node.js](https://nodejs.org/) (v18.17.0 vagy újabb ajánlott)
* [MySQL Server](https://dev.mysql.com/downloads/) (v8.0 vagy újabb)
* `npm`, `yarn` vagy `pnpm` csomagkezelő

---

## 🚀 Telepítés és indítás

Kövesd az alábbi lépéseket a projekt helyi környezetben történő elindításához:

1. **Repository klónozása:**
   ```bash
   git clone https://github.com/felhasznaloneved/agro-fleet-control.git
   cd agro-fleet-control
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
   A alkalmazás elérhetővé válik a [http://localhost:3000](http://localhost:3000) címen.

---

## 🔐 Környezeti változók (.env)

Hozd létre a `.env` fájlt a projekt gyökérkönyvtárában az alábbi tartalommal:

```env
# MySQL Adatbázis kapcsolat
DATABASE_URL="mysql://FELHASZNALONEV:JELSZO@localhost:3306/agro_fleet_db"

# Alkalmazás beállítások
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Térkép API kulcs (ha használsz pl. Mapboxot vagy Google Maps-et)
NEXT_PUBLIC_MAP_API_KEY="sajat_terkep_api_kulcsod"

# Hitelesítés (pl. NextAuth)
NEXTAUTH_SECRET="nagyon_titkos_generalt_kulcs"
NEXTAUTH_URL="http://localhost:3000"
```

---

## 🗄️ Adatbázis séma (MySQL)

A rendszer főbb táblái a MySQL adatbázisban:
* `users`: Rendszeradminisztrátorok és gépkezelők adatai.
* `vehicles`: Drónok és munkagépek törzsadatai (típus, azonosító, státusz, kapacitás).
* `telemetry_logs`: Időbélyeggel ellátott GPS koordináták, sebesség, akkumulátor/üzemanyag állapot.
* `missions`: Kiosztott feladatok, permetezési tervek és azok állapota (tervezett, folyamatban, befejezett).

---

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

---

## 🤝 Közreműködés

1. Készíts egy *Fork*-ot a projektről.
2. Hozz létre egy új *Feature Branch*-et (`git checkout -b feature/UjFunkcio`).
3. *Commit*-old a változtatásaidat (`git commit -m 'Új funkció hozzáadása'`).
4. *Push*-old a branch-et (`git push origin feature/UjFunkcio`).
5. Nyiss egy *Pull Request*-et.

---
*Készült ❤️-tel a modern precíziós mezőgazdaságért.*
