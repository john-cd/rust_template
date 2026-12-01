<!-- TODO Reviewed ??-??-2026. -->

# Contributing

Create focused branches from `develop`. Keep changes small enough to review and describe the problem,
resulting behavior, and validation in your pull request. Releases are promoted to `main`.

## Setup

Install [Rust through rustup](https://rust-lang.org/tools/install/) first. On Linux or macOS, run
`curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh` and follow the prompts. On Windows,
run the `rustup-init.exe` installer from that page and install the MSVC C++ build tools if prompted.
Open a new terminal and verify `rustup --version` and `cargo --version`. Git is needed to clone the
repository; the Linux installer also needs Bash and a supported package manager for GitHub CLI.
Docker with Compose is needed only for the devcontainer or production image.

Use rustup to install the build toolchain from `rust-toolchain.toml` and the formatter toolchain from
`rustfmt-toolchain.toml`. The build pin and formatter pin also appear in CI and the devcontainer; keep
them synchronized when updating. The declared Rust 1.100.1 minimum must be checked separately before
claiming compatibility after dependency or language changes.

From the repository root, install the pinned components with
`rustup toolchain install {{rust_version}} --profile minimal --component clippy,rustfmt` and
`rustup toolchain install {{rustfmt_version}} --profile minimal --component rustfmt`.

The shared devcontainer settings are in `.devcontainer/.env`. It sets the Compose project prefix,
production executable name, Rust version, and development-tool versions. Edit and commit changes
there; these values are not secrets. Compose requires them and passes the build settings to Docker.
Store any credentials in a separate ignored secret file. The devcontainer uses the Debian suite named
by `DEBIAN_VERSION`. After changing versions, rebuild the container. The toolchain pins used by Cargo and CI remain in
`rust-toolchain.toml`, `rustfmt-toolchain.toml`, and the workflow; update those too when changing the
workspace's compiler or formatter version.

VS Code loads `.devcontainer/compose.devcontainer.yaml` for its development container. Production
image commands use `.devcontainer/compose.production.yaml`; the two files are standalone so each
Compose operation includes only its intended service.

Install `cargo-binstall` first with `cargo install --locked cargo-binstall --version {{cargo_binstall_version}}`, then install the development
tools with its prebuilt-binary support (CI and the devcontainer also install these):

```sh
cargo binstall --locked --no-confirm cargo-make@{{cargo_make_version}} cargo-nextest@{{cargo_nextest_version}} cargo-deny@{{cargo_deny_version}} dprint@{{dprint_version}} lychee@{{lychee_version}} sccache@{{sccache_version}} typos-cli@{{typos_version}}
```

On Linux, `bash scripts/install-tools.sh` installs the pinned Cargo tools and GitHub CLI. Use
`bash scripts/install-tools.sh --dry-run` to inspect the commands first. On Windows, run
`pwsh -NoProfile -File scripts/install-tools.ps1`; both scripts read `.devcontainer/.env`.
The installers include cargo-machete, cargo-llvm-cov, zizmor, and `llvm-tools-preview`.

The platform installers download Zola {{zola_version}} from its GitHub release and verify the archive checksum.
To install it separately, use the official [Zola installation guide](https://www.getzola.org/documentation/getting-started/installation/).
On Windows, put developer tools under `C:/tools` and package caches under `D:/packages`.
The repository itself uses portable relative paths and requires no global compiler cache or linker.

## Validation

Optional Git hooks use [prek.toml](prek.toml). Install `prek` 0.5.6 or newer, then run
`prek install` and `prek run --all-files`. Hook installation is local to your clone.
The hooks check file hygiene and call the existing formatter checks; CI remains
the full validation gate. See the [adoption guide](docs/guides/adopting-template.md)
for fresh-checkout setup, compiler-cache bootstrap, and release decisions.

```sh
cargo tools format       # Apply Rust and dprint formatting
cargo make --quiet pre    # Formatting, check, and Clippy
cargo tools check        # Check all workspace targets
cargo make --quiet ci    # Complete local CI, including dependency and documentation checks
cargo make --quiet links-online # Optional external-link check (requires network access)
cargo run -p {{cli_package_name}} -- Alice
```

Commit `Cargo.lock` changes together with manifest changes. Add meaningful tests for changed behavior.
Run doctests as well as nextest: nextest does not execute documentation examples. Keep workspace lint
inheritance on every crate; document any narrowly scoped exception. Never commit credentials or local
environment files. Ignore files are convenience filters, not a security boundary.

## Layout and documentation

Application and library crates live under `crates/`; the development binary lives under `tools/`.
Each crate has a README. The root contributor guide and dual-license texts apply to all workspace
crates. When adding a crate, inherit shared metadata and lints; inspect its package contents before
publishing.

Keep architecture, contributor instructions, and reference material under [docs](docs/README.md).
Edit public-facing content and templates under [website](website/README.md). Before using this starter
for another project, rename the crates, update authorship and license notices as appropriate, and set
the website's real `base_url`. The starter does not publish or deploy automatically.

Unless explicitly stated otherwise, contributions are licensed under the same MIT OR Apache-2.0
terms as the workspace. See [LICENSE-MIT](LICENSE-MIT) or [LICENSE-APACHE](LICENSE-APACHE).
