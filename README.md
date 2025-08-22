# 🍔 FoodApp — Ordering & Delivery Monorepo

Next.js (web, SSR/ISR) • Expo (mobile) • NestJS (API) • PostgreSQL + PostGIS • Drizzle ORM • Turborepo

FoodApp enables customers to discover restaurants, place orders, and track delivery in real time. It supports multi-role flows (customer / restaurant / rider) and an admin panel.

---

## 🧭 Table of Contents

1. [Tech Overview](#-tech-overview)
2. [Repo Structure](#-repo-structure)
3. [Prerequisites](#-prerequisites)
4. [Getting Started](#-getting-started)
5. [Rendering Strategy (SSR/ISR/SSG)](#-rendering-strategy-ssrisrssg)
6. [Local Stack (Docker)](#-local-stack-docker)
7. [Database & Drizzle](#-database--drizzle)
8. [NestJS API](#-nestjs-api)
9. [Next.js + React Native Web](#-nextjs--react-native-web)
10. [Expo (Mobile)](#-expo-mobile)
11. [Environment Variables](#-environment-variables)
12. [Testing & Quality](#-testing--quality)
13. [Build & Deploy](#-build--deploy)
14. [Turbo Remote Caching](#-turbo-remote-caching)
15. [Useful Links](#-useful-links)

---

## 🧱 Tech Overview

* **Web**: **Next.js 15** (App Router, Server Components/Actions, **SSR/ISR**)
* **Mobile**: **Expo (React Native)** — iOS/Android via EAS
* **API**: **NestJS** (Node.js) with **Drizzle ORM**
* **DB**: **PostgreSQL** + **PostGIS** (geo queries / delivery ETAs)
* **Realtime**: **Socket.io** (orders, rider location)
* **Queue**: **BullMQ** (Redis) for order workflow
* **Maps/Routes**: Mapbox or Google Maps (pick one)
* **UI**: React Native + `react-native-web` (Tamagui or NativeWind)
* **Tooling**: Turborepo • pnpm • TypeScript • ESLint • Prettier

---

## 📂 Repo Structure

```
apps/
  web/            # Next.js storefront + restaurant portal (SSR/ISR)
  mobile/         # Expo app (iOS/Android) - customer/rider roles
  api/            # NestJS REST (orders, menus, auth)
packages/
  ui/             # Universal RN components (no DOM/Node APIs)
  api-client/     # Isomorphic SDK (fetch/tRPC + zod types)
  db/             # Drizzle schema + migrations + client
  config/         # Shared tsconfig/eslint/tailwind/tamagui
```

> Keep `packages/ui` DOM-free; add platform wrappers (see “Next.js + RNW”).

---

## ✅ Prerequisites

* Node 20+, pnpm 9+
* Docker & Docker Compose
* Xcode (macOS) for iOS, Android Studio for Android
* (Optional) EAS CLI: `npm i -g eas-cli`

---

## 🚀 Getting Started

Install deps:

```bash
pnpm install
```

Start infra (Postgres + Redis):

```bash
docker compose up -d
```

Generate DB types & run migrations:

```bash
pnpm --filter=@packages/db drizzle:generate
pnpm --filter=@packages/db drizzle:migrate
```

Dev all apps (parallel):

```bash
pnpm turbo run dev --parallel
```

Dev per app:

```bash
pnpm turbo run dev --filter=api
pnpm turbo run dev --filter=web
pnpm turbo run dev --filter=mobile
```

---

## 🧠 Rendering Strategy (SSR/ISR/SSG)

| Route                        | Mode                    | Notes                                                             |
| ---------------------------- | ----------------------- | ----------------------------------------------------------------- |
| **Home / Explore**           | **SSR**                 | Geo-aware listings; short CDN cache optional                      |
| **Restaurant page**          | **ISR**                 | `revalidate: 120–300s`; on-demand revalidate on menu/status edits |
| **Menu item**                | **ISR**                 | `revalidate: 120–300s`                                            |
| **Search / Filters**         | **SSR**                 | Query params & personalization                                    |
| **Cart / Checkout / Orders** | **SSR** (no cache)      | User-specific & secure                                            |
| **Tracking**                 | **CSR + Realtime**      | Socket.io stream for rider location                               |
| **CMS/Help**                 | **SSG** or long-TTL ISR | Rare updates                                                      |

---

## 🐳 Local Stack (Docker)

`docker-compose.yml` (snippet)

```yaml
version: "3.9"
services:
  postgres:
    image: postgis/postgis:16-3.4
    environment:
      POSTGRES_DB: foodapp
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    command: ["redis-server", "--save", "60", "1"]
volumes:
  pgdata:
```

---

## 🗄 Database & Drizzle

**Schema (excerpt)** — `packages/db/src/schema.ts`

```ts
import { pgTable, serial, text, integer, timestamp, boolean, numeric } from "drizzle-orm/pg-core";
import { sql } from "drizzle-orm";

export const users = pgTable("users", {
  id: serial("id").primaryKey(),
  email: text("email").notNull().unique(),
  role: text("role").$type<"customer"|"restaurant"|"rider"|"admin">().notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});

export const restaurants = pgTable("restaurants", {
  id: serial("id").primaryKey(),
  name: text("name").notNull(),
  slug: text("slug").notNull().unique(),
  isOpen: boolean("is_open").default(true).notNull(),
  // PostGIS geography(Point,4326) column:
  location: sql`geography(Point,4326)` as unknown as { data: string }, // stored as WKT
});

export const menuItems = pgTable("menu_items", {
  id: serial("id").primaryKey(),
  restaurantId: integer("restaurant_id").references(() => restaurants.id).notNull(),
  title: text("title").notNull(),
  price: numeric("price", { precision: 10, scale: 2 }).notNull(),
  isAvailable: boolean("is_available").default(true).notNull(),
});

export const orders = pgTable("orders", {
  id: serial("id").primaryKey(),
  userId: integer("user_id").references(() => users.id).notNull(),
  restaurantId: integer("restaurant_id").references(() => restaurants.id).notNull(),
  status: text("status").$type<"pending"|"accepted"|"preparing"|"picked"|"delivered"|"cancelled">().notNull(),
  total: numeric("total", { precision: 10, scale: 2 }).notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});
```

**Nearest restaurants (geo)**

```ts
import { db } from "../client";
import { sql } from "drizzle-orm";

// meters radius around (lat, lon)
export async function nearbyRestaurants(lat: number, lon: number, radius = 3000) {
  return db.execute(sql`
    SELECT id, name, slug, is_open
    FROM restaurants
    WHERE ST_DWithin(
      location,
      ST_SetSRID(ST_MakePoint(${lon}, ${lat}), 4326)::geography,
      ${radius}
    )
    ORDER BY ST_Distance(
      location,
      ST_SetSRID(ST_MakePoint(${lon}, ${lat}), 4326)::geography
    ) ASC
    LIMIT 50;
  `);
}
```

**Drizzle scripts** — `packages/db/package.json`

```jsonc
{
  "scripts": {
    "drizzle:generate": "drizzle-kit generate",
    "drizzle:migrate": "drizzle-kit migrate",
    "drizzle:studio": "drizzle-kit studio"
  }
}
```

---

## 🧩 NestJS API

**Key features**

* Auth (JWT), RBAC (customer/restaurant/rider/admin)
* Restaurants, menus, carts, orders
* Webhooks: payments (Stripe/local), on-demand ISR revalidation
* Socket.io gateway for order status & rider GPS
* BullMQ for order lifecycle jobs

**Drizzle in NestJS**

```ts
// apps/api/src/db/db.module.ts
import { Module } from "@nestjs/common";
import { drizzle } from "drizzle-orm/node-postgres";
import { Pool } from "pg";
import * as schema from "packages/db/src/schema";

@Module({
  providers: [
    {
      provide: "DB",
      useFactory: async () => {
        const pool = new Pool({ connectionString: process.env.DATABASE_URL });
        return drizzle(pool, { schema });
      },
    },
  ],
  exports: ["DB"],
})
export class DbModule {}
```

**Revalidate ISR on menu/price change**

```ts
// apps/api/src/webhooks/revalidate.service.ts
import fetch from "node-fetch";
export async function revalidateTag(tag: string) {
  await fetch(`${process.env.WEB_URL}/api/revalidate`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ tag, token: process.env.REVALIDATE_TOKEN }),
  });
}
```

---

## 🌐 Next.js + React Native Web

`apps/web/next.config.ts`

```ts
import type { NextConfig } from "next";
const config: NextConfig = {
  experimental: { serverActions: true },
  transpilePackages: [
    "react-native", "react-native-web",
    "@expo/vector-icons", "react-native-svg",
    "packages/ui"
  ],
  webpack: (cfg) => {
    cfg.resolve.alias = { ...(cfg.resolve.alias||{}), "react-native$": "react-native-web" };
    return cfg;
  },
};
export default config;
```

**ISR page example** — Restaurant page

```tsx
// apps/web/app/(app)/r/[slug]/page.tsx
import { getRestaurantBySlug } from "packages/api-client/restaurants";
import { RestaurantScreen } from "packages/ui/restaurant";

export const revalidate = 180;

export default async function Page({ params }: { params: { slug: string } }) {
  const restaurant = await getRestaurantBySlug(params.slug);
  return <RestaurantScreen restaurant={restaurant} />;
}
```

**API route for on-demand revalidate**

```ts
// apps/web/app/api/revalidate/route.ts
import { revalidateTag } from "next/cache";
export async function POST(req: Request) {
  const { tag, token } = await req.json();
  if (token !== process.env.REVALIDATE_TOKEN) return new Response("Unauthorized", { status: 401 });
  revalidateTag(tag);
  return Response.json({ ok: true });
}
```

---

## 📱 Expo (Mobile)

`apps/mobile/metro.config.js`

```js
const { getDefaultConfig } = require("expo/metro-config");
const path = require("path");
const projectRoot = __dirname;
const workspaceRoot = path.resolve(projectRoot, "../..");
const config = getDefaultConfig(projectRoot);
config.watchFolders = [workspaceRoot];
config.resolver.nodeModulesPaths = [
  path.join(projectRoot, "node_modules"),
  path.join(workspaceRoot, "node_modules"),
];
module.exports = config;
```

Run dev:

```bash
cd apps/mobile
pnpm dev     # press i / a / w
```

---

## 🔐 Environment Variables

**Root `.env` (example)**

```
# Database
DATABASE_URL=postgres://postgres:postgres@localhost:5432/foodapp

# Web
WEB_URL=http://localhost:3000
REVALIDATE_TOKEN=supersecret

# API
PORT=4000
JWT_SECRET=change_me
REDIS_URL=redis://localhost:6379

# Third-party
MAPBOX_TOKEN=...
STRIPE_SECRET_KEY=...
ONESIGNAL_APP_ID=...
```

**Per app**

* `apps/web/.env.local`

  ```
  NEXT_PUBLIC_API_URL=http://localhost:4000
  REVALIDATE_TOKEN=supersecret
  MAPBOX_TOKEN=...
  ```
* `apps/api/.env` → uses the root vars (or duplicate if needed)
* `apps/mobile/.env`

  ```
  EXPO_PUBLIC_API_URL=http://localhost:4000
  EXPO_PUBLIC_MAPBOX_TOKEN=...
  ```

> Use `NEXT_PUBLIC_*` / `EXPO_PUBLIC_*` only for variables safe to expose to clients.

---

## 🧪 Testing & Quality

* Lint: ESLint + Prettier
* Types: TypeScript project refs
* Unit: Vitest + React Testing Library
* E2E (web): Playwright
* E2E (mobile): Detox (optional)
* API: Pact or Supertest

**Root scripts (suggested)**

```jsonc
{
  "scripts": {
    "dev": "turbo run dev --parallel",
    "dev:web": "turbo run dev --filter=web",
    "dev:api": "turbo run dev --filter=api",
    "dev:mobile": "turbo run dev --filter=mobile",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "typecheck": "turbo run typecheck",
    "test": "turbo run test"
  }
}
```

---

## 🏗 Build & Deploy

**Build all**

```bash
pnpm turbo build
```

**Web (prod)**

```bash
pnpm --filter=web build
pnpm --filter=web start      # or deploy to Vercel
```

**API**

```bash
pnpm --filter=api build
pnpm --filter=api start
```

**Mobile (EAS)**

```bash
eas build -p ios --profile production
eas build -p android --profile production
# (optional) eas submit -p ios/android
```

---

## ⚡ Turbo Remote Caching

```bash
pnpm turbo login
pnpm turbo link
```

---

## 🔗 Useful Links

* Next.js: [https://nextjs.org/docs](https://nextjs.org/docs)
* Expo: [https://docs.expo.dev](https://docs.expo.dev)
* NestJS: [https://docs.nestjs.com](https://docs.nestjs.com)
* Drizzle: [https://orm.drizzle.team](https://orm.drizzle.team)
* PostGIS: [https://postgis.net/documentation](https://postgis.net/documentation)
* Turborepo: [https://turborepo.com/docs](https://turborepo.com/docs)

---

🍽️ *FoodApp — fast ordering, fresh deliveries.*
