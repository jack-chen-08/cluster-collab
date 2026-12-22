# clawhunt-mini-track

Typed WeChat mini-program tracking SDK. Four calls, nine common fields injected
automatically, no third-party analytics dependency.

```ts
import { init, track, setUser, clearUser } from 'clawhunt-mini-track';

init({ endpoint: 'https://collect.example.test/track', appVersion: '1.4.2', siteId: 'site-001' });
track('page_view', { path: 'pages/member/index' });
setUser('session-token-001');
clearUser();
```

## Requirements

| item | version |
| --- | --- |
| Node.js | >= 20.11 (uses `import.meta.dirname`) |
| TypeScript | >= 5.6 (dev dependency, ships `dist/types`) |
| Package manager | npm 10+ or pnpm 9+ |

Runtime dependencies: none. The bundle never imports an analytics SDK; the only
external surface is the mini-program `wx` global, declared in `src/wx.ts`.

## Install and verify

```bash
npm install          # dev dependencies only
npm run verify       # tsc + negative type check + build + size gate + unit tests
```

Individual targets:

| command | what it does | log |
| --- | --- | --- |
| `npm run typecheck` | `tsc --noEmit` over `src` and `__tests__` (typed AC2 cases included) | `docs/checks/ac2-typecheck.log` |
| `npm run typecheck:negative` | strips the `@ts-expect-error` guards and requires tsc to fail on the undefined event name | `docs/checks/ac2-typecheck-negative.log` |
| `npm run build` | tsc to `.build`, rollup + terser bundles, 15 KB size gate | `docs/checks/ac3-build-size.log` |
| `npm test` | vitest unit, network, session and static-scan suites | `docs/checks/ac1-unit-tests.log` |
| `npm run test:static` | AC4 device-identifier scan over `src` and `dist` | `docs/checks/ac4-static-check.log` |
| `npm run size` | re-measures the bundles already on disk | `dist/size-report.txt` |

Every step above is executed in order by `npm run verify`, which also writes the
consolidated `docs/checks/ac-states.log` table.

## API

### init(options)

```ts
init({ endpoint: string, appVersion?: string, siteId?: string }): void
```

`endpoint` is required and trimmed; an empty value throws `Error('endpoint required')`.
`appVersion` defaults to `0.0.0`, `siteId` to an empty string. Call it once at app
launch. A second call starts a fresh session id and clears the queue.

### track(event, props)

```ts
track<E extends EventName>(event: E, props: PropsOf<E>): void
```

The event name and its props come from `EventMap` in `src/event-map.ts`. Values
are checked by the compiler:

```ts
track('resource_click', { resource_id: 'res-001', position: 1 }); // ok
track('not_exist_event', { path: 'pages/a' });                    // tsc: not assignable to keyof EventMap
track('resource_click', { resource_id: 'res-001' });              // tsc: property 'position' is missing
```

### setUser(sessionToken) / clearUser()

`setUser` attaches `session_token` to every following event; `clearUser` removes
it. An empty or non-string token behaves like `clearUser`.

## Injected common fields

Nine fields are added to every event regardless of the props passed in; a prop
that collides with one of them is overwritten by the injected value and triggers
a development warning.

| field | source |
| --- | --- |
| `ts` | `Date.now()` at track time (ms) |
| `event_id` | RFC 4122 v4 UUID generated in-process (`src/uuid.ts`) |
| `session_id` | created at init, rotated when the app returns after 30 minutes or more in background |
| `page` | top `route` of `getCurrentPages()`, `unknown` when unavailable |
| `app_version` | `init({ appVersion })` |
| `sdk_version` | `SDK_VERSION` (`0.1.0`) |
| `model` | `model` of `getSystemInfoSync()` |
| `system` | `system` of `getSystemInfoSync()` |
| `networkType` | `getNetworkType()`, `unknown` on failure |

`session_id` rotation rule: the hide time is recorded on `AppHide`; `AppShow`
compares it with the current time and rotates only when the app was away
30 minutes or longer (29 min keeps it, 30 min rotates, 31 min
rotates, all covered in `__tests__/session.spec.ts`).

## Privacy: what is deliberately not collected

The SDK never reads a device identifier. It calls `getSystemInfoSync()` for
`model` and `system` only and ignores every other field of that payload. There
is no storage access, no `openid`, no login call and no advertising id: the
minimal `wx` type in `src/wx.ts` does not even declare such APIs, and
`__tests__/static-check.spec.ts` scans both `src` and the built bundles for the
forbidden names, with a planted reverse-control file to prove the scan turns red.

`getSystemInfoSync()` is deprecated in newer base libraries; the call is wrapped
in `try/catch` and falls back to `unknown`, so a future platform change cannot
break event delivery.

## Development-mode validation

When `NODE_ENV` is not `production` (the default in a mini-program dev build),
`track()` warns on the console for: unknown event name, unknown prop, missing
required prop, a prop that shadows a common field, and `track()` before `init()`
(the event is dropped in that last case). The rollup build pins
`process.env.NODE_ENV` to `"production"` before terser runs, so the released
bundle contains zero `console.warn` calls — checked by the size report.

## Package size

Measured on the committed bundles (`dist/size-report.txt`):

| file | raw | gzip | brotli |
| --- | --- | --- | --- |
| `dist/index.min.js` (CommonJS) | 4538 B | 1719 B | 1534 B |
| `dist/index.esm.min.js` (ES module) | 4512 B | 1721 B | 1542 B |

Budget is 15360 B (15 KB) for the minified bundle; the gate fails the build when
the raw byte count exceeds it or when a `console.warn` survives into `dist`.

## Feeding the generated event map

`src/event-map.ts` is a local stub that mirrors the event catalogue produced by
the upstream event-typing task. Replace the `EventMap` interface with the
generated one and keep the accompanying `EVENT_SCHEMA` in sync; the `track()`
signature, the injected fields and the tests stay unchanged.

## Layout

```
src/index.ts       public surface: init, track, setUser, clearUser, __debug
src/tracker.ts     queue, batching, request, development validation
src/session.ts     session_id lifecycle
src/system.ts      model/system/page readers
src/event-map.ts   EventMap + runtime schema mirror
src/env.ts         constants (version, 30 min, queue cap, batch size, field list)
src/uuid.ts        RFC 4122 v4 from Math.random
__tests__/         sdk, network, session, static-check specs + AC2 type cases
scripts/           build, size report, negative typecheck, verify pipeline
docs/checks/       raw logs and the AC state table
shots/             build output screenshot
```