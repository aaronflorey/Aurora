# Local behaviour

Checks for the whole workspace skip examples: `crates/steamclient/examples/probe` does not link on Linux.

`cargo test --workspace --locked --lib --bins --tests --no-fail-fast`

## GG.deals price comparisons

Users with their own GG.deals API key see current and historical low prices on game pages, store cards and wishlist rows. The purchase flow is unchanged.

- Paths: `crates/store/src/ggdeals.rs`, `apps/desktop/src/builtin/store.rs`, `apps/desktop/src/builtin/store_more.rs`
- Check: `cargo test -p store`
- Upstream changes: port store UI changes around the price rows; keep them alongside any upstream price feature.

## Recent activity library order

The clock button orders the sidebar by the newest of last play and license acquisition, grouped into Recent, months, years and No recorded activity.

- Paths: `apps/desktop/src/builtin/library.rs`, `crates/client/src/pics.rs`, `crates/client/src/session.rs`
- Check: `cargo test -p client -p aurora`
- Upstream changes: port other sidebar orders and groupings next to this one; keep acquisition times in license records.

## Hourly update checks and Download all

While signed in, new game builds are found every hour, and Downloads offers to queue every pending update at once.

- Paths: `crates/client/src/session.rs`, `apps/desktop/src/builtin/downloads.rs`
- Check: `cargo test -p client`
- Upstream changes: keep the hourly refresh; it needs the full license records.

## Pending update sizes

Downloads and Big Picture show what a pending update will download, not the installed size. Manifests cached by the Steam client are decrypted, so updates reuse their chunks and DLC cleanup finds their files.

- Paths: `crates/client/src/download.rs`, `crates/client/src/session.rs`, `crates/depot/src/install.rs`, `apps/desktop/src/builtin/library.rs`, `apps/desktop/src/builtin/downloads.rs`, `apps/desktop/src/bigpicture/screens.rs`
- Check: `cargo test -p depot -p client -p aurora`
- Upstream changes: keep the size estimate in step with the install planning.

## Windows packaging from any host

`mise run installer` builds the Windows setup and portable zip, cross-compiling for `x86_64-pc-windows-gnu` on non-Windows hosts and shipping `WebView2Loader.dll`. Windows builds through mise use Zig as the C and C++ compiler.

- Paths: `xtask/`, `mise.toml`, `crates/html_helper/src/main.rs`
- Check: `mise run installer` (needs the MinGW toolchain)
- Upstream changes: port packaging changes to both host kinds.

## Open upstream pull requests

Useful pull requests that upstream has not merged yet are imported early. When upstream lands its own version, take upstream's and keep the behaviour above.

- Check: `bun .claude/skills/maintain-github-fork/scripts/upstream.ts status`
- Upstream changes: prefer the landed version over the imported one.
