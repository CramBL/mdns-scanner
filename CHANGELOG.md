# Changelog

## [unreleased]

### Dependencies

- `log`: 0.4.34 → 0.4.35 ([#335](https://github.com/CramBL/mdns-scanner/pull/335))
- `regex`: 1.13.1 → 1.13.2 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `ratatui-textarea`: 0.9.3 → 0.9.5 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `rlimit`: 0.11.0 → 0.12.0 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `smallvec`: 1.16.4 → 1.16.6 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `toml`: 1.1.8+spec-1.1.0 → 1.2.3+spec-1.1.0 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `toml_edit`: 0.25.17+spec-1.1.0 → 0.25.21+spec-1.1.0 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `rstest`: 0.28.0 → 0.29.1 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `hickory-proto`: 0.26.3 → 0.26.4 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `anyhow`: 1.0.104 → 1.0.105 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `zip`: 9.1.3 → 9.9.0 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `url`: 2.5.8 → 2.5.9 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- `pin-project-lite`: 0.2.17 → 0.2.19 ([#339](https://github.com/CramBL/mdns-scanner/pull/339))
- Replace unmaintained `chrono` with `jiff` for log timestamps.

## [1.0.2] - 2026-10-29

### Dependencies

- Raise the minimum supported Rust version to 1.95.0 and update `parking_lot` to 0.13.0, `aes` to 0.9.3, and `uuid` to 1.29.0.
- Refresh `Cargo.lock`, including `zip` 9.1.3, `lzma-rust2` 0.23.0, and `typed-path` 0.13.0.
- Update the `tempfile` dependency on `getrandom` to 0.4.3.
- Update `rustls`/`rustls-webpki`/`ctutils`/`webpki-root-certs` to fix various vulnerabilities ([#329](https://github.com/CramBL/mdns-scanner/pull/329))
- `ratatui-textarea`: 0.9.2 → 0.9.3 ([#329](https://github.com/CramBL/mdns-scanner/pull/329))
- `dns-lookup`: 4.0.1 → 4.0.2 ([#329](https://github.com/CramBL/mdns-scanner/pull/329))
- `insta`: 1.48.0 → 1.49.0 ([#329](https://github.com/CramBL/mdns-scanner/pull/329))
- `tokio`: 1.53.1 → 1.54.1 ([#332](https://github.com/CramBL/mdns-scanner/pull/332))
- `axoupdater`: 0.10.2 → 0.10.3 ([#332](https://github.com/CramBL/mdns-scanner/pull/332))
- `smallvec`: 1.16.2 → 1.16.3 ([#332](https://github.com/CramBL/mdns-scanner/pull/332))
- `proptest`: 1.11.0 → 1.12.0 ([#332](https://github.com/CramBL/mdns-scanner/pull/332))
- `rstest`: 0.27.0 → 0.28.0 ([#332](https://github.com/CramBL/mdns-scanner/pull/332))
- `arboard`: 3.6.1 → 3.7.0 ([#332](https://github.com/CramBL/mdns-scanner/pull/332))
- `zip`: 8.6.0 → 9.0.5 ([#332](https://github.com/CramBL/mdns-scanner/pull/332))

## [1.0.1] - 2026-09-30

### Fixed

- Join the mDNS multicast group for DNS-SD discovery so responses sent to `224.0.0.251:5353` are received, as required by [RFC 6762 5.2](https://www.rfc-editor.org/rfc/rfc6762.html#section-5.2) ([#315](https://github.com/CramBL/mdns-scanner/issues/315)).
- Ignore Known Answers in mDNS query packets during DNS-SD discovery, as required by [RFC 6762 7.1](https://www.rfc-editor.org/rfc/rfc6762.html#section-7.1); [18.2](https://www.rfc-editor.org/rfc/rfc6762.html#section-18.2) defines the query/response bit ([#316](https://github.com/CramBL/mdns-scanner/issues/316)).
- Ignore mDNS responses from UDP source ports other than 5353 or with a non-zero OPCODE, as required by [RFC 6762 6](https://www.rfc-editor.org/rfc/rfc6762.html#section-6) and [18.3](https://www.rfc-editor.org/rfc/rfc6762.html#section-18.3) ([#317](https://github.com/CramBL/mdns-scanner/issues/317)).
- Correct IPv4 host counts and scanning ranges, including `/0`, `/31`, and `/32` networks, [RFC 3021 2.1](https://www.rfc-editor.org/rfc/rfc3021.html#section-2.1) treats both `/31` addresses as hosts on point-to-point links ([#321](https://github.com/CramBL/mdns-scanner/issues/321)).
- DNS-SD service-type enumeration now recognizes PTR owner names regardless of letter case, as required by [RFC 1035 2.3.3](https://www.rfc-editor.org/rfc/rfc1035.html#section-2.3.3) ([#320](https://github.com/CramBL/mdns-scanner/issues/320)).

### Dependencies

- `dns-lookup`: 3.0.1 → 4.0.1 ([#314](https://github.com/CramBL/mdns-scanner/pull/314))
- `dirs`: 6.0.0 → 7.0.0 ([#314](https://github.com/CramBL/mdns-scanner/pull/314))
- `rstest`: 0.26.1 → 0.27.0 ([#314](https://github.com/CramBL/mdns-scanner/pull/314))

## [1.0.0] - 2026-09-24

MDNS Scanner now runs on Android (Termux), see the [readme installation section for details](https://github.com/CramBL/mdns-scanner#on-android-with-termux)

### Added

- `ui.emojis` config option to turn off all emojis in the UI.
- Clipboard support is now optional and off by default on Android/Termux, where it can't build anyway.
- Enable the `wayland-data-protocol` feature on `arboard` which will attempt to initialize the clipboard under Wayland if `WAYLAND_DISPLAY` is set.

### Dependencies

- `hickory-proto`: 0.26.1 -> 0.26.3
- `tikv-jemallocator`: 0.6.1 → 0.7.1
- Migrate from `tui-textarea` to `ratatui-textarea` and update from `0.7.0` to `0.9.2`

## [0.28.0] - 2026-08-16

### Added

- Port scanning of the host selected in the table: choose from the standard port ranges or a custom list, optionally check the multicast DNS port. Each host keeps its last result, shown in the info popup.
- A dedicated port-scan thread count, separate from the network scan, defaulting to `dynamic` or a fixed value from 1-8192.

### Dependencies

- Run `cargo update` (fixes [RUSTSEC-2026-0253](https://osv.dev/vulnerability/RUSTSEC-2026-0253))
- `tokio`: 1.53.0 → 1.53.1 ([#284](https://github.com/CramBL/mdns-scanner/pull/284))
- `toml`: 1.1.2+spec-1.1.0 → 1.1.3+spec-1.1.0 ([#284](https://github.com/CramBL/mdns-scanner/pull/284))
- `toml_edit`: 0.25.12+spec-1.1.0 → 0.25.13+spec-1.1.0 ([#284](https://github.com/CramBL/mdns-scanner/pull/284))
- `thiserror`: 2.0.18 → 2.0.19 ([#284](https://github.com/CramBL/mdns-scanner/pull/284))
- `clap`: 4.6.2 → 4.6.4 ([#284](https://github.com/CramBL/mdns-scanner/pull/284))

## [0.27.5] - 2026-07-19

Maintenance release. Prebuilt binaries are now built with Rust `1.97.1` which
fixes a rare miscompilation that could affect previous versions.

### Dependencies

- Update Rust from 1.94 to 1.97.1
- `console`: 0.16.3 → 0.16.4 ([#279](https://github.com/CramBL/mdns-scanner/pull/279))
- `tokio`: 1.52.3 → 1.53.0 ([#281](https://github.com/CramBL/mdns-scanner/pull/281))
- `tikv-jemallocator`: 0.6.1 → 0.7.0 ([#281](https://github.com/CramBL/mdns-scanner/pull/281))
- `socket2`: 0.6.4 → 0.6.5 ([#281](https://github.com/CramBL/mdns-scanner/pull/281))
- `regex`: 1.12.4 → 1.13.1 ([#281](https://github.com/CramBL/mdns-scanner/pull/281))
- `clap`: 4.6.1 → 4.6.2 ([#281](https://github.com/CramBL/mdns-scanner/pull/281))
- `anyhow`: 1.0.103 → 1.0.104 ([#281](https://github.com/CramBL/mdns-scanner/pull/281))

## [0.27.4] - 2026-07-03

### Fixed

- Services on busy networks were discovered but never appeared in the table. Responses arriving out of order, such as an address record before the service record that references it, are now resolved instead of dropped, and the discovery window stays open long enough to collect late responses.
- Hostname matching is now case-insensitive and tolerates trailing dots, as required by RFC 6762, so services advertised with a different casing than their address records resolve correctly.
- Hosts announcing several addresses now show their services on every address instead of only the last one seen.
- Distinct services sharing an instance name but having different types are no longer merged into one.
- The same hostname no longer appears twice for one address when both the regular DNS lookup and the mDNS lookup resolve it.

## [0.27.3] - 2026-06-27

Maintenance release, bumps some dependencies that released bug fixes.

## Changed

- `quinn-proto`: 0.11.14 -> v0.11.15 [RUSTSEC-2026-0185](https://osv.dev/vulnerability/RUSTSEC-2026-0185)
- cargo update, fixes issues in `log` and `anyhow`

## [0.27.2] - 2026-06-21

This release is primarily a maintenance update, but it includes a major version bump to `hickory-proto` (0.25 -> 0.26). The core DNS parsing engine, resulting in a leaner scanner and more reliable handling of malformed packets from quirky network devices.

### Dependencies

- `hickory-proto`: 0.25.2 -> 0.26.1
- `tokio`: 1.51.1 → 1.52.3
- `mimalloc`: 0.1.48 → 0.1.52
- `clap`: 4.6.0 → 4.6.1
- `pastey`: 0.2.1 → 0.2.3
- `zip`: 8.5.1 → 8.6.0
- Run `cargo update`
- `socket2`: 0.6.3 → 0.6.4 ([#271](https://github.com/CramBL/mdns-scanner/pull/271))
- `chrono`: 0.4.44 → 0.4.45 ([#273](https://github.com/CramBL/mdns-scanner/pull/273))
- `regex`: 1.12.3 → 1.12.4 ([#273](https://github.com/CramBL/mdns-scanner/pull/273))
- `log`: 0.4.30 → 0.4.32 ([#273](https://github.com/CramBL/mdns-scanner/pull/273))
- `smallvec`: 1.15.1 → 1.15.2 ([#273](https://github.com/CramBL/mdns-scanner/pull/273))
- `insta`: 1.47.2 → 1.48.0 ([#273](https://github.com/CramBL/mdns-scanner/pull/273))
- `tikv-jemallocator`: 0.6.1 → 0.7.0 ([#274](https://github.com/CramBL/mdns-scanner/pull/274))
- `ratatui`: 0.30.0 → 0.30.2 ([#274](https://github.com/CramBL/mdns-scanner/pull/274))
- `config`: 0.15.22 → 0.15.24 ([#274](https://github.com/CramBL/mdns-scanner/pull/274))
- `tui-popup`: 0.7.4 → 0.7.6 ([#274](https://github.com/CramBL/mdns-scanner/pull/274))

## [0.27.1] - 2026-04-15

### Fixed

- Fix `row_highlight_secs` not persisting to the config on save
- Update `rand` to fix [RUSTSEC-2026-0097](https://rustsec.org/advisories/RUSTSEC-2026-0097)
- Update `rustls-webpki` to fix [RUSTSEC-2026-0098](https://osv.dev/vulnerability/RUSTSEC-2026-0098) & [RUSTSEC-2026-0099](https://osv.dev/vulnerability/RUSTSEC-2026-0099)

## [0.27.0] - 2026-04-14

### Added

- Copying a multi-line cell now enters sub-line selection mode to allow copying just a single line or all
- Customizable UI themes: choose from dark, light, gruvbox dark, nord, solarized, tokyo night, and pitch in the config window.
- New config option to control how long a row stays highlighted green after new information arrives for it, such as when a host responds to a scan, its hostname resolves via mDNS, or a service is discovered. Set to zero to disable the highlight entirely.

### Fixed

- Fix spurious debug assert when a service hostname was stripped as redundant and a subsequent mDNS announcement re-supplied it
- Fix duplicate hostname entries on dual-stack hosts where the reverse DNS result and the mDNS absolute FQDN differed only by a trailing dot
- Reduced memory usage

### Changed

- Improve config window scaling
- Improve doc comment word-wrapping and positioning

### Dependencies

- `toml_edit`: 0.25.7+spec-1.1.0 → 0.25.8+spec-1.1.0 ([#240](https://github.com/CramBL/mdns-scanner/pull/240))
- `proptest`: 1.10.0 → 1.11.0 ([#240](https://github.com/CramBL/mdns-scanner/pull/240))
- `semver`: 1.0.27 → 1.0.28 ([#247](https://github.com/CramBL/mdns-scanner/pull/247))
- `insta`: 1.46.3 → 1.47.2 ([#247](https://github.com/CramBL/mdns-scanner/pull/247))
- `tokio`: 1.50.0 → 1.51.1 ([#249](https://github.com/CramBL/mdns-scanner/pull/249))
- `tui-popup`: 0.7.2 → 0.7.4 ([#249](https://github.com/CramBL/mdns-scanner/pull/249))
- `zip`: 8.4.0 → 8.5.1 ([#249](https://github.com/CramBL/mdns-scanner/pull/249))
- Run `cargo update`

## [0.26.3] - 2026-03-23

### Fixed

- Fix debug/test panic and silent dropping of valid DNS-SD services when mDNS records arrived out of order (e.g. TXT/SRV before PTR)

### Dependencies

- `toml`: 0.9.12+spec-1.1.0 → 1.0.6+spec-1.1.0 ([#235](https://github.com/CramBL/mdns-scanner/pull/235))
- `toml_edit`: 0.24.1+spec-1.1.0 → 0.25.4+spec-1.1.0 ([#235](https://github.com/CramBL/mdns-scanner/pull/235))
- `console`: 0.16.2 → 0.16.3 ([#237](https://github.com/CramBL/mdns-scanner/pull/237))
- `config`: 0.15.19 → 0.15.21 ([#237](https://github.com/CramBL/mdns-scanner/pull/237))
- `tempfile`: 3.26.0 → 3.27.0 ([#237](https://github.com/CramBL/mdns-scanner/pull/237))
- `clap`: 4.5.60 → 4.6.0 ([#237](https://github.com/CramBL/mdns-scanner/pull/237))

## [0.26.2] - 2026-03-07

### Changed

- Update Rust version from 1.93 to 1.94

### Dependencies

- `tempfile`: 3.24.0 → 3.25.0 ([#226](https://github.com/CramBL/mdns-scanner/pull/226))
- `proptest`: 1.9.0 → 1.10.0 ([#226](https://github.com/CramBL/mdns-scanner/pull/226))
- `axoupdater`: 0.9.1 → 0.10.0
- `tokio`: 1.49.0 → 1.50.0 ([#230](https://github.com/CramBL/mdns-scanner/pull/230))
- `chrono`: 0.4.43 → 0.4.44 ([#230](https://github.com/CramBL/mdns-scanner/pull/230))
- `strum`: 0.27.2 → 0.28.0 ([#230](https://github.com/CramBL/mdns-scanner/pull/230))
- `socket2`: 0.6.2 → 0.6.3 ([#230](https://github.com/CramBL/mdns-scanner/pull/230))
- `clap`: 4.5.57 → 4.5.60 ([#230](https://github.com/CramBL/mdns-scanner/pull/230))
- `anyhow`: 1.0.100 → 1.0.102 ([#230](https://github.com/CramBL/mdns-scanner/pull/230))
- `zip`: 7.2.0 → 8.2.0 ([#230](https://github.com/CramBL/mdns-scanner/pull/230))
- Run `cargo update`

## [0.26.1] - 2026-02-03

### Changed

- Format F keys like F11 as `F11` instead of `F(11)`
- Keybindings are now sorted by length in the keybindings popup, with shorter (usually simpler) keystrokes appearing first. Keystrokes of equal length are sorted alphabetically.
- Removed dependency on the `derive_deref` crate
- Update from rust version `1.91` to `1.93`
- Configuration files now support TOML spec 1.1.0

### Dependencies

- `console`: 0.16.1 → 0.16.2 ([#215](https://github.com/CramBL/mdns-scanner/pull/215))
- `toml_edit`: 0.23.9 → 0.24.0+spec-1.1.0 ([#215](https://github.com/CramBL/mdns-scanner/pull/215))
- `pastey`: 0.2.0 → 0.2.1 ([#215](https://github.com/CramBL/mdns-scanner/pull/215))
- `reqwest`: 0.12.24 → 0.12.28 ([#215](https://github.com/CramBL/mdns-scanner/pull/215))
- `tokio`: 1.48.0 → 1.49.0 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `chrono`: 0.4.42 → 0.4.43 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `socket2`: 0.6.1 → 0.6.2 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `ratatui`: 0.29.0 → 0.30.0 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `rlimit`: 0.10.2 → 0.11.0 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `toml`: 0.9.8 → 0.9.11+spec-1.1.0 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `thiserror`: 2.0.17 → 2.0.18 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `insta`: 1.44.3 → 1.46.3 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `clap`: 4.5.53 → 4.5.56 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `tui-popup`: 0.6.2 → 0.7.2 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))
- `zip`: 6.0.0 → 7.2.0 ([#221](https://github.com/CramBL/mdns-scanner/pull/221))

## [0.26.0] - 2025-12-07

### Added

- Customizable keybindings with a `keymap.toml` configuration file (see the default [here](./docs/default_keymap.toml))
- Validate `keymap.toml` with the `check-keymap` sub-command
- Keybindings popup accessible with `?`

### Changed

- `y` now also copies to clipboard
- Removed support for complex and unintuitive modifier combinations, such as `ctrl-shift-alt-esc` for closing a window, and `ctrl-shift-enter` for select
- Removed help footer and "compact mode" setting

### Fixed

- IP info table row selection no longer resets when reaching the last visible row with `hide_bare_ips` enabled

### Dependencies

- Run cargo update
- `clap`: 4.5.51 → 4.5.53 ([#199](https://github.com/CramBL/mdns-scanner/pull/199))
- `pastey`: 0.1.1 → 0.2.0 ([#199](https://github.com/CramBL/mdns-scanner/pull/199))
- `insta`: 1.43.2 → 1.44.3 ([#201](https://github.com/CramBL/mdns-scanner/pull/201))

## [0.25.2] - 2025-11-24

### Changed

- Improve ordering of some atomic operations

### Fixed

- [#196](https://github.com/CramBL/mdns-scanner/issues/196): panic on invalid gauge ratio

### Dependencies

- run `cargo update`

## [0.25.1] - 2025-11-07

### Dependencies

- Update to rust v1.91.0 and fix lints
- run `cargo update`

## [0.25.0] - 2025-11-01

- Add progress bar for network scanner progress

## [0.24.2] - 2025-11-01

### Changed

- Selecting next/previous table row no longer wraps

### Fixed

- Fix `RTT` stats periodically getting overwritten
- Fix [#186](https://github.com/CramBL/mdns-scanner/issues/186): table stayed scrolled down when a search term was applied that filtered out items in view, but scrolling up a bit would fill the view with items again.

## [0.24.1] - 2025-10-31

### Dependencies

- Update actions
- Update `dist` to latest
- `serde`: 1.0.219 → 1.0.224 ([#173](https://github.com/CramBL/mdns-scanner/pull/173))
- `semver`: 1.0.26 → 1.0.27 ([#173](https://github.com/CramBL/mdns-scanner/pull/173))
- `config`: 0.15.15 → 0.15.16 ([#173](https://github.com/CramBL/mdns-scanner/pull/173))
- `toml_edit`: 0.23.4 → 0.23.5 ([#173](https://github.com/CramBL/mdns-scanner/pull/173))
- `toml`: 0.9.5 → 0.9.6 ([#173](https://github.com/CramBL/mdns-scanner/pull/173))
- `proptest`: 1.7.0 → 1.8.0 ([#174](https://github.com/CramBL/mdns-scanner/pull/174))
- `anyhow`: 1.0.99 → 1.0.100 ([#174](https://github.com/CramBL/mdns-scanner/pull/174))
- `tempfile`: 3.21.0 → 3.23.0 ([#176](https://github.com/CramBL/mdns-scanner/pull/176))
- `thiserror`: 2.0.16 → 2.0.17 ([#176](https://github.com/CramBL/mdns-scanner/pull/176))
- `parking_lot`: 0.12.4 → 0.12.5 ([#179](https://github.com/CramBL/mdns-scanner/pull/179))
- `socket2`: 0.6.0 → 0.6.1 ([#181](https://github.com/CramBL/mdns-scanner/pull/181))
- `regex`: 1.11.2 → 1.12.2 ([#181](https://github.com/CramBL/mdns-scanner/pull/181))
- `clap`: 4.5.47 → 4.5.49 ([#181](https://github.com/CramBL/mdns-scanner/pull/181))
- `reqwest`: 0.12.23 → 0.12.24 ([#181](https://github.com/CramBL/mdns-scanner/pull/181))
- `zip`: 5.0.0 → 6.0.0 ([#181](https://github.com/CramBL/mdns-scanner/pull/181))

## [0.24.0] - 2025-09-13

### Added

- **Copying cell contents during search**: Toggle focus while searching to navigate the IP table, including copying cell contents.

### Dependencies

- `mimalloc`: 0.1.47 → 0.1.48 ([#167](https://github.com/CramBL/mdns-scanner/pull/167))
- `insta`: 1.43.1 → 1.43.2 ([#167](https://github.com/CramBL/mdns-scanner/pull/167))
- `console`: 0.16.0 → 0.16.1 ([#167](https://github.com/CramBL/mdns-scanner/pull/167))
- `chrono`: 0.4.41 → 0.4.42 ([#167](https://github.com/CramBL/mdns-scanner/pull/167))
- `config`: 0.15.14 → 0.15.15 ([#167](https://github.com/CramBL/mdns-scanner/pull/167))
- `log`: 0.4.27 → 0.4.28 ([#167](https://github.com/CramBL/mdns-scanner/pull/167))
- `clap`: 4.5.45 → 4.5.47 ([#167](https://github.com/CramBL/mdns-scanner/pull/167))
- `zip`: 4.5.0 → 5.0.0 ([#167](https://github.com/CramBL/mdns-scanner/pull/167))

## [0.23.1] - 2025-08-26

### Fixed

- Prevent scrolling in the log window going past the position of the oldest log messages
- Fuzz DNS name unescaping, optimize and improve handling of some rare edge cases

### Dependencies

- `config`: 0.15.13 → 0.15.14 ([#160](https://github.com/CramBL/mdns-scanner/pull/160))
- `clap`: 4.5.44 → 4.5.45 ([#160](https://github.com/CramBL/mdns-scanner/pull/160))
- `anyhow`: 1.0.98 → 1.0.99 ([#160](https://github.com/CramBL/mdns-scanner/pull/160))
- `reqwest`: 0.12.22 → 0.12.23 ([#160](https://github.com/CramBL/mdns-scanner/pull/160))
- `regex`: 1.11.1 → 1.11.2 ([#163](https://github.com/CramBL/mdns-scanner/pull/163))
- `dns-lookup`: 2.1.0 → 2.1.1 ([#163](https://github.com/CramBL/mdns-scanner/pull/163))
- `tempfile`: 3.20.0 → 3.21.0 ([#163](https://github.com/CramBL/mdns-scanner/pull/163))
- `thiserror`: 2.0.13 → 2.0.16 ([#163](https://github.com/CramBL/mdns-scanner/pull/163))
- `toml_edit`: 0.23.3 → 0.23.4 ([#163](https://github.com/CramBL/mdns-scanner/pull/163))
- `arboard`: 3.6.0 → 3.6.1 ([#163](https://github.com/CramBL/mdns-scanner/pull/163))
- `zip`: 4.3.0 → 4.5.0 ([#163](https://github.com/CramBL/mdns-scanner/pull/163))

## [0.23.0] - 2025-08-17

### Added

- `CTRL+C` copies the selected cell to the clipboard

### Changed

- `SHIFT+C` opens the config editor (changed from `CTRL+C`)

## [0.22.4] - 2025-08-16

### Fixed

- [#147](https://github.com/CramBL/mdns-scanner/issues/147) Log and discard key/value pairs in TXT records with invalid UTF-8 instead of displaying the lossy representation (where invalid characters are replaced by �)
- [#148](https://github.com/CramBL/mdns-scanner/issues/148) Ensure graceful column width scaling for the IP info table
- Don't render emojis if locale does not indicate UTF-8 support or the terminal is not a tty
- Ignore empty ignore patterns, which when compiled to regex would exclude all network interfaces

### Changed

- Retry mDNS reverse lookup if it fails due to `interrupted system call`
- Increase mDNS reverse lookup timeout from 1 to 2 seconds.
- Failing to resolve a DNS-SD service IP within the 2s timeout is no longer treated as an error

### Dependencies

- `google/osv-scanner-action`: 2.1.0 → 2.2.1
- `cargo-bins/cargo-binstall`: 1.14.3 → 1.14.4

## [0.22.3] - 2025-08-13

### Fixed

- [#143](https://github.com/CramBL/mdns-scanner/issues/143): Log error instead of crashing on partially resolved DNS-SD service with no associated IP
- Update `slab` from `0.4.10` to `0.4.11` to fix out-of-bounds access [RUSTSEC-2025-0047](https://rustsec.org/advisories/RUSTSEC-2025-0047)

### Dependencies

- `tokio`: 1.47.0 → 1.47.1 ([#138](https://github.com/CramBL/mdns-scanner/pull/138))
- `toml_edit`: 0.23.2 → 0.23.3 ([#138](https://github.com/CramBL/mdns-scanner/pull/138))
- `toml`: 0.9.3 → 0.9.5 ([#138](https://github.com/CramBL/mdns-scanner/pull/138))
- `crate-ci/typos`: 1.34.0 → 1.35.1 ([#139](https://github.com/CramBL/mdns-scanner/pull/139))
- `cargo-bins/cargo-binstall`: 1.14.2 → 1.14.3 ([#139](https://github.com/CramBL/mdns-scanner/pull/139))
- `dns-lookup`: 2.0.4 → 2.1.0 ([#142](https://github.com/CramBL/mdns-scanner/pull/142))
- `clap`: 4.5.41 → 4.5.44 ([#142](https://github.com/CramBL/mdns-scanner/pull/142))
- `thiserror`: 2.0.12 → 2.0.13 ([#142](https://github.com/CramBL/mdns-scanner/pull/142))

## [0.22.2] - 2025-08-01

- Migrate back to the original `cargo-dist` (dist) for packaging and releasing as it's now maintained again
- Fix homebrew publish job (broke in the astral fork of `cargo-dist`)

## [0.22.1] - 2025-07-30

- Publish to homebrew
- Fix incorrect width of `Services` column.

### Dependencies

- `ringbuffer`: 0.15.0 → 0.16.0

## [0.22.0] - 2025-07-29

### Added

- IP/Hostname entries are now merged if they share an IP/Hostname mapping, in practice that means that a host that is discovered both via IPv4 and IPv6 appears as a single entry in the table
- Searching also fuzzy-searches the `services` column

### Fixed

- Store both ipv4 and ipv6 for DNS-SD services and ensure all IPs get associated to discovered services, regardless of order of received DNS packets
- Fix the IP column width to the size of an IPv6
- Fix RTT stats not being collected for a host that was first discovered via DNS-SD

### Dependencies

- `tokio`: 1.46.1 → 1.47.0 ([#125](https://github.com/CramBL/mdns-scanner/pull/125))
- `socket2`: 0.5.10 → 0.6.0 ([#125](https://github.com/CramBL/mdns-scanner/pull/125))
- `toml`: 0.9.2 → 0.9.3 ([#125](https://github.com/CramBL/mdns-scanner/pull/125))
- `cargo-bins/cargo-binstall`: 1.14.1 → 1.14.2 ([#124](https://github.com/CramBL/mdns-scanner/pull/124))

## [0.21.0] - 2025-07-24

- Unescape escaped UTF-8 in domain names when displaying them, according to [RFC 1035 section 5.1](https://datatracker.ietf.org/doc/html/rfc1035#section-5.1)
- Remove redundant DNS-SD name when the same name is later discovered to be a hostname associated with the same IP that the service is also associated with
- Add `log_level` configuration key for specifying the log level at startup
- Wrap lines when displaying properties of a DNS-SD service
- Differentiate timeout errors (logged as `debug`) from other errors when performing mDNS lookup
- Improve some log messages and reduce verbosity of log statements from received DNS records from `info` to `debug`

### Dependencies

- `axoupdater`: 0.9.0 → 0.9.1 ([#112](https://github.com/CramBL/mdns-scanner/pull/112))
- `strum`: 0.27.1 → 0.27.2 ([#112](https://github.com/CramBL/mdns-scanner/pull/112))
- `toml_edit`: 0.23.1 → 0.23.2 ([#112](https://github.com/CramBL/mdns-scanner/pull/112))

## [0.20.0] - 2025-07-21

- Optimize logging implementation by avoiding string allocating and formatting for messages that are below the current verbosity
- Remove the verbosity indicator from log lines (e.g. `[I]` for `info`)
- Somehow reduce binary size by ~100KiB after integrating the custom logger with the `log` facade

## [0.19.0] - 2025-07-20

- Add popup when selecting a discovered IP from the table pane, the popup shows additional information such as RTT stats and more.
- Log the time to get a reply from a host via either ping or TCP connection
- Allow configuring the number of `io_threads` used for network scans (or use the default 'dynamic' setting). See the config editor or the [default_config.toml](./docs/default_config.toml) for more.
- Deduplicate list values before assignment when editing lists in the config editor

## [0.18.0] - 2025-07-18

### Config Editor

- Enabled editing of all configuration values via the config editor popup.
- Added inline descriptions for the currently selected configuration key.
- Reworked the config editor layout.

### Dependencies

- Updated TOML-related crates to their latest versions.
- Refreshed other project dependencies with `cargo update.

## [0.17.1] - 2025-06-30

### Changed

- On high-end CPUs on unix platforms, the "Maximum number of open files" would likely be hit, `mdns-scanner` now dynamically requests to raise that limit, or limits socket I/O if needed.

## [0.17.0] - 2025-06-29

### Added

- Dynamic resource scaling. Thread usage and TUI refresh rate now adapt to the host's [available parallelism](https://doc.rust-lang.org/std/thread/fn.available_parallelism.html), improving performance on high-end CPUs and ensuring efficiency on low-power devices.

### Fixed

- Rare crash if an DNS-SD service was identified at an IP before a host was identified at the same IP. Can occur if scanning an (exclusively) Ipv6 network interface, as the Ipv6 scanning support is only partial at this point.
- False positives when using the native ping binary on windows (fallback if insufficient permissions for raw socket use)

## [0.16.1] - 2025-06-29

### Changed

- Remove `jemalloc` from the prebuilt binaries for all platforms except for x86_64 Linx and MacOS. Please report any issues, `jemalloc` will be completely removed if more issues pop up.

## [0.16.0] - 2025-06-28

### Changed

- Replace `dns-parser` with `hickory-proto` for all low level DNS operations.
- Reworked `DNS-SD` service resolution for massive performance gain.

## [0.15.1] - 2025-06-28

### Changed

- Improve the **refresh** action, avoiding showing any stale scanning information. Abusing the refresh action (e.g. by holding down CTRL+R) can cause it to enter a state where new IP info is never displayed, in this case it's fixed by freshing once more.
- (Unix) Simpler and more efficient ICMP host up check when using raw sockets

## [0.15.0] - 2025-06-23

### Added

- The `scan.tcp_ports` setting now determines which TCP ports are scanned to ascertain host reachability.

### Changed

- If an IP address was previously found to be reachable, the status is now re-verified using the exact method (exact TCP port connection or ICMP ping) that initially confirmed its reachability.

## [0.14.0] - 2025-06-23

### Added

- the `ui.log_limit` setting controls the maximum number of logs to store before the oldest logs are dropped

### Changed

- Flip table/log panes, the log now appears on the bottom which seems better
- Adjust search box to take up less space, and scale with the input if it's enough to fill the box

## [0.13.2] - 2025-06-22

### Fixed

- Erroneous definition of the `interfaces.ignore_patterns` config option

## [0.13.1] - 2025-06-22

### Changed

- Corrected label `Compact Output` to `Compact UI` to better reflect what it does
- Don't accept missing values from persisted config
- Tweak config layout for better readability and extensibility

## [0.13.0] - 2025-06-22

### Added

- config file, dump the default config to the terminal with the command `dump-default-config`
- config key `hide_bare_ips` hides any IPs with no resolved hostnames or services
- Pressing `Ctrl+C` opens a config window for editing the config during a session, currently limited to toggling boolean values
- Pressing `Ctrl+R` refreshes all scanning state

### Changed

- Significantly reduce binary size by scrutinizing dependencies
- To simplify installation from source with the default profile, `jemalloc` is feature-gated. While it's included in prebuilt binaries, users installing from source must explicitly enable the `jemalloc` feature to use it instead of the system allocator, i.e.: `cargo install --git https://github.com/CramBL/mdns-scanner mdns-scanner --features jemalloc`

## [0.12.1] - 2025-06-15

### Changed

- Update docs
- Use `parking_lot` for synchronization primitives

## [0.12.0] - 2025-06-15

### Added

- The `update` command allows updating `mdns-scanner` (and downgrading if needed), only available if `mdns-scanner` is installed through the (new) install script
- support for `aarch64-pc-windows-msvc`
- support for `i686-pc-windows-msvc`
- support for `powerpc64-unknown-linux-gnu`
- support for `powerpc64le-unknown-linux-gnu`
- support for `riscv64gc-unknown-linux-musl`
- support for `s390x-unknown-linux-gnu`
- support for `i686-unknown-linux-musl`

### Fixed

- Fix and occasional thread panic that could happen while the app is shutting down

## [0.11.1] - 2025-06-15

### Changed

- Use `jemalloc` on most unix and unix-like systems (using `mimalloc` on windows).

## [0.11.0] - 2025-06-14

### Added

- Add CLI option `ip-check-timeout-ms` for setting the upper time limit for checking if a host is up on an IP
- Add CLI option `ping-timeout-ms` for setting how long to wait for echo replies
- Add CLI option `tcp-port-timeout-ms` for setting how long to wait before timing out a TCP connection on each individual port

### Changed

- Tweaked CLI style to have generally more readable colors.
- Migrate to workspace and update some dependencies
- Reduce binary size by ~3%
- Add a max waiting time for either ICMP or TCP IP checking to finish

### Fixed

- Sending ICMP Echo Requests via raw sockets on windows would hang if the host was unreachable

## [0.10.0]

### Added

- Replace global allocator with mimalloc for windows and macos targets
- Compact mode `-c` or `--compact` hides the footer that displays key bindings (and version)

### Changed

- Fix lint from clippy v1.87.0
- Update dependencies

### Fixed

- Fix crash in certain window resolutions when log pane size reaches minimum.

## [0.9.1]

### Fixed

- Failed to identify running network interfaces on windows
- Incorrect usage of native ping binary on windows when falling back from programmatically sending ICMP packets

## [0.9.0]

### Added

- Add `--no-dns-sd` for disabling service discovery

### Changed

- Ensure a narrow window width doesn't hide IP, or hostnames. Instead, the `Services` column is gradually cropped off.

## [0.8.0]

### Added

- Add Service discovery: now resolves and shows local DNS-SD services, including TXT metadata.

## [0.7.0]

### Changed

- Keyboard shortcut indicator for quit changed from 'q' to 'Q' (both are valid though)
- rename command-line option `ignore-re-iface` to `iface-ignore-re`
- Interfaces that resemble docker networks are excluded by default, can be included with `--iface-include-docker`
- Improve CLI help description

### Internal

- Remove dependency on `get_if_addrs`
- Add `dependabot.yml`
- Add test coverage tracking
- Add typo-checking
- Update dependencies

## [0.6.1]

### Fixed

- Help footer showed incorrect key shortcut for quitting

## [0.6.0]

### Added

- Discovered hosts are colored green for 10s when they are first discovered or whenever they are updated (e.g. if a new hostname is found to be associated with the IP)
- Discovered hosts that become unreachable are colored red

## [0.5.0]

### Added

- Add minimal CLI with version and help flags
- Add the `ignore-re-iface` option which can be used (multiple times) to ignore network interfaces based on regular expression pattern matching

### Changed

- Decreasing verbosity is now done with `g` instead of `c`

### Fixed

- Fix issues with wrongly resolved hostnames from misinterpreted PTR records.

## [0.4.1]

### Changed

- Changed verbosity of some log messages

### Fixed

- Fix pane resizing caused crash if log pane got size 1 in QTerminal
- Fix hostnames would contain duplicates under certain conditions
- Remove a bad mDNS query question that would show up in the log as an error with the text `query type 1388 is invalid`
- Fix mDNS queries using invalid query ID, now compliant with RFC6762

## [0.4.0]

### Added

- Footer with key mapping info
- Ability to adjust proportional size of each pane with `+/-` keys

### CI

- Add code scanning via `osv-scanner` & `cargo-audit`.
- Add check for minimum support rust version

## [0.3.0]

### Added

- Add scrollbar and navigation for log pane

## [0.2.0]

### Changed

- Add search box to filter IP info table
- Add/fix ip info pane scrollbar
- Limit stored logs to 1000

## [0.1.0]

- Initial release
