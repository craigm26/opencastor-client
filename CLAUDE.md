# CLAUDE.md — opencastor-client

Flutter web app for remote fleet management of OpenCastor robots. Deployed at **[app.opencastor.com](https://app.opencastor.com)** via Cloudflare Pages. Apache 2.0 + managed SaaS; business/legal detail lives in the private [opencastor-ops](https://github.com/craigm26/opencastor-ops) repo.

> **Design system:** Read `DESIGN.md` before making any UI changes. Never use magic numbers — always reference `AppTheme`, `Spacing`, and `AppRadius`.

Keep this file short — it loads every session. Add gotchas and rationale; the `lib/` layout and provider list are readable from the source.

---

## Architecture — MVVM, and the rules that aren't obvious from the tree

Follows the [Flutter Architecture Guide](https://docs.flutter.dev/app-architecture/guide): **Views → ViewModels → Repositories → Services**.

| Layer | Classes | Rule |
|---|---|---|
| **View** | `*Screen`, `*Widget` | Display state, call Commands only. Zero business logic. |
| **ViewModel** | `*ViewModel`, Riverpod providers | Convert repo data to UI state. Expose Commands. |
| **Repository** | `*Repository` (abstract) | Source of truth. Caching, error handling, retry logic. |
| **Service** | `Firestore*Service`, `AuthService` | Wraps a raw API (Firebase SDK). Stateless. |

- **Views are dumb.** No `ref.read(robotRepositoryProvider)` in screen files — only `ref.watch(someProvider)` and `ref.read(someCommand.notifier).method()`.

  ```dart
  onEstop: () => ref.read(estopCommandProvider.notifier).send(robot.rrn),   // ✅
  onEstop: () => ref.read(robotRepositoryProvider).sendEstop(robot.rrn),    // ❌
  ```

- **One ViewModel per screen**, owning all providers for its feature in `*_view_model.dart`. Screens import from there.
- **Depend on abstract repositories**, never on `FirestoreRobotService` directly — the DI binding is `robotRepositoryProvider`.
- **`AuthService` is the single source of auth.**
- **`fleetProvider` watches `authStateProvider`** so it rebuilds on sign-in/out. Never capture `uid` once at build time.
- **Unidirectional flow**: Firestore → Repository → ViewModel → View; user events → Command → Repository → Firestore.
- **Command state uses the sealed-class pattern** (`EstopIdle` / `EstopSending` / `EstopSent` / `EstopError`).
- **The domain layer is optional** — add use-cases only when logic is shared across ViewModels. Not needed yet.

---

## Safety invariants (Protocol 66) — never remove or weaken

1. **ESTOP is never rate-limited** — `CommandScope.safety` bypasses all rate limiting in Cloud Functions `relay.ts`.
2. **A confirmation modal is required** for every `CommandScope.control` command — `ControlViewModel.execute()` enforces this by requiring the screen to show the dialog *before* calling execute.
3. **Protocol 66 runs locally on the robot** — `castor bridge` enforces safety regardless of what the cloud sends.
4. **R2RAM consent is required** for cross-robot access — enforced in Cloud Functions `consent.ts`.

---

## Backend shape (Firebase project `opencastor`, region `nam5`)

```
/robots/{rrn}                   Robot registration + live telemetry
/robots/{rrn}/commands/{cmdId}  Command queue + results
/robots/{rrn}/alerts/{id}       Safety alerts
/robots/{rrn}/consent_requests  R2RAM inbound requests
/robots/{rrn}/consent_peers     Approved robot peers
```

Cloud Functions: `sendCommand` (validates R2RAM scope, rate-limits, relays), `resolveConsent`, `requestConsent`, `revokeConsent`, `registerFcmToken`. Auth is Google Sign-In (`signInWithRedirect` on web, `GoogleSignIn` on native).

**Robots connect outbound-only to Firestore — no public ports.** The robot API token never reaches the Flutter app; it exists only in Cloud Functions env vars.

**Credential handling:** real `firebase_options.dart` and `google-services.json` live ONLY as GitHub Secrets. The repo commits `REPLACE_WITH_*` placeholders, and CI injects the real values before build via `FIREBASE_OPTIONS_DART` / `GOOGLE_SERVICES_JSON`.

---

## RCAN (consumer side)

- **RRN** — `RRN-000000000001` format, unique robot identifier.
- **RURI** — `rcan://[org].[model].[instance]`, the routing address.
- **R2RAM** consent scopes: `discover(0) < status(1) < chat(2) < control(3) < safety(99)`. A higher scope satisfies a lower one (control implies chat). **ESTOP is the exception — any authenticated owner can send it regardless of scope.**
- Message-type integers are defined in `rcan-py/rcan/message.py` and are stable per spec; see [rcan.dev/compatibility](https://rcan.dev/compatibility) for the current spec version.

---

## Gotchas

- **Web renderer is `html`, not `canvaskit`** — ~1.5MB vs ~6MB, significantly faster TTI. Don't "fix" this to the default.
- **iOS Firebase config is still a placeholder** — needs `flutterfire configure --platforms=ios` run on macOS. Android package `com.craigm26.opencastor_client`; iOS bundle `com.craigm26.opencastorClient`.
- **EU AI Act compliance deadline: 2026-08-02.**

---

## ⚠️ Unresolved: this repo's deploy depends on GitHub Actions

`.github/workflows/build.yml` and `deploy-web.yml` build and ship to Cloudflare Pages, and they are also what injects the Firebase credentials. That conflicts with the standing operator doctrine that CI and deploys skip GitHub Actions and run locally. Unlike other repos, the conflict is load-bearing here — a local deploy would need another way to inject secrets. **Resolve this and delete this section.** Until then, don't assume either path works without checking.
