# FileVault — UI asset embedding migration: `rust-embed` → `static-serve`

**Audience:** a coding agent making this change in the `FileVault` Rust workspace.
**Read this entire document before editing anything.** Section 1 is mandatory
pre-flight verification. Do not apply the diffs in Section 3 until every
checkbox in Section 1 is resolved — several details in this plan are stated
assumptions, not confirmed facts, and are explicitly flagged as such.

---

## 0. Goal and scope

Today `crates/http/src/http/ui.rs` uses `rust-embed` to embed a hand-written
`assets/ui/` tree (`index.html`, `live.html`, `css/app.css`, `js/*.js`) into
the binary, with manual per-request SHA-256 ETag computation, no response
compression, and two hand-enumerated axum routes (`/js/{*path}`,
`/css/{*path}`).

The project plans to replace the hand-written JS/CSS with a built **React
SPA** (e.g. a Vite build), still embedded into the binary at compile time.
This change swaps the asset-serving mechanism from `rust-embed` to
`static-serve`, which generates compression + ETag/304 + caching + routing
for an entire directory from one macro call, so the hand-rolled serving
code in `ui.rs` goes away. The two root HTML shells (`index.html`,
`live.html`) keep their own hand-written handlers, unchanged in spirit,
because they carry request-time logic (content negotiation, auth) that a
generic directory router cannot express.

**Out of scope:** this document does not cover the React/Vite rewrite
itself, only the Rust-side embedding mechanism it will be built on.

---

## 1. MANDATORY pre-flight verification (do this first, before editing anything)

Do **not** skip this section. The plan below was written by reading
`static-serve`'s published README/docs across versions 0.2.2 → 0.6.0 and
axum 0.8's source, **without compiling it against this repository**. Two
specific details are explicitly uncertain (flagged inline in Section 3) and
must be confirmed from the real, installed crate before you rely on them.

- [ ] **1.1 — Confirm the crate exists and check its latest version.**
      Run `cargo search static-serve` or check
      `https://crates.io/crates/static-serve`. Confirm the author is
      `M4SS-Code` and the description matches "A helper for compressing and
      embedding static assets in an Axum webserver". If a crate named
      `static-serve` does not exist, or exists but is unrelated, **stop and
      report back** — do not substitute a different crate silently.

- [ ] **1.2 — Confirm axum version compatibility.**
      This workspace pins `axum = "0.8.9"` in the root `Cargo.toml`.
      `static-serve` 0.5.0+ depends directly on `axum = "0.8"`. Run
      `cargo add static-serve --dry-run -p filevault-http` (or just add it
      and run `cargo check`) and confirm no version conflict is reported
      for `axum`, `axum-core`, `http`, or `tower`.

- [ ] **1.3 — Confirm the exact macro signature for the version you land on.**
      Run `cargo doc -p static-serve --open --no-deps` (or read
      `https://docs.rs/static-serve/<version>`) and read the real
      documentation for:
      - `embed_assets!` — confirm the required/optional parameter names
        (this plan assumes: positional directory path, `compress = bool`,
        `ignore_paths = [...]`, `cache_busted_paths = [...]`).
      - What `cache_busted_paths` actually matches on (a directory name, a
        glob, `"."` for "everything under this embed root"?). **This plan
        guesses `["."]`** — if that's wrong, either fix it to the real
        syntax or remove the argument entirely (compression and ETag/304
        still work without it; you only lose the `immutable` cache header).
      - The exact name and return type of the generated router function
        (this plan assumes it is literally `static_router()` returning
        `Router` i.e. `Router<()>`).

- [ ] **1.4 — Confirm the `nest_service` + stateless-router approach compiles.**
      This plan nests a `Router<()>` (from `static_router()`) into the
      app's `Router<AppState>` via `.nest_service("/assets", ...)`, relying
      on `Router<()>` implementing `tower::Service<Request>` directly. This
      is standard axum behavior but was not compiled against this specific
      codebase. After making the changes in Section 3, run
      `cargo check -p filevault-http` and resolve any type error on that
      line before moving on — do not silently change the architecture
      (e.g. switching to `.merge()` or adding a `.with_state(())`) without
      first reading the compiler's actual error.

