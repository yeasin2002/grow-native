# Database and Sync Guide: Drizzle, TanStack Query & Local-First Replication

This document provides a comprehensive guide to the SQLite database architecture, component queries using TanStack Query, and the local-first synchronization strategy between the **Grow Native** mobile application and the **NestJS Backend** within the shared monorepo workspace.

---

## 1. Drizzle & SQLite Configuration Status

The Drizzle setup in the mobile app is fully configured and functional. The main pieces are:

1. **Configuration ([drizzle.config.ts](file:///d:/programming/personal/grow-native/drizzle.config.ts))**: Points to the SQLite core schema at `src/db/schema.ts`, saves output in the `./drizzle` migrations directory, and uses the `expo` driver.
2. **Bundler & Compiler Support**:
   - [metro.config.js](file:///d:/programming/personal/grow-native/metro.config.js): Correctly enables loading of `.sql` source files using `config.resolver.sourceExts.push('sql')`.
   - [babel.config.js](file:///d:/programming/personal/grow-native/babel.config.js): Configures the `babel-plugin-inline-import` with `sql` extensions to safely bundle and load SQL migrations.
3. **Database Client ([src/lib/drizzle.ts](file:///d:/programming/personal/grow-native/src/lib/drizzle.ts))**: Opens the SQLite connection database file (`database.db`) using `openDatabaseSync` from `expo-sqlite` and instantiates the Drizzle DB client instance.
4. **App Initialization & Migrations ([src/app/_layout.tsx](file:///d:/programming/personal/grow-native/src/app/_layout.tsx))**:
   - Imports migrations dynamically from `../../drizzle/migrations`.
   - Evaluates migrations synchronously or asynchronously at startup via `useMigrations(db, migrations)`.
   - Integrates `useDrizzleStudio(expoDb)` for remote schema debugging when running in development mode.

> [!NOTE]
> Database migration states are handled automatically in [src/app/_layout.tsx](file:///d:/programming/personal/grow-native/src/app/_layout.tsx). The application will display a loading fallback until the database is successfully configured and migrated.

---

## 2. Component Queries with Drizzle & TanStack Query

Instead of running raw asynchronous `useEffect` queries inside components, the best practice is wrapping Drizzle calls with **TanStack Query**.

### Why TanStack Query?
- **State Synchronization**: Automatically updates components across different tabs or routes if data updates/deletes in one place.
- **Handling UI States**: Exposes properties like `isPending` (loading), `error`, and `refetch` natively.
- **Cache Management**: Minimizes SQLite I/O overhead on page loads.

### Setting Up the Query Client

Wrap the root provider chain in [src/app/_layout.tsx](file:///d:/programming/personal/grow-native/src/app/_layout.tsx) with the `QueryClientProvider`:

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient();

export default function StackLayout() {
  // ... (migrations validation logic)

  return (
    <QueryClientProvider client={queryClient}>
      <GestureHandlerRootView style={{ flex: 1 }}>
        {/* ... Rest of providers */}
      </GestureHandlerRootView>
    </QueryClientProvider>
  );
}
```

### Implementing Query Hooks

Create clean custom hooks under `src/api/hooks/` or inside a dedicated database service hook:

```typescript
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { db } from "@/lib/drizzle";
import { notes } from "@/db/schema";
import { desc, eq } from "drizzle-orm";

// Fetch notes sorted by creation time
export function useGetNotes() {
  return useQuery({
    queryKey: ["notes"],
    queryFn: async () => {
      return await db.select().from(notes).orderBy(desc(notes.created_at));
    },
  });
}

// Create a new note and invalidate cache
export function useCreateNote() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: async (newNote: typeof notes.$inferInsert) => {
      return await db.insert(notes).values(newNote);
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["notes"] });
    },
  });
}
```

---

## 3. Local-First Sync Architecture

In a true local-first architecture, the React Native application UI remains fully interactive offline because all read/write interactions target only the local SQLite database. A background **Sync Engine** reconciles differences asynchronously.

```mermaid
sequenceDiagram
    participant UI as React Native UI
    participant SQLite as Local SQLite (Drizzle)
    participant Engine as Sync Engine (Expo App)
    participant NestJS as NestJS Backend (ts-rest)
    participant Postgres as Postgres DB

    UI->>SQLite: 1. Writes changes locally (Instant UI response)
    SQLite-->>UI: 2. TanStack Query refreshes state
    Engine->>SQLite: 3. Scans for 'pending' state modifications
    Engine->>NestJS: 4. Sends payload (changes & last_sync_time) via ts-rest
    NestJS->>Postgres: 5. Applies mutations (Last-Write-Wins)
    NestJS-->>Engine: 6. Returns server delta changes & new server timestamp
    Engine->>SQLite: 7. Updates SQLite records & clears 'pending' flag
    Engine-->>UI: 8. Invalidates queries to refresh UI screen
```

### 1. Extending the Shared API Contract (`ts-rest`)

The project uses `@ts-rest/core` for defining shared endpoint contracts inside the monorepo at [packages/api/src/index.ts](file:///D:/programming/personal/Grow/packages/api/src/index.ts). Extend it with a unified sync endpoint:

```typescript
// packages/api/src/index.ts
import { initContract } from "@ts-rest/core";
import { z } from "zod";

const c = initContract();

const NoteSyncSchema = z.object({
  id: z.string(),
  title: z.string(),
  body: z.string(),
  created_at: z.number(),
  updated_at: z.number(),
  deleted: z.boolean(),
});

export const contract = c.router({
  // Existing contracts...
  syncNotes: {
    method: "POST",
    path: "/notes/sync",
    body: z.object({
      lastSyncedAt: z.number().nullable(),
      localChanges: z.array(NoteSyncSchema),
    }),
    responses: {
      200: z.object({
        timestamp: z.number(),
        serverChanges: z.array(NoteSyncSchema),
      }),
    },
  },
});
```

### 2. Updating local Drizzle SQLite schema ([src/db/schema.ts](file:///d:/programming/personal/grow-native/src/db/schema.ts))

Add tracking properties so the local application knows what needs to sync and handles deleted items offline without immediately erasing them (soft-delete):

```typescript
import { integer, sqliteTable, text } from "drizzle-orm/sqlite-core";

export const notes = sqliteTable("notes", {
  id: text("id").primaryKey(),
  title: text("title").notNull(),
  body: text("body").notNull(),
  created_at: integer("created_at").notNull(),
  updated_at: integer("updated_at").notNull(),

  // Local-first sync flags
  sync_state: text("sync_state").default("pending").notNull(), // 'synced' | 'pending'
  deleted: integer("deleted", { mode: "boolean" }).default(false).notNull(), // Soft delete tracking
});
```

### 3. Client Sync Engine Execution (Expo App)

The sync engine gathers unsynced updates, submits them to the backend contract client, receives database updates, and updates the local state:

```typescript
import { db } from "@/lib/drizzle";
import { notes } from "@/db/schema";
import { eq, and } from "drizzle-orm";
import { client } from "@/lib/api-client"; // Custom configured ts-rest client
import * as SecureStore from "expo-secure-store";

export async function synchronizeDatabase() {
  try {
    // 1. Fetch timestamp checkpoint
    const lastSyncStr = await SecureStore.getItemAsync("last_sync_checkpoint");
    const lastSyncedAt = lastSyncStr ? parseInt(lastSyncStr, 10) : null;

    // 2. Fetch modified local records
    const localChanges = await db
      .select()
      .from(notes)
      .where(eq(notes.sync_state, "pending"));

    // 3. Post to shared NestJS API
    const response = await client.syncNotes({
      body: {
        lastSyncedAt,
        localChanges: localChanges.map(n => ({
          ...n,
          deleted: !!n.deleted,
        })),
      },
    });

    if (response.status === 200) {
      const { timestamp, serverChanges } = response.body;

      // Wrap local changes write inside a database transaction
      await db.transaction(async (tx) => {
        // A. Set locally sent changes as synced
        for (const localRecord of localChanges) {
          await tx
            .update(notes)
            .set({ sync_state: "synced" })
            .where(eq(notes.id, localRecord.id));
        }

        // B. Upsert new incoming remote records
        for (const remote of serverChanges) {
          await tx
            .insert(notes)
            .values({
              ...remote,
              sync_state: "synced",
            })
            .onConflictDoUpdate({
              target: notes.id,
              set: {
                title: remote.title,
                body: remote.body,
                updated_at: remote.updated_at,
                deleted: remote.deleted,
                sync_state: "synced",
              },
            });
        }
      });

      // Save new checkpoint
      await SecureStore.setItemAsync("last_sync_checkpoint", timestamp.toString());
    }
  } catch (error) {
    console.error("Database sync execution failed: ", error);
  }
}
```

### 4. Server Reconciliation Implementation (NestJS Controller)

The NestJS backend processes the incoming changes, reconciles them with the Postgres schema, and returns remote changes:

```typescript
import { Controller } from "@nestjs/common";
import { tsRestHandler, TsRestHandler } from "@ts-rest/nest";
import { contract } from "@grow/api";
import { InjectDb } from "@/lib/db.decorator"; // Custom db injection
import { notes } from "@/db/schema";
import { eq, gt, and } from "drizzle-orm";

@Controller()
export class SyncController {
  constructor(@InjectDb() private readonly postgresDb: any) {}

  @TsRestHandler(contract.syncNotes)
  async syncNotes() {
    return tsRestHandler(contract.syncNotes, async ({ body }) => {
      const { lastSyncedAt, localChanges } = body;
      const currentServerTime = Date.now();

      // 1. Process client mutations (Last-Write-Wins logic)
      for (const clientChange of localChanges) {
        await this.postgresDb
          .insert(notes)
          .values(clientChange)
          .onConflictDoUpdate({
            target: notes.id,
            set: {
              title: clientChange.title,
              body: clientChange.body,
              updated_at: clientChange.updated_at,
              deleted: clientChange.deleted,
            },
          });
      }

      // 2. Fetch server updates since client last synced
      const serverChanges = await this.postgresDb
        .select()
        .from(notes)
        .where(
          lastSyncedAt 
            ? gt(notes.updated_at, lastSyncedAt) 
            : undefined
        );

      return {
        status: 200,
        body: {
          timestamp: currentServerTime,
          serverChanges,
        },
      };
    });
  }
}
```

---

## 4. Key Local-First Guidelines & Best Practices

> [!IMPORTANT]
> **Strict Read Isolation**: Components must never execute remote fetches dynamically during rendering. Always fetch local SQLite data via Drizzle query hooks.

1. **UUID Generation**: All local records should use client-side unique identifiers (e.g. `cuid2` or `uuidv4`) generated instantly when the client creates a record, rather than relying on server-generated auto-increment IDs.
2. **Soft Deletions**: Always flag deleted items using a boolean field (e.g., `deleted`) rather than hard-deleting the row locally. Hard-deletes cannot be tracked or propagated to other clients.
3. **Conflict Resolution**: Last-Write-Wins (LWW) based on `updated_at` timestamps is the simplest conflict resolution model. For complex nested task operations, design structures with incremental sync tokens or JSON diff patches.
