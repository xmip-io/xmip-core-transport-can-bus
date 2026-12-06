# xmip-core-transport-can-bus

Controller Area Network (CAN): one classical CAN frame, up to eight data bytes, is one Stream, its identifier beside it. A Receive Location hears every frame on its bus; a Send Location transmits one frame under its identifier. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

A Location's address names the bus, `can://can0`. The identifier is most of a frame's meaning, so it travels in the origin URI, `can://can0/0x181?extended=false`, and as the arrival's property `context::property::CAN_IDENTIFIER`, where the protocols above read it back. A send goes under the `id` setting, or the identifier its target names, `can://can0/0x18fef100` (read by `codec::hex::prefixed_number`, which refuses a sign); one over `0x7ff` is extended. Over eight bytes, or an identifier wider than the frame, is refused before the bus.

## The bus

`Bus` is the boundary, and `open_bus` the one way from an address to a bus for every technology riding on CAN: CANopen, ISO-TP (ISO 15765-2), J1939, Unified Diagnostic Services (UDS) and On-Board Diagnostics (OBD-II) build on it.

- **The Linux kernel's bus**, SocketCAN (`can0` and its kind), behind the `socketcan` feature, off by default. `xmip-service` turns it on and links this transport on Linux alone (ADR-0015, amendment 2026-11-27).
- **A simulated bus** of the address's name, a node on the broadcast medium of Xmip's software development kit (`sdk::broadcast::Medium`), where the build has no kernel bus: what every test and every machine without a CAN interface drives.

Windows and macOS have no kernel CAN socket; an adapter's vendor stack would be a further bus behind the same trait.

## The loopback session

`loopback::Session` is the two nodes every loopback over CAN stands up: a near node and a far node on one fresh simulated bus, each hearing what the other transmits. This crate's own loopback, ISO-TP's tester and electronic control unit (and so UDS's and OBD-II's), and J1939's sender and receiver all stand up this one pair. What the two nodes say to each other is the technology's.

## Acknowledgement

Acceptance is at most once (`AT_MOST_ONCE`). A CAN frame is acknowledged in its ACK slot by every controller that hears it, before any receiver reads it, and has no reply above that: nobody is left to tell how the receive cycle ended. Each frame arrives whole. The protocols above that have a reply, ISO-TP's flow control or a CANopen service data object response, answer it themselves.

## Security

- **The wire.** The host's, both ways: the bus the machine is wired to, and the kernel's or the process's own.
- **What it presents.** Nothing. A Location naming a secret is refused as its node starts.
- **Not spoken yet.** Nothing: classical CAN's standard defines no protection (open problem 278).

## The declaration

`src/declaration.rs` declares the settings and the scheme `can`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). A receive's default wait, `RECEIVE_TIMEOUT`, is declared there, and the code takes it from there.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `id` | send | required | the frame's identifier unless a target names one |
| `timeout` | receive | 1 s | a receive's wait for a frame |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
