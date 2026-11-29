# Decisions

Decisions that constrain how NetCheck is built today, each with its reason; Obsidian decision IDs are given where the accessible vault records them.

## Report IDs come from Rust

Report identifiers are generated only by [[src-tauri/src/report_id.rs#generate]] as `NCHK-YYYY-XXXXXXXX` (UTC year, 8 uppercase hex digits).

There is one generator for the app and the local backend ([[src-tauri/src/backend/domain.rs#is_report_id]] validates the same format). The suffix is a 32-bit keyed hash of time, a counter, and the process ID. That is unique enough for one device's history but not collision-free at scale, which makes the burst test flaky ([[tasks#Deferred#NC-08 Flaky report ID burst test]]).

## Fixed targets, enum-only IPC

The frontend can only choose a [[src-tauri/src/diagnostics.rs#DiagnosticKind]]; targets, URLs, and timeouts are Rust constants.

This removes any path from user input to a network target or shell, a course security requirement recorded in [[AGENTS.md]].

## Single platform layer

All OS-specific Rust lives under `src-tauri/src/platform/`; shared modules call its interfaces and never branch on the OS themselves.

Introduced by the mobile foundation (PR #22). Each target compiles exactly one ICMP backend and one device-name implementation, and [[src-tauri/src/platform/mod.rs#info]] exposes which backend is active so the UI can be honest about it.

## Real ICMP or nothing

A platform without a real ICMP path reports the ping tests as unavailable; no TCP, HTTP, or other probe is ever presented as ICMP.

Mobile platforms do not spawn processes, so Android and iOS use unprivileged ICMP datagram sockets (D-45, D-52) rather than a `ping` binary.

## Constant ICMP sequence on Android

Each Android echo uses a fresh socket and sequence number 1, because the kernel already gives every socket a unique identifier.

A process-wide incrementing sequence lost replies when concurrent pings passed through the emulator's NAT (measured 0/6 for 8.8.8.8 alongside 1.1.1.1). Constant per-socket sequence restored 6/6, matching iputils `ping` (D-46).

## Own address is never a gateway

An interface's own address is excluded from gateway candidates by [[src-tauri/src/network.rs#pick_gateway]] on every platform (D-51).

Found on a physical Android phone on Turkcell mobile data, where the default route points at the phone itself. See [[networking#Network snapshot#Gateway selection]].

## Darwin socket verified on macOS CI

The Darwin ICMP path is unit-tested against loopback on GitHub's macOS runner, while macOS desktop builds keep using the system `ping` (D-53).

iOS shares the XNU kernel with macOS, so this is the only reproducible check of the socket logic available without an iOS device in CI. It does not prove on-device iOS behavior.

## netdev features per target

`netdev` is built with default features off: `gateway` on every target, `android-extra` only on Android, and `apple-system-configuration-extra` only on macOS.

The SystemConfiguration symbols that netdev's default Apple feature uses are `API_UNAVAILABLE(ios)` in the iOS SDK. Linking the framework only hid the problem (PR #28). iOS therefore uses Network.framework, `getifaddrs`, route `sysctl`, and `/etc/resolv.conf`, which is why iOS DNS server discovery is weaker ([[networking#Network snapshot#DNS servers and device name]]).

## Least-privilege mobile permissions

Android declares only `INTERNET` and `ACCESS_NETWORK_STATE`; iOS declares no extra usage descriptions or entitlements beyond the generated template.

`ACCESS_WIFI_STATE` is not needed because link speed is not shown (D-48). Whether iOS needs `NSLocalNetworkUsageDescription` for the gateway ping must be decided on a physical device (D-54; [[tasks#Open work#NC-04 iOS local network permission]]).

The inventory is a static contract in [[src-tauri/src/platform/permissions.rs]] (one table per target, selected by [[src-tauri/src/platform/permissions.rs#inventory]]) and is explained to the user on `/izinler` with reasons from the dictionary; tests keep it equal to the Android source and merged manifests, the iOS `Info.plist` and the capability file ([[tests#Permission inventory]]). No permission is requested at runtime, so there is no request command and no live permission state is shown. The notification plugin proposed for PR #52 was not adopted: no feature produces notifications, its Android library would have merged `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED` and `WAKE_LOCK` into the manifest, and `notification:default` would have exposed every plugin command to the webview ([[docs/izinler.md]]).

## No container queries

Responsive rules use media queries only, because the iOS deployment target is 15.0 and WKWebView lacks `@container` before iOS 16.

Recorded with the responsive layout (PR #30); see [[frontend#Responsive layout]].

## Local-first storage

Reports, history, and theme are stored in WebView `localStorage`; there is no server, account, or sync in the shipped screens.

The SQLite backend from PR #31 is a separate, temporary layer meant to keep command names stable when a server is introduced. It does not change where the current screens store data ([[architecture#Local SQLite backend]]).

## Admin panel on the local backend

The admin panel talks to the local SQLite backend only through the Tauri IPC boundary, behind a local sign-in, with every permission decided in Rust; its colors come only from the app's tokens.

The instructor asked for the AI Studio panel to live in the main project, follow the project rules (branch and PR, no hard-coded colors, texts from a dictionary), and then retire the separate repository. On 2026-10-21 the owner's authorization covered only the interface: mock and seed data were dropped and data screens said they were not connected, because the data features need the backend, login and remote management that [[AGENTS.md]] lists as out of scope (conflict C-3 in [[docs/course-compliance.md]]). On 2026-10-28 the owner chose to keep the real integration from PR #32 instead of a mock panel and to harden it first: the backend fixes and tests in [[tests#Local backend]], then one canonical panel in [[admin]] wired through [[admin/api/index.ts#api]] ([[architecture#Admin panel]]). The owner merged the branch as PR #48 (`9c74c34`) on 2026-10-28. That is an implementation decision by the repository owner; the instructor's course-scope answer C-3 remains pending and the merge does not stand in for it ([[tasks#Open work#NC-16 Conflicting course requirements]]).

The panel's code is written with Tailwind utilities. Rewriting it in plain CSS was rejected as a large, error-prone change, so Tailwind was kept but limited to `admin/styles/admin.css`, with its palette replaced by token names. `react-router-dom` was dropped in favour of Astro pages.

## Turkish-first interface

Turkish is the default app language; the user can switch app screens to English, Arabic or Persian, and Arabic and Persian are RTL.

Originally only the information pages were multilingual. Course Tasks 12–14 require switching the app language and four-language state and detail texts, and [[AGENTS.md]] treats task files as binding, so on 2026-10-21 the owner authorized an app language setting (conflict C-2 in [[docs/course-compliance.md]]; instructor confirmation pending). To keep the change small, only texts moved into the dictionary are translated; see [[frontend#Localization]].

## Style CSP nonces disabled

Tauri asset CSP modification is disabled for `style-src` in [[src-tauri/tauri.conf.json]] so Astro ClientRouter can apply styles fetched with later pages.

Tauri's generated style nonce is absent from the first document's CSP on ClientRouter navigation; CSP3 then ignores `'unsafe-inline'` while a nonce is present. `script-src` remains protected, including Tauri's inline script hashes/nonces. The local release executable retained all three stylesheets and had no CSP errors after navigation; see [[docs/istemler/csp-stil-nonce.md]].
