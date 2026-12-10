# touchHLE core for the Applesauce iOS host

This is [touchHLE](https://github.com/touchHLE/touchHLE) `trunk` (0.3.0, commit
`ca1de89c`, 2026-11-29) with the small patch set that lets it run as a second
emulator core inside the [Applesauce iOS app](https://github.com/Win-Sandbox/Applesauce-Reborn-iOS).

The app ships two cores, each built as a dylib and loaded with `dlopen`
(`libhyperhle_core.dylib`, `libtouchhle_core.dylib`), so this tree is not a
standalone release of touchHLE — it has no launcher, no app picker and no
desktop bundles.

## What was changed relative to upstream

| File | Change |
| --- | --- |
| `Cargo.toml` | `dynamic-sdl` feature (SDL2 comes from the shared library the host app embeds); `sdl2`/`sdl2-sys` point at `vendor/rust-sdl2` instead of the git dependency, because the git dependency cannot be built for iOS; `platform/ios/rust-entry` added as a workspace member |
| `src/lib.rs` | iOS-only host services: `request_host_exit`, `clear_host_exit_request`, `host_fps`, `report_host_fps`, `take_host_exit_request` and `inspect_host_app` (title/bundle id/orientations/icon of a guest app, for the host's library grid). The default options file now comes from `TOUCHHLE_DEFAULT_OPTIONS_FILE`, so each core in the app reads its own defaults |
| `src/paths.rs` | the bundled-resources lookup also applies to iOS, not just macOS, and `default_options_file()` reads that environment variable |
| `src/environment.rs` | the main run loop returns to the host when the entry requests an exit, instead of the app having to be killed |
| `src/gles/present.rs` | the frame counter reports FPS to the host as well as logging it |
| `platform/ios/rust-entry/` | the `cdylib` the host loads; it exports the 12 `touchhle_ios_*` C symbols, calls `touchHLE::main`, and turns panics into an error return instead of unwinding across the FFI boundary |

Nothing else in `src/` was touched: game compatibility work, every framework
implementation and every option is upstream touchHLE as of the commit above.

## Submodules

`vendor/` holds the libraries the emulator needs at build time:

| Path | Why this one |
| --- | --- |
| `vendor/dynarmic` | HyperHLE's `ios-hyperhle-experiment` branch: upstream dynarmic does not build for iOS |
| `vendor/rust-sdl2` | the iOS-capable rust-sdl2 fork (`touchhle-ios-host`); its nested `sdl2-sys/SDL` is the SDL2 revision the app's shared SDL2 is built from |
| `vendor/openal-soft`, `vendor/stb` | as upstream |

`touchHLE_fonts/` and `touchHLE_dylibs/` are not in this repository: the host
app bundles them (they are the same files upstream ships), so a core-only
checkout has no use for a second copy.

## Building

From the host app's checkout, with an iOS toolchain:

```sh
export TOUCHHLE_BOOST_ROOT="$PWD/vendor/boost"          # headers in vendor/boost/boost
export TOUCHHLE_CORE_REPO="$PWD/cores/touchhle"          # this checkout
sh platform/ios/scripts/build-sdl-shared.sh iphoneos
sh platform/ios/scripts/build-rust.sh aarch64-apple-ios Release
sh platform/ios/scripts/build-host.sh iphoneos Release
sh platform/ios/scripts/package-ipa.sh
```

`build-rust.sh` builds the core this repository's `Cargo.toml` describes *and*,
when `TOUCHHLE_CORE_REPO` is set, the second core; both dylibs end up in the app
bundle's `Frameworks` folder.
