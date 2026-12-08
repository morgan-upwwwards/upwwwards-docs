# Observer

Shares one **MutationObserver**, one **IntersectionObserver**, and one **ResizeObserver** for the whole app. Native callbacks are batched and dispatched on `Up.Thread` (flag `512`), not inline in the browser observer callback.

| | |
| --- | --- |
| **Enable** | `plugins: ['Observer']` |
| **Access** | `Up.Observer` |
| **Peers** | none |
| **Scope** | client-only |

**Levels:** 🟢 [Essentials](#essentials) (start here) · 🟡 [Going further](#going-further) (optional) · ⬛ [Under the hood](#under-the-hood) (optional)

---

## Essentials

> 🟢 **Essentials** — day-to-day use. Start here.

### Subscribe and unsubscribe

Call `sub` / `unsub` **after** `Up.set`.

```ts
import Up from 'upwwwards'

function onResize(entry: ResizeObserverEntry) {
  console.log(entry.contentRect)
}

Up.Observer.sub(element, [
  ['RESIZE', onResize],
  ['INTERSECTION', (entry) => console.log(entry.isIntersecting)],
  ['MUTATION', (record) => console.log(record.type), { childList: true }]
])

Up.Observer.unsub(element, [['RESIZE', onResize]])
```

Always **`unsub` when the element or component goes away** — observation does not stop when the node leaves the DOM. By default (`anonymous = false`), `unsub` stops that kind for the element **regardless of callback**; matching the same function reference only matters with `anonymous: true` (Going further).

### Kinds at a glance

| Kind | Callback arg | Options (3rd tuple item) |
| --- | --- | --- |
| `MUTATION` | `MutationRecord` | **Required** `MutationObserverInit` |
| `INTERSECTION` | `IntersectionObserverEntry` | None |
| `RESIZE` | `ResizeObserverEntry` | Optional `ResizeObserverOptions` |

Recipe: [recipes — Observer](../recipes.md#observer-resize).

---

## Going further

> 🟡 **Going further** — optional. Safe to skip.

### Option details

- `MUTATION`: `subtree: true` is **not allowed**.
- `INTERSECTION`: no options — one shared observer with browser defaults (viewport root, threshold `0`).
- `RESIZE`: avoid observing **inline** elements (ResizeObserver does not report them usefully).

### `anonymous`

Third argument on `sub` / `unsub` (default `false`). Must match between subscribe and unsubscribe.

| `anonymous` | `sub` | `unsub` |
| --- | --- | --- |
| `false` (default) | One callback per element and kind (a later `sub` replaces it) | Stops that kind for the element, whatever the callback |
| `true` | Several callbacks per element and kind | Removes only the matching callback; observation stops when none remain |

When adding a callback to an existing anonymous observation, the new ticket’s options are ignored — the first subscription’s options keep applying.

---

## Under the hood

> ⬛ **Under the hood** — internals / debug. Safe to skip.

### Shared observers

- One native observer instance **per kind** for the whole app; callbacks are stored in a `WeakMap` per element.  
- Internal dispatch order per batch: `MUTATION` → `INTERSECTION` → `RESIZE`.  
- `MUTATION` has no `unobserve`: unsubscribing disconnects and re-observes remaining elements from an internal history map.  
- Pending `Wait` wrappers (debounce / throttle / frame) on the callback are cancelled on `unsub`.  

---

## See also

- [Plugins index](../plugins.md)  
- [Core — Thread](../core.md)  
