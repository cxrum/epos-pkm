<div align="center">

<img src="app/public/epistemic-oop.png" alt="Epos app icon" width="128" height="128" />

<br />

<h1> Epos </h1>

<p>
  A local-first desktop personal knowledge manager built around typed objects and inheritance.
</p>

<br />

`Local-First` &nbsp;·&nbsp; `Typed Objects` &nbsp;·&nbsp; `Electron + Vue 3`
<br />
<br />

</div>

## Main Purpose

Epos helps you organize personal knowledge as structured, connected objects rather than plain text files. Every piece of information in a workspace—whether an entire page or a single block inside a page such as a paragraph, heading, code snippet, or link—is an **object** with a defined **type** and structured **properties**.

You can arrange pages in a hierarchy, write inside a rich block editor, create custom object types that inherit properties from parent types, inspect your type system as an interactive visual graph, and search across your workspace. Your data stays on your computer by default, with optional sign-in for a sync server.

---

## Architecture and Data Flow

```
User Interface & Stores   → Views, block editor, type graph, reactive state, event bus
Application Services      → Workspace rules (defaults, unique titles, links, inheritance)
Domain Model              → Pure data shapes, check helpers, storage contracts
Storage Repositories      → In-memory cache & index
      ↕ Desktop Bridge
Desktop Shell             → Window, native dialogs, OS-encrypted tokens, local disk I/O
      ↕
Local Workspace JSON Files
```

**Data flow:** On startup, repositories scan the workspace once into an in-memory index so browsing and search read from memory. When you edit a page, the editor updates an in-memory draft and, after a short pause or on leaving the page, sends the change down through the service, repository, and bridge to overwrite the JSON file on disk, then re-indexes the workspace.

---

## Storage System

All workspace data is stored locally as plain JSON files:

- **Pages (containers):** one JSON file per page, with child pages in matching subfolders.
- **Blocks (inline objects):** stored in an ordered list inside their parent page's file.
- **Types:** stored together in a single JSON inheritance tree.
- **Config & auth:** workspace settings in a local JSON file; optional refresh tokens in OS encrypted storage when available.

**No ACID support:** Because changes overwrite JSON files directly without a database engine, there are no all-or-nothing transactions (multi-file actions like creating or moving a page can partially succeed on a crash), no write locks to prevent overlapping edits, and no rollback or crash journal.

---

## Domain-Specific Design Solutions

- **Container vs. inline objects:** A locked system flag (`isContainer`) separates file-backed pages from inline blocks stored inside them.
- **Mounted page links:** Parent pages embed a system link block pointing to each child page by ID, keeping subpages in the page order and tree without duplicating data.
- **Three-tier type hierarchy:** Types are split into locked _system_ types, built-in _default_ block types, and custom _user_ types that inherit ancestor properties with cycle detection.
- **Two-way editor mapping:** A translation layer converts between the rich text editor's document format and Epos's typed objects on load and edit, keeping stable block IDs and custom properties intact.
- **Visual type graph:** Types render as an auto-laid-out, zoomable class diagram showing both local and inherited properties.
- **Graceful auth fallback:** Login is optional; if OS encrypted storage is unavailable, the app uses an in-memory session instead of saving tokens in plain text.

---

## Domain Modeling Patterns

- **Layered blueprints:** General definitions for properties and objects are narrowed step by step into specific variants instead of repeating fields.
- **Labeled variants:** Objects, types, and properties carry category labels (`system`, `default`, `user`, or type IDs) grouped under umbrella types.
- **Runtime check helpers:** Small guard functions check an object's label or flags so surrounding code can safely read variant-specific fields.
- **Locked vs. open fields:** Core structural flags are non-changeable system properties, while custom fields stay flexible.
- **Distinct IDs:** Object IDs and system, default, and user type IDs are typed separately to avoid mix-ups.
- **Plain data + rule helpers:** Entities remain plain JSON-friendly objects while rules (like inheritance checks) live in small companion helpers.

---

## Limitations of Direct Disk Saving

The page editor waits for a brief typing pause before saving, but the storage layer writes straight to disk on every create, update, move, or delete without an async write queue or timed batch flushing:

- **Repeated writes:** Multi-step actions rewrite full JSON files back to back instead of batching changes in memory.
- **Full re-indexing:** Every write re-scans the workspace from disk, slowing down as page count grows.
- **Write races:** Concurrent edits or moves can overwrite newer changes or hit missing-file errors.
- **Crash corruption:** Overwriting files in place risks half-written JSON or broken parent-child links on sudden exit.
- **UI lag & sync friction:** Direct disk I/O can stall interactive actions on large workspaces and makes tracking incremental sync deltas harder.

---

## Main Tech Stack

- **Desktop:** Electron, TypeScript, Electron Builder, Electron Store, Electron Updater.
- **Frontend:** Vue 3, TypeScript, Vite, Pinia, Vue Router, Tailwind CSS, Vue I18n (EN/UA), VueUse, Floating UI, Mitt.
- **Editor:** TipTap (ProseMirror), drag-handle support, Yjs packages for future collaboration.
- **Graphs & testing:** D3, ELK, Vitest, ESLint, Sass.

---

## In Future

### ACID Storage, Async Persistence, and Server Sync

- [ ] **Async write queue:** Serialize writes through an in-memory queue with timed batch flushing instead of writing directly on every action.
- [ ] **Local transaction journal:** Log every create, update, move, and delete as an append-only operation in local SQLite (desktop) or browser storage (IndexedDB).
- [ ] **ACID transactions:** Wrap multi-step actions (like creating or moving a page with its parent link) in atomic transactions to prevent partial state on crashes.
- [ ] **Incremental cache updates:** Refresh in-memory indexes from committed journal entries instead of re-scanning the whole workspace after every save.
- [ ] **Background server sync:** Batch-upload unsynced journal entries to the sync server, pull remote changes, and replay them locally.

### Custom Type Creation

- [ ] **Create type flow:** Add a UI form to create a new custom type with a title, icon, and parent type.
- [ ] **Property builder:** Allow adding, editing, reordering, and removing custom properties (text, number, boolean, select) on user types.
- [ ] **Inheritance controls:** Let users reparent custom types in the type editor and graph with cycle and lock checks.
- [ ] **Use custom types in workspace:** Make user-defined container and inline types selectable when creating new pages or inserting blocks.
