# Scroll

Smooth scrolling via **[Lenis](https://github.com/darkroomengineering/lenis)**, loaded lazily and advanced each frame by a `Up.Thread` **driver** (`autoRaf: false`, before modifiers).

| | |
| --- | --- |
| **Enable** | `plugins: ['Scroll']` |
| **Access** | `Up.Scroll` |
| **Peer** | `lenis` |
| **Lazy** | yes — the Lenis constructor loads on the first `workspace` |
| **Config** | `{ autodrive?: boolean, lenisOptions?: … }` — `autodrive` default off (`true` calls `drive()` on the first `LIFE`). `lenisOptions` is forwarded when `drive()` creates the shared instance |

> **Warning — do not import `lenis` yourself** (except TypeScript `import type`). Manual runtime imports bypass the Vite lazy graph and can break build-time optimization. Use Lenis only through `Up.Scroll` APIs (`to`, `stop`, `start`, `workspace`, …) — access is asynchronous until the first load **and** its callback queue flush both finish (then `workspace` is sync).

**Levels:** 🟢 [Essentials](#essentials) (start here) · 🟡 [Going further](#going-further) (optional) · ⬛ [Under the hood](#under-the-hood) (optional)

---

## Essentials

> 🟢 **Essentials** — day-to-day use. Start here.

Install `lenis`, enable the plugin, restart Vite. `workspace` only loads the constructor. The shared instance starts in `drive()` (or on the first `LIFE` when `autodrive` is set). `to` / `stop` / `start` stay on their pre-Lenis fallbacks until then and do not call `drive`.

To start smooth scroll on the first page entry without an explicit `drive()` call:

```ts
plugins: [{ name: 'Scroll', config: { autodrive: true, lenisOptions: { lerp: 0.1 } } }]
```

`lenisOptions` accepts Lenis constructor options except `autoRaf`, `wrapper`, `content`, `eventsTarget`, and function options (`easing`, `prevent`, `virtualScroll`). `drive()` passes them to `new Lenis(...)` and forces `autoRaf: false` (the Thread driver calls `raf`). The shared instance is the window scroller; a custom root is a separate `new Lenis` you create in `workspace` from `bucket.Lenis`. Callbacks nested in `anchors` are still typed, but the Vite plugin serializes this config with `JSON.stringify`, so they are dropped at build.

```ts
import Up from 'upwwwards'

Up.Scroll.to('#contact', { offset: -80 })
Up.Scroll.stop()  // e.g. modal open
Up.Scroll.start()
```

| Method | Role |
| --- | --- |
| `drive()` | Create the shared instance, bind `to` / `stop` / `start`, arm scroll modifiers. A second call does nothing |
| `to(target, options?)` | Scroll to element / number / selector (Lenis `scrollTo` once `drive()` has run) |
| `stop` / `start` | Pause / resume the shared instance |

`to` / `stop` / `start` options match Lenis once `drive()` has run (`ScrollToOptions` for `to`). Safe fallbacks before that.

Modal pause: [recipes](../recipes.md#modal-open--pause-smooth-scroll).

---

## Going further

> 🟡 **Going further** — optional. Safe to skip.

Optional.

### `drive` and `workspace`

`drive()` creates the shared instance (`bucket.driver`). `workspace` only guarantees the constructor (`bucket.Lenis`). Call `drive()` first if the callback needs `driver`: a callback queued before `drive()` still sees it unset.

```ts
Up.Scroll.drive()

Up.Scroll.workspace(({ Lenis, driver }) => {
  // Lenis = constructor; driver = shared instance after drive()
  driver!.on('scroll', console.log)
})
```

### With Anime / ScrollTrigger

1. Enable **Scroll** + **Anime** with `ScrollTrigger` in Anime `plugins`.  
2. In `Anime.sub`, create tweens / `Timeline` as usual.  
3. After `drive()` (or `autodrive`), Lenis **`Thread.arm(32)`** on `scroll`, so Anime’s ScrollTrigger modifiers (`update` / refresh on scroll & resize) run in the Thread modifiers phase after the Lenis driver — no manual `ScrollTrigger.update()` listener required for the basic case.  
4. For a custom scroller element, still set up `ScrollTrigger.scrollerProxy` yourself (Lenis docs).

---

## Under the hood

> ⬛ **Under the hood** — internals / debug. Safe to skip.

Optional.

- The first `workspace` (including the one inside `drive()`) imports `lenis` and stores the constructor on the bucket. It does not create the shared instance.  
- `drive()` builds that instance from `lenisOptions`, forces `autoRaf: false`, and subscribes to **`LOAD`**. If `LOAD` has already started, the handler runs immediately. That handler registers the Thread **driver** (`raf`). Lenis `scroll` arms flag `32`. A second `drive()` returns before constructing another instance (`driver` is not reconfigurable).  
- With **`autodrive: true`**, the first **`LIFE`** calls `drive()` on the live class (`Up.patch`).  
- Lazy timing: queued `workspace` callbacks flush on `Up.Thread` after load; sync fast-path only after that flush (returned promise / `App.addWait` cover both).  
- The config type drops `wrapper`, `content`, `eventsTarget`, and function options (`easing`, `prevent`, `virtualScroll`), because this object is `JSON.stringify`'d into the virtual module.  
- Client-only. Peer required on first real use — [FAQ](../faq.md#missing-peer-gsap--lenis--three).

---

## See also

- [Plugins index](../plugins.md)  
- [Anime](anime.md) · [Core](../core.md)