- [ ] **1.5 — Confirm the real Vite build output path.**
      This plan assumes the React/Vite build's output lands at
      `crates/http/assets/ui/dist/` with:
      - `crates/http/assets/ui/dist/index.html`
      - `crates/http/assets/ui/dist/live.html`
      - `crates/http/assets/ui/dist/assets/` (hashed JS/CSS/font bundle,
        Vite's default `assets/` subfolder name)

      If the actual (or planned) `vite.config.ts` sets a different
      `build.outDir` or a different assets subfolder name, **update every
      path in Section 3 accordingly before applying the diffs** — do not
      apply them with the wrong paths and then patch around compile
      errors file-by-file.

- [ ] **1.6 — Confirm nothing else in the workspace depends on `rust-embed`.**
      Run:
      ```bash
      grep -rln "rust_embed\|RustEmbed" crates/
      ```
      As of this writing, the only match is `crates/http/src/http/ui.rs`.
      If your grep returns additional files, **stop** — those need their
      own migration plan, which this document does not cover.

- [ ] **1.7 — Confirm `hex` / `sha2` / `md-5` are still needed.**
      These stay in `crates/http/Cargo.toml` because
      `crates/http/src/routes/hashing.rs` uses them for the `/api/sha256`
      and `/api/md5` endpoints — unrelated to UI asset serving. Confirm
      with:
      ```bash
      grep -rln "sha2::\|hex::\|md5::" crates/http/src
      ```
      If `hashing.rs` no longer exists or no longer uses these, they can
      be removed too — but that is unrelated to this migration, don't
      remove them as a side effect without checking.

**Only proceed to Section 3 once every box above is checked and any
mismatches between this plan and reality have been corrected.**

---

## 2. Decision summary (why `static-serve`, and why not the alternatives)

For context on why this is the chosen approach — useful if you need to
explain the diff in a PR description or commit message:

- **`servo` (github.com/servo/servo)** — rejected. This is a full browser
  *rendering engine* (HTML/CSS/JS layout, GPU compositing), meant for
  embedding a native webview inside a desktop app. FileVault is a
  token-authenticated HTTP server reached via the user's own browser, not
  a native single-window app — servo solves an unrelated problem and would
  be a large, unrelated dependency.

- **`rust-embed-for-web` (SeriousBug)** — a solid, mature fork of
  `rust-embed` (current release 11.3.0) that precomputes ETag/Last-Modified
  and pre-compresses with gzip/brotli/zstd at build time. It is a valid
  alternative, but it still requires you to write the axum route handlers
  yourself (like today's `ui.rs`) — it only removes the runtime hashing
  and adds compression, not the routing boilerplate.

- **`axum-embed` (informationsea)** — **rejected**: it depends on
  `axum-core = "0.4"`, which only lines up with `axum 0.7.x`. This
  workspace pins `axum 0.8.9`, so `axum-embed` will not compile here
  without forcing an incompatible dependency resolution.

- **`axum-embeddy`** (a fork of `axum-embed` "to support newer axum
  versions") — its exact `axum-core` pin could not be confirmed from
  published docs at the time this plan was written. Not used, to avoid
  shipping an unverified assumption.

- **`static-serve` (M4SS-Code)** — **chosen**. Depends directly on
  `axum = "0.8"` (matches this workspace), and its macros
  (`embed_assets!` / `embed_asset!`) generate embedding + gzip/zstd
  compression + ETag/`If-None-Match` (304) + `Cache-Control` for
  content-hashed paths + HTTP Range support + a ready-made `Router`, in
  one call. This is the option that actually removes the hand-written
  serving code in `ui.rs`, not just parts of it.

---

## 3. Implementation steps

### Step 3.1 — Swap the dependency

**File:** root `Cargo.toml` (workspace dependencies section)

Before:
```toml
rust-embed = "8.14.0"
```

After:
```toml
static-serve = "0.6"
```

**File:** `crates/http/Cargo.toml`

Before:
```toml
rust-embed = { workspace = true }
```

After:
```toml
static-serve = { workspace = true }
```

Leave every other dependency in both files untouched, including `hex`,
`sha2`, `md-5` (see pre-flight check 1.7).

---

### Step 3.2 — Replace `crates/http/src/http/ui.rs`

Replace the entire file content with:

```rust
//! The embedded web UI: the two root HTML shells, served with their own
//! auth/content-negotiation logic, plus the built SPA's static asset tree
//! (JS/CSS/fonts), pre-compressed and served via `static-serve` — all
//! baked into the binary with no external static files.

use axum::Router;
use axum::http::{StatusCode, header};
use axum::response::{IntoResponse, Response};

use static_serve::embed_assets;

// Embeds the Vite build's `assets/` subfolder (hashed JS/CSS/font
// bundles). This path is relative to this crate's Cargo.toml directory
// (`crates/http/`), matching the convention `rust-embed`'s `#[folder]`
// used before. Confirm against pre-flight check 1.5 before relying on it.
//
// `cache_busted_paths` is an unverified guess at syntax — see pre-flight
// check 1.3. If it doesn't compile or doesn't match real paths, remove
// the argument; everything else (compression, ETag/304) still works.
embed_assets!(
    "assets/ui/dist/assets",
    compress = true,
    cache_busted_paths = ["."]
);

/// Public static asset tree, mounted at `/assets` in `http/mod.rs` via
/// `.nest_service("/assets", ui::assets_router())`.
pub fn assets_router() -> Router {
    static_router()
}

const INDEX_HTML: &str = include_str!("../../assets/ui/dist/index.html");
const LIVE_HTML: &str = include_str!("../../assets/ui/dist/live.html");

/// The main SPA shell (served to browsers on `/` after authentication).
#[must_use]
pub fn index_page() -> Response {
    html_page(INDEX_HTML)
}

/// The live-view page (served on `/live` after authentication).
#[must_use]
pub fn live_page() -> Response {
    html_page(LIVE_HTML)
}

fn html_page(body: &'static str) -> Response {
    (
        StatusCode::OK,
        [
            (header::CONTENT_TYPE, "text/html; charset=utf-8"),
            (header::CACHE_CONTROL, "no-cache"),
        ],
        body,
    )
        .into_response()
}
```

Notes:
- `index.html` / `live.html` intentionally stay as plain `include_str!`
  constants rather than going through `static-serve`: they need
  request-time logic on top (content negotiation on `/`, the
  `Authenticated` extractor on `/live`) that a generic directory router
  can't express, and at two small, always-`no-cache` files, hand-rolling
  them is simpler than wrapping a macro-generated handler.
- The old per-request SHA-256 ETag computation for these two pages is
  gone. This is an intentional simplification, not an oversight: both
  pages are served with `Cache-Control: no-cache` already, so browsers
  revalidate on every load regardless of ETag; dropping the hash
  computation removes work with no behavior change.

---

### Step 3.3 — Update routing in `crates/http/src/http/mod.rs`

Find this block (inside the function building the listing/UI routes):

Before:
```rust
        // Live view page (auth) + public static UI assets.
        .route("/live", get(routes::listing::live))
        .route("/js/{*path}", get(routes::listing::ui_asset_js))
        .route("/css/{*path}", get(routes::listing::ui_asset_css))
```

After:
```rust
        // Live view page (auth) + public static UI assets.
        .route("/live", get(routes::listing::live))
        .nest_service("/assets", ui::assets_router())
```

This works because `static_router()` returns `Router<()>` (no missing
state), and `Router<()>` implements `tower::Service<Request>` directly —
the same category of thing `nest_service` already expects (confirm via
pre-flight check 1.4). No other change is needed in this file: `pub mod
ui;` is already declared here, so `ui::assets_router()` resolves directly
without a new `use`.

---

### Step 3.4 — Remove dead code from `crates/http/src/routes/listing.rs`

Delete these three items in full:

```rust
/// `GET /js/*` — public embedded UI scripts.
pub async fn ui_asset_js(Path(path): Path<String>) -> Response {
    asset_or_404(&format!("js/{path}"))
}

/// `GET /css/*` — public embedded UI styles.
pub async fn ui_asset_css(Path(path): Path<String>) -> Response {
    asset_or_404(&format!("css/{path}"))
}

fn asset_or_404(asset: &str) -> Response {
    ui::asset(asset).unwrap_or_else(|| {
        (
            StatusCode::NOT_FOUND,
            [(header::CONTENT_TYPE, "text/plain; charset=utf-8")],
            "Not found\n",
        )
            .into_response()
    })
}
```

Keep everything else in this file unchanged, including:
- `use crate::http::ui;` — still needed, because `root()` and `live()`
  call `ui::index_page()` / `ui::live_page()`.
- `use axum::extract::{Path, State};` — `Path` is still used by the `ls`
  handler elsewhere in this file; do not remove this import.

---

## 4. Post-change verification checklist

Run these in order. Fix any failure before moving to the next item —
do not accumulate unresolved errors.

- [ ] `cargo check -p filevault-http` — compiles with no errors.
- [ ] `cargo check --workspace` — nothing else broke (nothing else should
      reference `rust_embed`/`RustEmbed` per pre-flight check 1.6, but
      confirm).
- [ ] `cargo clippy -p filevault-http` — no new warnings introduced by
      this change specifically (pre-existing warnings elsewhere are out
      of scope).
- [ ] Once a real Vite build exists at the configured output path, run
      the server locally and confirm:
  - [ ] `GET /` returns the SPA shell HTML (unauthenticated → login page
        per existing auth middleware; authenticated → `index.html`).
  - [ ] `GET /live` behaves the same, gated by `Authenticated` as before.
  - [ ] `GET /assets/<actual-hashed-filename>.js` (copy a real filename
        from the built `dist/assets/` folder) returns `200` with the
        correct `Content-Type`.
  - [ ] The same request with `Accept-Encoding: gzip` returns a
        `Content-Encoding: gzip` response that is smaller than the
        uncompressed one.
  - [ ] A second request for the same asset with `If-None-Match: <etag
        from the first response>` returns `304 Not Modified`.
  - [ ] `GET /assets/does-not-exist.js` returns `404`.
- [ ] Existing automated tests still pass:
      `cargo test -p filevault-http`. Note: `tests/api.rs` may contain
      assertions tied to the old `/js/*` or `/css/*` paths or to the old
      UI asset tree — update any such test to the new `/assets/*` path
      rather than deleting it, unless it's testing behavior that
      genuinely no longer exists.

---

## 5. If something doesn't match this plan

This plan was written from published crate documentation, not from a
compiled build against this repository. If reality diverges from an
assumption stated here (macro parameter names, generated function name,
directory layout, `nest_service` type error), **fix the specific
assumption using the real compiler error or the real crate docs**, rather
than abandoning the overall approach (`static-serve`, directory-wide embed
+ generated router, two hand-written root pages) — the approach itself
was chosen deliberately per Section 2 and should hold even if a detail or
two needs correcting.
