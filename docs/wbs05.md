# Body+ (WBS05): local Bluetooth support

Body+ (WBS05) was first sold as **Nokia Body+**, while Nokia owned Withings (2016-2018); it's the same scale.

Body+ uses the same transport as [Body (WBS06)](wbs06.md): after a weigh-in
it initiates a **Bluetooth Classic RFCOMM** connection to Home Assistant and
speaks WPP inside FragFsm frames. Body Smart (WBS13) uses Bluetooth Low Energy
GATT instead. Everything on the [WBS06 page](wbs06.md) about requirements,
pairing, synchronization and safety applies to Body+ as well. This page only
lists what is specific to it.

## What was verified

A Body+ (model ID 5, firmware 1651) was tested against the same WPP client
this integration uses, with the computer acting as the scale's RFCOMM server:

- The scale connected after a weigh-in and sent the FragFsm RESET (`01 00`).
- The probe, challenge and authentication exchange with the account's `kl`
  succeeded, and the scale was verified.
- Battery, connect reason and the stored measurements were read. Each stored
  weigh-in held a weight only (body-composition values were not reported).
- The WBS06 settings work unchanged: app version `8050004`, no `SYNC_OK`.

The Home Assistant config flow, the pairing step and the sensors for this model
are covered by simulated tests. The complete flow inside a running Home
Assistant has **not** been tried on hardware yet; reports are welcome.

## Differences from Body (WBS06)

| | Body+ (WBS05) | Body (WBS06) |
|---|---|---|
| Model ID | 5 | 7 |
| Advertised name | `Body+ NN` | `Body NN` |
| Measurement transport | Incoming Classic RFCOMM | Incoming Classic RFCOMM |
| Pairing | Just Works, BR/EDR setup mode (button held 3 s) | Same |
| Per-user sensors | Weight, last weigh-in | Weight, last weigh-in |

`uv run tools/fetch_kl.py --model 5` fetches the key of a Body+ from your own
account.

## Note on other documentation

The [openwithings](https://github.com/totruok/openwithings/blob/main/docs/protocol.md)
notes describe weight synchronization for the Body+ over BLE GATT. The unit
tested here synchronized over Classic RFCOMM, as described above. Other
firmware versions or settings may behave differently, so if your Body+ does not
connect to Home Assistant, please open an issue with the model, firmware and
transport you observed. Redact its Bluetooth address, and do not attach
`captures/` files or `kl` secrets.
