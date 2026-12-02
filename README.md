# nix-bundle-elf

Bundle a dynamically-linked ELF into a self-extracting, runnable single file.

Two bundling strategies are available:

- **rpath** (default): Rewrites RPATH with `patchelf --set-rpath`. Simple and fast.
- **preload**: Uses `LD_PRELOAD` + `LD_LIBRARY_PATH` instead of rewriting RPATH.

Both strategies support Nix-built binaries and foreign (non-Nix) binaries.
Foreign binaries are auto-detected and their dependencies resolved via `nix-locate`.

## Demo

```bash
# Build a self-extracting executable derivation
nix build .#example-single-exe
./result -- --version
```

## Flake Usage

```nix
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
  inputs.flake-utils.url = "github:numtide/flake-utils";
  inputs.nix-bundle-elf.url = "github:hogeyama/nix-bundle-elf";

  outputs = { self, nixpkgs, flake-utils, nix-bundle-elf, ... }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = import nixpkgs { inherit system; };
        bundle = nix-bundle-elf.lib.${system};
      in {
        packages = {
          # rpath strategy (default)
          myapp = bundle.single-exe {
            inherit pkgs;
            name = "myapp";
            target = "${pkgs.curl}/bin/curl";
            extraFiles = { "conf/config.yaml" = ./config.yaml; };
            addFlags = [ "--config" "%ROOT/conf/config.yaml" ];
          };

          # preload strategy
          myapp-preload = bundle.single-exe {
            inherit pkgs;
            name = "myapp";
            target = "${pkgs.curl}/bin/curl";
            type = "preload";
            extraFiles = { "conf/config.yaml" = ./config.yaml; };
            addFlags = [ "--config" "%ROOT/conf/config.yaml" ];
          };
        };
      }
    );
}
```

### `lib.single-exe { pkgs; name; target; type ? "rpath"; extraFiles ? {}; extraLibs ? []; resolveWith ? []; addFlags ? []; }`

Builds a derivation that outputs a self-extracting executable.

- `name`: Output binary name.
- `target`: Path to the binary (e.g., `"${pkgs.foo}/bin/foo"`).
- `type` (optional): `"rpath"` (default) or `"preload"`.
- `extraFiles` (optional): Attrset of bundle-relative paths to source files.
- `extraLibs` (optional, preload only): List of shared library paths to bundle
  that are not discoverable via NEEDED/RPATH (e.g. `dlopen`-ed libraries).
- `resolveWith` (optional): List of `.so` file paths used as fallback when
  RPATH resolution fails. Matched by basename (soname).
- `addFlags` (optional): List of arguments injected before user-provided args.
  Placeholders: `%ROOT` = extracted bundle root, `%ORIG` = absolute path of
  the self-extracting script itself (useful for re-exec / self-reference
  scenarios such as bind-mounting the script into a sandbox), `%%` = literal
  `%`. `%ORIG` support is opt-in — referencing it causes the generated script
  to resolve `$0` at startup; bundles that do not use `%ORIG` produce
  byte-identical output to earlier versions.

### `lib.aws-lambda-zip { pkgs; name; target; }`

Builds a Lambda-compatible zip with `bootstrap` and bundled libraries.

## CLI Usage

Build the CLI with `nix build .#default`, then:

```bash
nix-bundle-elf <rpath|preload> [options] <binary>
```

### `nix-bundle-elf rpath`

Bundles using RPATH rewriting. Supports both Nix and foreign binaries.

```bash
# Nix binary
nix-bundle-elf rpath /nix/store/...-curl-*/bin/curl -o ./curl-bundled

# Foreign binary (auto-resolves deps via nix-locate)
nix-bundle-elf rpath ./some-foreign-binary -o ./my-app

# Bundle an extra config file and inject runtime flags
nix-bundle-elf rpath /nix/store/...-hl-*/bin/hl -o ./hl \
  --include ./config.yaml:conf/config.yaml \
  --add-flag '--config' \
  --add-flag '%ROOT/conf/config.yaml'

# Lambda zip
nix-bundle-elf rpath /nix/store/...-curl-*/bin/curl --format lambda -o ./function.zip
```

### `nix-bundle-elf preload`

Bundles using LD_PRELOAD instead of RPATH rewriting.

```bash
nix-bundle-elf preload ~/.local/bin/copilot -o ./copilot

# Bundle extra libraries needed by indirect dlopen dependencies
nix-bundle-elf preload --extra-lib libutil.so.1 ~/.local/bin/copilot -o ./copilot
```

Both CLI commands accept repeatable `--include <src>:<dest>`,
`--add-flag <arg>`, and `--resolve-with <file>` options.
`--add-flag` arguments are inserted before user arguments. Placeholders:
`%ROOT` expands to the extracted bundle root at runtime, `%ORIG` expands to
the absolute path of the self-extracting script itself, and `%%` escapes a
literal `%`.
`--resolve-with` provides a `.so` file as a fallback when RPATH resolution
fails (matched by basename).

The `preload` command additionally accepts repeatable `--extra-lib <soname>`
to bundle libraries that cannot be discovered by NEEDED/RPATH traversal
(e.g. libraries loaded at runtime via `dlopen`).
The soname is resolved through the same pipeline as regular NEEDED entries.

### nix-index database

