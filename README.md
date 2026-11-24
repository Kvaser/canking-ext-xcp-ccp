# DAQ Configurator: XCP and CCP measurement in Kvaser CanKing

Measure signals inside an ECU over CAN or CAN FD. Load the ECU's A2L file, pick the signals, and watch their physical values live in [Kvaser CanKing](https://kvaser.com/canking/), or log them on a Kvaser Memorator without a PC.

## What are the XCP and CCP protocols?

XCP and its predecessor CCP are ASAM standards for measuring and calibrating ECUs. With DAQ (data acquisition), a tool tells the ECU which variables to send and how often, and the ECU streams them on the bus without being polled. The ECU's A2L file describes each variable: where it is in memory, its data type, and how to convert the raw value to a physical value.

Doing this by hand means packing the variables into DAQ lists, sending the right command sequence to the ECU and manually decoding the frames it sends back. This tool does all of that automatically from just the A2L.

## Features

- Search, filter and select signals from an A2L by name, description, unit or measurement group.
- Assign signals to the ECU's events. The DAQ lists are packed for you.
- Start DAQ from CanKing and see the decoded signals in a Message Trace or a Signal Plot.
- Use XCP on CAN and CAN FD, or CCP on CAN, with any CanKing-compatible Kvaser interface.
- Generate a DBC file that decodes the DAQ frames in CanKing or any other DBC-aware tool.
- Generate a t-script that runs DAQ on a Kvaser Memorator: logging with trigger and stop conditions, pretrigger, repeated captures, and a DAQ restart if the ECU goes silent.
- Make the DBC and the t-script without CanKing, with the `a2l-daq-cli` command-line tool for Windows and Linux.

## Get started

Everything starts from the ECU's A2L file. Downloads are on the [latest release](https://github.com/Kvaser/canking-ext-xcp-ccp/releases/latest), or [build them](#build-and-test) yourself.

### In CanKing (recommended)

You need **Kvaser CanKing 7.6 or later** and a Kvaser interface connected to the ECU.

1. Download both `.ckext` files, the DAQ Configurator (`gui`) and the DAQ Decoder (`decoder`).
2. Install both in CanKing: **More** > **Extensions** > **Install**.
3. Open the DAQ Configurator view and follow its five steps, from loading the A2L to applying the setup.

The [DAQ Configurator user guide](canking-gui/user-guide.md) walks through the steps on how to use the CanKing extension.

### Without CanKing

Download `a2l-daq-cli` for Windows or Linux and run it with the A2L:

```
a2l-daq-cli path/to/ecu.a2l
```

It asks which signals to measure and how to set up the t-script, then writes a DBC and a t-script next to the A2L.
Compile the t-script with `scc.exe` from the Kvaser CANlib SDK (the CLI does this itself on Windows when it is installed), run it on a Memorator to log the ECU without a PC, and decode the logs with the DBC. There is no live view without CanKing. More in the [a2l-daq README](a2l-daq/README.md).

Questions or problems: open an [issue](https://github.com/Kvaser/canking-ext-xcp-ccp/issues)

## Components

| Directory | Contents |
|---|---|
| [canking-gui](canking-gui/README.md) | The DAQ Configurator: a CanKing workspace view, TypeScript/React. Loads the A2L, configures the DAQ Decoder, exports the DBC and t-script |
| [canking-service](canking-service/README.md) | The DAQ Decoder: a CanKing data processor, Rust compiled to wasm. Starts DAQ on the ECU and decodes the DAQ frames into signals |
| [a2l-daq](a2l-daq/README.md) | A2L parser, DAQ list packing, DBC and t-script generation. Builds `a2l-daq-cli` and the wasm component the GUI runs |
| [protocol-core](protocol-core/README.md) | What both extensions must agree on: data model, XCP/CCP command sequences, frame layout, the config JSON |
| [tests/ck-cli](tests/ck-cli/README.md) | End-to-end tests against a running CanKing |

```
A2L ──> DAQ Configurator (a2l-daq as wasm)
          ├─ config JSON ──> DAQ Decoder ──> decoded signals in CanKing
          ├─ DBC ──────────> decodes DAQ logs in any DBC-aware tool
          └─ t-script ─────> scc ──> Memorator, standalone logging
```

Both extensions take the protocol commands and the frame layout from `protocol-core`. The config JSON is the only interface between them and adding a field to it should follow [these rules](protocol-core/README.md#config-json-contract).

## Build and test

Prerequisites:

- Rust (stable) with the wasm target: `rustup target add wasm32-wasip2`
- Node.js 22 (minimum) with npm
- [cargo-about](https://github.com/EmbarkStudios/cargo-about) for `stage`: `cargo install --locked --features cli cargo-about`
- [Kvaser CanKing](https://kvaser.com/canking/) 7.6 or later to use the extensions i CanKing.
- Optional: `scc.exe` from the Kvaser CANlib SDK (Windows). The tests that compile generated t-scripts skip without it.

```sh
./run.sh          # lint, test, build and package everything
./run.sh --help   # to see how to use specific parts of the script
```

The `.ckext` packages end up in `canking-gui/dist/` and `canking-service/dist/`, and the CLI in `target/release/a2l-daq-cli`. The [Dockerfile](Dockerfile) has the same toolchain as CI.

## License

[MIT](LICENSE). The GUI depends on [`@kvaser/canking-api`](https://www.npmjs.com/package/@kvaser/canking-api), which Kvaser distributes under its own EULA, outside this license.

Each `.ckext` lists its third-party licenses: `THIRD_PARTY_LICENSES.html` for the Rust crates (cargo-about, configured in [about.toml](about.toml)) and, for the GUI, 
`dist/THIRD_PARTY_LICENSES.md` inside the `.tgz` (npm packages, from Vite's `build.license`) plus `THIRD_PARTY_LICENSES_FONTS.txt`.

Kvaser, CanKing and the Kvaser and CanKing logos (including `canking-gui/src/assets/icon.png`) are trademarks of Kvaser AB and not licensed under the MIT License.
