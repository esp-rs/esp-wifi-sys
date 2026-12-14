# esp-wifi-sys

This repository hosts the wireless-driver's binaries and low-level bindings.

If you are looking for `esp-wifi` see [esp-radio in esp-hal](https://github.com/esp-rs/esp-hal/tree/main/esp-radio)

The headers and libraries are prepared in [esp-wireless-drivers-3rdparty](https://github.com/esp-rs/esp-wireless-drivers-3rdparty).

## Features

Only the static libraries needed by the enabled features are linked. `libphy` and `libprintf` (and `librtc` on ESP32) are always linked.

- `wifi`: the Wi-Fi driver libraries
- `bt`: the Bluetooth controller libraries
- `bredr`: the Bluetooth Classic (BR/EDR) controller library, on top of `bt` (ESP32-S31)
- `ieee802154`: the libraries needed by the IEEE 802.15.4 driver (ESP32-C5, ESP32-C6, ESP32-H2, ESP32-H21, ESP32-H4, ESP32-S31)

Each crate only provides the features its chip supports. `libcoexist` is linked when any of them is enabled.

## Updating the drivers and adding chips

`cargo xtask [chips]` syncs this repository from `../esp-wireless-drivers-3rdparty` (or `--drivers <path>`):

- each crate's `Cargo.toml`, `build.rs`, `.cargo/config.toml`, `README.md` and `src/`, derived from `xtask/templates/` plus the chip's target and radios (`include/<chip>/sdkconfig.h`) and archives (`libs/<chip>/`). The crate version is kept from the existing `Cargo.toml`
- the headers in `c/include/` and libraries in `esp-wifi-sys-<chip>/libs/`
- the `#if` above `esp_bt.h` and `esp_coex_i154.h` in `c/include/include.h`, the workspace `members` in `Cargo.toml`, and the `ieee802154` chip list in this README
- `src/include.rs` for each selected chip, unless `--skip-bindings` is passed. If the shared headers in `c/include/` changed, it warns about the chips whose bindings it didn't regenerate

To add a chip, add it to esp-wireless-drivers-3rdparty first, then run `cargo xtask <chip>`. That creates `esp-wifi-sys-<chip>`.

The libraries each crate links come from `LIBS` in `xtask/src/gen.rs`, filtered to the archives present in that crate's `libs/`. Features that only exist on chips shipping a library, like `bredr`, come from `LIB_FEATURES`.

Depending on the `lld` version used by the toolchain you might see linker errors like this after copying the libs:

```
rust-lld: error: relocation refers to a symbol in a discarded section: .L0 
            >>> defined in /Users/espressif/action-runner/esp-rs/_work/esp-hal/esp-hal/target/riscv32imac-unknown-none-elf/debug/build/esp-wifi-sys-esp32c61-e592915ee1a41dea/out/libphy.a(phy_api.o)
            >>> referenced by phy_api.o:(.eh_frame+0x12d4) in archive /Users/espressif/action-runner/esp-rs/_work/esp-hal/esp-hal/target/riscv32imac-unknown-none-elf/debug/build/esp-wifi-sys-esp32c61-e592915ee1a41dea/out/libphy.a
```

You can strip the `.eh_frame` segment from these binaries like this, to make it work:
`riscv32-esp-elf-objcopy --remove-section=.eh_frame esp-wifi-sys-esp32c61/libs/libphy.a`

(This seems to be fixed now, the above step wasn't needed for the last update.)

Make sure to NOT use a `libclang` version later than 21! It will generate structs containing just a single field `pub _address: u8`.


## License

Licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or http://www.apache.org/licenses/LICENSE-2.0)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in
the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without
any additional terms or conditions.