Foreign binary bundling requires a `nix-locate` database. The database is
automatically downloaded from
[nix-community/nix-index-database](https://github.com/nix-community/nix-index-database)
releases. The nixpkgs revision used for `nix build` is derived from the same
release tag's `flake.lock`, ensuring the database and built packages are always
in sync.

Use **`--nix-index-db-ref <tag>`** to specify a different release tag
(e.g. `--nix-index-db-ref 2026-03-15-045700`).

This means foreign binary bundling works out of the box in CI environments
(e.g. GitHub Actions) without any extra setup — the database is fetched on
first use.

### Running the generated executable

```bash
# Execute directly (extracts to temp dir)
./my-app -- --version

# Extract permanently
./my-app --extract ./my-app.bundle
./my-app.bundle/bin/my-app --version
```

## How It Works

### rpath strategy

1. Detects the interpreter with `patchelf --print-interpreter`.
2. First tries to traverse dependencies via `patchelf --print-needed` using
   RPATH/RUNPATH. If that is insufficient, resolves dependencies via
   `nix-locate` (unless `--no-nix-locate` is set).
3. Copies the interpreter and libraries to `lib/`, rewrites RUNPATH to `$ORIGIN`.
4. Sets the binary's RPATH to `$ORIGIN/../lib` and interpreter to a placeholder.
5. Creates a self-extracting script that patches the interpreter at runtime via `dd`.

With `--format lambda`, steps 4 and 5 are replaced by writing a zip whose
`bootstrap` uses `./lib` as its interpreter directory and search path. The
Lambda runtime sets `LD_LIBRARY_PATH` to directories that contain the host's
glibc, and the loader consults `DT_RUNPATH` only after `LD_LIBRARY_PATH`, so
in this format `bootstrap` and the bundled libraries get a `DT_RPATH`
(`patchelf --force-rpath`), which takes precedence.

### preload strategy

1. Same dependency resolution as rpath.
2. Copies libraries to `lib/`, rewrites their RUNPATH to `$ORIGIN`.
3. Sets only the interpreter to a placeholder (no `--set-rpath` on the binary).
4. Compiles `cleanup_env.so` for `LD_PRELOAD`, which:
   - Saves and removes `LD_LIBRARY_PATH`/`LD_PRELOAD` from environ on startup.
   - Restores them on self re-exec, strips them for child processes.
5. Creates a self-extracting script. Each invocation copies the binary to a temp dir,
   patches the interpreter copy via `dd`, and runs with `LD_LIBRARY_PATH` + `LD_PRELOAD`.

Both strategies preserve `/proc/self/exe` by executing the binary directly
(not via `ld-linux --argv0`).

## Testing

```bash
# All tests (flake checks + foreign binary tests)
nix develop -c just test
```

## Requirements

- Linux `x86_64` or `aarch64`.

## Limitations

- Dependency discovery for Nix binaries relies on RPATH/RUNPATH. `$ORIGIN`
  entries are not expanded during discovery.
- Foreign binary resolution requires a `nix-locate` database (auto-downloaded
  if not present; see [nix-index database](#nix-index-database)).
- The produced artifact includes glibc and shared libs from your build
  environment. Portability is good in many cases, but not guaranteed if
  the target requires host facilities (e.g., NSS modules, CA certs).

### NSS modules (user lookups, DNS/hostname resolution)

glibc resolves users, groups, **and hostnames** through NSS. Which backend it
uses for each database is chosen by the **target host's** `/etc/nsswitch.conf`,
and each backend is loaded by a runtime `dlopen` — so NSS modules are **not**
discovered via NEEDED/RPATH and are **not bundled automatically**.

When the target host's `nsswitch.conf` names a backend that is not in the
bundle, the bundled glibc falls back to an absolute `/nix/store/...glibc.../lib`
path that does not exist on the target, and the lookup silently returns nothing.
Only `files` and `dns` are built into `libc.so.6` (glibc ≥ 2.34); everything
else is an external `libnss_<service>.so.2`. The symptom depends on which
database is affected — a few examples of the same underlying failure:

- `passwd`/`group`/`shadow` → user/group lookups fail. e.g. OpenSSH aborts at
  startup with `No user exists for uid 0`.
- `hosts` → hostname resolution fails, so the program cannot reach anything by
  name (DNS/`getaddrinfo` returns nothing, connections fail).

| `nsswitch.conf` entry | module | provided by |
|---|---|---|
| `passwd: compat` (Debian/Ubuntu default) | `libnss_compat.so.2` | glibc |
| `hosts: ... mdns4_minimal ...` (Avahi/mDNS) | `libnss_mdns4_minimal.so.2` | `nssmdns` |
| `hosts: ... resolve ...` (systemd-resolved) | `libnss_resolve.so.2` | systemd |
| `hosts: ... myhostname` | `libnss_myhostname.so.2` | systemd |
| `passwd: ... sss` | `libnss_sss.so.2` | sssd |

Fix (preload strategy / flake `extraLibs`): bundle the required module(s). For
glibc-provided modules the CLI can resolve them by soname:

```bash
nix-bundle-elf preload --extra-lib libnss_compat.so.2 -o ./ssh "$(command -v ssh)"
```

Modules provided by packages other than glibc are not on the target's RPATH, so
bundle them by absolute path (flake `extraLibs`):

```nix
bundle.single-exe {
  inherit pkgs;
  name = "ssh";
  target = "${pkgs.openssh}/bin/ssh";
  type = "preload";
  extraLibs = [
    "${pkgs.glibc}/lib/libnss_compat.so.2"       # passwd: compat
    "${pkgs.systemd}/lib/libnss_resolve.so.2"    # hosts: ... resolve (systemd-resolved)
  ];
}
```

Each module must match the bundled glibc version and may pull in further
dependencies of its own (e.g. `libnss_dns.so.2` needs `libresolv.so.2`).

## License

MIT; see [LICENSE](LICENSE). This includes the generated self-extracting
shell scripts and `cleanup_env.c` code embedded in bundles. Bundled executables
and third-party libraries retain their own licenses.
