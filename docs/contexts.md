# Contexts

SSR **request context** so Adapter cookie helpers and request-scoped stores (`Up.App` cache, `Up.Screen`, `Up.Transmitter`, lazy guards) work on the server.

Browser-only apps can skip this page entirely.

**Levels:** 🟢 [Essentials](#essentials) (start here) · 🟡 [Going further](#going-further) (optional) · ⬛ [Under the hood](#under-the-hood) (optional)

---

## Essentials

> 🟢 **Essentials** — day-to-day use. Start here.

Import the host module once so it registers the server implementation.

### Nuxt

`server/plugins/upwwwards-context.ts`:

```ts
export { default } from 'upwwwards/contexts/nuxt'
```

Peer: `h3` (usually already present with Nuxt).

### SvelteKit

`src/hooks.server.ts`:

```ts
import { sequence } from '@sveltejs/kit/hooks'
import sveltekitHandle from 'upwwwards/contexts/sveltekit'

export const handle = sequence(sveltekitHandle)
```

---

## Going further

> 🟡 **Going further** — optional. Safe to skip.

Optional.

### App usage

```ts
import Up from 'upwwwards'

// Browser: document.cookie — Server: active context required
Up.Adapter.setCookie('theme', 'dark', { expiryAfter: 30 })
Up.Adapter.getCookie('theme')
Up.Adapter.destroyCookie('theme', { path: '/' })
```

Cookie option table: [adapters — Cookie options](adapters.md#cookie-options).

Without a server context, cookie helpers no-op. `Up.App` cache, `Up.Screen`, `Up.Transmitter`, and lazy `getGuard` throw (`NO CONTEXT`).

Do **not** use `Cookies` from `upwwwards/scripts` on the server (`document` is missing); prefer the Adapter.

---

## Under the hood

> ⬛ **Under the hood** — internals / debug. Safe to skip.

Optional.

- **Nuxt** — h3 cookie helpers on the current request event (`getCookie` / `setCookie` / `deleteCookie`).  
- **SvelteKit** — `event.cookies` for the duration of `resolve`.  
- **Store.** Every request starts with `cache` (App) and `cookies` (SvelteKit `Cookies`, or the h3 wrapper with Nuxt). Plugins attach the rest on first use: `screenStore` (Screen), `transmitterManager` (Transmitter), `lazyCaches` (Lazy). Other string keys are allowed.  
- **`lazyCaches`.** One map per lazy plugin (`Scroll`, `Anime`, `Synthra`), then one entry per `getGuard()` token: queued `workspace` callbacks and `observe` registrations. Setting `guard.value` to a **falsy** value while the Lazy `QUEUE` is still active drops that guard’s queued callbacks; observers are notified on every `value` change. After the sync fast-path, only call-time checks remain. The map is request-scoped, so concurrent SSR requests do not share guards.  
- **Installation.** Importing `upwwwards/contexts/nuxt` or `…/sveltekit` installs the server implementation once, on `globalThis`. A later import reuses it.

---

## See also

- [Getting started](getting-started.md)  
- [Adapters](adapters.md)  
- [Scripts — Cookies](scripts/cookies.md)  
- [Plugins — Screen](plugins/screen.md)  
- [Plugins — Transmitter](plugins/transmitter.md)