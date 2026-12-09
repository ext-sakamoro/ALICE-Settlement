# Changelog

All notable changes to ALICE-Settlement will be documented in this file.

## [Unreleased]

### Security
- serde / serde_core / serde_derive を 1.0.229 から 1.0.230 へ (1.0.229 が取り下げられた、Cargo.lock、他の依存は動かしていない)
- 依存: alice-sign を 0.3 に上げた 公開鍵は読む時に検査され (曲線上に無い点・正規でない符号化・位数の小さい点を拒む)、`KeyPair::from_seed` は seed を参照で取る 鍵・署名の byte 列は同じ
- 依存: alice-sign を 0.2 に上げた (ed25519-dalek 3 / curve25519-dalek 5.1.0) RUSTSEC-2026-0620 (curve25519-dalek 4.x の AVX-512 backend の scalar 乗算) の版を解決から外す 鍵・署名の byte 列は同じ (alice-sign の golden で固定)

### Security
- CI: `security-audit.yml` を追加 毎回新しい解決で `cargo audit` と `cargo deny --all-features check all` を走らせ、解決と deny の graph がこの crate を含むこと (0 件は失敗) を検査する ignore する勧告は無い 週次は月曜 02:11 UTC
- `deny.toml` を追加: alice-settlement の AGPL 側を crate 単位の exception で許可、alice-sign の git source を許可

### Added
- CI: `Test (public siblings)` job `cargo test --all-features` を走らせ、cargo の失敗、失敗した試験、通った試験が 167 件未満のどれでも失敗 `ci/**` の push でも走る `scripts/preflight.sh` は生成し直して同じ step を持つ

### Changed
- security-audit: cargo-audit と cargo-deny を taiki-e/install-action (commit で固定) の prebuilt で入れ、版を cargo-deny 0.22.1 / cargo-audit 0.23.0 に固定した (版の無い cargo install は rust-toolchain 1.92.0 で cargo-deny 0.22.1 を build できなかった)
- `scripts/sibling_coverage_guard.py` と試験を共有の新しい bytes に揃えた (git の branch = main で引く alice-* も sibling として数える)

- `alice-sign` の git rev を 8a1b00d に上げた (HMAC-SHA256 の追加のみ、使っている API と byte 列は同じ)
- `merkle_trail` の Ed25519 / SHA-256 (`hash_data` / `Hash`) / `MerkleTree` を `alice-sign` (MIT OR Apache-2.0、公開、git rev 5420e71) から取るようにした 型と鍵・署名・hash・Merkle root の byte 列は同じ (これまでの依存先も同じ型を `alice-sign` から再公開していた) どこからも使っていなかった `alice-ledger` の path 依存を外した 公開の source だけで build できる
- **License: `AGPL-3.0-only` → `AGPL-3.0-only OR LicenseRef-Commercial` (dual-licensed、2026-09-27)** AGPL 側の条件は変更なし (既存 AGPL 利用者への影響ゼロ)、商用という選択肢が追加されただけ SPDX が AGPL 単独だと cargo-deny / FOSSA / SBOM に「商用オプションなし」と見えるため宣言を dual に 変更点: SPDX / `LICENSE` → `LICENSE-AGPL` / `LICENSE-COMMERCIAL.md` (商用トリガー 6 条件 = クローズド製品・商用 SaaS・エッジ / ファームウェア配布・plugin 再配布・プラットフォーム NDA・保証、社内利用は AGPL 側で無償と明記) / README の選択肢表 商用窓口は法人 `contact@extoria.co.jp`

## [0.1.0] - 2026-02-23

### Added
- `trade` — `Trade` and `SettlementStatus` (Pending → Netted → Cleared → Settled / Failed)
- `netting` — `NettingEngine` bilateral netting and `multilateral_net` reduction
- `clearing` — `ClearingHouse` with `ClearingAccount` fund management and transfer
- `margin` — SPAN-style `MarginEngine` (initial, variation, stress margin)
- `journal` — `SettlementJournal` append-only hash-chained event log
- `replay` — `ReplayVerifier` deterministic journal replay with discrepancy detection
- `waterfall` — `DefaultWaterfall` loss-absorption cascade with configurable layers
- FNV-1a shared hash utility
- Integration with ALICE-Ledger order types
- 115 tests (114 unit + 1 doc-test)
