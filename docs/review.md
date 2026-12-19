# Ooblin review, 17 December 2026

**Keep Tauri and Svelte.** A GPUI Kit port is feasible. The strongest reason to do it would be a measurable improvement in KVM or a much simpler desktop app to maintain. The two prototype tests below establish feasibility. Neither establishes that benefit. The two highest priority findings were in Rust. Both were fixed after the review.

## Follow-up fixes, 18 December 2026

- [Saved logins](../crates/ooblin/src/connections.rs#L158) can authenticate in parallel. Each host serializes its credential reads and writes, including Forget. A superseded login cannot write a password. Forget removes the old password before waiting for a console to close. A one-off command-line login keeps the saved username with its password. The [regression tests](../crates/ooblin/src/connections/tests.rs) use keyring's in-memory store.
- [FRU writes](../crates/ooblin-core/src/ipmi/client.rs#L215) validate the requested edit before unlocking. A timeout ends the session, so Ooblin can open another one to relock. A failed relock reports whether the write succeeded. [Normal exit](../crates/ooblin/src/connections.rs#L229) and [update installation](../crates/ooblin/src/main.rs) wait for active settings and credential writes, even after disconnect. Closing can therefore take longer than the five seconds allowed for console cleanup. A forced process kill, a crash or a BMC that refuses the lock can still leave the FRU unlocked.

## What I would fix next

| Priority | What can go wrong | Smallest useful next change |
| --- | --- | --- |
| Medium | [AMT status](../crates/ooblin-core/src/amt/status.rs#L38) fetches power and boot capabilities while the live indicator makes the same requests. Both wait on the same connection. | Measure the mock's request count at login. If changing the public library contract is acceptable, remove the duplicate snapshot from status and keep the live read. The current patch preserves the library's status fields. |
| Lower | [Device.svelte](../ui/src/device/Device.svelte#L63) accepts any component and [casts its data](../ui/src/device/Device.svelte#L565) to `never`. A command and its page can silently get out of sync. | Check command results against page props at the point that declares each tab. Use the existing generated types. Avoid a second handwritten model of the protocols. |

## Power and KVM

The commands to power off a host already existed. There were three separate problems. The menu showed unsupported commands, optional AMT boot data could block basic power controls, and the Status page could keep saying **On** after the live reading changed. The new [Power menu](../ui/src/device/Power.svelte) shows supported actions, explains prerequisites, confirms disruptive commands and shares the live reading with Status and the sidebar. After a shutdown it checks every three seconds for a minute, then warns if the host still reports **On**. A failed graceful shutdown never triggers a forced one.

| Connection | Host shutdown | Management controller restart |
| --- | --- | --- |
| Intel AMT | The [MS-02 recording](../fixtures/ms-02/wsman/CIM_ServiceAvailableToElement.Pull.xml) advertises 8 (forced) and omits 12 (graceful). [Intel](https://software.intel.com/sites/manageability/AMT_Implementation_and_Reference_Guide/WordDocuments/intelamtpowerstatetransitions.htm) describes how LMS enables graceful transitions and how firmware reports the choices currently available. | Outside this feature. |
| Supermicro | Redfish `ComputerSystem.Reset` with `GracefulShutdown` or `ForceOff`, as advertised. | [Manager.Reset](https://www.supermicro.com/en/support/faqs/faq.php?faq=23675) with `GracefulRestart`. The host keeps its power state. Expect KVM, console and virtual media to disconnect. |
| IPMI | Chassis Control 5 requests OS shutdown. Control 0 cuts power. The OS may ignore a soft request. | [Cold Reset](https://www.supermicro.com/en/support/faqs/faq.php?faq=19673), application command 0x02. A missing reply leaves the result unknown. Ooblin does not resend it on timeout. |
| Generic Redfish | Uses the system's advertised reset types, including those in ActionInfo. | Left out until manager selection and support for its reset action are confirmed. |

The tests distinguish host and controller commands on the wire. The X10 mock changes its reported host state and drops KVM on a Redfish controller reset. It does not simulate the controller's downtime. The AMT recording accepts a command and replays its original state, so it tests the warning. A physical power transition still needs hardware verification.

## What stays simple

- Keep protocol knowledge in [ooblin-core](../crates/ooblin-core/src/client.rs). Supermicro already composes IPMI and Redfish. The four explicit variants make unsupported combinations visible. A new plugin or trait hierarchy would add work each time a command applies to only one vendor.
- Keep the independently owned screen, serial and disk image sessions. A device can be hidden for minutes. Closing an old screen must never close its replacement. The existing session IDs and [tests](../crates/ooblin/src/connections/tests.rs) earn their complexity.
- Share what changes together. The power menu owns polling, confirmation and feedback. Tabs declare their write command, so generic Redfish Sensors no longer occupies the Settings position. Help and Power use the same menu styling. The sidebar preserves room for device names even with long firmware versions.
- Keep HTTP policy in [net](../crates/ooblin-core/src/net/mod.rs). The existing 8 MiB limit now covers each buffered Redfish and Supermicro web reply as well as AMT, including the unauthenticated probe. Larger resources will be rejected. [HTTPS-only requests](https://docs.rs/reqwest/0.13.5/reqwest/struct.ClientBuilder.html#method.https_only) also prevent redirects to cleartext. Editing the login host clears the previous host's certificate prompt.
- Preserve the generated Rust-to-TypeScript bindings. The production build reports one 505 kB JavaScript chunk (141 kB gzipped). Profile startup before splitting xterm into a separate load. The app ships these assets locally.

## GPUI Kit 1.0

Longbridge's [1.0 release](https://github.com/longbridge/gpui-kit/releases/tag/v1.0.0) gives the Kit's own API a compatibility commitment, adds a real-window driver and defaults to Zed's GPUI 0.3.0. Re-exported GPUI APIs can still break on Kit minor releases. The [installation guide](https://gpui-kit.com/docs/installation/) covers all three desktop platforms. This makes forms, menus, focus and UI testing credible reasons to try it again.

I built a separate macOS project with `gpui-kit = "=1.0.0"`, its `test-support` feature, and local paths to Ooblin's core and mock. The default backend failed on the repository's Rust 1.98.1 and on 1.99.1. In this dependency resolution `gpui-macros 0.3.0` calls [str::trim_prefix](https://doc.rust-lang.org/stable/std/primitive.str.html#method.trim_prefix). Both headless tests passed on an isolated Rust 1.100.0. The scratch project also resolved rustls 0.23.49, which warns about deprecated TLS builders in the core and mock. The experiment did not change the project's toolchain or dependency versions.

1. **Power controls** rendered from Ooblin's own `Power` and `PowerAction`. Clicking each button produced the distinct `SoftOff` and `Off` values directly. A Rust view can dispense with the command and binding layer for this.
2. **KVM** used the recorded X10 through the real decoder. A headless window reused a 1024 × 768 background (3 MiB of pixels) and overlaid the next 16 × 16 cursor change (1 KiB) after RGBA-to-BGRA conversion. The test checked buffer sizes and background reuse. It assumed this recording's geometry. It did not measure GPU uploads, frame latency, or arbitrary overlapping updates.

The [current canvas](../ui/src/device/Kvm.svelte#L62) can already apply arbitrary changed rectangles in place. A native port needs bounded image lifetimes during scrolling, resolution changes, keyboard capture and release, and equivalent mouse handling. The [serial console](../ui/src/device/Sol.svelte) relies on xterm for terminal behavior. A plausible Rust replacement, [gpui-terminal](https://github.com/pilgrimagesoftware/gpui-terminal), accepts a byte transport, but its [manifest](https://github.com/pilgrimagesoftware/gpui-terminal/blob/main/Cargo.toml) pinned Kit 0.13.0 at review time. Test scrollback, selection, paste, escape sequences and reconnect before dropping xterm. The [Iced and egui review](../HANDOVER.md#L461) found that terminal behavior was easy to lose.

**Revisit the decision with one working console window.** Run the same AMT and X10 recordings on Linux, macOS and Windows. Compare input latency, CPU, peak and steady memory, and redraws with one connection visible and another hidden. Include serial interaction, reconnect and close. Require a clear user benefit and a plan for the [existing installers and signed updates](../.github/workflows/ci.yml), single-instance launch and keychain integration before porting the remaining pages.

## Scope and verification

Three passes covered the Rust library, Tauri shell, Svelte views, mock recordings, tests and build configuration. The initial review took the source from 23,310 to 23,524 lines. The follow-up fixes took it to 23,753, with 163 of those extra 229 lines in tests. The count includes 451 generated lines across the same 93 Rust, Svelte, TypeScript and CSS files as after the initial review. The only dependency change was to use the existing keyring-core crate directly in tests.

After the follow-up fixes, 219 workspace tests passed on macOS, both Clippy configurations passed, and the production UI and verify app built. The initial review exercised the hidden app with the MS-02, X10 and DMTF rack server. For the fixes, the X10 mock recorded the unlock, write and relock through both Supermicro and IPMI, and the asset tag survived reconnecting. Tests exercised shutdown during a write and concurrent logins with an in-memory keychain. Real hardware, Linux, Windows and production CSP were outside this run.
